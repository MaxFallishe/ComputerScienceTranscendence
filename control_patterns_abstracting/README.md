# Абстрагируем управляющие паттерны
Хороший способ поддерживать оптимальную компактность кода - это не забывать проверять свой код на
наличие общих структур управления и абстрагироваться от них. Ниже на трех примерах с разными управленческими шаблонами 
рассмотрим как можно преобразовать их в подходящие абстракции, при этом усовершенствов компактность кода.

## Пример №1


### Существующая версия кода
В данном примере используем контекстный менеджер чтобы скрыть логику получения данных из редиса, 
тем самым отделив внутренние операции связанные с формированием батча от записи их в постоянное 
хранилище в postgres таблице.

```python
async def transfer_sensors(redis, postgres):
    batch = await redis.read_batch(limit=500)
    if not batch:
        return

    try:
        async with postgres.transaction():
            await postgres.insert_many([event.reading for event in batch])
    except Exception:
        logger.exception("Batch processing failed")
        raise
    else:
        await redis.ack([event.id for event in batch])
```

### Обновленная версия кода
```python
class CO2SensorStream:
    
    @asynccontextmanager
    async def batch(self, limit: int):
        events = await self.read_batch(limit)
        
        yield events
        
        if events:
            self.ack([event.id for event in batch])

            
async with redis.batch(limit=500) as events:
    if events:
        await postgres.insert_many([event.reading for event in batch])
```

## Пример №2
В примере ниже можно увидеть как исходное решение, служащее для игнорирования запоздавших данных 
с датчиков при отображении пользователю, изменилось после перехода к абстракции с объединением
записи события и структуры условного изменения состояния. Важный момент что в данном примере часть 
python кода было заменено на код Lua для обеспечения атомарности кода при выполнении его редисом.

### Существующая версия кода
```python
async def receive_sensor_data(redis, reading):
    await redis.xadd(
        "sensor:events",
        reading.to_dict()
    )
    key = f"sensor:latest:{reading.sensor_id}"
    current = await redis.hgetall(key)

    if not current or reading.seq > int(current[b"seq"]):
        await redis.hset(
            key,
            mapping=reading.to_dict()
        )
        await redis.publish(
            "sensor:live",
            reading.model_dump_json()
        )
```

### Обновленная версия кода
```python
# Lua script
# local id = redis.call(
#     'XADD', KEYS[1], '*', 'data', ARGV[3]
# )
# 
# local current = redis.call(
#     'HGET', KEYS[2], 'seq'
# )
# 
# if not current or tonumber(ARGV[1]) > tonumber(current) then
#     redis.call(
#         'HSET', KEYS[2],
#         'seq', ARGV[1],
#         'data', ARGV[3]
#     )
# 
#     redis.call(
#         'PUBLISH', ARGV[2], ARGV[3]
#     )
# end
# 
# return id

async def ingest(self, reading):
    return await self.redis.eval(
        INGEST_LUA,
        2,
        "sensor:events",
        f"sensor:latest:{reading.sensor_id}",
        reading.seq,
        "sensor:live",
        reading.model_dump_json(),
    )

await sensor_feed.ingest(reading)
```

## Пример №3
В завершающем примере рассматривается код для агрегации среднего значения tvoc в минуту 
с учетом возможности задержки некоторой части значений и отсутствия гарантии последовательной
поставки данных с датчика. Через добавление абстракции `windows()` в качестве элемента 
stream processing удается инкапуслировать управление временем и жизненным циклом временного окна.

### Существующая версия кода
```python
windows = defaultdict(list)
latest = None

async for reading in sensor_stream:
    latest = max(
        latest or reading.observed_at,
        reading.observed_at
    )
    watermark = latest - timedelta(seconds=10)
    
    if reading.observed_at <= watermark:
        await late_events.store(reading)
        continue

    start = reading.observed_at.replace(
        second=0,
        microsecond=0
    )
    windows[reading.sensor_id, start].append(
        reading.value
    )

    for key in list(windows):
        sensor_id, start = key
        if start + timedelta(minutes=1) <= watermark:
            values = windows.pop(key)
            await analytics.upsert_average(
                sensor_id, start, mean(values)
            )
```

### Обновленная версия кода
```python

async for window in sensor_stream.windows(
    minutes=1.
    lateness=10,
)
    await analytics.upsert_average(
        window.sensor_id,
        window.start,
        window.average,
)
```

## Заключение
Хорошо подобранная абстракция позволяет эффективно устранять не просто повторяющийся код внутри
проекта, а повторяющуюся логику управления внутри этого кода. Кроме того явное разделение
логики захвата и освобождения некоего ресурса от кода обработки этого ресурча - весьмма частая 
закономерность, которую можно обнаружить во многих языках (AutoCloseable из Java, FileOpen из Ruby, 
RALL в Rust и C++ и т.д.).
Отдельно стоит упоминуть примеры из лекции ["Beyond PEP 8 -- Best practices for beautiful intelligible code - PyCon 2015"](https://www.youtube.com/watch?v=wf-BqAjZb8M),
в частности рефакторинг структуры управления try-except-else-finally в структуру контекстного 
менеджера with. 
