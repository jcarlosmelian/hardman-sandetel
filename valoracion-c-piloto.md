# Valoración de la oferta técnica (sobre nº 2) — Oferta C
Expediente EXPT25-00115 (SANDETEL) — Criterios sujetos a juicio de valor (PCAP, Anexo I, 8.A)

## 1. Tabla de puntuaciones

| Criterio | Nota (0-10) | Calificación | Puntuación absoluta |
|---|---|---|---|
| CJV.01 Metodología auditoría e inspecciones (máx. 12,25) | 2,50 | Insuficiente | 3,06 |
| CJV.02 Sistema SaaS de gestión y operación (máx. 9,80) | 2,00 | Insuficiente | 1,96 |
| CJV.03 Metodología consultoría técnica (máx. 4,90) | 2,50 | Insuficiente | 1,23 |
| CJV.04 Metodología PRL (máx. 4,90) | 2,50 | Insuficiente | 1,23 |
| CJV.05 Gestión y seguimiento de órdenes de trabajo (máx. 4,90) | 2,50 | Insuficiente | 1,23 |
| CJV.06 Sistema SaaS para CAE (máx. 2,94) | 3,00 | Insuficiente | 0,88 |
| CJV.07 Calidad (máx. 2,94) | 1,50 | Deficiente | 0,44 |
| CJV.08 Relación con el cliente (máx. 2,45) | 3,00 | Insuficiente | 0,74 |
| CJV.09 Concreción (máx. 2,45) | 3,00 | Insuficiente | 0,74 |
| CJV.10 Presencia (máx. 1,47) | 3,00 | Insuficiente | 0,44 |

## 2. Total

**Total: 11,95 / 49 puntos.** No supera el umbral mínimo de 24,5 puntos (50 %), por lo que, conforme al apartado 8.A del Anexo I del PCAP, la oferta no continuaría en el procedimiento.

## 3. Motivación por criterio

### CJV.01 — Metodología para la ejecución del servicio de auditoría e inspecciones (2,50 · Insuficiente)
- **Aspectos peor valorados:** La metodología (apdo. 3.2) se limita a invocar la ISO 19011 y a definir en una frase cada tipo de revisión ("análisis exhaustivo", "verificar en campo", "comprobar que funcionan"), sin procedimientos, listas de chequeo, protocolos de pruebas ni criterios de aceptación, que el PPT (servicio 1) exige diseñar y ejecutar. No trata el diseño y mantenimiento del inventario de activos, la coordinación con entidades locales y contratistas, ni la dirección de obra puntual. El caso práctico (3.8), especialmente premiado, es un esquema genérico de cuatro fases (planificación, revisión documental, campo, informe) aplicable a cualquier auditoría: no concreta pruebas para videocámaras (resolución, campo de visión, grabación, latencia, PoE), fibra (OTDR, atenuación, empalmes), Wi-Fi (cobertura, throughput) ni red móvil, ni muestreo, tolerancias o registro georreferenciado de evidencias. Es precisamente la propuesta "de corte general no particularizada" que el criterio penaliza especialmente.
- **Aspectos mejor valorados:** Distingue las tres vertientes del servicio (documental, instalación, funcionamiento) y prevé informe con no conformidades y recomendaciones. Cita equipamiento de medida con calibración (3.3) y el uso de drones e IA (3.4), aunque sin concretar uso. En el caso práctico identifica correctamente como aspectos críticos la calidad de imagen, la disponibilidad de las comunicaciones y la integración con el centro de control.

### CJV.02 — Sistema SaaS de gestión y operación (2,00 · Insuficiente)
- **Aspectos peor valorados:** La descripción de "UrbiTrack" (3.6) es un listado comercial de siete líneas que se cierra con la afirmación de que "cumple los requisitos técnicos del pliego", sin acreditarlo. No menciona ninguno de los requisitos diferenciales del PPT 5.1 y 4.3.2: app iOS/Android para trabajo en campo, ciclo de vida completo de equipos e infraestructuras físicas, interfaz GIS sincronizable con PostgreSQL/PostGIS, integración con Microsoft Dynamics NAV, módulos económico-legales, integración ya desarrollada con control remoto de accesos, datos abiertos de 3 estrellas, formatos de exportación (CSV, xls, ods, kml, geojson, shapefile), roles y perfiles por dominio, procesos configurables sin desarrollos, elementos ilimitados (~15.000), disponibilidad ≥99 %, RPO/RTO ≤1 h, ni fases de inicio/ejecución/cierre. No acredita que sea herramienta "ya existente y consolidada" ni su implementación de la metodología de campo.
- **Aspectos mejor valorados:** Declara acceso web y aplicación móvil, inventario geolocalizado, gestión de órdenes de trabajo de campo, cuadros de mando e informes, API abiertas y arquitectura cloud escalable, y prevé configuración en la fase de inicio. Son funciones alineadas con el objeto, pero enunciadas sin detalle verificable.

### CJV.03 — Metodología para la ejecución del servicio de consultoría técnica (2,50 · Insuficiente)
- **Aspectos peor valorados:** La metodología (secc. 4) es una secuencia genérica de una línea (necesidades, recopilación, análisis, conclusiones, recomendaciones) y no cubre las tareas del PPT: cuadros de mando, análisis estadísticos e indicadores, apoyo a técnicos de campo, estudios de mercado y valoraciones de ofertas. El caso práctico no concreta los criterios técnicos de comparación de cámaras de tráfico (resolución, WDR, visión nocturna, ANPR/analítica, ONVIF, compresión, IP/IK, alimentación, ciberseguridad), ni fabricantes, ni el método de ponderación. La estructura de entregables que pide el pliego se reduce a "resumen ejecutivo, metodología, análisis y conclusiones" y una presentación, sin índice ilustrativo real.
- **Aspectos mejor valorados:** Plantea una secuencia lógica (requisitos con SANDETEL, análisis de mercado de fabricantes, comparativa técnica y económica, recomendaciones) e identifica dos entregables. La implicación de SANDETEL en la definición de requisitos es acertada.

### CJV.04 — Metodología para la ejecución del servicio de PRL (2,50 · Insuficiente)
- **Aspectos peor valorados:** Un único párrafo que enumera tareas de forma genérica. No aborda la acreditación del personal de contratistas (certificados PRL, RLC/RNT, aceptación del Plan de Seguridad y Salud), la base de datos de personal autorizado, las actas de reuniones PRL, el análisis de proyectos, la coordinación de seguridad y salud, ni cómo se integra el Plan interno de SANDETEL validado el 11/07/2025 en el flujo de trabajo. El aspecto especialmente premiado —poner a disposición un SPA acreditado por el órgano competente durante todo el contrato— solo se insinúa ("apoyo especializado de un servicio de prevención ajeno"), sin identificar entidad, acreditación ni compromiso temporal.
- **Aspectos mejor valorados:** Encuadra correctamente el servicio en el papel de SANDETEL como órgano contratante, cita Ley 31/1995 y RD 171/2004, menciona el Plan interno de SANDETEL y recoge revisión documental de contratistas y subcontratistas, CAE, visitas de seguimiento y propuesta de medidas.

### CJV.05 — Gestión y seguimiento general de las órdenes de trabajo (2,50 · Insuficiente)
- **Aspectos peor valorados:** El apdo. 2.2 invoca ITIL y PMBOK sin particularizarlos: cuatro fases (planificar, ejecutar, controlar, cerrar) descritas en una frase cada una. No refleja el ciclo de vida específico del PPT 4.5: estimación mensual de SANDETEL, propuesta de horas por perfil, aceptación, certificación de dedicación, no facturación de correcciones imputables, límite del 50 % de desplazamientos, Plan de Trabajo General ni informe mensual. Tampoco diferencia la tipología de órdenes (auditoría, consultoría, PRL), que es lo que el criterio penaliza especialmente.
- **Aspectos mejor valorados:** Incluye estimación de esfuerzo, asignación de recursos, gestión de desviaciones, validación y lecciones aprendidas, y se compromete a la trazabilidad en la herramienta de SANDETEL (Redmine, citado en 2.3).

### CJV.06 — Sistema SaaS para CAE (3,00 · Insuficiente)
- **Aspectos peor valorados:** "SegurCAE" se describe en una sola frase-listado. No acredita autenticación multifactor, SLA ≥99,9 % mensual, copias diarias con retención de 30 días, acceso web sin instalación, gestión de usuarios análoga a 5.1, exportación a Excel/PDF ni capacidad para más de 300 entidades locales; tampoco explica cómo sostiene la metodología PRL (flujo de validación previa del personal, base de datos de autorizados).
- **Aspectos mejor valorados:** Enumera varias funciones mínimas del PPT 5.3: gestión documental preventiva, control de accesos con validación de trabajadores, alertas por caducidades, cuadros de mando de cumplimiento, RGPD y multientidad.

### CJV.07 — Calidad (1,50 · Deficiente)
- **Aspectos peor valorados:** El apdo. 2.4 es exactamente la "mera descripción general" que el criterio penaliza: referencia a ISO 9001 y al ciclo PDCA, y el compromiso de que "todos los entregables se revisarán antes de su envío". No hay controles concretos por servicio o entregable (listas de verificación, revisión por pares, validación de datos de inventario, control de evidencias de campo, criterios de aceptación previos a la puesta a validación), ni indicadores de calidad, ni tratamiento de no conformidades. La frase de cierre ("la calidad es un aspecto fundamental para nuestra empresa") no aporta contenido.
- **Aspectos mejor valorados:** Declara un sistema ISO 9001, prevé revisión previa de entregables y medición periódica de la satisfacción de SANDETEL.

### CJV.08 — Relación con el cliente (3,00 · Insuficiente)
- **Aspectos peor valorados:** Menciona cuadros de mando "con los principales indicadores" pero sin acceso actualizado y dinámico, sin definir indicadores (el PPT 4.5.5.2 exige al menos progreso, equipo, calidad y presupuesto/facturación) ni su frecuencia de actualización. No recoge las actas en dos días hábiles ni contenido de las sesiones. El nivel "operativo" para "resolución ágil de incidencias" es esencialmente reactivo.
- **Aspectos mejor valorados:** Estructura en tres niveles con periodicidad (mensual estratégico, semanal táctico, continuo operativo), coherente con las sesiones semanales y mensuales del PPT 4.5.5.1, e interlocutor único (jefe de proyecto) disponible por teléfono y correo.

### CJV.09 — Concreción (3,00 · Insuficiente)
- **Aspectos peor valorados:** La brevedad no equivale a concreción: la mayor parte del texto es declarativo y vacío de contenido práctico ("alianza estratégica", "cultura de servicio orientada a resultados", "le da la máxima importancia", "como se puede observar, la calidad es un aspecto fundamental"). El resumen ejecutivo y la conclusión repiten fórmulas genéricas y afirmaciones de cumplimiento no demostradas.
- **Aspectos mejor valorados:** El documento es corto y no dispersa, y en algunos pasajes (fases del caso práctico, listado de funciones de los SaaS) presenta la información de forma sintética.

### CJV.10 — Presencia (3,00 · Insuficiente)
- **Aspectos peor valorados:** Formato de texto corrido sin índice, tablas, figuras, diagramas ni cronogramas que mejoren la comprensión. Se aparta de la estructura de referencia (faltan los epígrafes 4.1-4.3 y 5.1-5.3; los subapartados se insertan como párrafos). Errores ortográficos recurrentes (ausencia de tildes en títulos y texto: "AUDITORIA", "PRACTICO", "CONSULTORIA", "gestionaran", "practicas"). La extensión (unas pocas páginas frente a las 120 admitidas) y el tono transmiten falta de dedicación para una oferta profesional.
- **Aspectos mejor valorados:** Lenguaje formal y orden general por servicios que sigue a grandes rasgos los cinco bloques de la estructura de referencia.

## 4. Valoración global

Lo que más ha pesado es la falta de particularización en los dos criterios de mayor peso (CJV.01 y CJV.02, que suman 22,05 de los 49 puntos). El caso práctico de auditoría, que el pliego premia especialmente, es una plantilla de fases intercambiable con cualquier otro objeto, sin pruebas, mediciones ni criterios de aceptación propios de un sistema de videovigilancia de tráfico sobre red mixta Wi-Fi/móvil/fibra. Además, el SaaS de gestión se presenta mediante una afirmación genérica de cumplimiento sin cubrir los requisitos diferenciales del PPT (PostGIS, Dynamics NAV, datos abiertos, formatos de exportación, integración de control de accesos, parámetros de disponibilidad). El mismo patrón se repite en el resto de criterios: la oferta enumera conceptos correctos (ISO 19011, ITIL/PMBOK, PDCA, SPA, CAE) pero no los convierte en procedimientos aplicables al servicio. Eso la sitúa de forma general en la franja "insuficiente", con la calidad en "deficiente", y la deja en 11,95 puntos, muy por debajo del umbral de 24,5.
