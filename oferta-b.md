<!-- OFERTA B -->
# Oferta técnica — Sobre nº 2
## EXPT25-00115 · Servicios de apoyo para el control y seguimiento de proyectos Smart Cities
### Licitador: Vértice Andaluz de Ingeniería y Control, S.L. (VAIC)


---

## 1. Resumen ejecutivo

Proponemos un servicio diseñado para los 21 proyectos CITI, no para «proyectos Smart Cities» en abstracto. Tres decisiones lo vertebran:

1. **Inspeccionar por vertical, no por proyecto.** Agrupamos los 21 proyectos en cinco familias técnicas (videovigilancia y movilidad; agua y riego; energía y alumbrado; plataformas horizontales y GIS; recarga de vehículos) y para cada una aplicamos un protocolo de pruebas propio. Así, el técnico que inspecciona la sensorización del abastecimiento de Almería (P15) y la telegestión de riego de la Loma (P25) usa la misma lista de comprobación calibrada para redes de sensores de agua.
2. **Una sola fuente de verdad de los activos.** Nuestra plataforma ActivaRed (en producción desde 2021 en tres operadores de infraestructura) registra cada uno de los ~15.000 elementos con su geometría en PostGIS, su estado de verificación y sus evidencias, y se sincroniza con la base de datos interna de SANDETEL.
3. **Calidad antes de la validación.** Ningún entregable llega a SANDETEL sin una revisión cruzada por una persona distinta de su autor, con lista de control firmada. Es la forma de evitar que SANDETEL descubra los fallos.

## 2. Metodología de gestión general

### 2.1 Modelo de relación con el cliente
| Nivel | Participantes | Frecuencia | Producto |
|---|---|---|---|
| Operativo | Jefe de proyecto + técnicos / responsable técnico SANDETEL | Semanal (lunes, 30 min, videoconferencia) | Acta en 24 h y lista de órdenes de la semana |
| Ejecutivo | Jefe de proyecto + director de cuenta / responsable del contrato | Mensual | Informe mensual y revisión de indicadores |
| Excepcional | Comité de incidencias (JP + técnico implicado + SANDETEL) | En 4 h hábiles desde la alerta | Plan de acción con responsable y fecha |

**Cuadro de mando vivo.** SANDETEL dispondrá desde la primera semana de un cuadro de mando en ActivaRed, actualizado cada hora mediante un proceso ETL (extracción nocturna completa y cargas incrementales horarias desde la base operativa, con validación de integridad por recuento y suma de control). Muestra en tiempo real los 12 indicadores del apartado 2.4, el estado de cada orden de trabajo y el mapa de activos inspeccionados. SANDETEL no tiene que esperar al informe mensual para saber cómo va el servicio.

**Proactividad.** Cada lunes el jefe de proyecto envía una nota de riesgos (máximo una página) con los tres asuntos que pueden retrasar trabajos en las cuatro semanas siguientes: permisos municipales pendientes, accesos a cubiertas, dependencias de contratistas llave en mano.

### 2.2 Gestión y seguimiento de las órdenes de trabajo
Adaptamos el ciclo de ITIL v4 (gestión de peticiones de servicio) al ciclo específico de una inspección:

**Recepción → Análisis (48 h) → Propuesta de horas por perfil → Aceptación SANDETEL → Planificación de rutas → Ejecución → Revisión cruzada → Puesta a validación → Cierre y facturación.**

- **Propuesta de horas en 48 h hábiles**, desglosada por perfil y con el tiempo de desplazamiento estimado por separado, para controlar el límite del 50 % del PPT.
- **Agrupación geográfica de órdenes.** Si llegan órdenes en Jaén para Bailén (P26), La Carolina (P27) y Mengíbar (P30), las agrupamos en una sola ruta. En nuestra simulación con las ubicaciones del Anexo I, el desplazamiento medio baja del 38 % al 22 % del tiempo de cada orden.
- **Estados visibles para SANDETEL** en Redmine (respetamos su herramienta por defecto) y espejo en ActivaRed para las órdenes de campo, con trazabilidad completa.
- **Horas de corrección no facturadas.** Se registran aparte con el código «REWORK» para que SANDETEL las vea y no se certifiquen.

### 2.3 Sistemas de apoyo
Usaremos Redmine y Nextcloud de SANDETEL como sistemas generales. ActivaRed (apartado 3.6) y CoordinaPRL (apartado 5.3) se integran con ellos: cada orden de Redmine tiene su ficha en ActivaRed, y los documentos finales se depositan automáticamente en la carpeta Nextcloud del proyecto.

### 2.4 Modelo de gestión de la calidad
Sistema certificado ISO 9001:2015 e ISO 27001:2022. Lo aplicamos al contrato con cuatro controles concretos:

| Control | Qué se revisa | Quién | Cuándo |
|---|---|---|---|
| C1 Preparación | Que la orden tenga protocolo, equipo calibrado y permisos de acceso | Técnico | Antes de salir a campo |
| C2 Evidencias | Fotografía georreferenciada de cada elemento, medida registrada y certificado de calibración vigente adjunto | App móvil (bloqueo automático si falta) | Durante la inspección |
| C3 Revisión cruzada | Lista de control de 15 puntos del entregable | Técnico distinto del autor | Antes de la puesta a validación |
| C4 Conformidad | Revisión final y firma | Jefe de proyecto | Antes del envío |

**Doce indicadores** (en el cuadro de mando): órdenes en plazo; horas estimadas frente a reales; tiempo de desplazamiento por orden; elementos inspeccionados al mes; no conformidades emitidas por SANDETEL (objetivo: < 3 % de entregables); horas de REWORK; rotación del equipo; formación del equipo; ejecución del presupuesto; facturación; incidencias PRL; documentación CAE vencida.

**Gestión de la capacidad del equipo.** Con cuatro semanas de previsión de órdenes, el jefe de proyecto activa una bolsa de dos técnicos de campo de refuerzo, ya formados en el contrato, cuando la carga prevista supera el 110 % de la dedicación de referencia.

## 3. Servicio de auditoría e inspecciones

### 3.1 Descripción general
Distinguimos tres tipos de orden: auditoría documental, inspección de instalación (¿está donde debe y como debe?) e inspección de funcionamiento (¿hace lo que debe?). Cada tipo tiene su procedimiento de referencia y su plantilla de informe.

### 3.2 Metodología de ejecución

**Aspectos generales.** Basamos los procedimientos en la UNE-EN ISO/IEC 17020 (organismos de inspección) para la independencia y la trazabilidad, en la UNE 178104 (plataformas de ciudad inteligente) para las plataformas horizontales y en las normas técnicas de cada vertical.

**Procedimiento de auditoría documental (PR-AUD-01).** Contraste en tres columnas: lo comprometido en el contrato llave en mano, lo declarado por el contratista en el as-built y lo registrado en el inventario. Toda discrepancia genera una incidencia clasificada (crítica, mayor o menor) con propuesta de acción.

**Inspección de instalación (PR-INS-02).** Comprobación por muestreo estadístico (ISO 2859-1, nivel de inspección II) cuando hay más de 50 elementos homogéneos, y al 100 % en elementos críticos (cabeceras, nodos de red, armarios). Se verifica la ubicación (±2 m frente a la geometría declarada), la fijación, el etiquetado, las protecciones eléctricas y la canalización.

**Inspección de funcionamiento (PR-FUN-03).** Pruebas por vertical:
- Videovigilancia y movilidad: resolución efectiva, latencia extremo a extremo, grabación y retención, visión nocturna.
- Redes IoT: cobertura LoRaWAN/NB-IoT, tasa de entrega de paquetes en 72 h, batería.
- Fibra: reflectometría OTDR y pérdidas por tramo.
- Wi-Fi: mapa de cobertura y caudal.
- Plataformas: llegada de datos de extremo a extremo, desde el sensor hasta el cuadro de mando municipal.

### 3.3 Equipamiento
Por cada técnico: reflectómetro OTDR, medidor de potencia óptica, analizador de espectro portátil, analizador Wi-Fi, telémetro láser, cámara con GPS y escalera homologada. Todo con certificado de calibración vigente, que se adjunta automáticamente a cada informe.

### 3.4 Herramientas avanzadas
- **Dron** con operador habilitado (categoría específica) para inspeccionar báculos y cubiertas sin trabajos en altura.
- **Visión artificial** para comprobar en las fotografías de campo el etiquetado y la posición de las cámaras frente al proyecto: marca discrepancias para revisión humana; nunca decide por sí sola.

### 3.5 PRL en campo
Evaluación de riesgos específica por tipo de orden: altura, riesgo eléctrico, trabajo en vía pública, trabajador solo. Con trabajos en altura de más de 2 m, el técnico va siempre acompañado. Aviso de llegada y salida en la app con alarma automática si no se cierra la visita.

### 3.6 Sistema SaaS de gestión y operación: ActivaRed

| Requisito del PPT 5.1 | Cómo lo cumple ActivaRed |
|---|---|
| Web + app iOS/Android | App nativa con funcionamiento sin conexión y sincronización posterior |
| Ciclo de vida completo | Módulos de planificación, adquisición, instalación, operación y mantenimiento, facturación y desinstalación |
| Herramienta existente y consolidada | En producción desde 2021 en tres operadores (más de 40.000 activos) |
| Autenticación unificada, roles, dominios por proyecto | SSO con OpenID Connect; 21 dominios (uno por proyecto CITI); roles preconfigurados para los 9 perfiles del PPT |
| GIS sincronizable con PostgreSQL/PostGIS | Motor GIS propio sobre PostGIS; réplica lógica bidireccional con la base de SANDETEL |
| Gestión económico-legal + Microsoft Dynamics NAV | Conector NAV en producción (facturas, centros de coste) |
| Informes dinámicos | Generador de informes con el ETL descrito en 2.1 |
| Interfaz con control remoto de accesos | Integración ya desarrollada con cerraduras electrónicas de casetas |
| Datos abiertos 3 estrellas | Exportación CSV, xls, ods, kml, geojson y shapefile; publicación en formato abierto no propietario |
| Migración de sistemas heredados | Asistente de importación con mapeo de campos |
| SaaS 24x7, ≥99 %, RPO/RTO ≤1 h | Alojamiento en dos zonas de disponibilidad en la UE; RPO 15 min y RTO 45 min; SLA del 99,5 % |

**Plan de puesta en marcha (un mes):** semana 1, mapa de procesos con SANDETEL y pruebas de vulnerabilidades; semanas 2-3, configuración de los 21 dominios y carga inicial de los inventarios as-built; semana 4, formación de los usuarios de SANDETEL y de las entidades locales piloto (Pozoblanco P07 y Huéscar P20). Cierre: exportación íntegra y acta de trasvase de conocimiento en el último mes.

**Límite conocido y cómo lo cubrimos.** La gestión de arrendamientos de ActivaRed está pensada para emplazamientos de operador. Para los arrendamientos municipales configuraremos el catálogo de servicios en el mes de inicio, sin desarrollo nuevo.

### 3.7 Servicio de desplazamiento
Vehículo híbrido enchufable puesto a disposición de SANDETEL en los términos del PPT 5.2.1 (sustitución en 24 h en caso de avería; tarjeta de recarga exclusiva).

### 3.8 Caso práctico: auditoría de un sistema de control de tráfico con videocámaras y red mixta

**Supuesto.** 24 cámaras en ocho intersecciones; red troncal de fibra, último tramo Wi-Fi punto a punto en cuatro intersecciones y 4G de respaldo; centro de control en el ayuntamiento.

**Fase 0. Preparación (2 días).** Lectura del contrato llave en mano, del proyecto y del as-built. Matriz de requisitos con 46 requisitos verificables, cada uno con su método de prueba. Coordinación con el contratista y la policía local para cortar carriles si hace falta.

**Fase 1. Auditoría documental (1 día).** Contraste en tres columnas (PR-AUD-01). Ejemplo de hallazgo típico: el proyecto prevé cámaras con WDR de 120 dB y el as-built declara un modelo de 100 dB. Es una incidencia mayor.

**Fase 2. Inspección de instalación (3 días).** 100 % de los armarios y de las cámaras (son elementos críticos). Ubicación y orientación respecto del plano de campos de visión, fijación a báculo, toma de tierra, etiquetado y estanqueidad de los conectores. Dron para las cámaras de más de 6 m.

**Fase 3. Pruebas de funcionamiento (3 días).**
| Subsistema | Prueba | Criterio de aceptación |
|---|---|---|
| Fibra | OTDR en todos los tramos | Pérdida ≤ presupuesto de enlace del proyecto |
| Wi-Fi PtP | Caudal sostenido 24 h y alineación | ≥ 1,5 × caudal de las cámaras del enlace |
| 4G respaldo | Corte forzado de la fibra | Conmutación < 60 s sin pérdida de grabación > 60 s |
| Cámaras | Resolución efectiva (carta ISO 12233), noche, matrículas | Según pliego del proyecto |
| Centro de control | Latencia extremo a extremo y retención | Latencia < 500 ms; retención conforme a la normativa de protección de datos |

**Fase 4. Informe (2 días).** Informe de auditoría con resumen ejecutivo, matriz de 46 requisitos (cumple, no cumple o no verificable), incidencias clasificadas con evidencia fotográfica georreferenciada, propuesta de acciones correctoras al contratista y dictamen sobre la recepción. Revisión cruzada C3 antes de entregarlo.

**Total:** 11 días-persona de técnico de campo y 2 de jefe de proyecto.

## 4. Servicio de consultoría

### 4.1-4.2 Descripción y metodología
Método en cinco pasos: pregunta (qué decisión debe tomar SANDETEL), fuentes, análisis, síntesis y recomendación. Cada estudio declara sus fuentes y su fecha de corte. Los cuadros de mando se construyen sobre el mismo ETL que alimenta el cuadro del servicio.

### 4.3 Caso práctico: estudio comparativo de cámaras de control de tráfico
**Pregunta:** ¿qué cámara conviene especificar en los próximos pliegos de movilidad de SANDETEL?

1. **Necesidades** (entrevista a SANDETEL y a dos policías locales): lectura de matrículas, conteo, visión nocturna, integración con la plataforma horizontal.
2. **Mercado:** catálogos de seis fabricantes, ficha técnica normalizada y precios de referencia de licitaciones públicas de los últimos 24 meses.
3. **Análisis:** matriz multicriterio (prestaciones 40 %, coste total en cinco años 30 %, integración ONVIF y API 20 %, ciberseguridad 10 %), con análisis de sensibilidad de los pesos.
4. **Prueba de campo opcional** de los dos finalistas en una intersección piloto.

**Entregables:** (a) informe de 15 páginas (resumen de una página, metodología, matriz, sensibilidad, recomendación); (b) hoja de cálculo con la matriz editable; (c) cláusulas técnicas de pliego listas para usar; (d) presentación de 10 diapositivas para la dirección.

## 5. Servicio de prevención de riesgos laborales

### 5.1-5.2 Descripción y metodología
- **Base:** el Plan interno de Gestión General de Riesgos Laborales de SANDETEL (validado el 11/07/2025). No lo sustituimos: lo operamos.
- **Revisión de proyectos.** Antes del inicio de cada obra, la técnica PRL revisa el Plan de Seguridad y Salud del contratista frente al estudio del proyecto, con un informe de observaciones en cinco días.
- **Acreditación de personal.** Nadie entra en un emplazamiento sin estar validado en CoordinaPRL: certificado PRL, RLC/RNT del mes, aptitud médica y aceptación del PSS.
- **Visitas.** Al menos una visita PRL por obra activa al mes, y además cada vez que entra un subcontratista nuevo.
- **Servicio de Prevención Ajeno.** Contamos con Prevenia Sur SPA, acreditado por la autoridad laboral de Andalucía, durante todo el contrato. Pone a disposición del equipo un técnico superior (tres especialidades) para consultas en 48 h y revisa trimestralmente nuestras actuaciones. Su compromiso firmado figura en el anexo.
- **Coordinación de seguridad y salud** puntual mediante un coordinador con más de 200 h de formación PRL, activable en 5 días.

### 5.3 Sistema SaaS de CAE: CoordinaPRL
| Requisito PPT 5.3 | CoordinaPRL |
|---|---|
| Multientidad (más de 300 EE. LL.) | Modelo multiinquilino; cada entidad gestiona sus centros |
| Gestión documental | Evaluaciones de riesgos, formación, EPI, aptitudes, con caducidades |
| Control de accesos | Semáforo de acceso por trabajador; integración con ActivaRed para bloquear órdenes de campo si un trabajador no está validado |
| Alertas | Vencimientos a 30, 15 y 5 días; incidencias en tiempo real |
| Panel e informes | Indicadores de cumplimiento por contratista; exportación a Excel y PDF |
| Seguridad | Cifrado AES-256, MFA obligatorio, RGPD (DPA firmado) |
| SLA | 99,9 % mensual |
| Copias | Diarias, retención de 35 días |
