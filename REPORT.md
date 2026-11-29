# SDN — Flow Monitoring & Anomaly Detection Report

## Flow Monitoring

### Периодический опрос

Контроллер периодически отправляет запросы `OFPFlowStatsRequest` каждому подключенному коммутатору. Интервал отправки запросов определяется конфигурацией `config/monitor.json`.

Для каждого запроса сохраняются идентификатор, время отправки и полученные части ответа. При потере ответа предусмотрен таймаут, после которого программа возобновляется.

### Вычисление интенсивности

Для каждого коммутатора сохраняются время предыдущего измерения и накопительные счетчики потоков. Интенсивность трафика вычисляется на основе разности счетчиков между последовательными измерениями. Скорости потоков одного IPv4-источника суммируются.

```text
pps = Σ max(0, Δpackets) / Δtime
bps = 8 Σ max(0, Δbytes) / Δtime
```

## Anomaly Detection

### Логика детектора

При инициализации проверяется корректность конфигурации `config/policies.json`. Для каждого источника измеренная интенсивность графика сравнивается с порогом `max_pps`. При превышении порога источник временно блокируется. Информация о блокировках хранится отдельно для каждого коммутатора и IP-адреса. 

### OpenFlow-блокировка

Для каждой новой блокировки контроллер формирует и отправляет коммутатору сообщение `OFPFlowMod`. По истечении `hard_timeout` коммутатор автоматически удаляет блокирующее правило. Информация о блокировках записывается в лог контроллера и экспортируется в поле `blocked` файла `runtime/metrics.json`.

## Unit Tests
```bash
python3 -m pytest -q
```
Вывод команды:
```text
23 passed
```
Все юнит тесты успешно прошли.

## Integration Tests

### Flow Monitoring

```bash
sudo "$(which python3)" tests/integration/check_live.py --task 1
```

Вывод команды:

```text
PASS: basic IPv4 connectivity
PASS: measured traffic, max observed pps=210.89
```
Integration тесты для первого задания успешно прошли.

### Anomaly Detection

```bash
sudo "$(which python3)" tests/integration/check_live.py --task 2
```

Вывод команды:

```text
PASS: basic IPv4 connectivity
PASS: measured traffic, max observed pps=202.87
PASS: temporary drop rule installed for anomalous source
```

Integration тесты для второго задания успешно прошли.

## JSON Metrics

## OpenFlow Rules

### Before Blocking

### During Blocking

### After Block Expiration
