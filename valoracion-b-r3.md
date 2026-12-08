# Valoración de la oferta técnica (sobre nº 2) — Oferta B
## EXPT25-00115 · Servicios de apoyo para el control y seguimiento de proyectos Smart Cities

## 1. Tabla de puntuaciones

| Criterio | Nota (0-10) | Calificación | Puntuación absoluta |
|---|---|---|---|
| CJV.01 Metodología de auditoría e inspecciones (máx. 12,25) | 7,50 | Bueno | 9,19 |
| CJV.02 Sistema SaaS de gestión y operación (máx. 9,80) | 6,80 | Bueno | 6,66 |
| CJV.03 Metodología de consultoría técnica (máx. 4,90) | 6,20 | Bueno | 3,04 |
| CJV.04 Metodología de PRL (máx. 4,90) | 7,40 | Bueno | 3,63 |
| CJV.05 Gestión y seguimiento de órdenes de trabajo (máx. 4,90) | 7,60 | Bueno | 3,72 |
| CJV.06 Sistema SaaS para CAE (máx. 2,94) | 7,00 | Bueno | 2,06 |
| CJV.07 Calidad (máx. 2,94) | 7,80 | Bueno | 2,29 |
| CJV.08 Relación con el cliente (máx. 2,45) | 8,40 | Destacable | 2,06 |
| CJV.09 Concreción (máx. 2,45) | 8,50 | Destacable | 2,08 |
| CJV.10 Presencia (máx. 1,47) | 7,00 | Bueno | 1,03 |

## 2. Total

**Total: 35,76 puntos sobre 49.** Supera el umbral mínimo de 24,5 puntos (50 %), por lo que la oferta continúa en el procedimiento.

## 3. Motivación por criterio

### CJV.01 — Metodología para la ejecución del servicio de auditoría e inspecciones (7,50 · Bueno)
**Aspectos peor valorados.** La agrupación de los 21 proyectos en cinco familias (apdo. 1) solo se ilustra con ejemplos (P15, P25, P26-P30). No hay una tabla que asigne cada proyecto a su familia y protocolo. Quedan sin desarrollar varias tareas del PPT: la coordinación con entidades locales y contratistas, el diseño y mantenimiento del inventario de activos como tarea metodológica y las funciones puntuales de dirección de obra. En el caso práctico (3.8), el criterio de aceptación de las cámaras se remite a «según pliego del proyecto». Faltan pruebas de ciberseguridad o de configuración de los equipos de red, y la prueba Wi-Fi se limita al caudal y la alineación.
**Aspectos mejor valorados.** La metodología está claramente particularizada. Hay tres procedimientos con código (PR-AUD-01 de contraste en tres columnas, PR-INS-02 con muestreo ISO 2859-1 nivel II y 100 % en elementos críticos, con tolerancia de ±2 m, y PR-FUN-03 con pruebas por vertical). Se apoya en UNE-EN ISO/IEC 17020 y UNE 178104, y aporta un equipamiento calibrado (3.3), un dron y visión artificial con revisión humana (3.4). El caso práctico es sólido. Tiene un supuesto concreto, una matriz de 46 requisitos verificables, un ejemplo realista de hallazgo (WDR 120 frente a 100 dB) y una tabla de pruebas con criterios de aceptación cuantificados (conmutación 4G < 60 s, latencia < 500 ms, caudal ≥ 1,5×). Estima además el esfuerzo (11 + 2 días-persona) y cierra con un dictamen sobre la recepción.

### CJV.02 — Sistema SaaS de gestión y operación (6,80 · Bueno)
**Aspectos peor valorados.** La tabla de cumplimiento (3.6) deja sin acreditar varios requisitos del PPT 4.3.2 y 5.1:
- de rendimiento y operación: ancho de banda ≥ 0,5 Gbps y latencia ≤ 15 ms, ausencia de límites de tráfico, autoescalado, monitorización 24x7 con informes y copias de datos y máquinas;
- de usuarios: registro automático o moderado de usuarios y derecho de supresión;
- de configuración y alcance: procesos configurables sin desarrollos (solo se menciona para los arrendamientos), interfaz 100 % en castellano, elementos ilimitados, gestor documental y notificaciones y alertas configurables.

El propio licitador reconoce un límite funcional en la gestión de arrendamientos. No hay capturas ni descripción de las vistas GIS por rol.
**Aspectos mejor valorados.** Es una herramienta existente y consolidada (en producción desde 2021, más de 40.000 activos). Tiene app nativa con modo sin conexión, PostGIS con réplica bidireccional, un conector NAV en producción y una integración ya desarrollada con cerraduras electrónicas. Configura 21 dominios (uno por proyecto CITI) y ofrece RPO de 15 min y RTO de 45 min. El plan de puesta en marcha es de un mes, con pilotos concretos (P07, P20) y un cierre con trasvase de conocimiento, ajustado a las fases del PPT.

### CJV.03 — Metodología para la ejecución del servicio de consultoría técnica (6,20 · Bueno)
**Aspectos peor valorados.** La metodología general (4.1-4.2) se reduce a cinco pasos genéricos en tres líneas. No trata los estudios estadísticos, las valoraciones técnicas de ofertas ni el apoyo a los técnicos de campo, aunque son tareas del PPT. De los entregables del caso práctico solo se da un índice somero del informe. No se aporta su estructura ilustrativa con el detalle que pide el apartado 4.3 de la estructura de referencia.
**Aspectos mejor valorados.** El caso práctico parte de una pregunta de decisión útil para SANDETEL (especificación en pliegos futuros). Recoge las necesidades de la policía local y usa precios de licitaciones públicas de los últimos 24 meses. La matriz multicriterio tiene pesos explícitos, incluidas la integración ONVIF/API y la ciberseguridad, y se acompaña de un análisis de sensibilidad. Se propone una prueba de campo opcional. Hay cuatro entregables bien definidos (informe, hoja editable, cláusulas de pliego y presentación).

### CJV.04 — Metodología para la ejecución del servicio de PRL (7,40 · Bueno)
**Aspectos peor valorados.** No desarrolla varias tareas del PPT: las actas de reuniones PRL, los estudios y planes de prevención, el seguimiento periódico de medidas y el mantenimiento de la base de datos de personal autorizado. Esta última solo queda implícita en CoordinaPRL. Tampoco aclara el «contacto permanente con el SPA» de SANDETEL frente al SPA propio del licitador. El compromiso firmado del SPA se remite a un anexo que no consta en la oferta.
**Aspectos mejor valorados.** Pone a disposición un SPA acreditado por la autoridad laboral andaluza (Prevenia Sur) durante todo el contrato, con un técnico superior en tres especialidades, consultas en 48 h y revisión trimestral. Este es el aspecto que el criterio premia especialmente. Opera sobre el Plan interno de SANDETEL de 11/07/2025, revisa el PSS en cinco días y aplica la regla «nadie entra sin validar», con los documentos que exige el PPT. Prevé visitas mensuales y cuando entra un subcontratista nuevo, y un coordinador de seguridad y salud con más de 200 h activable en 5 días.

### CJV.05 — Gestión y seguimiento general de las órdenes de trabajo (7,60 · Bueno)
**Aspectos peor valorados.** No describe cómo se recibe y planifica la estimación mensual de SANDETEL ni cómo se modifican o cancelan órdenes en curso. Tampoco vincula expresamente el ciclo con el Plan de Trabajo General ni con la certificación mensual de dedicación. La reducción del desplazamiento del 38 % al 22 % se presenta como resultado de una simulación que no se acredita.
**Aspectos mejor valorados.** Adapta una metodología contrastada (ITIL v4, peticiones de servicio) a un ciclo de vida específico de inspección de nueve fases, que incluye la revisión cruzada y la puesta a validación. Propone horas en 48 h con el desplazamiento desglosado para controlar el límite del 50 % y agrupa las rutas con un ejemplo real del Anexo I (P26, P27, P30). Registra las horas no facturables con el código REWORK y mantiene Redmine con espejo en ActivaRed.

### CJV.06 — Sistema SaaS para CAE (7,00 · Bueno)
**Aspectos peor valorados.** No se acreditan expresamente la gestión de usuarios análoga a la del sistema del 5.1, el acceso web sin instalación ni la escalabilidad. No se aportan datos de implantación de CoordinaPRL (antigüedad, clientes, volumen) ni descripción de las pantallas. El tratamiento queda en una tabla de requisitos.
**Aspectos mejor valorados.** Cubre todos los mínimos del PPT 5.3. Es multiinquilino para más de 300 entidades locales, con alertas a 30, 15 y 5 días, MFA obligatorio, AES-256, un DPA firmado, SLA del 99,9 % mensual y retención de 35 días, que supera los 30 exigidos. Destaca la integración con ActivaRed para bloquear órdenes de campo si el trabajador no está validado, porque convierte la herramienta en un instrumento real de la metodología PRL.

### CJV.07 — Calidad (7,80 · Bueno)
**Aspectos peor valorados.** No se detallan los 15 puntos de la lista de control C3. Los controles están pensados para la inspección en campo y no se concretan para los entregables de consultoría ni de PRL. No se describe el tratamiento de las no conformidades (análisis de causa y acción correctiva) más allá del indicador.
**Aspectos mejor valorados.** Los cuatro controles concretos (C1-C4) indican qué se revisa, quién lo revisa y cuándo. Incluyen un bloqueo automático en la app si falta la evidencia y la revisión por una persona distinta del autor antes de la puesta a validación, lo que responde a lo que pide el PPT 4.5.5.3. Se fija un objetivo cuantificado de no conformidades (< 3 %), se hace seguimiento del REWORK, hay una bolsa de refuerzo con umbral del 110 % y el sistema tiene certificación ISO 9001 y 27001.

### CJV.08 — Relación con el cliente (8,40 · Destacable)
**Aspectos peor valorados.** Hay una incoherencia menor: el cuadro de mando se dice «en tiempo real», pero se actualiza cada hora. No se explicita la disponibilidad telefónica y por correo del jefe de proyecto ni el procedimiento para acordar con SANDETEL los indicadores principales.
**Aspectos mejor valorados.** Ofrece un cuadro de mando dinámico desde la primera semana, con un ETL descrito y validación de integridad, 12 indicadores, el estado de las órdenes y un mapa de activos, que es justo lo que el criterio premia especialmente. El modelo es claramente proactivo: una nota semanal de riesgos con tres asuntos a cuatro semanas. Tiene tres niveles de relación con frecuencia y producto, comité de incidencias en 4 h y acta en 24 h, más exigente que los dos días hábiles del PPT.

### CJV.09 — Concreción (8,50 · Destacable)
**Aspectos peor valorados.** En algunos apartados la síntesis se convierte en falta de desarrollo (4.1-4.2 y la tabla 5.3). Hay afirmaciones sin soporte (la simulación de desplazamientos y las referencias de los operadores).
**Aspectos mejor valorados.** La oferta es muy concreta y no repite. Casi cada afirmación lleva un dato operativo (plazos, porcentajes, códigos de procedimiento, normas, criterios de aceptación). Usa tablas de requisitos frente a la solución y no tiene texto de relleno, que es la capacidad de síntesis que premia el criterio.

### CJV.10 — Presencia (7,00 · Bueno)
**Aspectos peor valorados.** Fusiona apartados de la estructura de referencia (4.1-4.2 y 5.1-5.2). No incluye diagramas, mapas ni capturas que mejoren la comprensión, por ejemplo del ciclo de órdenes, del GIS o del cuadro de mando. Remite a un anexo que no se aporta.
**Aspectos mejor valorados.** Sigue fielmente el índice de referencia del pliego, usa un lenguaje formal y preciso y emplea tablas bien construidas. La presentación es limpia y profesional, sin descuidos de forma.

## 4. Valoración global
Lo que más ha pesado es la particularización real de la oferta a los 21 proyectos CITI y a las prescripciones del PPT. Se nota en los procedimientos codificados con normas de referencia, en el caso práctico de auditoría con requisitos y criterios de aceptación cuantificados y en el uso del Anexo I para planificar rutas. También en los controles de calidad con responsable y momento y en un cuadro de mando dinámico desde la primera semana. Todo ello sitúa los criterios de mayor peso (CJV.01 y CJV.05) y los de relación, calidad y concreción en la franja alta de «bueno» o en «destacable». Ha restado sobre todo la falta de profundidad en algunos puntos. El SaaS de gestión (CJV.02, segundo criterio en peso) deja sin acreditar requisitos técnicos y funcionales relevantes y reconoce una carencia propia. La metodología general de consultoría y algunas tareas de PRL y de auditoría (inventario, coordinación, dirección de obra) apenas se desarrollan. Por eso ningún criterio de peso alto llega a «destacable».
