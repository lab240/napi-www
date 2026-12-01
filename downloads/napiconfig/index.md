---
sidebar_position: 6
title: NapiConfig
description: "NapiConfig — веб-интерфейс для настройки и мониторинга устройств сбора данных. Пакет для Armbian, Debian и Ubuntu (arm64, x86_64), встроен в NapiLinux."
keywords: [NapiConfig, napiconfig, веб-интерфейс, Armbian, Debian, Ubuntu, NapiLinux, Modbus, SNMP, датчики]
---

# NapiConfig

:::tip
Полное описание NapiConfig с установкой, возможностями и скриншотами находится на GitHub:

**[github.com/lab240/napiconfig](https://github.com/lab240/napiconfig)**
:::

**NapiConfig** — веб-интерфейс для настройки и мониторинга устройства: датчики и графики, сеть,
шлюзы Modbus RTU → Modbus TCP и SNMP v2c → SNMP v3, службы и логи, веб-терминал.

Теперь это самостоятельный продукт: NapiConfig ставится одним пакетом на **Armbian, Debian и
Ubuntu** (arm64 и x86_64). В **NapiLinux** он по-прежнему встроен, ставить ничего не нужно.

![Главная панель NapiConfig](img/01-home.png)

## Установка

Подходят Debian 12/13, Ubuntu 24.04 и Armbian на их базе. Все команды выполняются от root.

1. Подключите репозиторий NapiLab:

    ```bash
    curl -fsSL https://repo.napilab.ru/napilab.gpg | gpg --dearmor > /usr/share/keyrings/napilab.gpg
    echo "deb [signed-by=/usr/share/keyrings/napilab.gpg] https://repo.napilab.ru stable main" \
        > /etc/apt/sources.list.d/napilab.list
    ```

2. Подключите репозиторий InfluxData (из него ставится InfluxDB 2):

    ```bash
    mkdir -p /etc/apt/keyrings
    curl -fsSL https://repos.influxdata.com/influxdata-archive.key | gpg --dearmor > /etc/apt/keyrings/influxdata-archive.gpg
    echo "deb [signed-by=/etc/apt/keyrings/influxdata-archive.gpg] https://repos.influxdata.com/debian stable main" \
        > /etc/apt/sources.list.d/influxdata.list
    ```

3. Установите пакет:

    ```bash
    apt update && apt install napiconfig
    ```

4. Откройте в браузере `https://<ip-устройства>:8099/`. Вход по умолчанию — `admin` / `admin`,
   пароль сразу смените.
