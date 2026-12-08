# Valoración de la oferta técnica (sobre nº 2) — Oferta B
## EXPT25-00115 (SANDETEL) · Criterios sujetos a juicio de valor (PCAP, Anexo I, 8.A)

Licitador: Vértice Andaluz de Ingeniería y Control, S.L. (VAIC)

## 1. Tabla de puntuaciones

| Criterio | Nota (0-10) | Calificación | Puntuación absoluta |
|---|---|---|---|
| CJV.01 Metodología auditoría e inspecciones (máx. 12,25) | 7,75 | Bueno | 9,49 |
| CJV.02 Sistema SaaS de gestión y operación (máx. 9,80) | 6,50 | Bueno | 6,37 |
| CJV.03 Metodología consultoría técnica (máx. 4,90) | 6,25 | Bueno | 3,06 |
| CJV.04 Metodología PRL (máx. 4,90) | 7,25 | Bueno | 3,55 |
| CJV.05 Gestión y seguimiento de órdenes de trabajo (máx. 4,90) | 7,50 | Bueno | 3,68 |
| CJV.06 Sistema SaaS para CAE (máx. 2,94) | 7,00 | Bueno | 2,06 |
| CJV.07 Calidad (máx. 2,94) | 7,75 | Bueno | 2,28 |
| CJV.08 Relación con el cliente (máx. 2,45) | 8,25 | Destacable | 2,02 |
| CJV.09 Concreción (máx. 2,45) | 8,25 | Destacable | 2,02 |
| CJV.10 Presencia (máx. 1,47) | 7,00 | Bueno | 1,03 |

## 2. Total

**Total: 35,56 / 49 puntos.** Supera el umbral mínimo de 24,5 puntos (50 %), por lo que la oferta continúa en el procedimiento.

## 3. Motivación por criterio

### CJV.01 — Metodología para la ejecución del servicio de auditoría e inspecciones (7,75)
**Aspectos peor valorados.** No desarrolla varias tareas del servicio 1 del PPT: diseño, registro y mantenimiento del inventario de activos como procedimiento (solo se infiere de ActivaRed), coordinación entre entidades locales, contratistas y otros agentes fuera del caso práctico, ni las funciones puntuales de dirección de obra. En el caso práctico, el criterio de aceptación de las cámaras se remite «según pliego del proyecto» y no incluye pruebas de ciberseguridad de cámaras y red (credenciales por defecto, segmentación, cifrado), relevantes en una red mixta con Wi-Fi y 4G. La familia «recarga de vehículos» no figura entre las tipologías del PPT y la de redes de comunicaciones como vertical propia queda difuminada.
**Aspectos mejor valorados.** Metodología claramente particularizada: agrupación de los 21 proyectos CITI en cinco familias con protocolos propios y ejemplos reales (P15, P25); tres procedimientos de referencia codificados (PR-AUD-01 contraste en tres columnas contrato/as-built/inventario, PR-INS-02 con muestreo ISO 2859-1 y 100 % en elementos críticos, tolerancia ±2 m, PR-FUN-03 con pruebas por vertical); equipamiento con calibración, dron y visión artificial con supervisión humana; PRL de campo concreta. El caso práctico (3.8) es sólido: supuesto definido, matriz de 46 requisitos con método de prueba, fases con duración, tabla de pruebas por subsistema con criterios cuantificados (OTDR, caudal ≥1,5×, conmutación 4G <60 s, latencia <500 ms) y estimación de esfuerzo (11 + 2 días-persona).

### CJV.02 — Sistema SaaS de gestión y operación (6,50)
**Aspectos peor valorados.** La tabla de cumplimiento omite requisitos expresos del PPT 4.3.2 y 5.1: ancho de banda ≥0,5 Gbps y latencia ≤15 ms, ausencia de límites de tráfico/consultas, autoescalado, monitorización 24x7 con informes, copias de máquinas, registro de usuarios automático/moderado y derecho de supresión, gestor documental propio, notificaciones y alertas configurables, configuración de procesos por el usuario sin desarrollos, interfaz 100 % en castellano, acceso multinavegador y diseño adaptativo, y despliegue adicional/backup en infraestructura de SANDETEL. No se aporta ninguna evidencia visual (capturas, vistas por rol) que permita comprobar la completitud funcional.
**Aspectos mejor valorados.** Herramienta existente y consolidada (en producción desde 2021, >40.000 activos), app nativa con modo sin conexión, ciclo de vida completo, 21 dominios (uno por proyecto CITI) y roles para los perfiles del PPT, GIS sobre PostGIS con réplica bidireccional, conector NAV en producción, integración ya desarrollada con cerraduras electrónicas, exportaciones en todos los formatos exigidos, RPO 15 min / RTO 45 min. Plan de puesta en marcha de un mes alineado con las fases del PPT y reconocimiento honesto de un límite (arrendamientos municipales) con solución sin desarrollo.

### CJV.03 — Metodología para la ejecución del servicio de consultoría técnica (6,25)
**Aspectos peor valorados.** La metodología general (4.1-4.2) se despacha en cuatro líneas con un método genérico de cinco pasos; no aborda las tareas concretas del PPT: estudios estadísticos, diseño e implementación de indicadores, apoyo a técnicos de campo, valoración técnica de ofertas. En el caso práctico, la estructura de los entregables se da solo como enumeración entre paréntesis, sin índice ilustrativo desarrollado, y no hay calendario ni dedicación por perfil; la ciberseguridad (10 %) no se concreta en subcriterios (ENS, origen del fabricante, actualizaciones).
**Aspectos mejor valorados.** El caso práctico está bien orientado a la decisión de SANDETEL (pregunta clara), combina necesidades, mercado (seis fabricantes, precios de licitaciones de 24 meses), matriz multicriterio ponderada con análisis de sensibilidad y prueba de campo opcional; los entregables son útiles y accionables (hoja editable, cláusulas de pliego listas para usar, presentación para dirección). Declaración de fuentes y fecha de corte y reutilización del ETL para cuadros de mando.

### CJV.04 — Metodología para la ejecución del servicio de PRL (7,25)
**Aspectos peor valorados.** No se tratan expresamente varias tareas del PPT: actas de reuniones PRL, elaboración de estudios y planes de prevención, mantenimiento de la base de datos de personal autorizado como tarea propia, seguimiento periódico de medidas y contacto permanente con el SPA de SANDETEL (se confunde con el SPA propio). El compromiso firmado del SPA se remite a un anexo que no consta en la documentación valorada. Falta concreción del papel del TAE-PRL y su dedicación.
**Aspectos mejor valorados.** Se ofrece expresamente lo que el criterio premia especialmente: SPA acreditado (Prevenia Sur SPA) durante todo el contrato, con técnico superior de tres especialidades, respuesta en 48 h y revisión trimestral. Parte del Plan interno de SANDETEL validado el 11/07/2025 («no lo sustituimos: lo operamos»), revisión del PSS en cinco días, regla de no acceso sin validación previa (certificado PRL, RLC/RNT, aptitud, aceptación del PSS), frecuencia mínima de visitas y coordinador de seguridad y salud (>200 h) activable en 5 días.

### CJV.05 — Gestión y seguimiento general de las órdenes de trabajo (7,50)
**Aspectos peor valorados.** No se vincula expresamente el ciclo con la estimación mensual que comunica SANDETEL ni se prevén órdenes urgentes, priorización, modificación o cancelación de órdenes en curso, ni criterios formales de cierre. La reducción del desplazamiento del 38 % al 22 % se afirma sobre una «simulación» no aportada. La adaptación de ITIL v4 se enuncia sin desarrollar roles ni acuerdos de nivel de servicio por fase más allá de las 48 h.
**Aspectos mejor valorados.** Ciclo de vida completo y específico para inspecciones (de recepción a cierre y facturación, con revisión cruzada y puesta a validación); propuesta de horas en 48 h desglosada por perfil con el desplazamiento separado para controlar el límite del 50 %; agrupación geográfica con ejemplo real (P26, P27, P30); respeto de Redmine con espejo en ActivaRed; registro «REWORK» de horas de corrección no facturables, coherente con el PPT 4.5; bolsa de refuerzo activada por umbral de carga (110 %).

### CJV.06 — Sistema SaaS para CAE (7,00)
**Aspectos peor valorados.** Respuesta exclusivamente tabular, sin descripción del flujo de validación previa ni del uso por las más de 300 entidades locales; no se acredita que la herramienta esté consolidada (referencias, implantaciones) ni se tratan la gestión de usuarios análoga a 5.1, el acceso web sin instalación y la escalabilidad. Sin capturas ni ejemplos de panel.
**Aspectos mejor valorados.** Cubre de forma explícita casi todos los mínimos del PPT 5.3: multiinquilino, gestión documental con caducidades, semáforo de acceso, alertas escalonadas (30/15/5 días), panel con exportación Excel/PDF, AES-256, MFA obligatorio, RGPD con DPA, SLA 99,9 % mensual y copias diarias con 35 días de retención (supera los 30). Valor diferencial: integración con ActivaRed que bloquea órdenes de campo si un trabajador no está validado.

### CJV.07 — Calidad (7,75)
**Aspectos peor valorados.** No se muestra el contenido de la lista de control de 15 puntos, y los controles están pensados sobre todo para la inspección de campo; no hay controles diferenciados para entregables de consultoría y PRL. No se describe el tratamiento de las no conformidades detectadas (análisis de causa, acción correctiva, lecciones aprendidas) ni auditorías internas del contrato.
**Aspectos mejor valorados.** Va más allá de la mera declaración de certificaciones (ISO 9001 e ISO 27001): cuatro controles concretos con qué, quién y cuándo (C1 preparación, C2 evidencias con bloqueo automático en la app, C3 revisión cruzada por persona distinta del autor, C4 conformidad del JP), objetivo cuantificado de no conformidades (<3 % de entregables) e indicador de REWORK, exactamente orientados a evitar que el cliente detecte fallos tras la puesta a validación.

### CJV.08 — Relación con el cliente (8,25)
**Aspectos peor valorados.** No se recoge expresamente la disponibilidad telefónica y por correo del Jefe/a de proyecto que exige el PPT 4.5.5.1. Se habla de «tiempo real» con actualización horaria (imprecisión menor) y los 12 indicadores no tienen definidos umbrales ni fórmula, salvo uno.
**Aspectos mejor valorados.** Modelo en tres niveles (operativo semanal, ejecutivo mensual, comité de incidencias en 4 h hábiles), acta en 24 h (mejora los dos días hábiles del PPT), cuadro de mando dinámico desde la primera semana con ETL horario y validación de integridad, que muestra indicadores, estado de órdenes y mapa de activos: es justo lo que el criterio valora especialmente. Componente proactivo explícito con la nota semanal de riesgos a cuatro semanas.

### CJV.09 — Concreción (8,25)
**Aspectos peor valorados.** La síntesis llega a ser escasa en algunos apartados (4.1-4.2 y 5.1-5.2 fusionados y muy breves) y algunas afirmaciones cuantitativas no se respaldan (simulación de desplazamientos, «más de 40.000 activos»).
**Aspectos mejor valorados.** Oferta muy concreta y sin relleno: tablas de cumplimiento requisito a requisito, cifras verificables (plazos, umbrales, SLA, RPO/RTO, días-persona), ejemplos con proyectos CITI identificados y ausencia de textos descriptivos reiterativos.

### CJV.10 — Presencia (7,00)
**Aspectos peor valorados.** No incluye índice, diagramas de flujo, mapas, capturas de las herramientas ni ningún recurso gráfico más allá de tablas, pese a que el criterio valora especialmente la mejora de la comprensión mediante estas técnicas. Se remite a un anexo no aportado y hay apartados fusionados respecto a la estructura de referencia.
**Aspectos mejor valorados.** Sigue fielmente la estructura de referencia del pliego (1 a 5 con sus subapartados, incluidos los casos prácticos 3.8 y 4.3), lenguaje formal y claro, uso eficaz de tablas para comparar requisitos y controles; no se aprecia descuido.

## 4. Valoración global

Lo que más ha pesado es la fuerte particularización de la oferta al objeto real del contrato (21 proyectos CITI, verticales, ubicaciones y Plan PRL de SANDETEL) y la calidad del caso práctico de auditoría, que justifican la nota alta en CJV.01, el criterio de mayor peso; a ello se suman la oferta expresa de un SPA acreditado durante todo el contrato (premiada especialmente en CJV.04), unos controles de calidad concretos y un cuadro de mando dinámico que convierte la relación con el cliente en proactiva. En sentido contrario, la principal pérdida de puntos está en CJV.02: la tabla de ActivaRed deja sin respuesta un número apreciable de requisitos del PPT 4.3.2 y 5.1, y en un criterio que premia la completitud funcional esas omisiones no pueden darse por cubiertas. También penalizan la metodología general de consultoría, casi inexistente fuera del caso práctico, y la ausencia de soporte gráfico. En conjunto, es una oferta buena, concreta y profesional, con 35,56 puntos, holgadamente por encima del umbral de 24,5.
