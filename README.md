# Medix · primer prototipo por voz

![Kotlin](https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)

**App Android para agendar, confirmar, cancelar y reprogramar citas médicas hablando, con letra y botones grandes.**

> **El proyecto siguió en otro lugar.** La versión actual es [medix-app](https://github.com/G11-Medix/medix-app), junto con su [backend de IA](https://github.com/G11-Medix/medix-ai-api). Este repositorio conserva el primer prototipo, de febrero de 2026.

<img src="docs/img/medix.webp" alt="Pantalla del prototipo: botón para hablar, respuesta de Medix, horarios disponibles y citas agendadas" width="300">

## Cómo funciona

```mermaid
flowchart LR
    V[Tu voz] -->|reconocimiento de Android| I[Intención<br/>por palabras clave]
    I --> R[Citas de ejemplo<br/>en memoria]
    R --> T[Respuesta en pantalla<br/>y en voz alta]
```

| Dices | Medix hace |
|---|---|
| «Quiero agendar una cita» | Propone el primer horario libre y pide confirmar |
| «Confirmo» | Guarda la cita |
| «Cancelar» | Cancela la última cita y libera el horario |
| «Mover la cita» | Propone otro horario y pide confirmar |

No usa un modelo de IA ni un servidor.

## Compilarlo

Abre el proyecto en Android Studio con JDK 17 y ejecútalo en un celular con Android 8.0 o superior. Desde la terminal, con la ruta del SDK en `local.properties`:

```bash
sh gradlew assembleDebug
```

## Estructura

```
app/src/main/java/com/example/medixmvp/
  ui/          Pantalla en Compose
  viewmodel/   Estado y respuestas
  logic/       Reconoce la intención
  data/        Horarios y citas de ejemplo
  voice/       Texto a voz
```

## Límites conocidos

- Los horarios son fijos y las citas se pierden al cerrar la app.
- Solo reconoce frases con las palabras clave previstas.
- No tiene pruebas automáticas, aparte de las de ejemplo que genera Android Studio.

## English

First prototype of the Medix voice app, from February 2026: book, confirm, cancel and reschedule medical appointments by speaking. It uses Android speech recognition, keyword matching and in-memory sample data, with no AI model or server. Current work lives in [medix-app](https://github.com/G11-Medix/medix-app).
