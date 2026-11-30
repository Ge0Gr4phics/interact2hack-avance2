# PRD · App Interact2Hack 2027

- **Versión:** 1.0 · 29 de noviembre de 2026
- **Autora:** Geo (equipo de una persona)
- **Fuente:** [respuestas del cliente](../cliente/respuestas.md). Cada decisión cita la pregunta de la que sale (P1, P2…).
- **Estado:** la estructura y lo que ya se sabe del evento están completos. Las celdas marcadas **Pendiente** se llenan con las respuestas del cliente; hasta entonces no se escribe nada en su lugar.

## 1. Resumen

Interact2Hack es el hackatón anual de USFQ Medios Interactivos y NESTLab. La edición 2027 es la tercera y se hace en el campus Cumbayá de la USFQ. La app móvil reúne en un solo lugar lo que los asistentes necesitan durante el evento: entrar con su cuenta, ver la agenda, conocer los retos, ubicarse en el mapa, saber quién auspicia y quién mentorea, y recibir los anuncios de la organización. **Pendiente (P20):** cuáles de estas funciones son indispensables según el cliente.

## 2. El evento

| Dato | Valor | Fuente |
| --- | --- | --- |
| Fechas | 19, 20 y 21 de febrero de 2027 | Brandboard del cliente (ver S2) |
| Duración | 32 horas | Brandboard del cliente (ver S2) |
| Lugar | Campus Cumbayá, Universidad San Francisco de Quito | Brandboard del cliente (ver S2) |
| Retos | 5 retos | Brandboard del cliente (ver S2) |
| Asistentes | Pendiente | P__ |
| Conectividad del lugar | Pendiente | P__ |

## 3. Usuarios y roles

| Rol | Qué hace en la app | Fuente |
| --- | --- | --- |
| Pendiente | Pendiente | P18 |

Quién puede crear una cuenta: **Pendiente** (P2). El registro se hace con correo o con Gmail (enunciado del curso).

## 4. Secciones de la app

Las 8 secciones las fija el enunciado del curso. Lo que muestra cada una y quién la actualiza lo define el cliente.

| Sección | Qué hace | Qué muestra | Quién actualiza el contenido |
| --- | --- | --- | --- |
| Splash con Nooby | Abre la app con la mascota | Nooby y el logo del evento | Fijo |
| Registro e inicio de sesión | Da acceso con correo o Gmail | Pendiente (P2) | Pendiente (P19) |
| Agenda | Dice qué pasa y cuándo | Pendiente | Pendiente (P19) |
| Retos | Presenta los retos del evento | Pendiente | Pendiente (P19) |
| Mapa interactivo | Ayuda a ubicarse | Pendiente | Pendiente (P19) |
| Auspiciantes y mentores | Muestra quién apoya y quién mentorea | Pendiente | Pendiente (P19) |
| Anuncios | Comunica avisos de la organización | Pendiente | Pendiente (P19) |
| Perfil | Identifica a la persona usuaria | Pendiente | Pendiente |

## 5. Reglas de negocio (decisiones del cliente)

Cada fila se llena solo con lo que el cliente respondió, numerada D1, D2… y redactada para que se pueda comprobar con una acción en la app.

| # | Decisión | Fuente |
| --- | --- | --- |
| D1 | Pendiente: quién puede crear una cuenta | P2 |
| D2 | Pendiente: roles y qué puede hacer cada uno | P18 |
| D3 | Pendiente: quién carga y actualiza el contenido | P19 |
| D4 | Pendiente: si las soluciones se entregan desde la app | P8 |

## 6. Alcance del MVP

| Prioridad | Qué incluye | Fuente |
| --- | --- | --- |
| Imprescindible para el evento | Pendiente: las tres secciones indispensables | P20 |
| Puede esperar al final del proyecto | Pendiente | P20 |
| Fuera de alcance | Pendiente | P__ |

## 7. Requisitos no funcionales

- **Plataformas:** Android e iOS, probada con Expo Go (enunciado del Avance 3).
- **Idioma:** español (ver S1).
- **Apariencia:** solo modo oscuro, como indica el brandboard del cliente.
- **Accesibilidad:** contraste mínimo de 4,5:1 en todo texto, controles de al menos 44 de alto y estados comunicados con texto, no solo con color.
- **Sin conexión y privacidad de los datos:** Pendiente (preguntas por confirmar con el cliente).
- **Restricción técnica del curso:** React Native con Expo y Firebase.

## 8. Métricas de éxito

| Métrica | Meta | Fuente |
| --- | --- | --- |
| Pendiente | Pendiente | P__ |

## 9. Supuestos y puntos abiertos

**Supuestos de la autora** (no los dijo el cliente; se confirman antes del Avance 3):

- S1. La app es solo en español.
- S2. Las fechas, el lugar, la duración y el número de retos salen del brandboard "Señal Neón" que entregó el cliente, y no de las respuestas del Avance 1. Los voy a contrastar con la organización.
- S3. Cada persona usa la app desde un solo teléfono.

**Puntos abiertos:**

| # | Pregunta | A quién | Fuente |
| --- | --- | --- | --- |
| A1 | ¿Cuáles son las tres secciones indispensables? | Cliente | P20 |
| A2 | ¿Quién puede crear una cuenta y qué roles existen? | Cliente | P2, P18 |
| A3 | ¿Quién carga el contenido y puede cambiarlo durante el evento? | Cliente | P19 |
| A4 | ¿Se entregan soluciones desde la app? | Cliente | P8 |
| A5 | ¿Qué pasa con los datos personales después del evento? | Organización | Por confirmar |
