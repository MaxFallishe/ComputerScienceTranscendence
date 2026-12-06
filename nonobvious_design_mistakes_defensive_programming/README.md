# Неочевидные проектные ошибки (отладка, логи, проверки)
Если проект нуждается в большом количестве проверок, некототорые из которых могут растягиваться на длинные цепочки условных операторов
высока вероятность что существует проблема на уровне дизайна, так как проверки которые необходимо осуществлять по логике проекта не вытекают
логически из дизайна системы. На тоже может указывать большой "потенциал" проекта к покрытию логированием (или отладкой), когда за какую функциональность не возьмешься
сразу же возникает мысль о том, что было бы неплохо подстраховаться посредством логгером на протяжении всего пути исполнения. 
Ниже на примерах попробуем рассмотреть как можно по другому взглянуть на привычные способы борьбы с ошибками в коде.

## Пример №1
Переводим проверку полноценности данных (количество пришедших батчей) из плоскости индивидуального условного оператора в каждом методе по обработке
в плоскость работы с типами - теперь есть возможность явно указать `CompleteWindow` в сигнатуре методов.

### Существующая версия кода
```python
...

def calculate_air_quality(batches):
    if len(batches) < MIN_BATCH_COUNT:
        logger.warning("Breached sensor data threshold")
        return None

    return calculate_aqi(batches)

...
```

### Обновленная версия кода
```python
...

class CompleteWindow(BaseModel):
    model_config = ConfigDict(frozen=True)

    batches: Annotated[
        tuple[MeasurementBatch, ...],
        Field(min_length=8),
    ]

class IncompleteWindow(BaseModel):
    model_config = ConfigDict(frozen=True)

    batches: Annotated[
        tuple[MeasurementBatch, ...],
        Field(max_length=7),
    ]

def build_window(
    batches: tuple[MeasurementBatch, ...],
) -> CompleteWindow | IncompleteWindow:

    if len(batches) >= MIN_BATCH_COUNT:
        return CompleteWindow(batches=batches)

    return IncompleteWindow(batches=batches)

...
```

## Пример №2
Здесь посмотрим на то как можно исправить некорректные состояния в модели данных. Очень часто спустя некоторое время требуется добавить поле, которое логически конфликтует
с имеющимися с точки зрения новой потенциаьной ситуации, лучше сразу в этом случае разграничить допустимые и недопустимые состояния.
В этом случае ниже это сделано через функционал Pydantic, теперь исключена ситуация в которой, к примеру, и `co2 = None` и `is_online = True`.

### Существующая версия кода
```python
...

class SensorResponse(BaseModel):
    sensor_id: int
    is_online: bool
    pm25: float | None = None
    co2: float | None = None
    measured_at: datetime | None = None
    
...    
```

### Обновленная версия кода
```python
...

class DomainModel(BaseModel):
    model_config = ConfigDict(
        frozen=True,
        extra="forbid",
    )


class AirReading(DomainModel):
    pm25: float
    co2: float
    measured_at: AwareDatetime


class LiveSensor(DomainModel):
    sensor_id: int
    status: Literal["live"] = "live"
    reading: AirReading


class StaleSensor(DomainModel):
    sensor_id: int
    status: Literal["stale"] = "stale"
    last_reading: AirReading
    
...    
```

## Пример №3
В данном примере можно заметить как каскад условных операторов приводит к race condition, поэтому вместо проверок на python
лучше делегировать логику проверки легитимности присваивания датчика к проекту на postgres в проекте.

### Существующая версия кода
```python
...

if not account.subscription_active:
    raise SubscriptionRequired()

if project.account_id != account_id:
    raise PermissionDenied()

if sensor.account_id != account_id:
    raise PermissionDenied()

count = await db.count_attached_sensors(account_id)

if count >= account.plan.sensor_limit:
    raise SensorLimitExceeded()
await db.attach_sensor(project_id, sensor_id)

...
```

### Обновленная версия кода
```sql
CREATE TABLE sensor_slots (
    account_id BIGINT NOT NULL REFERENCES accounts(id),
    slot_no INTEGER NOT NULL CHECK (slot_no > 0),

    PRIMARY KEY (account_id, slot_no)
);

CREATE TABLE project_sensors (
    account_id BIGINT NOT NULL,
    project_id BIGINT NOT NULL,
    sensor_id BIGINT NOT NULL,
    slot_no INTEGER NOT NULL,

    PRIMARY KEY (account_id, sensor_id),

    UNIQUE (account_id, slot_no),

    FOREIGN KEY (account_id, slot_no)
        REFERENCES sensor_slots(account_id, slot_no),

    FOREIGN KEY (account_id, project_id)
        REFERENCES projects(account_id, id),

    FOREIGN KEY (account_id, sensor_id)
        REFERENCES sensors(account_id, id)
);
```

## Пример №4
В этом примере можно увидеть как следует перекладывать функционала валидации на существующие инстурменты и встраивать в дизайн проекта
вместо того что выстраивать цепочку проверок.

### Существующая версия кода
```python
...

async def process_ESP32_sensor_measurements(project, measurements):
    settings = project.settings
    if settings.get("mode") not in ["raw", "aggregated"]:
        raise InvalidSettings()

    if settings["mode"] == "aggregated":
        if settings.get("interval") is None:
            raise InvalidInterval()

        if settings["interval"] <= 0:
            raise InvalidInterval()

        if settings.get("function") not in ["max", "min"]:
            raise InvalidAggregation()

        return aggregate(measurements, settings)

    return measurements

...
```

### Обновленная версия кода
```python
...

class SettingsModel(BaseModel):
    model_config = ConfigDict(
        frozen=True,
        extra="forbid",
        strict=True,
    )

class RawSettings(SettingsModel):
    mode: Literal["raw"]


class AggregatedSettings(SettingsModel):
    mode: Literal["aggregated"]

    interval_seconds: Annotated[
        int, Field(ge=10, le=3600)
    ]

    function: Literal["max", "min"]

AnalyticsSettings = Annotated[
    RawSettings | AggregatedSettings,
    Field(discriminator="mode"),
]


class ProjectSettings(SettingsModel):
    analytics: AnalyticsSettings

@app.put("/projects/{project_id}/settings")
async def update_ESP32_sensor_settings(
    project_id: int,
    settings: ProjectSettings,
):
    await repository.save_settings(project_id, settings)
    return settings
...    
```

## Пример №5
В заключающем примере, пример будет построен вокруг timeseries структуры. В изначальном варианте данные о подключении/отключении данных 
хранились в формате (sensor_id, event, timestamp) без учета привязки событий друг к другу. Исправив это на уровне структуры данных в postgres через представления подключения в качестве timeseries
появилась возможность исключить ситуации с "потеренными" парами подключения и отключения, "переизбытка" событий для одной сессии, записи в нахлест 
и одновременные подключения на один сенсор.  

### Существующая версия кода
```python
CREATE TABLE sensor_events (
    id BIGSERIAL PRIMARY KEY,
    sensor_id BIGINT NOT NULL,
    event_type TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL
);
```

### Обновленная версия кода
```python
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE sensor_connections (
    id BIGSERIAL PRIMARY KEY,

    sensor_id BIGINT NOT NULL REFERENCES sensors(id),

    connected_at TIMESTAMPTZ NOT NULL,
    disconnected_at TIMESTAMPTZ,

    CHECK (
        disconnected_at IS NULL
        OR disconnected_at > connected_at
    ),

    EXCLUDE USING gist (
        sensor_id WITH =,
        tstzrange(
            connected_at,
            disconnected_at,
            '[)'
        ) WITH &&
    )
);
```

## Заключение
При проектировании API, типов и структур данных - фактически происходит выбор множества состояний в которых может находится программа.
Поэтому следует проектировать сразу такое множества, которое не содержит ошибочных состояний, в это особую помощь вам составит
работа над системой типов, однако это тот процесс который должен быть проделан качественно и не может быть сделан сепарировано только там где
этого бы хотелось. 

Защитное же программирование (накачивание своего кода всяческими внутренними проверками) может указывать на то
что в программе уже появилось что-то от чего нужно защищаться, отчего не стоит препятствовать ошибкам специально, а наоборот
делать ошибки невозможными