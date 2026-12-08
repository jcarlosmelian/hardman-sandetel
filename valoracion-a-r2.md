# Valoración de la oferta técnica (sobre nº 2) — Oferta A
## EXPT25-00115 · Servicios de apoyo para el control y seguimiento de proyectos Smart Cities

## 1. Tabla de puntuaciones

| Criterio | Nota (0-10) | Calificación | Puntuación absoluta |
|---|---|---|---|
| CJV.01 Metodología auditoría e inspecciones (máx. 12,25) | 2,50 | Insuficiente | 3,06 |
| CJV.02 Sistema SaaS de gestión y operación (máx. 9,80) | 2,00 | Insuficiente | 1,96 |
| CJV.03 Metodología consultoría técnica (máx. 4,90) | 2,40 | Insuficiente | 1,18 |
| CJV.04 Metodología PRL (máx. 4,90) | 3,00 | Insuficiente | 1,47 |
| CJV.05 Gestión y seguimiento de órdenes de trabajo (máx. 4,90) | 2,00 | Insuficiente | 0,98 |
| CJV.06 Sistema SaaS CAE (máx. 2,94) | 2,00 | Insuficiente | 0,59 |
| CJV.07 Calidad (máx. 2,94) | 1,50 | Deficiente | 0,44 |
| CJV.08 Relación con el cliente (máx. 2,45) | 3,20 | Insuficiente | 0,78 |
| CJV.09 Concreción (máx. 2,45) | 4,00 | Insuficiente | 0,98 |
| CJV.10 Presencia (máx. 1,47) | 5,50 | Suficiente | 0,81 |

## 2. Total

**Total: 12,25 puntos sobre 49.** No alcanza el umbral mínimo de 24,5 puntos (50 %) del PCAP; la oferta no continuaría en el procedimiento.

## 3. Motivación por criterio

### CJV.01 — Metodología para la ejecución del servicio de auditoría e inspecciones (2,50)
**Aspectos peor valorados.** La metodología (apdo. 3.2) se limita a invocar la ISO 19011 y a definir en una línea cada tipo de actuación («análisis exhaustivo de la documentación», «verificación en campo»), sin procedimientos de referencia, listas de comprobación, protocolos de pruebas, criterios de muestreo ni tratamiento del inventario de activos, la coordinación con entidades locales y contratistas o la dirección de obra que exige el PPT. No hay mención alguna a los 21 proyectos CITI, sus tipologías (riego, agua, SCADA, recarga, plataformas) ni a su dispersión territorial. El caso práctico (3.8) es una tabla de cuatro fases genérica, aplicable a cualquier auditoría: no detalla qué pruebas se harían sobre cámaras (resolución, FPS, visión nocturna, grabación), Wi-Fi (cobertura, throughput), móvil (señal, SIM/APN) o fibra (OTDR, atenuación, potencia), ni criterios de aceptación, evidencias o plantillas. Es exactamente el «corte general no particularizado» que el criterio penaliza especialmente.
**Aspectos mejor valorados.** Distingue las tres líneas exigidas (documental, instalación, funcionamiento) y prevé informe con no conformidades. El caso práctico identifica con acierto, aunque sin desarrollarlos, tres puntos críticos (calidad de imagen, disponibilidad de comunicaciones e integración con el centro de control). Menciona equipamiento de medida de fibra y RF calibrado (3.3) y drones/IA (3.4), si bien sin aplicación concreta.

### CJV.02 — Sistema SaaS de gestión y operación (2,00)
**Aspectos peor valorados.** SmartAssets 360 se describe en una tabla de siete capacidades genéricas y una declaración de que «cumple los requisitos técnicos del pliego» (3.6), que no puede valorarse como acreditación. No se justifican requisitos esenciales del PPT 5.1 y 4.3.2: app nativa iOS/Android, interfaz GIS por rol con sincronización PostgreSQL/PostGIS, integración con Microsoft Dynamics NAV, módulos económico-legales, integración ya desarrollada con control de acceso físico, datos abiertos de 3 estrellas y exportación a kml/geojson/shapefile, gestión de dominios y roles, elementos ilimitados (~15.000), disponibilidad ≥99 %, RPO/RTO ≤1 h, despliegue de backup en SANDETEL, fases de inicio/cierre. No se explica cómo la herramienta soporta la metodología de inspección en campo.
**Aspectos mejor valorados.** Recoge acceso web y móvil, inventario con geolocalización, órdenes de trabajo de campo, cuadros de mando y API abiertas, y prevé configuración en la fase de inicio. Es un mínimo funcional que evita la calificación de deficiente, pero sin particularización alguna.

### CJV.03 — Metodología para la ejecución del servicio de consultoría técnica (2,40)
**Aspectos peor valorados.** La metodología (4.1-4.2) es una secuencia genérica de cinco pasos sin referencia a los cometidos del PPT (cuadros de mando, indicadores, estudios estadísticos, apoyo a técnicos de campo, valoraciones técnicas de ofertas). El caso práctico (4.3) no define criterios de comparación de cámaras de tráfico (sensor, resolución, WDR, IR, analítica embarcada/LPR, protocolos ONVIF, compresión, IP/IK, alimentación PoE, ciberseguridad, TCO), ni fuentes, ni método de ponderación.
**Aspectos mejor valorados.** Incluye la definición de requisitos con SANDETEL y un análisis técnico-económico, y aporta, aunque de forma mínima, una estructura de entregable (resumen ejecutivo, metodología, análisis, conclusiones, presentación), como pide el apdo. 4.3 de la estructura de referencia.

### CJV.04 — Metodología para la ejecución del servicio de PRL (3,00)
**Aspectos peor valorados.** La referencia al SPA («apoyo especializado de un servicio de prevención ajeno», 5.1-5.2) no identifica la entidad, no afirma su acreditación por el órgano competente ni el compromiso durante todo el periodo de ejecución, que es lo que el criterio premia especialmente. No desarrolla el uso del Plan interno validado el 11/07/2025, la acreditación del personal de contratistas (certificados PRL, RLC/RNT, aceptación del PSS), la base de datos de personal autorizado, las actas PRL ni la coordinación de seguridad y salud.
**Aspectos mejor valorados.** Cita el marco correcto (Ley 31/1995, RD 171/2004) y el Plan interno de SANDETEL, y enumera las líneas básicas: revisión documental de contratistas y subcontratistas, CAE, visitas y medidas correctoras. La mera mención de un SPA de apoyo aporta algo, aunque poco valorable.

### CJV.05 — Gestión y seguimiento general de las órdenes de trabajo (2,00)
**Aspectos peor valorados.** El ciclo Planificar-Ejecutar-Controlar-Cerrar (2.2) es una invocación genérica de ITIL/PMBOK sin particularizar el ciclo de vida del PPT 4.5: estimación mensual de SANDETEL, propuesta de horas por perfil, aceptación, certificación de dedicación, no facturación de correcciones, límite del 50 % de desplazamientos, informe mensual ni Plan de Trabajo General. Tampoco distingue la tipología de órdenes (auditoría, consultoría, PRL), que el criterio penaliza especialmente.
**Aspectos mejor valorados.** Prevé estimación de esfuerzo, asignación de recursos, gestión de desviaciones y cierre con validación y lecciones aprendidas, y acepta la herramienta que determine SANDETEL (Redmine) con trazabilidad.

### CJV.06 — Sistema SaaS para CAE (2,00)
**Aspectos peor valorados.** PrevenNet Cloud se presenta en una tabla de seis líneas sin acreditar requisitos mínimos del PPT 5.3: autenticación multifactor, cifrado, SLA ≥99,9 % mensual, copias diarias con retención de 30 días, exportación a Excel y PDF, acceso web sin instalación, gestión de usuarios análoga a 5.1, escala a más de 300 entidades locales. No explica cómo se integra en la metodología PRL ni en el Plan interno de SANDETEL.
**Aspectos mejor valorados.** Cubre nominalmente gestión documental, control de accesos con validación de trabajadores, alertas de caducidad, cuadros de mando, RGPD y multientidad.

### CJV.07 — Calidad (1,50)
**Aspectos peor valorados.** El modelo (2.4) es una tabla PDCA genérica y una referencia a ISO 9001; la única acción concreta («todos los entregables se revisarán antes de su envío») es precisamente la «mera descripción general» que el criterio penaliza especialmente. No hay controles por servicio, revisión por pares, listas de verificación de entregables, criterios de aceptación, indicadores de calidad con umbrales ni tratamiento de no conformidades antes de la puesta a validación (PPT 4.5.5.3).
**Aspectos mejor valorados.** Prevé revisión previa de entregables, revisión de indicadores y medición periódica de la satisfacción de SANDETEL.

### CJV.08 — Relación con el cliente (3,20)
**Aspectos peor valorados.** Los cuadros de mando se anuncian sin indicar si son dinámicos, con acceso actualizado, qué indicadores contienen (progreso, equipo, calidad, presupuesto y facturación, PPT 4.5.5.2) ni en qué herramienta residen. No se compromete el acta en dos días hábiles ni el contenido de las sesiones; el nivel operativo se define como «resolución ágil de incidencias», un enfoque reactivo.
**Aspectos mejor valorados.** Estructura tres niveles con frecuencias coherentes con el PPT (semanal y mensual), designa al jefe de proyecto como interlocutor único con disponibilidad telefónica y por correo y menciona cuadros de mando con indicadores.

### CJV.09 — Concreción (4,00)
**Aspectos peor valorados.** La brevedad no responde a capacidad de síntesis sino a ausencia de contenido práctico: abundan las fórmulas declarativas («alianza estratégica», «visibilidad total», «máxima calidad», «cumple los requisitos técnicos del pliego») sin datos verificables, y varios apartados (3.5, 3.7, 2.3) son meras declaraciones de una o dos líneas.
**Aspectos mejor valorados.** No hay textos reiterativos ni dispersos; la información se presenta de forma directa y con tablas, sin relleno.

### CJV.10 — Presencia (5,50)
**Aspectos peor valorados.** Fusiona apartados de la estructura de referencia (4.1-4.2, 5.1-5.2), carece de diagramas de flujo, cronogramas, mapas o esquemas de red que facilitarían la comprensión, y su escasa extensión transmite una dedicación limitada a la preparación de la oferta.
**Aspectos mejor valorados.** Sigue el orden de la estructura de referencia del pliego, usa lenguaje formal correcto y tablas que ordenan la información, sin errores formales apreciables.

## 4. Valoración global

Lo que más ha pesado es que la oferta no particulariza nada a las necesidades del servicio, que es el motivo de penalización especial común a casi todos los criterios. No hay ninguna referencia a los 21 proyectos CITI, a sus tecnologías ni a su ámbito territorial; las metodologías se reducen a invocar normas (ISO 19011, ISO 9001, ITIL, PMBOK) y ciclos genéricos; y los dos casos prácticos, que el pliego premia especialmente en los criterios de mayor peso (CJV.01 y CJV.03), son esquemas de fases intercambiables sin pruebas, mediciones ni criterios técnicos propios de cámaras de tráfico o redes mixtas. Los dos sistemas SaaS se describen con tablas de capacidades genéricas y una afirmación de cumplimiento no acreditada, sin justificar requisitos clave (PostGIS, Dynamics NAV, iOS/Android, datos abiertos, MFA, SLA 99,9 %). La oferta solo obtiene algo más de puntuación en los criterios formales (presencia y, en menor medida, concreción). Con 12,25 puntos queda muy por debajo del umbral de 24,5.
