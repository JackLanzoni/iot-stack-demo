# iot-stack-demo

Stack IoT industriale completo: Mosquitto + Node-RED + ThingsBoard Community Edition.

## Requisiti
- Docker Desktop installato
- Porta 1880, 1884, 1885, 9090 libere

## Avvio rapido
```bash
git clone https://github.com/TUO_USERNAME/iot-stack-demo
cd iot-stack-demo
docker compose up -d
```

In 5 minuti hai:
- **Mosquitto** broker MQTT su porta 1885
- **Node-RED** su http://localhost:1880
- **ThingsBoard** su http://localhost:9090

## Credenziali ThingsBoard
- URL: http://localhost:9090
- Login: tenant@thingsboard.org / tenant

## Architettura
```
Dispositivo Edge (RPi/ESP32)
        ↓ MQTT :1885
    Mosquitto Broker
        ↓
    Node-RED (routing e trasformazione dati)
        ↓ MQTT :1884
    ThingsBoard (dashboard e device management)
```

## Flow Node-RED
Il file `flows.json` contiene un flow pre-configurato che:
- Riceve telemetria da dispositivi edge sul topic `fabbrica/raspberry/telemetria`
- Trasforma il payload in formato ThingsBoard
- Pubblica su `v1/devices/me/telemetry`
