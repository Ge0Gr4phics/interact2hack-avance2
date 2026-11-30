# PRD · App Interact2Hack 2027

- **Versión:** 1.1 · 29 de noviembre de 2026
- **Equipo:** Geovana Montenegro y Manuel Rosero
- **Fuente:** [respuestas del cliente](../cliente/respuestas.md). Las decisiones citan las preguntas P1–P18.
- **Estado:** basado en las respuestas recibidas. Los datos no confirmados y las decisiones pendientes están identificados en la sección 9.

## 1. Resumen

La app móvil de Interact2Hack 2027 reúne información útil para cualquier persona interesada en el hackatón, incluidos participantes, mentores y público externo. Permite consultar la información general de los retos, revisar el cronograma y ubicar los espacios del evento en el campus; también ofrece registro, perfiles de consulta y anuncios de la organización. El cliente priorizó retos, agenda y mapa para que estén disponibles al abrir las puertas (P1, P2, P7–P13).

## 2. El evento

| Dato | Valor | Fuente |
| --- | --- | --- |
| Fechas | 19, 20 y 21 de febrero de 2027 | Supuesto S1: brandboard del cliente, por confirmar |
| Duración | 32 horas | Supuesto S1: brandboard del cliente, por confirmar |
| Lugar | Campus Cumbayá, Universidad San Francisco de Quito | Supuesto S1: brandboard del cliente, por confirmar |
| Número de retos | 5 | Supuesto S1: brandboard del cliente, por confirmar |
| Asistentes | No especificado | Por confirmar con la organización |
| Conectividad en la sede | No especificada | P5 define que no se exige una sección sin conexión, pero no describe la conectividad del lugar |

## 3. Usuarios y roles

| Rol o grupo | Qué puede hacer o consultar | Fuente |
| --- | --- | --- |
| Usuario general | Registrarse con correo o Google y consultar la información de la app. No necesita haber pagado o estar inscrito en el evento para registrarse. | P1, P7 |
| Administrador | Cuenta entregada a la organización; carga el cronograma antes del evento. | P1, P4, P8 |
| Mentores, jueces y auspiciantes | Sus fichas son contenido de consulta; no se definió que necesiten una cuenta de acceso. | P1 |
| Público externo | Puede usar la app como persona interesada y registrarse como usuario general. | P1, P7 |

El registro solicita nombre, correo y teléfono. La organización proporciona la cuenta administrativa (P1, P7). No está definido si para consultar la información pública hace falta iniciar sesión (A1).

## 4. Secciones de la app

| Sección | Qué hace y qué información muestra | Quién aporta o actualiza el contenido |
| --- | --- | --- |
| Splash con Nooby | Presenta la app y a Nooby. El equipo puede elegir el tratamiento de inicio, conservando los rasgos reconocibles de la mascota. | El equipo elige la presentación; los recursos gráficos los entrega la organización. P6, P16 |
| Registro e inicio de sesión | Permite registrarse con correo o Google y solicita nombre, correo y teléfono. El registro no depende de la inscripción o el pago del evento. | La organización proporciona la cuenta administrativa; los usuarios generales crean sus cuentas. P1, P7 |
| Agenda | Muestra el cronograma general, con horario y lugar de cada charla. La agenda y las salas se cargan antes del evento y permanecen fijas durante el hackatón. | La organización entrega el cronograma definitivo; el administrador lo carga antes del evento. P4, P8 |
| Retos | Presenta información general de los retos y su cantidad. La explicación detallada ocurre presencialmente; la sección no gestiona equipos ni asignaciones. | La organización explica los retos; quién carga y actualiza la información general en la app está por confirmar. P3, P9 |
| Mapa | Muestra el plano numerado del campus para ubicar los espacios indicados en la agenda. El contenido al tocar un punto queda a decisión del equipo. | Existe un plano numerado de referencia; quién lo carga y actualiza en la app está por confirmar. P10 |
| Auspiciantes y mentores | Muestra fichas de auspiciantes para conocer sus marcas y fichas de mentores con el lugar donde encontrarlos. Puede incluir videos en fichas de auspiciantes. El contacto por WhatsApp aparece solo con autorización del mentor. Las fichas de jueces también son de consulta. | Quién carga y actualiza las fichas está por confirmar. P1, P11, P12 |
| Anuncios | Reúne todos los avisos generales. Un anuncio marcado importante también genera una notificación push para quienes habilitaron las notificaciones. | La organización gestiona los avisos y puede marcarlos como importantes. P13 |
| Perfil | Muestra nombre, correo y teléfono. Al desactivar una cuenta se conservan el registro y sus datos; registrarse otra vez con el mismo correo o cuenta de Google reactiva la cuenta existente. | El usuario aporta sus datos. Los campos editables aún están por definir. P14 |

## 5. Reglas de negocio (decisiones del cliente)

| # | Decisión verificable | Fuente |
| --- | --- | --- |
| D1 | La app contempla usuario general y administrador. La organización recibe la cuenta administrativa; las fichas de mentores, jueces y auspiciantes son de consulta. | P1 |
| D2 | Cualquier persona puede registrarse con correo o Google, haya pagado o no la entrada y se haya inscrito o no en el evento. El registro pide nombre, correo y teléfono. | P7 |
| D3 | Las tres funciones imprescindibles al abrir las puertas son consultar información general de retos, revisar la agenda y ubicar espacios en el mapa. | P2 |
| D4 | La entrega final de los equipos ocurre fuera de la app; la app no recibe entregas. | P3 |
| D5 | La agenda general incluye horario y lugar de cada charla. La organización la entrega y el administrador la carga antes del evento; no se requiere cambiar charlas de sala en vivo. | P4, P8 |
| D6 | La sección de retos es informativa. La formación de equipos y la asignación de retos se realizan fuera de la app. | P3, P9 |
| D7 | El mapa permite ubicar los espacios indicados en la agenda usando el plano numerado de referencia. | P10 |
| D8 | Las fichas de auspiciantes pueden registrar visitas para informar su visibilidad; el video es contenido opcional. | P11 |
| D9 | La ficha de cada mentor indica dónde encontrarlo. Solo muestra el botón de WhatsApp si el mentor autorizó compartir su contacto. | P12 |
| D10 | Todos los avisos generales aparecen en Anuncios. Los marcados importantes también envían notificación push a quienes habilitaron las notificaciones. | P13 |
| D11 | El perfil contiene nombre, correo y teléfono. Desactivar la cuenta conserva el registro y los datos; un nuevo registro con el mismo correo o cuenta de Google reactiva la cuenta. | P14 |
| D12 | El correo del perfil no es visible para otros usuarios generales. La organización solicita exportar registros a Excel, pero el contenido del archivo y las personas autorizadas no están definidos. | P15 |
| D13 | La presentación de Nooby puede elegirla el equipo, pero debe conservar sus rasgos reconocibles. | P6, P16 |

## 6. Alcance del MVP

| Prioridad | Qué incluye | Fuente |
| --- | --- | --- |
| Imprescindible al abrir las puertas | Información general de retos, agenda y mapa del campus. | P2 |
| Puede esperar | El cliente no indicó qué otras funciones pueden postergarse. No se asigna prioridad adicional sin confirmación. | Punto abierto A7 |
| Fuera de alcance | Recibir entregas finales, formar equipos y asignarles retos dentro de la app. | P3, P9 |

El enunciado del avance solicita describir las ocho secciones; eso no confirma por sí solo que todas deban estar terminadas para la primera versión del evento.

## 7. Requisitos no funcionales

- **Plataformas:** Android e iOS, de acuerdo con los requisitos del curso.
- **Idioma:** español, supuesto del equipo S2; el cliente no especificó idioma.
- **Accesibilidad:** mantener contraste mínimo de 4,5:1 para texto, controles de al menos 44 px y estados comunicados con texto además de color. La orientación del mapa para lector de pantalla sigue pendiente (P17).
- **Sin conexión:** el acceso sin conexión sería deseable, pero el cliente no exige que una sección específica funcione sin internet en la primera versión (P5).
- **Privacidad:** el correo es privado y no se muestra a otros usuarios generales. La exportación a Excel, incluyendo si contiene correo y quién accede al archivo, está pendiente (P15).
- **Restricción técnica del curso:** React Native con Expo y Firebase.

## 8. Métricas de éxito

| Métrica | Uso | Fuente |
| --- | --- | --- |
| Descargas | La organización las revisará para decidir si mantener la app en futuras ediciones. No se fijó una meta numérica. | P18 |
| Cuentas registradas | La organización revisará la cantidad para decidir si mantener la app. No se fijó una meta numérica. | P18 |
| Visitas a fichas de auspiciantes | La organización las medirá para reportar visibilidad a los auspiciantes. No se fijó una meta numérica. | P11, P18 |

## 9. Supuestos y puntos abiertos

**Supuestos del equipo** (no confirmados por las respuestas del cliente):

- S1. Las fechas, duración, campus y cantidad de retos provienen del brandboard del cliente; deben confirmarse con la organización antes de tratarse como datos definitivos.
- S2. La app tendrá sus textos en español; el cliente no respondió sobre idioma.

**Puntos abiertos:**

| # | Pregunta o decisión pendiente | A quién | Fuente |
| --- | --- | --- | --- |
| A1 | ¿Hace falta iniciar sesión para consultar la información general de la app? | Organización | P1, P7 |
| A2 | ¿Cuántas personas se esperan y qué conectividad habrá en la sede? | Organización | Sin respuesta específica |
| A3 | ¿Qué campos del perfil puede editar el usuario? | Organización | P14 |
| A4 | ¿La exportación a Excel incluirá el correo y quién podrá acceder al archivo? | Organización | P15 |
| A5 | ¿Cómo se orienta a una persona que usa lector de pantalla en el mapa? | Organización | P17 |
| A6 | ¿Qué información se muestra al tocar cada punto del mapa? | Equipo; validar con organización si afecta contenido oficial | P10 |
| A7 | ¿Qué funciones, además de las tres prioritarias, pueden postergarse? | Organización | P2 |
| A8 | El cliente permite nuevas poses o una versión 3D de Nooby (P6), mientras el enunciado del avance pide usar la mascota entregada sin modificarla. ¿Se debe limitar el entregable a los archivos oficiales? | Docente | Enunciado del Avance 2; P6, P16 |
| A9 | ¿Quién carga y actualiza la información de retos, mapa, auspiciantes, mentores y jueces? | Organización | P1, P3, P9–P12 |
