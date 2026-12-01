---
sidebar_position: 8
title: Репозиторий repo.napilab.ru
description: "repo.napilab.ru — APT-репозиторий проекта Napi: NapiConfig, Telegraf, InfluxDB, шлюзы Modbus, утилиты для плат NAPI. Debian, Ubuntu, Armbian, arm64 и amd64."
keywords: [repo.napilab.ru, apt, репозиторий, NapiLab, NapiConfig, napi-discovery, mbusd, Modbus, Armbian, Debian, Ubuntu]
---

# Репозиторий repo.napilab.ru

**repo.napilab.ru** — APT-репозиторий проекта Napi. В нём собраны пакеты для плат NAPI и для
обычных систем: Debian 12/13, Ubuntu 24.04 и Armbian на их базе. Есть сборки для **arm64** (платы
NAPI и другие ARM-платы) и **amd64** (обычные ПК и серверы); apt сам выбирает нужную архитектуру.
Пакеты подписаны ключом NapiLab.

Репозиторий поддерживает команда **NapiLab**. Скрипты, которыми он собирается:
[github.com/lab240/repo-napilab](https://github.com/lab240/repo-napilab).

## Подключение

Все команды выполняются от root:

```bash
curl -fsSL https://repo.napilab.ru/napilab.gpg | gpg --dearmor > /usr/share/keyrings/napilab.gpg
echo "deb [signed-by=/usr/share/keyrings/napilab.gpg] https://repo.napilab.ru stable main" \
    > /etc/apt/sources.list.d/napilab.list
apt update
```

После этого пакеты ставятся обычным способом, например `apt install napiconfig`.

## Пакеты

### Веб-интерфейс и мониторинг

| Пакет | Что это | Исходный код |
|---|---|---|
| napiconfig | Веб-конфигуратор NapiConfig: датчики, графики, сеть, шлюзы Modbus и SNMP | [lab240/napiconfig](https://github.com/lab240/napiconfig) (описание), [napi-api](https://gitlab.nnz-ipc.net/pub/napilinux/napi-api), [napi-ui](https://gitlab.nnz-ipc.net/pub/napilinux/napi-ui), [napiconfig-make-deb](https://github.com/lab240/napiconfig-make-deb) |
| telegraf-light | Telegraf с урезанным набором плагинов, сбор данных с датчиков | [lab240/telegraf-ligth](https://github.com/lab240/telegraf-ligth) |
| influxdb2, influxdb2-cli | База данных временных рядов InfluxDB 2 и её консольный клиент | [influxdata/influxdb](https://github.com/influxdata/influxdb) |
| napi-grafana | Grafana для плат NAPI: источник данных InfluxDB и дашборды датчиков | [lab240/telegraf-grafana-configs](https://github.com/lab240/telegraf-grafana-configs) |
| napi-grafana-repo | Подключает официальный APT-репозиторий Grafana | [apt.grafana.com](https://apt.grafana.com) |

### Modbus

| Пакет | Что это | Исходный код |
|---|---|---|
| mbusd | Шлюз Modbus TCP → Modbus RTU | [3cky/mbusd](https://github.com/3cky/mbusd) |
| mbusgw-t2r | Многопортовый многопоточный шлюз Modbus TCP → RTU | [napilab/mbus-gw-t2r](https://github.com/napilab/mbus-gw-t2r) |
| modlink | Мост Modbus TCP → Modbus RTU | [napilab/modlink](https://github.com/napilab/modlink) |
| mbscan | Быстрый поиск устройств на шине Modbus RTU | [lab240/mbscan](https://github.com/lab240/mbscan) |
| modbus-slave | Эмулятор Modbus RTU slave, программный датчик | [lab240/modbus-slave](https://github.com/lab240/modbus-slave) |

### Утилиты для плат

| Пакет | Что это | Исходный код |
|---|---|---|
| napi-discovery | Поиск плат NAPI в сети без знания IP (бывший napi-avahi) | [lab240/napi-discovery](https://github.com/lab240/napi-discovery) |
| napi-mac | MAC-адреса из EEPROM платы NAPI (только arm64) | [lab240/napi-macs-from-eeprom](https://github.com/lab240/napi-macs-from-eeprom) |
| i2cscan | Лёгкий сканер шины I2C | [lab240/i2cscan](https://github.com/lab240/i2cscan) |
| gpiod | Утилиты и библиотека для работы с GPIO | [libgpiod](https://github.com/brgl/libgpiod) |
| ttyd | Терминал Linux в браузере | [tsl0922/ttyd](https://github.com/tsl0922/ttyd) |
| rkdeveloptool | Прошивка плат Rockchip по USB (maskrom / loader) | [rockchip-linux/rkdeveloptool](https://github.com/rockchip-linux/rkdeveloptool) |

### NAPI-Switch

| Пакет | Что это | Исходный код |
|---|---|---|
| napi-switchd | Служба управления NAPI-Switch: REST API и веб-интерфейс (только arm64) | [lab240/napiswitch](https://github.com/lab240/napiswitch) |
| napi-mrp | Демон кольца MRP (IEC 62439-2) для NAPI-Switch | [microchip-ung/mrp](https://github.com/microchip-ung/mrp) |

### Розетки donoff

| Пакет | Что это | Исходный код |
|---|---|---|
| donoff-server | Локальный сервер для розеток donoff: брокер, история, панель | [dmnovikov/donoff-plate](https://github.com/dmnovikov/donoff-plate) |
