# Модуль Б — Настройка инфраструктуры

6 часов, 50 баллов.

## План решения

1. Базовые параметры
2. BGP и IS-IS
3. Коммутация
4. Оптимальная адресация
5. Сеть COD
6. NAT
7. DNS
8. Kea DHCPv4 и DDNS
9. Синхронизация времени
10. NODE
11. DATA
12. Центр сертификации
13. PostgreSQL и pgAdmin4
14. Zabbix
15. Кибер Бэкап
16. Бережливое производство

Решения будут добавляться после практической проверки.

## 1. Настройка базовых параметров

### Задание 1.1

> 1.1. Настройте имена устройств в соответствии с топологией:
> 
> 1.1.1. Для всех устройств используйте нижний регистр;
> 
> 1.1.2. На устройствах GW-*, PROVIDER-*, ZSPD-* в качестве доменного имени используйте ssa.prof;
> 
> 1.1.3. На устройствах COD-* в качестве доменного имени используйте cod.ssa.prof;
> 
> 1.1.4. На остальных устройствах использовать доменное имя не требуется.

### Решение — GW-CORE

Открываем консоль GW-CORE (VMID 10002), авторизуемся под root. Проверяем ОС:

```bash
cat /etc/os-release
hostnamectl
```

На стенде подтверждена ALT Server 11.0 (p11). Назначаем имя:

```bash
hostnamectl set-hostname gw-core.ssa.prof
exec bash
```

В фактическом опыте новая оболочка была запущена командой `/bin/bash`; `exec bash` — рекомендуемый эквивалент для обновления приглашения без вложенной оболочки.

Проверяем постоянное имя:

```bash
hostnamectl --static
```

Ожидаем `gw-core.ssa.prof`. На предоставленном снимке подтверждено изменение приглашения на `root@gw-core`; вывод `hostnamectl --static` ещё необходимо зафиксировать.

Проверяем интерфейсы:

```bash
ip -br link
```

| Интерфейс | Мост PVE | Назначение |
|---|---|---|
| ens18 | vmbr0 | Интернет |
| ens19 | vmbr5001 | GW-1 |
| ens20 | vmbr5002 | GW-2 |
| ens21 | vmbr5003 | GW-3 |

Имена интерфейсов подтверждены на реальном стенде. <p align="center">
  <img src="images/module-B/01/hostname-gw-core.png.png" width="700" />
</p>

На снимке показано назначение имени. Итоговый вывод `hostnamectl --static` ещё необходимо зафиксировать.

#### PROVIDER-SW (VMID 10005)

Назначаем имя устройства:

```bash
hostnamectl set-hostname provider-sw.ssa.prof
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `provider-sw.ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-provider-sw.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### ZSPD-SW (VMID 10006)

Назначаем имя устройства:

```bash
hostnamectl set-hostname zspd-sw.ssa.prof
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `zspd-sw.ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-zspd-sw.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### COD-SW-CORE (VMID 10010)

Назначаем имя устройства:

```bash
hostnamectl set-hostname cod-sw-core.cod.ssa.prof
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `cod-sw-core.cod.ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-cod-sw-core.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### COD-SRV (VMID 10012)

Назначаем имя устройства:

```bash
hostnamectl set-hostname cod-srv.cod.ssa.prof
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `cod-srv.cod.ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-cod-srv.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### DATA (VMID 10013)

Назначаем имя устройства:

```bash
hostnamectl set-hostname data
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `data`.

<p align="center">
  <img src="images/module-B/01/hostname-data.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### PUB (VMID 10014)

Назначаем имя устройства:

```bash
hostnamectl set-hostname pub
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `pub`.

<p align="center">
  <img src="images/module-B/01/hostname-pub.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### COD-ADMIN (VMID 10011)

Открываем терминал, переходим в root командой `su -`. Проверяем версию ОС командой `cat /etc/os-release`. На учебном стенде установлена ALT Workstation 10.1, тогда как задание требует версию 11. Это отличие необходимо учитывать.

Назначаем имя устройства:

```bash
hostnamectl set-hostname cod-admin.cod.ssa.prof
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `cod-admin.cod.ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-cod-admin.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.
