# Valoración de la oferta técnica (sobre nº 2) — Licitador D
Expediente EXPT25-00115 (SANDETEL) — Criterios sujetos a juicio de valor (PCAP, Anexo I, apdo. 8.A)

## 1. Tabla de puntuaciones

| Criterio | Nota (0-10) | Calificación | Puntuación absoluta |
|---|---|---|---|
| CJV.01 Metodología auditoría e inspecciones (máx. 12,25) | 7,50 | Bueno | 9,19 |
| CJV.02 Sistema SaaS de gestión y operación (máx. 9,80) | 6,80 | Bueno | 6,66 |
| CJV.03 Metodología consultoría técnica (máx. 4,90) | 6,00 | Bueno | 2,94 |
| CJV.04 Metodología PRL (máx. 4,90) | 7,50 | Bueno | 3,68 |
| CJV.05 Gestión y seguimiento de órdenes de trabajo (máx. 4,90) | 7,20 | Bueno | 3,53 |
| CJV.06 Sistema SaaS para CAE (máx. 2,94) | 6,80 | Bueno | 2,00 |
| CJV.07 Calidad (máx. 2,94) | 7,50 | Bueno | 2,21 |
| CJV.08 Relación con el cliente (máx. 2,45) | 8,20 | Destacable | 2,01 |
| CJV.09 Concreción (máx. 2,45) | 6,50 | Bueno | 1,59 |
| CJV.10 Presencia (máx. 1,47) | 3,50 | Insuficiente | 0,51 |

## 2. Total

**Total: 34,32 / 49** (suma de las puntuaciones absolutas redondeadas; sin redondeo intermedio, 34,31).
**Supera el umbral mínimo de 24,5 puntos** (50 %): continúa en el procedimiento.

## 3. Motivación por criterio

### CJV.01 — Metodología para la ejecución del servicio de auditoría e inspecciones (7,50 — Bueno)
- **Aspectos peor valorados:** No desarrolla el diseño, registro y mantenimiento del inventario como tarea metodológica (lo remite a TerraNodo), ni la coordinación con entidades locales y contratistas más allá del caso práctico, ni las funciones puntuales de dirección de obra (PPT, servicio 1). En el caso práctico (3.8) faltan pruebas de ciberseguridad y segmentación de la red de videovigilancia, de cobertura 4G (solo prueba la conmutación) y la verificación de retención/RGPD queda en «conforme a la normativa», sin criterio medible; la lectura de matrículas se remite al «pliego del proyecto» sin umbral.
- **Aspectos mejor valorados:** Metodología muy particularizada: tres tipos de orden con procedimiento propio (PR-AUD-01 contraste en tres columnas contrato/as-built/inventario con clasificación crítica-mayor-menor; PR-INS-02 muestreo ISO 2859-1 nivel II y 100 % en elementos críticos, tolerancia ±2 m; PR-FUN-03 pruebas por vertical). Agrupación de los 21 proyectos CITI en cinco familias técnicas. Caso práctico sólido: supuesto concreto (24 cámaras, 8 intersecciones), matriz de 46 requisitos con método de prueba, fases con duración, criterios de aceptación cuantificados (caudal ≥1,5×, conmutación <60 s, latencia <500 ms, ISO 12233), hallazgo ejemplo (WDR 120 vs 100 dB) y esfuerzo estimado coherente (11 días-persona + 2 JP). Uso de dron y visión artificial con supervisión humana.

### CJV.02 — Sistema SaaS de gestión y operación (6,80 — Bueno)
- **Aspectos peor valorados:** Cobertura incompleta de las especificaciones del PPT 5.1 y 4.3.2: no menciona registro de usuarios automático/moderado ni derecho de supresión, gestor documental propio, notificaciones y alertas configurables, configuración de procesos por el usuario sin desarrollos (solo lo afirma para arrendamientos), vistas/GIS optimizado por rol, 100 % castellano, elementos ilimitados, ni diseño adaptativo/navegadores. Tampoco acredita 0,5 Gbps/≤15 ms, ausencia de límites de tráfico, autoescalado, monitorización 24x7 con informes, copias de máquinas ni despliegue adicional/backup en infraestructura de SANDETEL. Los módulos económico-legales (contratos, costes, ingresos) se reducen al conector NAV. Los «3 estrellas» se afirman sin concretar formato/URI.
- **Aspectos mejor valorados:** Herramienta existente y consolidada (en producción desde 2021, >40.000 activos), app nativa iOS/Android con modo sin conexión, SSO OpenID Connect, 21 dominios (uno por proyecto CITI) y roles para los 9 perfiles, motor GIS sobre PostGIS con réplica bidireccional, conector NAV en producción, integración existente con cerraduras de casetas, exportación en todos los formatos exigidos, RPO 15 min/RTO 45 min/SLA 99,5 %, plan de arranque semanal con pilotos concretos (Pozoblanco P07, Huéscar P20) y cierre con trasvase. Reconoce honestamente un límite (arrendamientos municipales) y su solución sin desarrollo.

### CJV.03 — Metodología para la ejecución del servicio de consultoría técnica (6,00 — Bueno)
- **Aspectos peor valorados:** La metodología general es muy escueta (cinco pasos enunciados en tres líneas) y no atiende al conjunto de tareas del PPT: estudios estadísticos, diseño e implementación de cuadros de mando e indicadores, apoyo a técnicos de campo, estudios de mercado y valoraciones técnicas de ofertas. En el caso práctico los criterios de la matriz no se desglosan en parámetros técnicos (resolución, sensor/WDR, alcance IR, códec, IP/IK, ciberseguridad y certificaciones) y la «estructura de los principales entregables» que pide el pliego se limita a una enumeración de contenidos, sin índice ilustrativo real.
- **Aspectos mejor valorados:** El caso práctico parte de la decisión a tomar por SANDETEL (especificación en próximos pliegos), identifica necesidades por entrevista (SANDETEL y dos policías locales), estudio de mercado con seis fabricantes y precios de licitaciones de 24 meses, matriz multicriterio ponderada (40/30/20/10) con análisis de sensibilidad, prueba de campo opcional y entregables útiles (informe de 15 páginas, hoja editable, cláusulas de pliego listas para usar, presentación de 10 diapositivas).

### CJV.04 — Metodología para la ejecución del servicio de PRL (7,50 — Bueno)
- **Aspectos peor valorados:** No cubre expresamente varias tareas del PPT: análisis de proyectos en materia PRL, elaboración de estudios y planes de prevención, actas de reuniones PRL, seguimiento periódico de medidas y mantenimiento de la base de datos de personal autorizado (solo implícita en PrevenLink). No explica cómo se coordinará con las más de 300 entidades locales ni la relación con el SPA de SANDETEL. No acredita la formación ≥100 h de la técnica PRL.
- **Aspectos mejor valorados:** Cumple el aspecto especialmente premiado: SPA acreditado (Asesora Bética SPA) durante todo el contrato, con técnico superior en las tres especialidades, respuesta en 48 h, revisión trimestral y compromiso firmado anexo. Opera (no sustituye) el Plan interno validado el 11/07/2025; revisión del PSS antes de cada obra en 5 días; regla de acceso explícita (certificado PRL, RLC/RNT del mes, aptitud médica, aceptación PSS); visitas mensuales por obra y ante cada nuevo subcontratista; coordinador CSS (>200 h) activable en 5 días.

### CJV.05 — Gestión y seguimiento general de las órdenes de trabajo (7,20 — Bueno)
- **Aspectos peor valorados:** No trata la priorización ni las órdenes urgentes, ni la modificación/cancelación de órdenes en curso; no enlaza el ciclo con la estimación mensual que comunica SANDETEL ni con la certificación de dedicación del informe mensual. Los plazos «análisis en 48 horas» y «propuesta en 48 horas hábiles» se solapan sin aclarar su relación. No hay SLA por fase más allá de la propuesta.
- **Aspectos mejor valorados:** Particulariza una metodología contrastada (ITIL v4, gestión de peticiones) al ciclo específico de inspección con fases completas hasta cierre y facturación; propuesta por perfil con desplazamiento separado para controlar el límite del 50 %; agrupación geográfica con ejemplo concreto (Bailén, La Carolina, Mengíbar) y simulación cuantificada (38 % → 22 %); respeto de Redmine con espejo en TerraNodo; código «REWORK» para horas no facturables; bolsa de refuerzo activada al 110 % de carga prevista.

### CJV.06 — Sistema SaaS para CAE (6,80 — Bueno)
- **Aspectos peor valorados:** No acredita madurez del producto (antigüedad, implantaciones, referencias), ni la gestión de usuarios análoga al 5.1 (SSO, registro, supresión), ni el acceso web sin instalación ni la escalabilidad. No describe el flujo de validación documental (quién valida, plazos, rechazo) ni la configuración específica para los proyectos CITI y el Plan interno de SANDETEL.
- **Aspectos mejor valorados:** Cubre los mínimos del PPT 5.3 con datos concretos: multientidad multiinquilino para >300 EE.LL., gestión documental con caducidades, semáforo de acceso por trabajador, alertas a 30/15/5 días, panel por contratista con exportación a Excel/PDF, AES-256, MFA obligatorio, RGPD con DPA, SLA 99,9 % mensual, copias diarias con retención de 35 días (supera los 30). Valor añadido real: bloqueo de órdenes de campo en TerraNodo si el trabajador no está validado.

### CJV.07 — Calidad (7,50 — Bueno)
- **Aspectos peor valorados:** La lista de control C3 de «15 puntos» no se detalla; no se describe el tratamiento de no conformidades (análisis de causa, acción correctiva, cierre). Los controles están pensados sobre todo para la inspección de campo; no se concretan controles específicos para entregables de consultoría (estudios, cuadros de mando) ni de PRL. La frase final («la calidad es un aspecto fundamental») es vacía.
- **Aspectos mejor valorados:** Concreta cuatro controles con responsable y momento (C1 preparación, C2 evidencias con bloqueo automático en la app, C3 revisión cruzada por técnico distinto antes de la validación, C4 firma del JP), alineados con el objetivo del PPT 4.5.5.3 de evitar que SANDETEL detecte fallos; objetivo cuantificado de no conformidades (<3 %); doce indicadores que cubren los cuatro bloques exigidos por 4.5.5.2; ISO 9001 e ISO 27001.

### CJV.08 — Relación con el cliente (8,20 — Destacable)
- **Aspectos peor valorados:** No menciona expresamente la disponibilidad telefónica y por correo del JP exigida por 4.5.5.1; los indicadores se fijan unilateralmente, sin prever su acuerdo con SANDETEL; se afirma «tiempo real» para un cuadro de mando con actualización horaria.
- **Aspectos mejor valorados:** Cuadro de mando dinámico desde la primera semana (aspecto especialmente valorado), actualizado cada hora, con los 12 indicadores, el estado de cada orden y mapa de activos. Modelo claramente proactivo: nota semanal de riesgos a cuatro semanas con ejemplos reales (permisos municipales, accesos, dependencias de contratistas). Tres niveles (operativo semanal con acta en 24 h, mejorando las 48 h del PPT; ejecutivo mensual; comité de incidencias en 4 h hábiles con plan de acción).

### CJV.09 — Concreción (6,50 — Bueno)
- **Aspectos peor valorados:** Abundan fórmulas de relleno y reiteraciones: introducción del apartado 2 («fundamental para el buen desarrollo...»), «Como se ha indicado, estas tres decisiones son la base...», «Todo ello con el objetivo de que la relación sea fluida y eficaz», «servicio muy importante... máxima importancia», y una conclusión final sin contenido. La sintaxis en párrafos-bloque, con subordinadas encadenadas («el cual», «de manera que»), resta capacidad de síntesis.
- **Aspectos mejor valorados:** Bajo la prosa, el contenido es denso en datos prácticos (plazos, umbrales, porcentajes, normas, proyectos identificados por código P07, P15, P20, P25-P30) y la extensión es contenida; prácticamente cada apartado aporta compromisos verificables.

### CJV.10 — Presencia (3,50 — Insuficiente)
- **Aspectos peor valorados:** Presentación descuidada: ausencia generalizada de tildes en títulos y texto («METODOLOGIA», «GESTION», «AUDITORIA», «PRACTICO», «mas», «limite», «ultimo», «esta en producción», «facturaran», «este adaptada»); subapartados numerados dentro del párrafo y no como encabezados; secciones 4 y 5 sin la subdivisión 4.1-4.3 / 5.1-5.3 de la estructura de referencia; sin índice, tablas, esquemas ni diagramas, pese a contenidos que los pedían (indicadores, controles C1-C4, fases del caso práctico, matriz multicriterio). Párrafos de gran longitud que dificultan la lectura.
- **Aspectos mejor valorados:** Sigue en lo esencial el orden de la estructura de referencia del sobre nº 2 y emplea un lenguaje formal y técnico correcto; no incluye información de criterios evaluables mediante fórmulas.

## 4. Valoración global

Lo que más ha pesado es la particularización de la oferta a los 21 proyectos CITI y al servicio real: procedimientos de inspección con normas, tolerancias y criterios de aceptación cuantificados; un caso práctico de auditoría bien resuelto (el criterio de mayor peso, CJV.01); un SaaS de gestión existente con integraciones concretas (PostGIS, NAV, control de accesos); el SPA acreditado con compromiso firmado; y un modelo de relación proactivo con cuadro de mando dinámico. Esto sitúa casi todos los criterios en la franja «bueno». Lo que impide notas destacables en los criterios principales es la cobertura incompleta de las especificaciones de los sistemas SaaS (sobre todo requisitos generales 4.3.2 y varias funcionalidades de 5.1), la pobreza de la metodología general de consultoría y las tareas de PRL no tratadas. La forma penaliza de manera clara: prosa en bloques con fórmulas vacías y una presentación descuidada (sin tildes, sin tablas ni gráficos, subapartados sin formato), impropia de una oferta profesional. Resultado: 34,32 puntos sobre 49, por encima del umbral de 24,5.
