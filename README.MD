# Домашнее задание к занятию «Disaster Recovery и Keepalived»

---

## Задание 1. HSRP

На схеме hsrp_active.pkt настроена отказоустойчивость с использованием HSRP:

- **Router1**: IP 192.168.0.2/24, HSRP priority 105, preempt включён (Active)
- **Router2**: IP 192.168.0.3/24, HSRP priority 100 (Standby)
- **Virtual IP**: 192.168.0.1 — шлюз по умолчанию для PC0

![Схема HSRP](screenshots/hsrp_scheme.png)

### Настройка track для интерфейса Gi0/0

Для отслеживания состояния интерфейса Gi0/0 на Router1 необходимо добавить:

```
Router1(config)# track 1 interface GigabitEthernet0/0 line-protocol
Router1(config)# interface GigabitEthernet0/1
Router1(config-if)# standby 0 track 1 decrement 10
```

При падении интерфейса Gi0/0:
- Приоритет Router1 снижается с 105 до 95
- Router2 с приоритетом 100 становится Active
- Трафик автоматически переключается на Router2

---

## Задание 2. Keepalived

Настроена отказоустойчивость с использованием Keepalived на двух Ubuntu VM.

### Схема

| Роль | IP-адрес | Priority |
|------|----------|----------|
| MASTER | 10.1.0.1 | 100 |
| BACKUP | 10.1.0.2 | 90 |
| **VIP** | **10.1.0.100** | - |

### Скрипт проверки /usr/local/bin/check_nginx.sh

```bash
#!/bin/bash
# Проверка порта 80
if ! nc -z localhost 80; then
    exit 1
fi
# Проверка наличия index.html
if ! curl -s http://localhost/ | grep -q "html"; then
    exit 1
fi
exit 0
```

### Конфигурация MASTER (/etc/keepalived/keepalived.conf)

```
vrrp_script check_nginx {
    script "/usr/local/bin/check_nginx.sh"
    interval 3
    weight -20
}

vrrp_instance VI_1 {
    state MASTER
    interface enp0s8
    virtual_router_id 51
    priority 100
    advert_int 1
    
    virtual_ipaddress {
        10.1.0.100/24
    }
    
    track_script {
        check_nginx
    }
}
```

### Конфигурация BACKUP (/etc/keepalived/keepalived.conf)

```
vrrp_script check_nginx {
    script "/usr/local/bin/check_nginx.sh"
    interval 3
    weight -20
}

vrrp_instance VI_1 {
    state BACKUP
    interface enp0s8
    virtual_router_id 51
    priority 90
    advert_int 1
    
    virtual_ipaddress {
        10.1.0.100/24
    }
    
    track_script {
        check_nginx
    }
}
```

### Скриншоты

#### Keepalived запущен на обеих VM
![Keepalived MASTER](screenshots/keepalived_master_running.png)
![Keepalived BACKUP](screenshots/keepalived_backup_running.png)

#### VIP на MASTER при нормальной работе
![VIP на MASTER](screenshots/vip_on_master.png)

#### Failover: VIP переехал на BACKUP после остановки nginx
![VIP на BACKUP](screenshots/vip_on_backup.png)

#### Failback: VIP вернулся на MASTER
![VIP вернулся](screenshots/vip_returned.png)

### Результат тестирования

1. При работающем nginx на MASTER — VIP 10.1.0.100 на MASTER
2. После `systemctl stop nginx` на MASTER — VIP переезжает на BACKUP
3. После `systemctl start nginx` на MASTER — VIP возвращается на MASTER

Интервал проверки vrrp_script: **3 секунды**

---
