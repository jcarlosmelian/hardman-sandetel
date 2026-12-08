# Valoración de la oferta técnica (sobre nº 2) — Oferta B
## EXPT25-00115 · Servicios de apoyo para el control y seguimiento de proyectos Smart Cities
### Licitador: Vértice Andaluz de Ingeniería y Control, S.L. (VAIC)

Valoración conforme a los criterios sujetos a juicio de valor del PCAP (Anexo I, apdo. 8.A), con la escala del pliego: deficiente [0-2), insuficiente [2-5), suficiente [5-6), bueno [6-8), destacable [8-10]. Puntuación absoluta = nota/10 × máximo del criterio, redondeada a dos decimales.

## 1. Tabla de puntuaciones

| Criterio | Nota (0-10) | Calificación | Puntuación absoluta |
|---|---|---|---|
| CJV.01 Metodología auditoría e inspecciones (máx. 12,25) | 7,50 | Bueno | 9,19 |
| CJV.02 Sistema SaaS de gestión y operación (máx. 9,80) | 6,80 | Bueno | 6,66 |
| CJV.03 Metodología consultoría técnica (máx. 4,90) | 6,50 | Bueno | 3,19 |
| CJV.04 Metodología PRL (máx. 4,90) | 7,50 | Bueno | 3,68 |
| CJV.05 Gestión y seguimiento de órdenes de trabajo (máx. 4,90) | 7,50 | Bueno | 3,68 |
| CJV.06 Sistema SaaS para CAE (máx. 2,94) | 6,80 | Bueno | 2,00 |
| CJV.07 Calidad (máx. 2,94) | 7,50 | Bueno | 2,21 |
| CJV.08 Relación con el cliente (máx. 2,45) | 8,50 | Destacable | 2,08 |
| CJV.09 Concreción (máx. 2,45) | 8,50 | Destacable | 2,08 |
| CJV.10 Presencia (máx. 1,47) | 7,50 | Bueno | 1,10 |

## 2. Total

**Total: 35,87 / 49 puntos.** Supera el umbral mínimo de 24,5 puntos (50 %) y continúa en el procedimiento.

## 3. Motivación por criterio

### CJV.01 — Metodología para la ejecución del servicio de auditoría e inspecciones (7,50 · Bueno)
**Aspectos peor valorados.** No se desarrolla el diseño, registro y mantenimiento del inventario de activos como tarea del servicio (PPT, servicio 1), más allá de remitir a ActivaRed; tampoco las funciones puntuales de dirección de obra ni un procedimiento de coordinación con entidades locales y contratistas llave en mano (solo una mención en la fase 0 del caso). En el caso práctico (3.8) se anuncia una matriz de 46 requisitos que no se muestra, ni siquiera parcialmente, y faltan pruebas de ciberseguridad de cámaras y red (credenciales por defecto, segmentación, cifrado del Wi-Fi PtP), relevantes en un sistema de videovigilancia sobre red mixta. La retención «conforme a la normativa de protección de datos» queda sin concretar.
**Aspectos mejor valorados.** Propuesta claramente particularizada: agrupación de los 21 proyectos CITI en cinco familias técnicas con protocolos propios (apdo. 1), tres procedimientos de referencia codificados (PR-AUD-01 de contraste en tres columnas contrato/as-built/inventario; PR-INS-02 con muestreo ISO 2859-1 nivel II y 100 % en elementos críticos, tolerancia ±2 m; PR-FUN-03 con pruebas por vertical). El caso práctico es concreto y verificable: supuesto definido (24 cámaras, 8 intersecciones), fases con duración, tabla de pruebas con criterios de aceptación (OTDR frente a presupuesto de enlace, caudal Wi-Fi ≥1,5×, conmutación 4G <60 s, carta ISO 12233, latencia <500 ms), ejemplo de hallazgo y esfuerzo estimado (11 + 2 días-persona). Equipamiento con calibración y uso de dron y visión artificial con revisión humana.

### CJV.02 — Sistema SaaS de gestión y operación (6,80 · Bueno)
**Aspectos peor valorados.** La tabla de cumplimiento (3.6) omite o no acredita varios requisitos del PPT 4.3.2 y 5.1: ancho de banda ≥0,5 Gbps y latencia ≤15 ms, ausencia de límites de tráfico/consultas, autoescalado, monitorización 24x7 con informes y copias de seguridad de datos y máquinas; registro de usuarios (automático/moderado) y derecho de supresión; elementos ilimitados (solo se cita la experiencia con 40.000 activos); 100 % en castellano; diseño adaptativo y navegadores; notificaciones y alertas configurables; gestor documental propio (se apoya en Nextcloud); configuración de procesos por el usuario sin desarrollos, que solo se afirma para arrendamientos. No se aporta ninguna captura ni descripción funcional de pantallas, flujos de la app de campo o vistas por rol.
**Aspectos mejor valorados.** Herramienta existente y consolidada (en producción desde 2021, tres operadores), con app nativa iOS/Android con modo sin conexión, motor GIS sobre PostGIS con réplica bidireccional, conector Microsoft Dynamics NAV en producción, integración ya desarrollada con cerraduras electrónicas de casetas, exportaciones en todos los formatos exigidos, RPO 15 min/RTO 45 min y SLA 99,5 %. Particularización real: 21 dominios (uno por proyecto CITI), roles para los perfiles del PPT, plan de puesta en marcha de un mes con pilotos (P07, P20) y cierre con trasvase; reconoce honestamente un límite (arrendamientos municipales) y cómo lo cubre.

### CJV.03 — Metodología para la ejecución del servicio de consultoría técnica (6,50 · Bueno)
**Aspectos peor valorados.** La metodología general (4.1-4.2) es muy escueta: un método en cinco pasos en tres líneas, sin tratar las tareas del PPT de estudios técnicos y estadísticos, diseño e implementación de cuadros de mando e indicadores (solo una remisión al ETL), apoyo a técnicos de campo ni valoraciones técnicas de ofertas. En el caso práctico (4.3), la «estructura de los principales entregables» se limita a enumerarlos con un índice mínimo; no se aporta a modo ilustrativo una estructura desarrollada (índice detallado, plantilla de ficha técnica normalizada, ejemplo de matriz).
**Aspectos mejor valorados.** El caso parte de una pregunta de decisión concreta para SANDETEL, incluye identificación de necesidades con usuarios (policías locales), fuentes de mercado verificables (seis fabricantes, precios de licitaciones de 24 meses), matriz multicriterio con pesos explícitos y análisis de sensibilidad, prueba de campo opcional, y entregables útiles y diferenciados (informe de 15 páginas, hoja editable, cláusulas de pliego, presentación a dirección).

### CJV.04 — Metodología para la ejecución del servicio de prevención de riesgos laborales (7,50 · Bueno)
**Aspectos peor valorados.** No se desarrollan varias tareas del PPT: mantenimiento de la base de datos de personal autorizado (implícito en CoordinaPRL), actas de reuniones PRL, seguimiento periódico de medidas, elaboración de estudios y planes de prevención y la coordinación de prevención en obras como proceso. El compromiso firmado del SPA se remite a un anexo que no consta en el documento valorado, por lo que no puede contrastarse su alcance.
**Aspectos mejor valorados.** Cumple el aspecto especialmente premiado: SPA acreditado (Prevenia Sur) durante todo el contrato, con técnico superior en tres especialidades, consultas en 48 h y revisión trimestral. Se apoya expresamente en el Plan interno de SANDETEL validado el 11/07/2025 («no lo sustituimos: lo operamos»), con plazos concretos (revisión del PSS en cinco días), regla de acceso condicionado a validación (certificado PRL, RLC/RNT, aptitud, aceptación del PSS), frecuencia de visitas y coordinador de seguridad y salud (≥200 h) activable en 5 días.

### CJV.05 — Gestión y seguimiento general de las órdenes de trabajo (7,50 · Bueno)
**Aspectos peor valorados.** No se trata cómo se incorpora la estimación mensual que comunica SANDETEL, ni la priorización y urgencia de órdenes, su modificación o cancelación, ni los ciclos específicos de órdenes de consultoría y PRL (el ciclo descrito es el de una inspección). El dato de la simulación (desplazamiento del 38 % al 22 %) no se acompaña de método ni supuestos.
**Aspectos mejor valorados.** Particulariza una metodología contrastada (ITIL v4, gestión de peticiones) a un ciclo completo y específico (recepción → análisis 48 h → propuesta de horas → aceptación → rutas → ejecución → revisión cruzada → validación → cierre y facturación). Atiende requisitos concretos del PPT: desglose del tiempo de desplazamiento para controlar el límite del 50 %, horas de corrección registradas como «REWORK» y no certificadas, uso de Redmine con espejo en ActivaRed, y agrupación geográfica con ejemplo real (P26, P27, P30).

### CJV.06 — Sistema SaaS para CAE (6,80 · Bueno)
**Aspectos peor valorados.** No se acredita que CoordinaPRL sea una herramienta existente ni su implantación previa; no se describe la gestión de usuarios análoga a 5.1 (registro, roles, supresión), el acceso web sin instalación ni la escalabilidad. La tabla se limita prácticamente a reproducir los mínimos del PPT 5.3, sin describir flujos de validación documental, quién valida, ni la puesta en marcha con contratistas y entidades locales.
**Aspectos mejor valorados.** Cubre todos los mínimos explícitos con valores concretos (multiinquilino, alertas a 30/15/5 días, exportación Excel/PDF, AES-256, MFA obligatorio, DPA RGPD, SLA 99,9 % mensual, retención de 35 días frente a los 30 exigidos). Destaca la integración con ActivaRed que bloquea órdenes de campo si un trabajador no está validado, que conecta la herramienta con la metodología PRL.

### CJV.07 — Calidad (7,50 · Bueno)
**Aspectos peor valorados.** La lista de control de 15 puntos de la revisión cruzada (C3) no se detalla; los controles están pensados para la inspección en campo y no se diferencian para los entregables de consultoría (estudios, cuadros de mando) ni de PRL. No se describe el tratamiento de las no conformidades que sí lleguen a detectarse (análisis de causa, acciones correctivas).
**Aspectos mejor valorados.** Supera la mera descripción general: cuatro controles concretos con qué, quién y cuándo (C1 a C4), con un control automático (bloqueo en la app si falta foto georreferenciada, medida o calibración), revisión cruzada por persona distinta del autor antes de la puesta a validación (lo que atiende directamente al PPT 4.5.5.3), objetivo cuantificado (<3 % de no conformidades), indicador de horas REWORK y certificaciones ISO 9001 e ISO 27001.

### CJV.08 — Relación con el cliente (8,50 · Destacable)
**Aspectos peor valorados.** No se precisa la disponibilidad telefónica y por correo del jefe de proyecto (horario, tiempos de respuesta) exigida en el PPT 4.5.5.1, ni el acceso de SANDETEL al cuadro de mando (usuarios, permisos). Los 12 indicadores no tienen definidas fórmula ni umbrales, salvo uno.
**Aspectos mejor valorados.** Atiende exactamente lo especialmente valorado: cuadro de mando dinámico desde la primera semana, actualizado cada hora mediante ETL con control de integridad, con indicadores, estado de órdenes y mapa de activos. Modelo explícitamente proactivo (nota semanal de riesgos con tres asuntos a cuatro semanas) y no solo reactivo; tres niveles con frecuencias y productos, acta en 24 h (mejora los dos días hábiles del PPT) y comité de incidencias en 4 h hábiles. Los indicadores cubren las cuatro familias exigidas por el PPT 4.5.5.2.

### CJV.09 — Concreción (8,50 · Destacable)
**Aspectos peor valorados.** En algunos apartados la síntesis llega a ser insuficiencia de desarrollo (4.1-4.2 consultoría; 3.7 desplazamiento) y varias afirmaciones cuantitativas (simulación de desplazamientos, 46 requisitos, 15 puntos de control) no se respaldan con el detalle que las haga verificables.
**Aspectos mejor valorados.** Documento muy sintético, sin textos descriptivos reiterativos ni vacíos: casi cada párrafo contiene un compromiso verificable (plazos, porcentajes, normas, umbrales, proyectos concretos del Anexo I). Uso eficaz de tablas de cumplimiento y de pruebas.

### CJV.10 — Presencia (7,50 · Bueno)
**Aspectos peor valorados.** No incorpora diagramas, cronogramas, organigramas ni capturas de las herramientas que mejoren la comprensión (el ciclo de órdenes y el plan de puesta en marcha se presentan solo como texto); se remite a un anexo que no se incluye. Los apartados 4.1-4.2 y 5.1-5.2 se fusionan, apartándose de la estructura de referencia.
**Aspectos mejor valorados.** Sigue en lo sustancial la estructura de referencia del pliego (1 a 5, con 2.1-2.4 y 3.1-3.8), lenguaje formal y claro, tablas bien construidas y numeración coherente; no se aprecia descuido en la presentación.

## 4. Valoración global

Lo que más ha pesado es la particularización real de la oferta al objeto del contrato: los 21 proyectos CITI aparecen agrupados, citados por su identificador y utilizados en ejemplos (rutas, pilotos, familias de inspección), y el caso práctico de auditoría —el aspecto más ponderado del criterio de mayor peso— está resuelto con supuesto, fases, pruebas y criterios de aceptación medibles, lo que sitúa CJV.01 en la franja alta de «bueno». También han pesado a favor el cuadro de mando actualizado cada hora y el modelo proactivo de relación, los controles de calidad concretos con bloqueo automático, y la puesta a disposición de un SPA acreditado durante todo el contrato. En sentido contrario, han restado puntos la cobertura incompleta y no acreditada de varios requisitos técnicos de los dos SaaS (rendimiento, autoescalado, copias, gestión de usuarios, castellano, procesos configurables), la delgadez de la metodología de consultoría y de su caso práctico en cuanto a la estructura ilustrativa de entregables, y la omisión de varias tareas del PPT (inventario, dirección de obra, actas y seguimiento PRL). Es una oferta sólida, concisa y verificable, pero no exhaustiva, por lo que se mantiene mayoritariamente en «bueno», con «destacable» solo en relación con el cliente y concreción.
