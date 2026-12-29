# Smart Terrarium 🦎

A simulated smart terrarium for a pet gecko. It keeps the temperature and humidity right for the selected species, runs a day and night cycle, feeds the gecko and keeps an eye on its activity. A web app shows how the gecko is doing, and Grafana shows the history.

University project for the Internet of Things course. Everything runs in simulation, so no physical hardware is needed.

> **Status:** planning. The features below describe the intended scope and are not implemented yet.

## Features

- **Species profiles:** two gecko species (e.g. leopard and crested), each with its own temperature, humidity and feeding settings
- **Automatic climate control:** the heater and mister switch on and off to keep conditions in range
- **Day and night cycle:** accelerated time, with light that gradually changes through day, dusk and night
- **Feeding:** on a schedule or from the web app, with protection against overfeeding
- **Activity tracking:** resting during the day is normal, but a long period without movement at night raises a warning
- **Gecko status:** happy, sleeping, hungry, too cold, too hot, wrong humidity or inactive
- **Alarms:** different sounds for bad conditions and inactivity, which can be muted from the web app

## Components

| Component | Role |
| --- | --- |
| DHT sensor | Temperature and humidity |
| PIR sensor | Gecko movement |
| Servo motor | Feeder |
| RGB LED | Day, dusk and night lighting |
| Two LEDs | Heater and mister indicators |
| Buzzer | Alarms |

## Architecture

```mermaid
flowchart LR
    PI[Simulated Raspberry Pi] <-->|sensor data / commands| MQTT[MQTT broker]
    MQTT <--> API[FastAPI server]
    API --> DB[(InfluxDB)]
    DB --> G[Grafana]
    API <--> WEB[Web app]
```

- **Device script:** runs each component in its own thread and publishes readings in batches over MQTT. Components can be controlled and sensor events triggered from the console.
- **Server:** stores incoming data in InfluxDB and forwards commands from the web app to the device.
- **Web app:** shows the gecko, live conditions and recent events. It is also used to feed the gecko, choose the species and mute alarms.
- **Grafana:** shows temperature and humidity, gecko activity, device usage, and feeding and alarm history.

## Tech stack

Python, [rpi-sim](https://github.com/bandjeo/rpi-sim), MQTT, FastAPI, InfluxDB and Grafana.

## Getting started

Setup instructions will be added with the first working version.

## Possible extensions

- Manual control of the heater and mister from the web app
- Terrarium visuals that change with the species and time of day
- More gecko species
