# Valoración de la oferta técnica (sobre nº 2) — Oferta C
Expediente EXPT25-00115 — Servicios de apoyo para el control y seguimiento de proyectos Smart Cities
Licitador: Albero Ingeniería Digital, S.L. (AID)

## 1. Tabla de puntuaciones

| Criterio | Nota (0-10) | Calificación | Puntuación absoluta |
|---|---|---|---|
| CJV.01 Metodología auditoría e inspecciones (máx. 12,25) | 2,50 | Insuficiente | 3,06 |
| CJV.02 Sistema SaaS de gestión y operación (máx. 9,80) | 2,00 | Insuficiente | 1,96 |
| CJV.03 Metodología consultoría técnica (máx. 4,90) | 2,50 | Insuficiente | 1,23 |
| CJV.04 Metodología PRL (máx. 4,90) | 3,00 | Insuficiente | 1,47 |
| CJV.05 Gestión y seguimiento de órdenes de trabajo (máx. 4,90) | 2,50 | Insuficiente | 1,23 |
| CJV.06 Sistema SaaS para CAE (máx. 2,94) | 3,00 | Insuficiente | 0,88 |
| CJV.07 Calidad (máx. 2,94) | 2,00 | Insuficiente | 0,59 |
| CJV.08 Relación con el cliente (máx. 2,45) | 4,00 | Insuficiente | 0,98 |
| CJV.09 Concreción (máx. 2,45) | 3,00 | Insuficiente | 0,74 |
| CJV.10 Presencia (máx. 1,47) | 4,00 | Insuficiente | 0,59 |

## 2. Total

**Total: 12,73 puntos sobre 49.**
**No supera el umbral mínimo de 24,5 puntos** (50 % del conjunto de criterios sujetos a juicio de valor), por lo que la oferta no continuaría en el procedimiento.

## 3. Motivación por criterio

### CJV.01 — Metodología para la ejecución del servicio de auditoría e inspecciones (2,50)
**Aspectos peor valorados.** Los apartados 3.2 a 3.5 son enunciados genéricos («análisis exhaustivo de la documentación», «comprobar que los sistemas funcionan correctamente») sin procedimientos de referencia, listas de comprobación, criterios de aceptación ni protocolos de prueba, que el PPT exige diseñar y ejecutar. No se particulariza a la tipología de proyectos CITI (plataformas horizontales, verticales IoT de riego, agua, energía, videovigilancia; redes de comunicaciones; SaaS/on-premise), ni se trata el inventario de activos, la coordinación con entidades locales y contratistas llave en mano ni las funciones puntuales de dirección de obra. El caso práctico (3.8) se limita a cuatro fases estándar (planificación, revisión documental, campo, informe) sin pruebas concretas por tecnología: no hay mediciones de fibra (OTDR, potencia/atenuación), cobertura y throughput Wi-Fi/móvil, latencia y disponibilidad extremo a extremo, verificación de resolución/FPS/visión nocturna de las cámaras, ni muestreo o criterios de no conformidad. El equipamiento (3.3) y las herramientas avanzadas (3.4: drones, IA) se citan sin concretar modelos, usos ni valor añadido.
**Aspectos mejor valorados.** Se distinguen las tres líneas que exige el PPT (auditoría documental, inspección de instalación e inspección de funcionamiento) y se cita una referencia metodológica (ISO 19011). El caso práctico identifica los subsistemas a verificar (cámaras, Wi-Fi, móvil, fibra) y señala como aspectos críticos la calidad de imagen, la disponibilidad de comunicaciones y la integración con el centro de control, y asocia un entregable a cada fase.

### CJV.02 — Sistema SaaS de gestión y operación (2,00)
**Aspectos peor valorados.** La descripción de UrbiTrack (3.6) es comercial y apenas ocupa un párrafo; se sustituye la acreditación funcional por la afirmación genérica «cumple los requisitos técnicos del pliego». No se justifica ninguno de los requisitos diferenciales del PPT 5.1: app móvil iOS y Android para campo, ciclo de vida completo de activos (planificación a desinstalación), inventario con interfaz GIS por rol sincronizable con PostgreSQL/PostGIS, módulos económico-legales e integración con Microsoft Dynamics NAV, integración ya desarrollada con control remoto de accesos, datos abiertos de 3 estrellas y exportación a kml/geojson/shapefile, gestor documental, perfiles por dominio/proyecto, procesos configurables sin desarrollos, elementos ilimitados (~15.000), 100 % en castellano, ni las fases de inicio y cierre. Tampoco se acreditan los requisitos generales 4.3.2 (disponibilidad ≥99 %, RPO/RTO ≤1 h, ancho de banda, latencia, copias, monitorización). No se explica cómo el sistema soporta la metodología de auditoría de campo.
**Aspectos mejor valorados.** Se identifica una herramienta concreta, con acceso web y aplicación móvil, inventario geolocalizado, órdenes de trabajo de campo, cuadros de mando, API abiertas y arquitectura cloud escalable, y se compromete su configuración en la fase de inicio.

### CJV.03 — Metodología para la ejecución del servicio de consultoría técnica (2,50)
**Aspectos peor valorados.** La metodología (cap. 4) es una secuencia universal (necesidades, información, análisis, conclusiones, recomendaciones) sin relación con las tareas del PPT: estudios técnicos y estadísticos, cuadros de mando e indicadores, apoyo a técnicos de campo, valoración de ofertas. El caso práctico sobre cámaras de control de tráfico no define ni un solo criterio técnico (resolución, sensor, ANPR/LPR, analítica embarcada, protocolos ONVIF, compresión, IP/IK, consumo, ciberseguridad, TCO), ni método de ponderación, ni fuentes, ni muestra de fabricantes. La «estructura de los principales entregables» que pide el pliego se reduce a un índice de cuatro epígrafes y una presentación.
**Aspectos mejor valorados.** El caso práctico sigue una secuencia lógica (requisitos con SANDETEL, análisis de mercado, evaluación técnico-económica, recomendaciones) y menciona expresamente el informe con resumen ejecutivo como entregable.

### CJV.04 — Metodología para la ejecución del servicio de PRL (3,00)
**Aspectos peor valorados.** El aspecto que el pliego premia especialmente (puesta a disposición de una empresa acreditada como SPA durante todo el contrato) solo se menciona de forma vaga: «el apoyo especializado de un servicio de prevención ajeno», sin identificarlo, sin acreditación por la autoridad laboral, sin compromiso temporal ni modo de soporte a los técnicos. Faltan las tareas concretas del PPT: base de datos de personal autorizado, exigencia de certificados PRL y RLC/RNT, aceptación del Plan de Seguridad y Salud, actas de reuniones PRL, contacto con el SPA de SANDETEL, coordinación de seguridad y salud en obra, y no se articula cómo se utiliza el Plan interno validado el 11/07/2025.
**Aspectos mejor valorados.** Se encuadra correctamente el servicio en la Ley 31/1995 y el RD 171/2004, se cita el Plan interno de SANDETEL y se enumeran las líneas básicas (revisión documental de contratistas y subcontratistas, CAE, visitas de seguimiento, medidas correctoras).

### CJV.05 — Gestión y seguimiento general de las órdenes de trabajo (2,50)
**Aspectos peor valorados.** El apartado 2.2 invoca ITIL y PMBOK pero se limita a un ciclo genérico planificar-ejecutar-controlar-cerrar sin particularizarlo al ciclo de vida que define el PPT 4.5: estimación mensual de SANDETEL, propuesta de horas por perfil, aceptación, ejecución, certificación de dedicación y no facturación de horas de corrección. No se concretan plazos de respuesta, estados de la orden, control del límite del 50 % de desplazamiento, ni el Plan de Trabajo General o el informe mensual. La remisión a «la herramienta que determine SANDETEL» evita comprometer un sistema concreto.
**Aspectos mejor valorados.** Se adopta un marco de buenas prácticas reconocido, se incluye una fase de cierre con validación y lecciones aprendidas y se asume la trazabilidad de las órdenes y la adaptación a Redmine y Nextcloud.

### CJV.06 — Sistema SaaS para CAE (3,00)
**Aspectos peor valorados.** SegurCAE se describe en una sola frase-lista, sin acreditar requisitos mínimos del PPT 5.3: autenticación multifactor, cifrado, SLA ≥99,9 % mensual, copias diarias con retención de 30 días, exportación a Excel y PDF, acceso web sin instalación, gestión de usuarios análoga a 5.1, escalabilidad para más de 300 entidades locales. No se explica cómo la herramienta implementa la metodología PRL del servicio (validación previa de accesos en obra, vínculo con la base de datos de personal autorizado).
**Aspectos mejor valorados.** Se identifica un producto y se cubren nominalmente varias funciones mínimas: gestión documental preventiva, control de accesos con validación de trabajadores, alertas por caducidad, cuadros de mando de cumplimiento, RGPD y multientidad.

### CJV.07 — Calidad (2,00)
**Aspectos peor valorados.** El apartado 2.4 es exactamente la «mera descripción general» que el criterio penaliza: ISO 9001 y ciclo PDCA explicados en abstracto, y el único control concreto es que «todos los entregables se revisarán antes de su envío». No hay controles por servicio ni por tipo de entregable (revisión por pares de informes de auditoría, verificación de evidencias de campo, listas de control, criterios de aceptación antes de la puesta a validación), ni indicadores de calidad, ni tratamiento de no conformidades. La frase de cierre («la calidad es un aspecto fundamental para nuestra empresa») es retórica.
**Aspectos mejor valorados.** Se declara un sistema de gestión basado en ISO 9001, se prevé una revisión previa de entregables y la medición periódica de la satisfacción de SANDETEL.

### CJV.08 — Relación con el cliente (4,00)
**Aspectos peor valorados.** Los cuadros de mando se mencionan sin concretar si son dinámicos, con qué herramienta, qué indicadores mínimos (los cuatro bloques del PPT 4.5.5.2) ni con qué frecuencia de actualización o acceso, que es lo que el criterio valora especialmente. No se recoge el compromiso de acta en dos días hábiles ni contenidos de las sesiones; el nivel operativo es esencialmente reactivo («resolución ágil de incidencias»).
**Aspectos mejor valorados.** Se estructura en tres niveles (estratégico mensual, táctico semanal, operativo continuo), coherentes con las sesiones semanales y mensuales del PPT, con interlocutor único (Jefe de proyecto) disponible por teléfono y correo.

### CJV.09 — Concreción (3,00)
**Aspectos peor valorados.** Pese a su brevedad, la oferta tiene escaso contenido práctico: abundan frases vacías y reiterativas («la relación con el cliente es muy importante», «le da la máxima importancia», «la calidad es un aspecto fundamental», «servicio de calidad») y el párrafo final de conclusión no aporta nada. Brevedad no equivale a síntesis: faltan los datos que permitirían valorar (procedimientos, tablas de requisitos, cronogramas, entregables tipo).
**Aspectos mejor valorados.** El texto es corto y no disperso; cada apartado aborda el epígrafe que le corresponde sin digresiones extensas.

### CJV.10 — Presencia (4,00)
**Aspectos peor valorados.** Documento de texto corrido sin tablas, esquemas, diagramas, cronogramas ni figuras que mejoren la comprensión; numerosas omisiones de tildes (METODOLOGIA, AUDITORIA, CONSULTORIA, PREVENCION, practico, practicas, gestionaran), y apartados del capítulo 3 sin título (3.1, 3.3, 3.4, 3.5, 3.7). La extensión, muy por debajo de lo previsible para 120 páginas, transmite insuficiente dedicación.
**Aspectos mejor valorados.** Sigue en lo esencial la estructura de referencia del pliego (capítulos 1 a 5 con sus subapartados) y emplea un lenguaje formal correcto.

## 4. Valoración global

Ha pesado sobre todo la falta de particularización, que el pliego penaliza de forma expresa en casi todos los criterios. Los dos criterios de mayor peso (CJV.01 y CJV.02, 22,05 de 49 puntos) reciben un tratamiento casi enunciativo: los casos prácticos de auditoría y consultoría se resuelven con secuencias de fases válidas para cualquier encargo, sin pruebas, mediciones ni criterios técnicos propios de una red mixta Wi-Fi/móvil/fibra o de cámaras de tráfico, y el sistema SaaS se ofrece con una declaración genérica de cumplimiento que no acredita ninguno de los requisitos diferenciales (iOS/Android, GIS con PostGIS, Dynamics NAV, control de accesos, datos abiertos). A ello se suman un modelo de calidad sin controles concretos y un SPA sin identificar ni acreditar. La oferta no contiene errores de enfoque graves, pero no permite al comité comprobar cómo se prestaría el servicio, y por eso ningún criterio alcanza el nivel de suficiente y el total queda muy por debajo del umbral de 24,5 puntos.
