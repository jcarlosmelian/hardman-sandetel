# Valoración de la oferta técnica (sobre nº 2): oferta D
Expediente EXPT25-00115 (SANDETEL), «Servicios de apoyo para el control y seguimiento de proyectos Smart Cities»
Licitador: Guadalquivir Control Técnico, S.L. (GCT)

## 1. Cuadro de puntuaciones

| Criterio | Nota (0-10) | Calificación | Puntuación absoluta |
|---|---|---|---|
| CJV.01 Metodología auditoría e inspecciones (máx. 12,25) | 8,00 | Destacable | 9,80 |
| CJV.02 Sistema SaaS de gestión y operación (máx. 9,80) | 6,80 | Bueno | 6,66 |
| CJV.03 Metodología consultoría técnica (máx. 4,90) | 6,50 | Bueno | 3,19 |
| CJV.04 Metodología PRL (máx. 4,90) | 7,50 | Bueno | 3,68 |
| CJV.05 Gestión y seguimiento de órdenes de trabajo (máx. 4,90) | 8,00 | Destacable | 3,92 |
| CJV.06 Sistema SaaS CAE (máx. 2,94) | 7,00 | Bueno | 2,06 |
| CJV.07 Calidad (máx. 2,94) | 8,00 | Destacable | 2,35 |
| CJV.08 Relación con el cliente (máx. 2,45) | 8,50 | Destacable | 2,08 |
| CJV.09 Concreción (máx. 2,45) | 8,00 | Destacable | 1,96 |
| CJV.10 Presencia (máx. 1,47) | 5,00 | Suficiente | 0,74 |

## 2. Total

**Total: 36,44 puntos sobre 49.** Supera el umbral mínimo de 24,5 puntos (50 %), por lo que la oferta continúa en el procedimiento.

## 3. Motivación por criterio

### CJV.01 Metodología para la ejecución del servicio de auditoría e inspecciones: 8,00 (Destacable)
**Aspectos peor valorados.** No se desarrollan las funciones puntuales de dirección de obra ni el diseño del inventario de activos como tarea propia (se delega en TerraNodo). La coordinación con entidades locales y contratistas llave en mano se limita, en el caso práctico, al contratista y la policía local, sin papel para el ayuntamiento beneficiario ni para el responsable de SANDETEL. El caso práctico no incluye la evaluación de riesgos ni los medios PRL de los cortes de carril y trabajos en báculo.
**Aspectos mejor valorados.** Está muy particularizado a los 21 proyectos CITI: los agrupa en cinco familias técnicas con protocolo propio y pone ejemplos con P15 y P25 (apdo. 1). Tiene procedimientos de referencia identificados (PR-AUD-01 con contraste en tres columnas contrato/as-built/inventario; PR-INS-02 con muestreo ISO 2859-1 nivel II y el 100 % en elementos críticos, con tolerancia de ±2 m; PR-FUN-03 con pruebas por vertical) y apoyo en UNE-EN ISO/IEC 17020 y UNE 178104. El caso práctico (apdo. 3.8) es sólido: una matriz de 46 requisitos verificables, cada uno con su método de prueba; criterios de aceptación cuantificados (OTDR frente al presupuesto de enlace, Wi-Fi ≥1,5 veces el caudal, conmutación 4G <60 s, latencia <500 ms, carta ISO 12233); un ejemplo realista de hallazgo (WDR de 120 frente a 100 dB); fases con su duración y esfuerzo (11 días-persona de técnico más 2 de jefe de proyecto); y un dictamen sobre la recepción. Se añaden un dron con operador habilitado y visión artificial con revisión humana.

### CJV.02 Sistema SaaS de gestión y operación: 6,80 (Bueno)
**Aspectos peor valorados.** Hay requisitos del PPT 4.3.2 y 5.1 que la oferta no acredita: ancho de banda ≥0,5 Gbps y latencia ≤15 ms; ausencia de límites de tráfico y consultas; autoescalado; monitorización 24x7 con informes; copias de máquinas; registro de usuarios automático o moderado y derecho de supresión; interfaz 100 % en castellano; procesos configurables sin desarrollos; vistas por rol; gestor documental propio; notificaciones y alertas configurables; acceso desde los principales navegadores con diseño adaptativo; y despliegue adicional o de respaldo en la infraestructura de SANDETEL. Para los arrendamientos municipales se reconoce una limitación funcional, que se resuelve con configuración. Gran parte del apartado es una enumeración afirmativa de cumplimiento, sin demostración funcional del flujo de inspección en campo.
**Aspectos mejor valorados.** Es una herramienta existente y consolidada (en producción desde 2021, con más de 40.000 activos). Tiene app nativa iOS/Android que funciona sin conexión, un motor GIS sobre PostGIS con réplica bidireccional, un conector NAV en producción, SSO con OpenID Connect, 21 dominios (uno por proyecto CITI) y 9 roles, una integración ya desarrollada con cerraduras electrónicas y exportación a los formatos exigidos. Mejora el SLA (99,5 %), el RPO (15 min) y el RTO (45 min). El plan de arranque es de un mes, por semanas, con entidades piloto concretas (P07 y P20), y prevé el trasvase en el cierre. La app bloquea la inspección si faltan evidencias (control C2), lo que la integra con la metodología de campo.

### CJV.03 Metodología para la ejecución del servicio de consultoría técnica: 6,50 (Bueno)
**Aspectos peor valorados.** La metodología general es muy escueta: un esquema de cinco pasos en tres líneas. No trata los estudios estadísticos, el apoyo a los técnicos de campo ni la elaboración de estudios de mercado, ofertas y valoraciones técnicas como líneas de trabajo distintas. La estructura de los entregables que pide el pliego (apdo. 4.3) se reduce a una enumeración, sin índice desarrollado de cada uno. No se explica cómo se obtendrán los precios de licitaciones ni con qué fuentes concretas.
**Aspectos mejor valorados.** El caso práctico se orienta a la decisión: qué cámara especificar en futuros pliegos. Prevé entrevistas a SANDETEL y a policías locales, fichas normalizadas de seis fabricantes, una matriz multicriterio con pesos explícitos (prestaciones 40 %, TCO a 5 años 30 %, ONVIF/API 20 %, ciberseguridad 10 %) y análisis de sensibilidad. Incluye una prueba piloto opcional y un paquete de entregables útil (informe de 15 páginas, matriz editable, cláusulas de pliego y presentación). Los cuadros de mando se apoyan en el mismo ETL del servicio.

### CJV.04 Metodología para la ejecución del servicio de PRL: 7,50 (Bueno)
**Aspectos peor valorados.** No se desarrollan el análisis de los proyectos en materia PRL, la elaboración de estudios y planes de prevención, las actas de las reuniones PRL, el seguimiento periódico de las medidas ni el mantenimiento de la base de datos de personal autorizado como tarea con procedimiento propio. La revisión del PSS frente al estudio se atribuye a la técnica PRL sin deslindarla de las funciones del coordinador de seguridad y salud. Es un apartado corto y con alguna frase vacía («le da la máxima importancia»).
**Aspectos mejor valorados.** Pone a disposición un SPA acreditado por la autoridad laboral andaluza (Asesora Bética SPA) durante todo el contrato, con un técnico superior de las tres especialidades, respuesta en 48 h, revisión trimestral y compromiso firmado: es el aspecto que el pliego premia especialmente. Opera el Plan interno validado el 11/07/2025 sin sustituirlo. Las reglas de acceso son concretas (certificado PRL, RLC/RNT del mes, aptitud y aceptación del PSS), con visita mensual por obra activa y otra cada vez que entra un subcontratista. El coordinador de seguridad y salud (≥200 h) se activa en 5 días.

### CJV.05 Gestión y seguimiento general de las órdenes de trabajo: 8,00 (Destacable)
**Aspectos peor valorados.** No se vincula el ciclo con la estimación mensual de SANDETEL ni con el Plan de Trabajo General de las dos primeras semanas, y no se describe la certificación de dedicación del informe mensual. Se habla de análisis «en 48 horas» y de propuesta «en 48 horas hábiles» sin aclarar si son la misma fase. La simulación de desplazamientos (del 38 % al 22 %) no se acompaña de datos que la respalden.
**Aspectos mejor valorados.** Adapta una metodología contrastada (gestión de peticiones de ITIL v4) a un ciclo de vida específico de la inspección, en nueve fases, que incluye la revisión cruzada y la puesta a validación. La propuesta se desglosa por perfil y separa el tiempo de desplazamiento para controlar el límite del 50 %. Agrupa las rutas con un ejemplo real del Anexo I (P26, P27 y P30), respeta Redmine con un espejo en TerraNodo y registra aparte las horas de corrección no facturables («REWORK»), alineado con el PPT 4.5. Prevé una bolsa de refuerzo cuando la carga supere el 110 %.

### CJV.06 Sistema SaaS para CAE: 7,00 (Bueno)
**Aspectos peor valorados.** No se acredita que PrevenLink sea un producto consolidado ni se dan referencias de uso. No se describe una gestión de usuarios análoga a la del 5.1 (roles, registro, supresión), ni la escalabilidad, ni la validación previa de los trabajadores como flujo. No hay referencia expresa al art. 24 de la Ley 31/1995 ni al RD 171/2004.
**Aspectos mejor valorados.** Cubre de forma explícita casi todos los mínimos del PPT 5.3: modelo multiinquilino para las más de 300 entidades locales; gestión documental con caducidades; semáforo de acceso; alertas a 30, 15 y 5 días; panel exportable a Excel y PDF; AES-256 y MFA obligatorio; RGPD con DPA; SLA del 99,9 % mensual; y copias diarias con retención de 35 días (mejora los 30). Destaca la integración con TerraNodo, que bloquea las órdenes de campo de trabajadores no validados y conecta la CAE con la operación.

### CJV.07 Calidad: 8,00 (Destacable)
**Aspectos peor valorados.** Los controles se diseñan pensando en las órdenes de campo. No se concretan controles propios para los entregables de consultoría (por ejemplo, la verificación de fuentes y cálculos de la matriz) ni para la documentación PRL. No se describe la lista de 15 puntos ni el tratamiento de una no conformidad cuando se detecta.
**Aspectos mejor valorados.** Hay cuatro controles concretos, cada uno con su responsable y su momento: C1 de preparación, C2 de evidencias (con bloqueo automático en la app), C3 de revisión cruzada por persona distinta del autor con lista de 15 puntos y C4 de firma del jefe de proyecto. Están orientados expresamente a evitar que SANDETEL detecte fallos tras la puesta a validación. Fija un objetivo cuantificado de no conformidades (<3 %), mide las horas de REWORK y cuenta con certificación ISO 9001 e ISO 27001.

### CJV.08 Relación con el cliente: 8,50 (Destacable)
**Aspectos peor valorados.** Se dice que el cuadro de mando muestra los indicadores «en tiempo real», pero se actualiza cada hora; la imprecisión es menor. No se concreta la disponibilidad telefónica y por correo del jefe de proyecto (horario, tiempos de respuesta) ni el plazo del acta de la reunión mensual.
**Aspectos mejor valorados.** El cuadro de mando dinámico está disponible desde la primera semana, con ETL horario y validación de la integridad, los 12 indicadores, el estado de las órdenes y un mapa de activos: es justo el aspecto que el criterio premia especialmente. El modelo es proactivo, con una nota semanal de riesgos a cuatro semanas, y tiene tres niveles (semanal, mensual y un comité de incidencias en 4 horas hábiles). El acta se entrega en 24 h, mejorando los dos días hábiles del PPT. Los indicadores cubren las cuatro familias que exige el 4.5.5.2.

### CJV.09 Concreción: 8,00 (Destacable)
**Aspectos peor valorados.** Quedan frases de relleno que no aportan nada: la entradilla del apdo. 2, «la calidad es un aspecto fundamental», «le da la máxima importancia» y la conclusión final de autovaloración. Algunos párrafos repiten fórmulas de transición («como se ha indicado», «todo ello con el objetivo de»).
**Aspectos mejor valorados.** La oferta es muy sintética y está cargada de datos operativos: plazos, tolerancias, criterios de aceptación, porcentajes, días-persona e identificadores de proyectos. El resumen ejecutivo condensa la propuesta en tres decisiones verificables que luego se desarrollan. Hay pocos textos descriptivos vacíos.

### CJV.10 Presencia: 5,00 (Suficiente)
**Aspectos peor valorados.** El documento es texto corrido, con párrafos muy largos (2.1, 3.6, 3.8), sin tablas, diagramas, cronogramas ni figuras. Por ejemplo, el caso práctico o el cumplimiento del 5.1 habrían ganado mucho con una tabla. Hay errores ortográficos y de acentuación reiterados («METODOLOGIA», «AUDITORIA», «este adaptada», «mas», «limite», «facturaran», «catalogo», «practico»), y algunos epígrafes no tienen título (3.1, 3.3, 3.4). No se aplican técnicas que mejoren la comprensión.
**Aspectos mejor valorados.** Sigue la estructura de referencia del pliego, con numeración reconocible. El lenguaje es formal y técnico, y no incluye información de criterios evaluables mediante fórmulas.

## 4. Valoración global

Lo que más ha pesado es la particularización real al objeto del contrato. La oferta trabaja sobre los 21 proyectos CITI, cita identificadores del Anexo I y resuelve el caso práctico de auditoría con requisitos verificables, criterios de aceptación cuantificados y un esfuerzo estimado. Esto le da una nota alta en el criterio de mayor peso (CJV.01). También han pesado positivamente la coherencia del sistema (las órdenes en Redmine, TerraNodo y PrevenLink se integran entre sí, el control C2 bloquea en la app, las horas de REWORK son visibles y el cuadro de mando es horario), la existencia de controles de calidad concretos y la puesta a disposición del SPA acreditado. En sentido contrario, el SaaS de gestión (segundo criterio por peso) se ha penalizado porque no acredita varios requisitos técnicos y funcionales del PPT 4.3.2 y 5.1, y su descripción es más declarativa que demostrativa. La consultoría tiene una metodología general demasiado escueta, y la presentación es pobre: texto corrido sin apoyos visuales y con errores ortográficos. El resultado (36,44 sobre 49) refleja una oferta técnicamente sólida y concreta, con carencias de completitud en los sistemas y de cuidado formal.
