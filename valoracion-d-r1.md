# Valoración de la oferta técnica (sobre nº 2): Oferta D
Expediente EXPT25-00115 (SANDETEL): «Servicios de apoyo para el control y seguimiento de proyectos Smart Cities»
Licitador: Guadalquivir Control Técnico, S.L. (GCT)

## 1. Tabla de puntuaciones

| Criterio | Nota (0-10) | Calificación | Puntuación absoluta |
|---|---|---|---|
| CJV.01 Metodología auditoría e inspecciones (máx. 12,25) | 7,75 | Bueno | 9,49 |
| CJV.02 Sistema SaaS de gestión y operación (máx. 9,80) | 7,00 | Bueno | 6,86 |
| CJV.03 Metodología consultoría técnica (máx. 4,90) | 6,50 | Bueno | 3,19 |
| CJV.04 Metodología PRL (máx. 4,90) | 7,50 | Bueno | 3,68 |
| CJV.05 Gestión y seguimiento de órdenes de trabajo (máx. 4,90) | 8,00 | Destacable | 3,92 |
| CJV.06 Sistema SaaS para CAE (máx. 2,94) | 7,50 | Bueno | 2,21 |
| CJV.07 Calidad (máx. 2,94) | 7,50 | Bueno | 2,21 |
| CJV.08 Relación con el cliente (máx. 2,45) | 8,50 | Destacable | 2,08 |
| CJV.09 Concreción (máx. 2,45) | 7,75 | Bueno | 1,90 |
| CJV.10 Presencia (máx. 1,47) | 4,50 | Insuficiente | 0,66 |

## 2. Total

**Total: 36,20 puntos sobre 49.** Supera el umbral mínimo de 24,5 puntos (50 %), por lo que la oferta continúa en el procedimiento.

## 3. Motivación por criterio

### CJV.01: Metodología para la ejecución del servicio de auditoría e inspecciones (7,75, Bueno)
**Aspectos peor valorados.**
- La oferta anuncia una agrupación de los 21 proyectos en cinco familias técnicas (apdo. 1), pero no incluye la tabla que asigne cada proyecto del Anexo I a su familia y a su protocolo. Solo pone ejemplos (P15, P25).
- No desarrolla varias tareas del PPT: el diseño, registro y mantenimiento del inventario de activos (lo delega en TerraNodo), la coordinación con entidades locales y contratistas (apenas una mención en el caso práctico) y las funciones puntuales de dirección de obra.
- En el caso práctico (3.8) se citan 46 requisitos verificables, pero no se listan ni se tipifican. Algunos criterios de aceptación quedan abiertos: la retención «conforme a la normativa de protección de datos» y las matrículas «según el pliego del proyecto».

**Aspectos mejor valorados.**
- Los procedimientos son propios, están codificados y responden a la estructura del pliego (3.2). PR-AUD-01 hace un contraste en tres columnas (contrato, as-built e inventario) con clasificación crítica, mayor o menor. PR-INS-02 aplica muestreo según ISO 2859-1, nivel II, inspección al 100 % de los elementos críticos y una tolerancia de ±2 m. PR-FUN-03 fija pruebas por vertical (OTDR, LoRaWAN/NB-IoT con PDR a 72 h, latencia extremo a extremo).
- El caso práctico está muy particularizado: 24 cámaras y 8 intersecciones, red mixta de fibra, Wi-Fi PtP y 4G, fases con duración, criterios cuantitativos (caudal ≥1,5 veces, conmutación en menos de 60 s, latencia menor de 500 ms, carta ISO 12233), un hallazgo tipo (WDR de 120 frente a 100 dB) y un esfuerzo estimado de 11 días-persona más 2 días del jefe de proyecto.
- Cuenta con equipamiento calibrado (3.3), un dron con operador habilitado y visión artificial con supervisión humana (3.4), y PRL de campo con alarma de trabajador solo (3.5).

### CJV.02: Sistema SaaS de gestión y operación (7,00, Bueno)
**Aspectos peor valorados.**
- Varios requisitos del PPT 5.1 y 4.3.2 no se mencionan:
  - el registro de usuarios automático o moderado y el derecho de supresión;
  - los procesos configurables sin desarrollos, con carácter general;
  - el uso al 100 % en castellano;
  - el gestor documental propio;
  - las notificaciones y alertas configurables;
  - los elementos ilimitados;
  - el ancho de banda y la latencia, el autoescalado, la monitorización 24x7 con informes y las copias de máquinas;
  - el diseño adaptativo y los navegadores;
  - el despliegue de respaldo en la infraestructura de SANDETEL.
- La descripción afirma el cumplimiento («cumple los requisitos») sin evidencias: no hay capturas, flujos ni referencias verificables de los tres operadores.
- El propio licitador reconoce una limitación funcional en la gestión de arrendamientos municipales y la resuelve por configuración.

**Aspectos mejor valorados.**
- Responde de forma concreta a los requisitos clave:
  - app nativa para iOS y Android con modo sin conexión;
  - ciclo de vida completo;
  - herramienta consolidada, en producción desde 2021 con más de 40.000 activos;
  - SSO con OpenID Connect, 21 dominios (uno por proyecto CITI) y 9 roles;
  - GIS sobre PostGIS con réplica bidireccional;
  - conector con Microsoft Dynamics NAV en producción;
  - integración ya desarrollada con cerraduras electrónicas;
  - exportación a CSV, xls, ods, kml, geojson y shapefile;
  - RPO de 15 minutos, RTO de 45 minutos y SLA del 99,5 %.
- El plan de puesta en marcha de un mes se ajusta a la fase de inicio del PPT, con entidades piloto identificadas (P07 y P20) y cierre con trasvase de conocimiento.

### CJV.03: Metodología para la ejecución del servicio de consultoría técnica (6,50, Bueno)
**Aspectos peor valorados.**
- La metodología general es muy escueta: cinco pasos enunciados en tres líneas. No trata los estudios estadísticos, el diseño e implementación de cuadros de mando más allá de reutilizar el ETL, el apoyo a los técnicos de campo ni la elaboración de ofertas y valoraciones técnicas.
- El pliego pide aportar «a modo ilustrativo la estructura de los principales entregables». La oferta solo enumera los entregables y los apartados del informe. No incluye índices desarrollados, un modelo de ficha técnica normalizada ni un ejemplo de matriz.

**Aspectos mejor valorados.**
- El caso práctico está bien enfocado a la decisión de SANDETEL (especificar la cámara en futuros pliegos). Recoge necesidades mediante entrevistas, analiza el mercado con seis fabricantes y precios de licitaciones de los últimos 24 meses, y aplica una matriz multicriterio con pesos explícitos (40/30/20/10) y análisis de sensibilidad.
- Prevé una prueba de campo opcional y entregables útiles: cláusulas de pliego listas para usar, hoja de cálculo editable y presentación para la dirección. Cada estudio declara sus fuentes y su fecha de corte.

### CJV.04: Metodología para la ejecución del servicio de PRL (7,50, Bueno)
**Aspectos peor valorados.**
- No desarrolla varias tareas del PPT: el análisis de proyectos en materia de PRL, los estudios y planes de prevención, las actas de reuniones PRL, el seguimiento periódico de medidas, el mantenimiento de la base de datos de personal autorizado (solo implícito en PrevenLink) y el contacto permanente con el SPA de SANDETEL.
- No se acredita la formación PRL (100 h o más) de la técnica asignada al servicio.

**Aspectos mejor valorados.**
- Opera el Plan interno de SANDETEL de 11/07/2025 en lugar de sustituirlo. Fija plazos concretos: revisión del PSS frente al estudio del proyecto en cinco días, al menos una visita mensual por obra activa y otra visita siempre que entre un subcontratista nuevo. Exige como requisitos de acceso el certificado PRL, el RLC/RNT del mes, la aptitud médica y la aceptación del PSS.
- Pone a disposición un SPA acreditado por la autoridad laboral andaluza durante todo el contrato, con compromiso firmado en el anexo. Ofrece un técnico superior con las tres especialidades, respuesta en 48 h y revisión trimestral. Es el aspecto que el pliego premia especialmente.
- Prevé un coordinador de seguridad y salud con más de 200 h de formación, activable en 5 días.

### CJV.05: Gestión y seguimiento de las órdenes de trabajo (8,00, Destacable)
**Aspectos peor valorados.**
- No explica cómo se incorpora la estimación mensual de SANDETEL ni cómo se priorizan las urgencias.
- No vincula el ciclo con el Plan de Trabajo General ni con la certificación de dedicación del informe mensual.
- Parte de la gestión de capacidad (la bolsa de refuerzo) aparece en el apartado de calidad, lo que dispersa el contenido.

**Aspectos mejor valorados.**
- Adapta una metodología contrastada (ITIL v4, gestión de peticiones) al ciclo de vida de una inspección, con fases completas hasta el cierre y la facturación.
- Separa el tiempo de desplazamiento para controlar el límite del 50 %. Agrupa geográficamente las rutas con un ejemplo real (P26, P27 y P30) y una simulación cuantificada (del 38 % al 22 %).
- Respeta Redmine con un espejo en TerraNodo y registra aparte las horas de corrección con el código «REWORK», visibles y no certificables, en línea con el PPT 4.5.

### CJV.06: Sistema SaaS para CAE (7,50, Bueno)
**Aspectos peor valorados.**
- No menciona expresamente la gestión de usuarios análoga a la del 5.1, el acceso web sin instalación ni la escalabilidad.
- No aporta datos de madurez de PrevenLink (desde cuándo está en producción, ni clientes de referencia).
- No describe un flujo CAE vinculado al art. 24 de la Ley 31/1995 y al RD 171/2004: la descripción es una relación de funciones.

**Aspectos mejor valorados.**
- Cubre los mínimos del PPT 5.3:
  - modelo multiinquilino para más de 300 entidades locales;
  - documentación con caducidades;
  - semáforo de acceso por trabajador;
  - alertas a 30, 15 y 5 días;
  - panel por contratista con exportación a Excel y PDF;
  - cifrado AES-256, MFA obligatorio y RGPD con DPA;
  - SLA del 99,9 % mensual;
  - copias diarias con retención de 35 días, por encima del mínimo de 30.
- Se integra con TerraNodo y bloquea las órdenes de campo de trabajadores no validados. Así queda unida a la metodología del servicio.

### CJV.07: Calidad (7,50, Bueno)
**Aspectos peor valorados.**
- La lista de control de 15 puntos del control C3 no se detalla.
- No hay controles específicos para los entregables de consultoría ni de PRL, aunque el PPT pide controles «en todos los servicios».
- No se describe el tratamiento de las no conformidades detectadas: análisis de causa y acción correctiva.

**Aspectos mejor valorados.**
- Cuatro controles concretos (C1 a C4) con responsable y momento definidos. C2 bloquea la app si falta la fotografía georreferenciada, la medida o el certificado de calibración. La revisión cruzada la hace una persona distinta del autor antes de la puesta a validación, que es justo lo que pide el criterio para evitar que SANDETEL detecte fallos.
- Hay certificación ISO 9001 e ISO 27001, un objetivo cuantificado de no conformidades por debajo del 3 % y un indicador de horas de REWORK.

### CJV.08: Relación con el cliente (8,50, Destacable)
**Aspectos peor valorados.**
- No se concreta la disponibilidad telefónica y por correo del Jefe de proyecto que exige el PPT 4.5.5.1.
- Hay una inconsistencia menor: se dice que el cuadro muestra los indicadores «en tiempo real», pero se actualiza cada hora.

**Aspectos mejor valorados.**
- Tres niveles: semanal, mensual y un comité de incidencias en 4 h hábiles con plan de acción. El acta se entrega en 24 h, mejorando el plazo de dos días hábiles.
- Desde la primera semana hay un cuadro de mando dinámico en TerraNodo con ETL horario y validación de integridad. Muestra 12 indicadores, el estado de las órdenes y un mapa de activos. Es el aspecto que el criterio valora especialmente.
- La nota semanal de riesgos a cuatro semanas, con ejemplos pertinentes (permisos municipales, dependencias de los contratistas llave en mano), demuestra un modelo proactivo y no solo reactivo.

### CJV.09: Concreción (7,75, Bueno)
**Aspectos peor valorados.**
- Hay frases de relleno sin contenido práctico: «la cual es fundamental para el buen desarrollo del contrato», «Como se puede observar, la calidad es un aspecto fundamental», «le da la máxima importancia» y la conclusión final.
- Los párrafos muy largos y la mezcla de contenidos (capacidad del equipo dentro de calidad) dificultan localizar la información.

**Aspectos mejor valorados.**
- Su capacidad de síntesis es alta: casi cada frase aporta un dato verificable (plazos, porcentajes, normas, umbrales, días-persona).
- No reitera contenidos y remite entre apartados (ETL, controles C3, TerraNodo) en lugar de repetirlos.

### CJV.10: Presencia (4,50, Insuficiente)
**Aspectos peor valorados.**
- El documento es un texto corrido, sin tablas, esquemas, diagramas de flujo, cronogramas ni figuras. Nada de eso aparece ni siquiera donde sería natural, como el ciclo de las órdenes, la matriz del caso práctico, los indicadores o la correspondencia con los requisitos del 5.1. Los subapartados van dentro del párrafo, sin encabezados.
- Hay descuidos ortográficos reiterados: faltan tildes («TECNICA», «METODOLOGIA», «AUDITORIA», «este adaptada», «mas», «critica», «ultimo», «facturaran», «registraran»). También abusa de muletillas («En cuanto a…», «consiste en…»).
- El apartado 3.2 no se subdivide según la estructura de referencia.

**Aspectos mejor valorados.**
- Sigue el orden general de la estructura de referencia del pliego (apartados 1 a 5 con sus subapartados numerados).
- El registro es formal y técnico, adecuado a una oferta profesional.

## 4. Valoración global

Lo que más ha pesado es el alto grado de particularización de la oferta al objeto del contrato. La oferta trabaja sobre los 21 proyectos CITI concretos, con procedimientos codificados, criterios de aceptación cuantitativos y un caso práctico de auditoría resuelto con fases, pruebas, umbrales y esfuerzo estimado. Esto sostiene la nota en el criterio de mayor peso (CJV.01) y en los de gestión de órdenes y relación con el cliente, donde aporta mecanismos concretos: control del 50 % de desplazamiento, código REWORK, cuadro de mando horario y nota de riesgos. Por debajo de la excelencia quedan tres cosas. La primera, las lagunas de cobertura frente a requisitos expresos del PPT en el SaaS de gestión (5.1 y 4.3.2) y en las tareas de PRL y consultoría. La segunda, una metodología de consultoría demasiado sucinta. La tercera, una presentación claramente deficiente para una oferta profesional: texto corrido sin apoyos gráficos y con descuidos ortográficos. La extensión reducida no se ha penalizado en sí misma. Sí se han penalizado los contenidos exigidos que, por esa brevedad, no aparecen.
