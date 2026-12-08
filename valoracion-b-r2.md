# Valoración de la oferta técnica (sobre nº 2) — Oferta B (VAIC)
## EXPT25-00115 · Criterios sujetos a juicio de valor (PCAP, Anexo I, apdo. 8.A)

## 1. Tabla de puntuaciones

| Criterio | Nota (0-10) | Calificación | Puntuación absoluta |
|---|---|---|---|
| CJV.01 Metodología auditoría e inspecciones (máx. 12,25) | 7,80 | Bueno | 9,56 |
| CJV.02 Sistema SaaS de gestión y operación (máx. 9,80) | 7,00 | Bueno | 6,86 |
| CJV.03 Metodología consultoría técnica (máx. 4,90) | 6,00 | Bueno | 2,94 |
| CJV.04 Metodología PRL (máx. 4,90) | 7,50 | Bueno | 3,68 |
| CJV.05 Gestión y seguimiento de órdenes de trabajo (máx. 4,90) | 7,50 | Bueno | 3,68 |
| CJV.06 Sistema SaaS para CAE (máx. 2,94) | 6,50 | Bueno | 1,91 |
| CJV.07 Calidad (máx. 2,94) | 7,00 | Bueno | 2,06 |
| CJV.08 Relación con el cliente (máx. 2,45) | 8,50 | Destacable | 2,08 |
| CJV.09 Concreción (máx. 2,45) | 8,50 | Destacable | 2,08 |
| CJV.10 Presencia (máx. 1,47) | 7,00 | Bueno | 1,03 |

## 2. Total

**Total: 35,88 puntos sobre 49.** Supera el umbral mínimo de 24,5 puntos (50 %) y continúa en el procedimiento.

## 3. Motivación por criterio

### CJV.01 — Metodología para la ejecución del servicio de auditoría e inspecciones (7,80)
**Aspectos peor valorados.** Las cinco «familias técnicas» (apdo. 1) se anuncian con protocolo propio, pero en 3.2 (PR-FUN-03) solo se listan pruebas en una línea por vertical, sin protocolos desarrollados para agua/riego, alumbrado o recarga (P10, P24, P25). No se tratan el diseño y mantenimiento del inventario como tarea metodológica (solo vía ActivaRed), la coordinación con entidades locales y contratistas más allá de la preparación del caso, ni las funciones puntuales de dirección de obra (PPT, servicio 1). En el caso práctico, la matriz de 46 requisitos no se muestra ni siquiera parcialmente, falta la verificación de ciberseguridad de cámaras/enlaces Wi-Fi y el criterio de aceptación de cámaras se remite «según pliego del proyecto».
**Aspectos mejor valorados.** Particularización real a los 21 proyectos CITI (agrupación por vertical con ejemplos P15/P25). Tres procedimientos codificados (PR-AUD-01 de contraste en tres columnas contrato/as-built/inventario; PR-INS-02 con muestreo ISO 2859-1 nivel II y 100 % en críticos, tolerancia ±2 m; PR-FUN-03), con referencias a UNE-EN ISO/IEC 17020 y UNE 178104. El caso práctico (3.8) es muy adecuado: supuesto dimensionado, fases con duración, ejemplo de hallazgo clasificado (WDR 120/100 dB), tabla de pruebas con criterios de aceptación medibles (OTDR, caudal ≥1,5×, conmutación 4G <60 s, latencia <500 ms), dictamen sobre recepción y estimación de esfuerzo (11+2 días-persona). Equipamiento con calibración, dron y visión artificial con supervisión humana.

### CJV.02 — Sistema SaaS de gestión y operación (7,00)
**Aspectos peor valorados.** La tabla de 3.6 omite requisitos del PPT 4.3.2 y 5.1: ancho de banda ≥0,5 Gbps y latencia ≤15 ms, ausencia de límites de tráfico/consultas, autoescalado, monitorización 24x7 con informes y copias de seguridad de datos y máquinas; registro de usuarios automático/moderado y derecho de supresión; configuración de procesos sin desarrollos (solo se afirma para arrendamientos); 100 % en castellano; notificaciones y alertas configurables; gestor documental propio; acceso multinavegador y diseño adaptativo; despliegue adicional/backup en infraestructura de SANDETEL. Se reconoce una carencia funcional en arrendamientos municipales.
**Aspectos mejor valorados.** Herramienta existente y consolidada (producción desde 2021, >40.000 activos), app nativa con modo sin conexión, ciclo de vida completo, 21 dominios por proyecto y roles para los 9 perfiles, GIS sobre PostGIS con réplica bidireccional, conector Microsoft Dynamics NAV en producción, integración ya desarrollada con cerraduras electrónicas, exportaciones en todos los formatos exigidos, RPO 15 min / RTO 45 min (mejoran el mínimo). Plan de puesta en marcha de un mes con pilotos concretos (P07, P20) y cierre con trasvase de conocimiento. Integración con Redmine/Nextcloud y bloqueo C2 de evidencias como herramienta de la metodología de campo.

### CJV.03 — Metodología para la ejecución del servicio de consultoría técnica (6,00)
**Aspectos peor valorados.** La metodología (4.1-4.2) se reduce a cinco pasos genéricos en tres líneas; no aborda específicamente estudios estadísticos, el diseño/revisión de cuadros de mando más allá de reutilizar el ETL, el apoyo a técnicos de campo ni las valoraciones técnicas de ofertas que enumera el PPT. En el caso práctico, la «estructura de los principales entregables» se limita a una relación de entregables con un índice esquemático del informe, sin desarrollar contenidos ni muestra de la ficha técnica normalizada.
**Aspectos mejor valorados.** El caso práctico (4.3) está bien orientado a la decisión de SANDETEL (especificación en pliegos), con fuentes concretas (seis fabricantes, precios de licitaciones de 24 meses), matriz multicriterio con pesos explícitos y análisis de sensibilidad, prueba de campo opcional y entregables útiles (matriz editable, cláusulas de pliego listas, presentación ejecutiva).

### CJV.04 — Metodología para la ejecución del servicio de prevención de riesgos laborales (7,50)
**Aspectos peor valorados.** No se desarrollan las actas de reuniones PRL, el contacto permanente y seguimiento periódico de medidas con el SPA de SANDETEL, el análisis de proyectos en materia PRL distinto de la revisión del PSS, ni la estrategia de coordinación con las más de 300 entidades locales. El compromiso firmado del SPA se remite a un anexo no incluido en la documentación valorada.
**Aspectos mejor valorados.** Se aporta el elemento que el criterio premia especialmente: SPA acreditado por la autoridad laboral andaluza durante todo el contrato, con técnico superior de tres especialidades, respuesta en 48 h y revisión trimestral. Operación (no sustitución) del Plan interno validado el 11/07/2025; revisión del PSS en cinco días; regla de acceso condicionada a validación en CoordinaPRL (certificado PRL, RLC/RNT, aptitud, aceptación PSS); frecuencia mínima de visitas; coordinador de seguridad y salud (>200 h) activable en 5 días.

### CJV.05 — Gestión y seguimiento general de las órdenes de trabajo (7,50)
**Aspectos peor valorados.** Solo la fase de análisis tiene plazo (48 h); no se fijan plazos ni criterios para planificación, validación y cierre, ni priorización/urgencias. No se explica la certificación de dedicación mensual ni cómo se ajusta la propuesta cuando SANDETEL no acepta las horas. La simulación de reducción del desplazamiento (38 % a 22 %) no se acompaña de supuestos.
**Aspectos mejor valorados.** Metodología contrastada (ITIL v4, gestión de peticiones) particularizada al ciclo de una inspección, con revisión cruzada y puesta a validación integradas. Desglose del tiempo de desplazamiento para controlar el límite del 50 %, agrupación geográfica con ejemplo real (P26, P27, P30), respeto a Redmine con espejo en ActivaRed, código REWORK para las horas no facturables y bolsa de refuerzo activable al 110 % de carga.

### CJV.06 — Sistema SaaS para CAE (6,50)
**Aspectos peor valorados.** Tabla de cumplimiento escueta: no se indica si CoordinaPRL es una herramienta existente ni sus referencias; no se explicitan la gestión de usuarios análoga a 5.1, el acceso web sin instalación ni la escalabilidad; no se describe el flujo CAE (art. 24 LPRL y RD 171/2004) entre SANDETEL, contratistas y entidades locales, ni el mantenimiento de la base de datos de personal autorizado como proceso.
**Aspectos mejor valorados.** Cubre todos los mínimos enumerados (multiinquilino, gestión documental con caducidades, semáforo de acceso, alertas a 30/15/5 días, exportación Excel/PDF, AES-256, MFA obligatorio, RGPD con DPA, SLA 99,9 % mensual, retención de 35 días que mejora la mínima). La integración con ActivaRed para bloquear órdenes de campo de trabajadores no validados es una particularización valiosa.

### CJV.07 — Calidad (7,00)
**Aspectos peor valorados.** Los controles C1-C4 están pensados para órdenes de campo; no hay controles específicos para entregables de consultoría ni del servicio PRL, pese a que el PPT exige procesos en todos los servicios. No se describe la lista de 15 puntos ni el tratamiento de no conformidades (análisis de causa, acción correctiva, cierre). Las certificaciones ISO se citan sin alcance.
**Aspectos mejor valorados.** Controles concretos con qué/quién/cuándo, incluido un bloqueo automático en la app si faltan evidencias (C2) y revisión cruzada por persona distinta del autor antes de la validación (C3), orientados expresamente a que SANDETEL no detecte fallos. Objetivo cuantificado (<3 % de no conformidades) e indicador de horas REWORK.

### CJV.08 — Relación con el cliente (8,50)
**Aspectos peor valorados.** No se concreta la disponibilidad telefónica y por correo del Jefe/a de proyecto (horario, tiempos de respuesta) que exige el PPT 4.5.5.1, ni el acceso al cuadro de mando de entidades locales u otros usuarios.
**Aspectos mejor valorados.** Modelo no reactivo: cuadro de mando dinámico desde la primera semana, actualizado cada hora con ETL validado, con 12 indicadores que cubren las cuatro familias del PPT 4.5.5.2; nota semanal de riesgos anticipatoria; tres niveles de relación con frecuencia y producto; acta en 24 h (mejora el plazo de dos días hábiles) y comité de incidencias en 4 h.

### CJV.09 — Concreción (8,50)
**Aspectos peor valorados.** La síntesis llega en algunos puntos a la insuficiencia de desarrollo (metodología de consultoría, PRL 5.1-5.2 fusionado), lo que impide valorar con mayor profundidad.
**Aspectos mejor valorados.** Oferta muy concreta, sin texto de relleno ni reiteraciones: tablas de requisito/cumplimiento, cifras, plazos y ejemplos ligados a proyectos del Anexo I. Reconoce con franqueza un límite funcional de su herramienta.

### CJV.10 — Presencia (7,00)
**Aspectos peor valorados.** Ausencia de diagramas, mapas, capturas de la plataforma o esquemas de flujo que mejoren la comprensión (el flujo de órdenes se presenta en una línea de texto). Fusión de apartados (4.1-4.2, 5.1-5.2) respecto de la estructura de referencia y remisión a un anexo no aportado.
**Aspectos mejor valorados.** Sigue fielmente la estructura de referencia del sobre nº 2, lenguaje formal y preciso, uso sistemático de tablas que facilitan la lectura y la trazabilidad con el PPT; documento cuidado y profesional.

## 4. Valoración global

Lo que más ha pesado es la particularización real al objeto: la oferta razona sobre los 21 proyectos CITI y sus verticales, codifica procedimientos con criterios medibles y resuelve el caso práctico de auditoría con un nivel de detalle técnico (pruebas, criterios de aceptación, esfuerzo) que justifica una nota alta en el criterio de mayor peso (CJV.01), reforzada por una plataforma SaaS consolidada con integraciones clave (PostGIS, NAV, control de accesos) y un modelo de relación y calidad claramente proactivo. En sentido contrario, la brevedad deja huecos de cumplimiento verificables frente al PPT —requisitos generales SaaS no acreditados, metodología de consultoría casi genérica, CAE descrito solo como lista de requisitos y controles de calidad limitados al trabajo de campo— que impiden alcanzar la franja «destacable» en los criterios de más peso.
