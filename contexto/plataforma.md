# Contexto de la plataforma web

Resumen de `Presentación-Plataforma/Plataforma-conceptual-spa.pdf` (documento conceptual, diciembre de 2026). Base de la presentación `Presentación-Plataforma/plataforma.tex`.

## Qué es

Plataforma web centralizada de la entidad reguladora: opera la red de sensores, muestra el espectro en vivo, ejecuta campañas y produce reportes de cumplimiento. Flujo: configurar → medir → conservar → analizar → informar. Resultado por emisión: cumple, fuera de parámetros o sin licencia asociada.

## Usuarios

- **Técnico / operador:** dispositivos y mapa, monitoreo en vivo, campañas, alertas, reportes.
- **Administrador:** todo lo anterior, más catálogo de antenas, sensores, cuentas y roles, parámetros globales.
- Ingreso con identidad institucional (Azure AD) o acceso local para cuentas de servicio. Roles guardados en la base de datos; bitácora con usuario y hora.
- Estados de una campaña en la interfaz: programada, en ejecución, terminada y cancelada.
- Vistas: Inicio, Dispositivos, Monitoreo, Campañas, Alertas, Configuración (solo administración); audio dentro del monitoreo.

## Por dentro

- Tres piezas: interfaz web, servicio de coordinación (monolito modular) y servicio de análisis; más base de datos histórica.
- El sensor siempre inicia la comunicación (consulta periódica); el servidor envía avisos a la interfaz por WebSocket (estado, ubicación, métricas de audio), mientras que el espectro en vivo lo consulta la interfaz de forma continua; el audio va en un canal separado.
- Flujo de datos (verificado en el código de la plataforma, diciembre de 2026): los sensores envían estado, ubicación y espectro. Estado y ubicación siempre se guardan; un estado anómalo genera además una alerta. El espectro del monitoreo en vivo solo se muestra; el resto se guarda ligado a su sensor y, si corresponde, a su campaña.
- Base de datos: PostgreSQL + TimescaleDB, migrada desde SQLite (límite práctico cercano a 2 GB). El estado de los sensores ya es serie temporal; espectro y GPS aún no. La compresión y la retención automáticas no están confirmadas en producción.
- Reportes síncronos, con tiempos de espera de hasta una hora y caché por campaña.
- Verificación cada 30 s: un sensor sin reportes pasa a desconectado y se genera alerta.
- Despliegue: contenedores en servidor institucional privado, con proxy inverso como único punto de entrada.

## Límites que no se deben omitir

- Sin alta disponibilidad ni balanceo; escalamiento vertical.
- Análisis síncrono, sin cola ni reintentos.
- Según la documentación de la API, no todos los endpoints exigen autenticación; la mitigación actual es la red privada. No afirmar que el servidor aplica la autorización por rol.
