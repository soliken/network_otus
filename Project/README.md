# Проектирование геораспределённой сети ЦОД на основе VXLAN EVPN

Итоговый проект курса OTUS «Дизайн сетей ЦОД».

## 1. Введение

Для объединения географически распределённых центров обработки данных необходима масштабируемая сетевая архитектура, обеспечивающая межсайтовую связность и резервирование оборудования и каналов связи. В проекте рассматриваются две независимые фабрики Spine-Leaf, объединённые посредством VXLAN EVPN Multi-Domain (Multi-Site).

Для проверки проектных решений используется виртуальный испытательный стенд EVE-NG с устройствами Arista vEOS-lab 4.33.1.1F.

## 2. Цель и задачи проекта

Цель — проектирование отказоустойчивой геораспределённой сети двух ЦОД с обеспечением межсайтовой L2- и L3-связности и проверкой выбранных решений на виртуальном стенде.

Задачи:

- Разработать топологию и адресный план двух фабрик Spine-Leaf.
- Спроектировать Underlay на основе eBGP, BFD и ECMP.
- Спроектировать Overlay на основе VXLAN и BGP EVPN.
- Обеспечить межсегментную маршрутизацию и межсайтовое взаимодействие.
- Предусмотреть резервирование оборудования, DCI и серверных подключений.
- Проверить работоспособность и отказоустойчивость проектных решений.

## 3. Требования к проектируемой сети

| Требование | Проектное решение |
|---|---|
| Географическое распределение | Две независимые фабрики |
| Масштабируемость | Spine-Leaf |
| Резервирование оборудования и каналов | Два Spine на площадку, ECMP, LACP |
| Обнаружение отказов | BFD, Link Tracking |
| Межсайтовая L2/L3-связность | EVPN Multi-Domain |
| Логическая сегментация | VLAN, VNI, VRF |
| Распределённая маршрутизация | Symmetric IRB, Anycast Gateway |
| Резервирование серверных подключений | ESI-LAG All-Active |
| Локальная связность при изоляции ЦОД | Независимые домены маршрутизации |

## 4. Архитектура и топология

На каждой площадке предусмотрены два Spine, четыре Leaf и два сервера. Каждый Leaf подключается к обоим локальным Spine. Серверы подключаются к парам Leaf посредством LACP и EVPN Multihoming.

Роли Spine и Border Gateway (BGW) совмещены для сокращения количества устройств. Между BGW предусмотрены четыре маршрутизируемых DCI-соединения по принципу Full Mesh между площадками.

Всего: 12 сетевых устройств, 4 эмулируемых сервера и 28 соединений (16 внутри фабрик, 4 DCI, 8 серверных).

```mermaid
graph TB
 subgraph DC1[ЦОД-1]
 S1[Spine-1 / BGW] & S2[Spine-2 / BGW]
 S1 & S2 --- L1[Leaf-1] & L2[Leaf-2] & L3[Leaf-3] & L4[Leaf-4]
 L1 & L2 --- H1[Host-1 / VLAN 100]
 L3 & L4 --- H2[Host-2 / VLAN 200]
 end
 subgraph DC2[ЦОД-2]
 S3[Spine-3 / BGW] & S4[Spine-4 / BGW]
 S3 & S4 --- L5[Leaf-5] & L6[Leaf-6] & L7[Leaf-7] & L8[Leaf-8]
 L5 & L6 --- H3[Host-3 / VLAN 100]
 L7 & L8 --- H4[Host-4 / VLAN 200]
 end
 S1 --- S3 & S4
 S2 --- S3 & S4
```

![Топология виртуального стенда EVE-NG](screenshots/topology.png)

## 5. Адресный план

### 5.1. Транспортные сети

| Назначение | ЦОД-1 | ЦОД-2 |
|---|---|---|
| Point-to-point | 10.1.0.0/24 | 10.2.0.0/24 |
| Loopback0 — Router ID | 10.1.1.0/24 | 10.2.1.0/24 |
| Loopback1 — VTEP | 10.1.2.0/24 | 10.2.2.0/24 |
| Loopback2 — общий BGW VTEP | 10.1.2.254/32 | 10.2.2.254/32 |

Для DCI выделен диапазон 10.255.0.0/24. Маршрутизируемые соединения используют маску /30, Loopback — /32.

### 5.2. ASN и Loopback

| Устройство | ASN | Loopback0 | Loopback1 |
|---|---:|---|---|
| Spine-1 | 64601 | 10.1.1.1/32 | 10.1.2.1/32 |
| Spine-2 | 64601 | 10.1.1.2/32 | 10.1.2.2/32 |
| Leaf-1 | 64602 | 10.1.1.11/32 | 10.1.2.11/32 |
| Leaf-2 | 64603 | 10.1.1.12/32 | 10.1.2.12/32 |
| Leaf-3 | 64604 | 10.1.1.13/32 | 10.1.2.13/32 |
| Leaf-4 | 64605 | 10.1.1.14/32 | 10.1.2.14/32 |
| Spine-3 | 64701 | 10.2.1.3/32 | 10.2.2.3/32 |
| Spine-4 | 64701 | 10.2.1.4/32 | 10.2.2.4/32 |
| Leaf-5 | 64702 | 10.2.1.15/32 | 10.2.2.15/32 |
| Leaf-6 | 64703 | 10.2.1.16/32 | 10.2.2.16/32 |
| Leaf-7 | 64704 | 10.2.1.17/32 | 10.2.2.17/32 |
| Leaf-8 | 64705 | 10.2.1.18/32 | 10.2.2.18/32 |

### 5.3. Соединения Spine — Leaf

| ЦОД | Spine / порт | IP Spine | Leaf / порт | IP Leaf |
|---|---|---|---|---|
| 1 | Spine-1 / Et3 | 10.1.0.1/30 | Leaf-1 / Et1 | 10.1.0.2/30 |
| 1 | Spine-1 / Et4 | 10.1.0.5/30 | Leaf-2 / Et1 | 10.1.0.6/30 |
| 1 | Spine-1 / Et5 | 10.1.0.9/30 | Leaf-3 / Et1 | 10.1.0.10/30 |
| 1 | Spine-1 / Et6 | 10.1.0.13/30 | Leaf-4 / Et1 | 10.1.0.14/30 |
| 1 | Spine-2 / Et3 | 10.1.0.17/30 | Leaf-1 / Et2 | 10.1.0.18/30 |
| 1 | Spine-2 / Et4 | 10.1.0.21/30 | Leaf-2 / Et2 | 10.1.0.22/30 |
| 1 | Spine-2 / Et5 | 10.1.0.25/30 | Leaf-3 / Et2 | 10.1.0.26/30 |
| 1 | Spine-2 / Et6 | 10.1.0.29/30 | Leaf-4 / Et2 | 10.1.0.30/30 |
| 2 | Spine-3 / Et3 | 10.2.0.1/30 | Leaf-5 / Et1 | 10.2.0.2/30 |
| 2 | Spine-3 / Et4 | 10.2.0.5/30 | Leaf-6 / Et1 | 10.2.0.6/30 |
| 2 | Spine-3 / Et5 | 10.2.0.9/30 | Leaf-7 / Et1 | 10.2.0.10/30 |
| 2 | Spine-3 / Et6 | 10.2.0.13/30 | Leaf-8 / Et1 | 10.2.0.14/30 |
| 2 | Spine-4 / Et3 | 10.2.0.17/30 | Leaf-5 / Et2 | 10.2.0.18/30 |
| 2 | Spine-4 / Et4 | 10.2.0.21/30 | Leaf-6 / Et2 | 10.2.0.22/30 |
| 2 | Spine-4 / Et5 | 10.2.0.25/30 | Leaf-7 / Et2 | 10.2.0.26/30 |
| 2 | Spine-4 / Et6 | 10.2.0.29/30 | Leaf-8 / Et2 | 10.2.0.30/30 |

### 5.4. DCI

| Устройство / порт | IP | Устройство / порт | IP |
|---|---|---|---|
| Spine-1 / Et1 | 10.255.0.1/30 | Spine-3 / Et1 | 10.255.0.2/30 |
| Spine-1 / Et2 | 10.255.0.5/30 | Spine-4 / Et1 | 10.255.0.6/30 |
| Spine-2 / Et1 | 10.255.0.9/30 | Spine-3 / Et2 | 10.255.0.10/30 |
| Spine-2 / Et2 | 10.255.0.13/30 | Spine-4 / Et2 | 10.255.0.14/30 |

### 5.5. Клиентские сегменты

| VLAN | L2VNI | Подсеть | Anycast Gateway | Локальный RT | RT DCI |
|---|---:|---|---|---|---|
| 100 | 10100 | 192.168.100.0/24 | 192.168.100.1 | 64600:10100 | 64900:10100 |
| 200 | 10200 | 192.168.200.0/24 | 192.168.200.1 | 64600:10200 | 64900:10200 |

Оба сегмента относятся к VRF-A (L3VNI 50000, RT 64600:50000). Общий MAC распределённого шлюза — `00:1c:73:00:00:99`.

| Сервер | Пара Leaf | IP /24 | VLAN | Port-Channel | ESI |
|---|---|---|---:|---|---|
| Host-1 | Leaf-1/2 | 192.168.100.11 | 100 | Po1 | 0000:0000:0000:0000:0001 |
| Host-2 | Leaf-3/4 | 192.168.200.12 | 200 | Po2 | 0000:0000:0000:0000:0002 |
| Host-3 | Leaf-5/6 | 192.168.100.13 | 100 | Po3 | 0000:0000:0000:0000:0003 |
| Host-4 | Leaf-7/8 | 192.168.200.14 | 200 | Po4 | 0000:0000:0000:0000:0004 |

## 6. Проектирование Underlay

Внутри каждой фабрики используется eBGP IPv4 Unicast. Spine одной площадки имеют общий ASN, каждый Leaf — собственный ASN. Соседства устанавливаются по непосредственно подключённым маршрутизируемым интерфейсам.

Предусмотрены два равнозначных пути ECMP, BFD и BGP-таймеры Keepalive/Hold 3/9 секунд. В Underlay анонсируются Loopback через фильтрацию connected-маршрутов; транзитные /30 не распространяются. MTU транспортных интерфейсов — 9214 байт.

Пример для Leaf-1 (фрагмент):

```text
ip prefix-list PL-LOOPBACK
   seq 10 permit 10.1.1.0/24 eq 32
   seq 20 permit 10.1.2.0/24 eq 32
route-map RM_FROM_CONNECTED_BGP permit 10
   match ip address prefix-list PL-LOOPBACK
router bgp 64602
   router-id 10.1.1.11
   maximum-paths 2 ecmp 2
   neighbor SPINE peer group
   neighbor SPINE remote-as 64601
   neighbor SPINE bfd
   neighbor SPINE timers 3 9
   neighbor 10.1.0.1 peer group SPINE
   neighbor 10.1.0.17 peer group SPINE
   address-family ipv4
      neighbor SPINE activate
      redistribute connected route-map RM_FROM_CONNECTED_BGP
```


### Проверка Underlay

**ЦОД-1: BGP, BFD и таблица маршрутизации Leaf-1**

![ЦОД-1: BGP, BFD и таблица маршрутизации Leaf-1](screenshots/underlay_leaf1.png)

**ЦОД-2: BGP, BFD и таблица маршрутизации Leaf-5**

![ЦОД-2: BGP, BFD и таблица маршрутизации Leaf-5](screenshots/underlay_leaf5.png)

**ЦОД-1: проверка транспортного MTU**

![ЦОД-1: проверка транспортного MTU](screenshots/underlay_ping_leaf1.png)

**ЦОД-2: проверка транспортного MTU**

![ЦОД-2: проверка транспортного MTU](screenshots/underlay_ping_leaf5.png)

## 7. Проектирование Overlay

BGP EVPN-соседства организуются между Loopback0 Leaf и Spine с использованием eBGP Multihop. Для EVPN передаются extended communities; IPv4 Unicast для этих соседств отключён. Spine сохраняет Next Hop при распространении маршрутов внутри локальной фабрики.

На Leaf используется VXLAN с источником Loopback1 и UDP-портом 4789. L2VNI обеспечивает связность внутри VLAN, L3VNI — маршрутизацию между сегментами в VRF-A посредством Symmetric IRB. Распределённый Anycast Gateway обеспечивает одинаковые IP и MAC шлюза на соответствующих Leaf обеих площадок.

RD локальных MAC-VRF формируется как `Loopback0:L2VNI`, RD IP-VRF — `Loopback0:50000`. RT определяют принадлежность маршрутов к сегментам и VRF.

| Тип EVPN-маршрута | Назначение |
|---|---|
| Type-1 (Ethernet Auto-Discovery) | Multihoming, массовый отзыв маршрутов |
| Type-2 (MAC/IP) | Распространение MAC- и IP-адресов клиентов |
| Type-3 (IMET) | Формирование списка VTEP для BUM-трафика |
| Type-4 (Ethernet Segment) | Обнаружение участников ES и выбор DF |
| Type-5 (IP Prefix) | Распространение IP-префиксов VRF |

Пример VXLAN и шлюза на Leaf-1:

```text
vrf instance VRF-A
interface Vlan100
   vrf VRF-A
   ip address virtual 192.168.100.1/24
interface Vxlan1
   vxlan source-interface Loopback1
   vxlan udp-port 4789
   vxlan vlan 100 vni 10100
   vxlan vrf VRF-A vni 50000
ip virtual-router mac-address 00:1c:73:00:00:99
ip routing vrf VRF-A
```


### Проверка Overlay

**EVPN и VXLAN на Leaf-1**

![EVPN и VXLAN на Leaf-1](screenshots/overlay_leaf1.png)

**EVPN и VXLAN на Leaf-5**

![EVPN и VXLAN на Leaf-5](screenshots/overlay_leaf5.png)

**EVPN Type-2: MAC/IP**

![EVPN Type-2: MAC/IP](screenshots/evpn_type2.png)

**EVPN Type-3: IMET и Flood VTEP**

![EVPN Type-3: IMET и Flood VTEP](screenshots/evpn_type3.png)

**EVPN Type-5: IP-префиксы**

![EVPN Type-5: IP-префиксы](screenshots/evpn_type5.png)

**VRF-A и шлюз VLAN 100 на Leaf-1**

![VRF-A и шлюз VLAN 100 на Leaf-1](screenshots/vrf_leaf1.png)

**VRF-A и шлюз VLAN 200 на Leaf-7**

![VRF-A и шлюз VLAN 200 на Leaf-7](screenshots/vrf_leaf7.png)

## 8. Проектирование межсайтового взаимодействия

DCI использует отдельные eBGP-соседства IPv4 Unicast и EVPN. Prefix-list ограничивают обмен транспортными маршрутами адресами пограничных шлюзов. Удалённые транспортные префиксы не распространяются на локальные Leaf.

| Параметр | ЦОД-1 | ЦОД-2 |
|---|---|---|
| Локальный EVPN Domain ID | 64601:1 | 64701:1 |
| Remote Domain ID | 64600:1 | 64600:1 |
| Общий BGW VTEP | 10.1.2.254 | 10.2.2.254 |
| BGW Router MAC | 02:00:00:00:01:fe | 02:00:00:00:02:fe |

BGW выполняют междоменное распространение EVPN-маршрутов с переоформлением Next Hop. Для MAC-VRF предусмотрены отдельные RD удалённого домена (`Loopback0:20100` и `Loopback0:20200`) и RT DCI. Для Type-5 используется междоменная обработка Next Hop; на каждом BGW явно задан Router ID в VRF-A.

Ключевой фрагмент конфигурации Spine-1:

```text
router bgp 64601
   bgp bestpath d-path
   address-family evpn
      neighbor DCI-EVPN activate
      neighbor DCI-EVPN domain remote
      neighbor EVPN-LEAF activate
      domain identifier 64601:1
      domain identifier 64600:1 remote
      neighbor default next-hop-self received-evpn-routes route-type ip-prefix inter-domain
   vrf VRF-A
      rd 10.1.1.1:50000
      route-target import evpn 64600:50000
      route-target export evpn 64600:50000
      router-id 10.1.1.1
```


### Проверка DCI и EVPN Multi-Domain

**DCI Underlay на Spine-1**

![DCI Underlay на Spine-1](screenshots/dci_underlay_spine1.png)

**DCI Underlay на Spine-3**

![DCI Underlay на Spine-3](screenshots/dci_underlay_spine3.png)

**Spine-1: EVPN Multi-Domain (1/3)**

![Spine-1: EVPN Multi-Domain (1/3)](screenshots/evpn_multidomain_spine1_1.png)

**Spine-1: EVPN Multi-Domain (2/3)**

![Spine-1: EVPN Multi-Domain (2/3)](screenshots/evpn_multidomain_spine1_2.png)

**Spine-1: EVPN Multi-Domain (3/3)**

![Spine-1: EVPN Multi-Domain (3/3)](screenshots/evpn_multidomain_spine1_3.png)

**Spine-3: EVPN Multi-Domain**

![Spine-3: EVPN Multi-Domain](screenshots/evpn_multidomain_spine3.png)

**Spine-1: Anycast VTEP, VXLAN и Link Tracking**

![Spine-1: Anycast VTEP, VXLAN и Link Tracking](screenshots/bgw_spine1.png)

**Spine-2: Anycast VTEP, VXLAN и Link Tracking**

![Spine-2: Anycast VTEP, VXLAN и Link Tracking](screenshots/bgw_spine2.png)

**Spine-3: Anycast VTEP, VXLAN и Link Tracking**

![Spine-3: Anycast VTEP, VXLAN и Link Tracking](screenshots/bgw_spine3.png)

**Spine-4: Anycast VTEP, VXLAN и Link Tracking**

![Spine-4: Anycast VTEP, VXLAN и Link Tracking](screenshots/bgw_spine4.png)

**ECMP до общего VTEP в ЦОД-1**

![ECMP до общего VTEP в ЦОД-1](screenshots/anycast_vtep_dc1.png)

**ECMP до общего VTEP в ЦОД-2**

![ECMP до общего VTEP в ЦОД-2](screenshots/anycast_vtep_dc2.png)

## 9. Подключение серверов

Каждый сервер подключается двумя интерфейсами к разным Leaf. На сервере формируется маршрутизируемый Port-Channel с LACP, на Leaf — access Port-Channel с одинаковым ESI, ES-Import RT и LACP System ID в пределах пары.

Режим All-Active позволяет использовать оба подключения. DF Election определяет ответственный Leaf для передачи BUM-трафика в Ethernet Segment; Non-DF не означает отключение всего пользовательского трафика.

Пример Leaf-7:

```text
interface Port-Channel4
   switchport access vlan 200
   evpn ethernet-segment
      identifier 0000:0000:0000:0000:0004
      route-target import 02:00:00:00:00:04
   lacp system-id 0200.0000.0004
interface Ethernet3
   channel-group 4 mode active
```


### Проверка EVPN Multihoming

**Leaf-1: LACP и Ethernet Segment**

![Leaf-1: LACP и Ethernet Segment](screenshots/esi_leaf1.png)

**Leaf-2: LACP и Ethernet Segment**

![Leaf-2: LACP и Ethernet Segment](screenshots/esi_leaf2.png)

**Host-1: состояние LACP**

![Host-1: состояние LACP](screenshots/lacp_host1.png)

**Служебные маршруты EVPN Multihoming**

![Служебные маршруты EVPN Multihoming](screenshots/evpn_multihoming.png)

## 10. Обеспечение отказоустойчивости

Резервирование предусмотрено на уровнях серверного подключения, фабрики и DCI. При отказе обоих DCI-интерфейсов одного BGW необходимо исключить его из путей межсайтовой передачи, даже если локальные подключения остаются активными.

Для этого применяется Link Tracking: Ethernet1–2 являются upstream-интерфейсами, Loopback2 — downstream. При потере обоих DCI-линков общий VTEP на изолированном BGW отключается и его маршрут отзывается. После восстановления предусмотрена задержка 15 секунд.

```text
link tracking group DCI
   recovery delay 15
interface Ethernet1
   link tracking group DCI upstream
interface Ethernet2
   link tracking group DCI upstream
interface Loopback2
   link tracking group DCI downstream
```

Механизм отслеживает состояние локальных интерфейсов и сам по себе не гарантирует обнаружение всех удалённых отказов при сохранении физического линка.

## 11. Проверка проектных решений

### 11.1. Функциональное тестирование

На виртуальном стенде проверены доступность распределённых шлюзов, локальная и межсайтовая связность. Ниже приведены результаты, полностью видимые на приложенных скриншотах.

| Источник | Назначение | Тип связности | ICMP |
|---|---|---|---|
| Host-1 | 192.168.100.1 | Anycast Gateway | 10/10 |
| Host-1 | Host-2 | Локальная L3 | 10/10 |
| Host-1 | Host-3 | Межсайтовая L2 | 10/10 |
| Host-3 | 192.168.100.1 | Anycast Gateway | 10/10 |
| Host-3 | Host-1 | Межсайтовая L2 | 10/10 |
| Host-3 | Host-2 | Межсайтовая L3 | 10/10 |

Во всех приведённых сериях потери составили 0%. На скриншотах также видны ответы Host-4, но итоговая статистика этих серий не попала в кадр. Остальные направления и связность тестовых Loopback100 (172.16.1.1/32 и 172.16.2.1/32 в VRF-A) проверялись ранее; отдельные скриншоты не приложены.

#### Результаты ICMP-проверок

**Проверка связности с Host-1**

![Проверка связности с Host-1](screenshots/ping_host1.png)

**Проверка связности с Host-3**

![Проверка связности с Host-3](screenshots/ping_host3.png)

### 11.2. Проверка отказоустойчивости

По результатам испытаний, подтверждённым автором проекта, предусмотренные механизмы резервирования работоспособны. В частности, проверялось исключение BGW при потере его DCI-соединений и восстановление межсайтовой связности. Количественные показатели времени сходимости и потерь непосредственно в момент отказа не приводятся: отдельные протоколы измерений не приложены.

Сквозной клиентский MTU 9000 не подтверждён; настройка MTU 9214 на транспортных линках не является доказательством поддержки Jumbo Frames по всему пути. Производительность физического оборудования на виртуальном стенде не оценивается.

### 11.3. Демонстрация отказоустойчивости

На защите проекта предусмотрена демонстрация следующих сценариев:

| Сценарий | Ожидаемый результат |
|---|---|
| Отказ одного серверного подключения | Связность через второй Leaf |
| Потеря обоих DCI-линков одного BGW | Отзыв общего VTEP с изолированного BGW, межсайтовая связность через оставшийся BGW |
| Полная изоляция площадки | Сохранение локальной связности, недоступность удалённой площадки |

## 12. Заключение

Разработан проект геораспределённой сети двух ЦОД на основе Spine-Leaf и VXLAN EVPN. Предусмотрены независимые транспортные домены, межсайтовая L2/L3-связность, распределённая маршрутизация, резервирование BGW и подключение серверов посредством ESI-LAG All-Active.

Работоспособность основных проектных решений подтверждена на виртуальном испытательном стенде. Разработанные топология, адресный план и конфигурации могут служить основой для дальнейшей детализации проекта с учётом требований реальной инфраструктуры.

## 13. Конфигурации оборудования

Полные конфигурации устройств виртуального стенда:

| ЦОД-1 | ЦОД-2 |
|---|---|
| [Spine-1](configs/Spine_1.txt) | [Spine-3](configs/Spine_3.txt) |
| [Spine-2](configs/Spine_2.txt) | [Spine-4](configs/Spine_4.txt) |
| [Leaf-1](configs/Leaf_1.txt) | [Leaf-5](configs/Leaf_5.txt) |
| [Leaf-2](configs/Leaf_2.txt) | [Leaf-6](configs/Leaf_6.txt) |
| [Leaf-3](configs/Leaf_3.txt) | [Leaf-7](configs/Leaf_7.txt) |
| [Leaf-4](configs/Leaf_4.txt) | [Leaf-8](configs/Leaf_8.txt) |
| [Host-1](configs/Host_1.txt) | [Host-3](configs/Host_3.txt) |
| [Host-2](configs/Host_2.txt) | [Host-4](configs/Host_4.txt) |

> В файле Spine_4.txt восстановлены отсутствовавшие разделители адресов, масок, MAC, RD и RT по адресному плану и конфигурации Spine-3. Исправленный экспорт отдельно на устройстве не проверялся.
