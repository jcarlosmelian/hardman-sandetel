# Valoración de la oferta técnica (sobre nº 2) — Licitador D (Guadalquivir Control Técnico, S.L.)
## Expte. EXPT25-00115 — Criterios sujetos a juicio de valor (PCAP, Anexo I, apdo. 8.A)

### 1. Tabla de puntuaciones

| Criterio | Nota (0-10) | Calificación | Puntuación absoluta |
|---|---|---|---|
| CJV.01 Metodología auditoría e inspecciones (máx. 12,25) | 8,00 | Destacable | 9,80 |
| CJV.02 Sistema SaaS de gestión y operación (máx. 9,80) | 7,00 | Bueno | 6,86 |
| CJV.03 Metodología consultoría técnica (máx. 4,90) | 6,25 | Bueno | 3,06 |
| CJV.04 Metodología PRL (máx. 4,90) | 7,25 | Bueno | 3,55 |
| CJV.05 Gestión y seguimiento de órdenes de trabajo (máx. 4,90) | 7,50 | Bueno | 3,68 |
| CJV.06 Sistema SaaS para CAE (máx. 2,94) | 7,50 | Bueno | 2,21 |
| CJV.07 Calidad (máx. 2,94) | 7,50 | Bueno | 2,21 |
| CJV.08 Relación con el cliente (máx. 2,45) | 8,50 | Destacable | 2,08 |
| CJV.09 Concreción (máx. 2,45) | 8,00 | Destacable | 1,96 |
| CJV.10 Presencia (máx. 1,47) | 4,50 | Insuficiente | 0,66 |

### 2. Total

**Total: 36,07 puntos sobre 49.** Supera el umbral mínimo de 24,5 puntos (50 %) y continúa en el procedimiento.

### 3. Motivación por criterio

**CJV.01 — Metodología para la ejecución del servicio de auditoría e inspecciones (8,00)**
- *Aspectos peor valorados:* No desarrolla el diseño, registro y mantenimiento del inventario de activos como tarea metodológica (se remite a TerraNodo, §1 y §3.6), ni las funciones puntuales de dirección de obra ni la coordinación ordinaria con entidades locales y contratistas llave en mano más allá de la fase 0 del caso. En el caso práctico (§3.8) se anuncian 46 requisitos verificables pero no se muestra ni un extracto de la matriz; el criterio de retención «conforme a la normativa de protección de datos» queda sin concretar.
- *Aspectos mejor valorados:* Plenamente particularizada a los 21 proyectos CITI: agrupación en cinco familias técnicas con protocolo propio (§1), tres procedimientos de referencia codificados (PR-AUD-01 contraste en tres columnas contrato/as-built/inventario con clasificación de incidencias; PR-INS-02 con muestreo ISO 2859-1 nivel II, 100 % en elementos críticos y tolerancia ±2 m; PR-FUN-03 con pruebas por vertical: OTDR, LoRaWAN/NB-IoT, PDR 72 h, extremo a extremo). Equipamiento calibrado, dron y visión artificial con supervisión humana (§3.3-3.4). El caso práctico responde exactamente al supuesto del pliego (red mixta fibra/Wi-Fi/4G), con fases, duraciones, criterios de aceptación cuantificados (caudal ≥1,5×, conmutación <60 s, latencia <500 ms, ISO 12233), hallazgo ejemplo (WDR 120/100 dB) y estimación de esfuerzo (11 + 2 días).

**CJV.02 — Sistema SaaS de gestión y operación (7,00)**
- *Aspectos peor valorados:* Respuesta declarativa, sin capturas ni evidencias de la herramienta. No se tratan expresamente: registro de usuarios automático/moderado y derecho de supresión, elementos ilimitados, gestor documental propio, notificaciones y alertas configurables, configuración de procesos sin desarrollos, 100 % castellano, diseño adaptativo, ni los requisitos generales 4.3.2 de ancho de banda/latencia, autoescalado, monitorización 24x7 con informes y copias de seguridad, ni el despliegue adicional/backup en infraestructura de SANDETEL. Reconoce una limitación en arrendamientos municipales.
- *Aspectos mejor valorados:* Herramienta existente y consolidada (en producción desde 2021, >40.000 activos), app nativa iOS/Android con modo sin conexión, ciclo de vida completo, SSO OpenID Connect, 21 dominios y roles para los 9 perfiles, GIS sobre PostGIS con réplica bidireccional, conector Microsoft Dynamics NAV en producción, integración ya desarrollada con cerraduras electrónicas de casetas, exportaciones exigidas y asistente de migración. RPO 15 min / RTO 45 min / SLA 99,5 % y plan de puesta en marcha semanal con pilotos identificados (P07, P20).

**CJV.03 — Metodología para la ejecución del servicio de consultoría técnica (6,25)**
- *Aspectos peor valorados:* La metodología general se reduce a cinco pasos enunciados en dos líneas (§4); no atiende a estudios estadísticos, análisis de datos e indicadores, apoyo a técnicos de campo ni a la elaboración de ofertas y valoraciones técnicas. El pliego pide aportar «la estructura de los principales entregables» y la oferta solo enumera su contenido, sin índice ni ejemplo.
- *Aspectos mejor valorados:* Caso práctico bien orientado a la decisión de SANDETEL (especificación en futuros pliegos): necesidades con usuarios reales (policías locales), mercado de seis fabricantes con ficha normalizada y precios de licitaciones de 24 meses, matriz multicriterio ponderada con análisis de sensibilidad, prueba piloto opcional y cuatro entregables útiles (incluidas cláusulas técnicas de pliego). Cuadros de mando apoyados en el mismo ETL del servicio.

**CJV.04 — Metodología para la ejecución del servicio de PRL (7,25)**
- *Aspectos peor valorados:* No cubre el análisis de proyectos en materia PRL ni la elaboración de estudios y planes de prevención, las actas de reuniones PRL, el seguimiento periódico de medidas ni la relación con el SPA de SANDETEL; el compromiso del SPA se remite a un anexo que no se acompaña. Arranca con un párrafo retórico sin contenido.
- *Aspectos mejor valorados:* Se apoya expresamente en el Plan interno de SANDETEL de 11/07/2025 («no se sustituye sino que se opera»); revisión del PSS en cinco días; regla de acceso condicionado a validación en PrevenLink (certificado PRL, RLC/RNT, aptitud, aceptación PSS); frecuencia mínima de visitas. Cumple el aspecto especialmente premiado: SPA acreditado en Andalucía durante todo el contrato, con técnico superior en las tres especialidades, respuesta en 48 h y revisión trimestral; coordinador de SyS ≥200 h activable en 5 días.

**CJV.05 — Gestión y seguimiento general de las órdenes de trabajo (7,50)**
- *Aspectos peor valorados:* No define priorización ni tratamiento de órdenes urgentes, ni gestión de cambios o ampliaciones de una orden en curso; no vincula el ciclo con el Plan de Trabajo General ni con la certificación de dedicación del informe mensual.
- *Aspectos mejor valorados:* Metodología contrastada (ITIL v4, gestión de peticiones) particularizada al ciclo de una inspección con fases completas hasta cierre y facturación; propuesta de horas en 48 h con desplazamiento separado para controlar el límite del 50 %; agrupación geográfica con ejemplo real (P26, P27, P30) y simulación cuantificada (38 % → 22 %); estados en Redmine con espejo en TerraNodo; horas de corrección marcadas «REWORK» y no certificadas; bolsa de refuerzo activable al 110 % de carga.

**CJV.06 — Sistema SaaS para CAE (7,50)**
- *Aspectos peor valorados:* Descripción breve y sin evidencias (capturas, referencias de implantación, antigüedad del producto). No menciona expresamente la gestión de usuarios análoga a 5.1, el acceso web sin instalación ni la escalabilidad; no explica cómo el sistema soporta la metodología del Plan interno de SANDETEL (actas, base de datos de personal autorizado).
- *Aspectos mejor valorados:* Cubre los mínimos del 5.3 con valores concretos: multiinquilino para >300 EE.LL., gestión documental con caducidades, semáforo de acceso por trabajador, alertas a 30/15/5 días, panel con exportación Excel/PDF, AES-256, MFA obligatorio, RGPD con DPA, SLA 99,9 % mensual y retención de 35 días (superior a 30). Valor añadido: integración con TerraNodo que bloquea órdenes de campo de trabajadores no validados.

**CJV.07 — Calidad (7,50)**
- *Aspectos peor valorados:* No se detallan los 15 puntos de la lista de control C3, ni el tratamiento de no conformidades (análisis de causa, acciones correctivas) ni controles específicos para los entregables de consultoría y PRL; los controles están pensados casi solo para el trabajo de campo.
- *Aspectos mejor valorados:* Supera la mera descripción general: cuatro controles concretos con responsable y momento (C1 preparación, C2 evidencias con bloqueo automático en la app, C3 revisión cruzada por persona distinta antes de la puesta a validación, C4 firma del JP), orientados a evitar que SANDETEL detecte fallos; objetivo de no conformidades <3 % y seguimiento de horas REWORK; certificaciones ISO 9001 e ISO 27001.

**CJV.08 — Relación con el cliente (8,50)**
- *Aspectos peor valorados:* No se recoge expresamente la disponibilidad telefónica y por correo del Jefe/a de proyecto exigida en 4.5.5.1; ligera incoherencia entre «actualizado cada hora» y «en tiempo real».
- *Aspectos mejor valorados:* Responde especialmente a lo premiado: cuadro de mando dinámico en TerraNodo desde la primera semana, con ETL horario y control de integridad, 12 indicadores, estado de órdenes y mapa de activos. Modelo claramente proactivo: nota semanal de riesgos a cuatro semanas, comité de incidencias en 4 h hábiles con plan de acción, y mejora del plazo de acta (24 h frente a dos días hábiles).

**CJV.09 — Concreción (8,00)**
- *Aspectos peor valorados:* Persisten frases de relleno («la calidad es un aspecto fundamental para nuestra empresa», «le da la máxima importancia», conclusión final autocomplaciente, introducción del apartado 2) y alguna reiteración del resumen ejecutivo.
- *Aspectos mejor valorados:* Oferta muy sintética y densa en contenido práctico: cifras, plazos, umbrales, códigos de procedimiento y ejemplos referidos a proyectos concretos del Anexo I en casi cada párrafo; prácticamente sin texto vacío.

**CJV.10 — Presencia (4,50)**
- *Aspectos peor valorados:* Presentación descuidada para una oferta profesional: bloques de texto muy largos sin tablas, figuras ni esquemas (el ciclo de órdenes, los controles C1-C4, los indicadores o la matriz del caso pedían tabla); subapartados numerados en línea dentro del párrafo y apartados 4 y 5 sin la subestructura de referencia; sin índice; errores ortográficos reiterados (falta de tildes en títulos y texto: «TECNICA», «METODOLOGIA», «practico», «mas», «limite», «facturaran», «este adaptada»); remisión a un anexo no aportado.
- *Aspectos mejor valorados:* Sigue en lo esencial la estructura de referencia del pliego (resumen ejecutivo, gestión general 2.1-2.4, servicios 3, 4 y 5) y usa un registro formal.

### 4. Valoración global

Ha pesado más, en sentido positivo, el alto grado de particularización de la oferta a los 21 proyectos CITI y, sobre todo, la calidad del caso práctico de auditoría (CJV.01, criterio de mayor peso), que traduce el supuesto del pliego en fases, pruebas y criterios de aceptación cuantificados; junto con un modelo de relación proactivo con cuadro de mando dinámico, una gestión de órdenes cuantificada y el SPA acreditado comprometido. En sentido negativo han pesado la cobertura incompleta y meramente declarativa de los requisitos del SaaS de gestión (CJV.02, segundo criterio en peso), la delgadez de la metodología general de consultoría y de parte de las tareas PRL, y una presentación formal claramente deficiente (texto compacto sin apoyos visuales y con errores ortográficos), que no restan mucho en puntos pero desmerecen una oferta técnicamente sólida y bien concreta.
