# Informe profesional de cambios - Ecosistema CDR Landing

**Fecha de corte:** 2026-12-07 14:00 UTC  
**Ventana analizada:** 2026-11-30 14:02 UTC a 2026-12-07 14:00 UTC  
**Fuente de revision:** historial Git de `origin/main` en las apps conectadas a CDR Landing  
**Repositorio hub:** `CDR_Landing`

## 1. Resumen ejecutivo

Durante la semana analizada, el ecosistema conectado a CDR Landing tuvo actividad en una sola aplicacion formal: **Control de Accesos CDU** (`gym_cdu`). No se detectaron commits nuevos en el hub CDR Landing ni en las demas plataformas integradas por SSO, asignacion manual, URLs configuradas o tablero de superadministracion.

El cambio semanal consolida un ajuste operativo y analitico importante: el total de actividad de Control de Accesos CDU ahora queda alineado con el desglose de **gimnasio, piscina y tenis de mesa**, y ademas se agregan vistas reutilizables para consultar entradas por instalacion.

| Frente | Resultado principal | Impacto operativo |
| --- | --- | --- |
| Analitica de actividad | El total de actividad suma gimnasio, piscina y tenis de mesa en el mismo corte. | Los reportes administrativos quedan mas consistentes entre total general y desglose por servicio. |
| Entradas por instalacion | Se reutiliza una nueva lista de entradas para gimnasio y piscina, con filtros por fecha, nombre y hora. | Los equipos pueden revisar registros diarios por espacio sin duplicar logica de interfaz. |
| Navegacion por sede/espacio | Se agregan rutas y reglas visibles para entradas de piscina y gimnasio segun sede. | La experiencia se adapta mejor a Melendez y San Fernando, evitando accesos no pertinentes. |
| Geocerca de asistencia | La validacion de ubicacion considera espacio y sede al marcar entrada/salida. | Reduce inconsistencias cuando un monitor opera en sedes o espacios distintos. |

## 2. Alcance de apps revisadas

Las plataformas se tomaron desde la configuracion formal de CDR Landing (`lib/platform-access-config.ts` y `lib/superadmin-platforms.ts`). `seguimiento_cont` se reviso como repositorio relacionado disponible en el workspace, pero actualmente no aparece como plataforma formal conectada en CDR Landing.

| App / modulo en CDR Landing | Repositorio revisado | Area | Integracion observada | Commits en la ventana | Estado semanal |
| --- | --- | --- | --- | ---: | --- |
| CDR Landing | `CDR_Landing` | Hub | Login, dashboard, SSO, superadmin y resumen de plataformas | 0 | Sin cambios nuevos |
| Bitacora AC | `BitacoraAC` | Cultura y Deporte | Acceso por SSO / plataforma superadmin | 0 | Sin cambios nuevos |
| Bitacora COM | `bit_com` | Cultura | Acceso por SSO / plataforma superadmin | 0 | Sin cambios nuevos |
| Stock Cultura | `stock_cultura` | Cultura | Acceso por URL configurada y asignacion manual | 0 | Sin cambios nuevos |
| Horarios Cultura | `Horarios_Cultura` | Cultura | Acceso por URL configurada y asignacion manual | 0 | Sin cambios nuevos |
| Asistencias Cultura | `Asistencia_cultura` | Cultura | Acceso por SSO y resumen de asistencias | 0 | Sin cambios nuevos |
| Canal Comunicaciones | `CanalComunicaciones` | Cultura y Deporte | SSO con roles nativos de canal | 0 | Sin cambios nuevos |
| Stock CDU Melendez | `stock-cdu` | Deporte | Acceso por URL configurada y asignacion manual | 0 | Sin cambios nuevos |
| Stock CDU San Fernando | `stock-cdu-sanfer` | Deporte | Acceso por URL configurada y sede | 0 | Sin cambios nuevos |
| Horarios CDU | `Horarios_CDU` | Deporte | Acceso por URL configurada y asignacion manual | 0 | Sin cambios nuevos |
| Control de Accesos CDU | `gym_cdu` | Deporte | SSO, asignacion por sede/espacio y resumen de control | 1 | Con cambios relevantes |
| Asistencias Deporte | `Asistencia_cultura` | Deporte | Acceso por SSO y modulo compartido de asistencias | 0 | Sin cambios nuevos |
| Prestamos Escenarios | `Prestamo_Escenarios` | Deporte | SSO hacia administracion de escenarios | 0 | Sin cambios nuevos |
| Seguimiento de contratos | `seguimiento_cont` | Relacionado | No integrado formalmente en CDR Landing | 0 | Sin cambios nuevos / fuera de integracion formal |

## 3. Cambios detectados en la semana

| Fecha | App | Commit | Tipo | Descripcion | Archivos principales |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Control de Accesos CDU | `20b1b9d` | Feature operacional y analitica | Ajusta el total de actividad para que coincida con gimnasio, piscina y tenis de mesa; agrega vista de entradas de piscina y refactoriza la lista de entradas para reutilizarla por instalacion. | `components/entradas-lista.tsx`, `app/piscina/entradas/page.tsx`, `app/gimnasio/entradas/page.tsx`, `app/estadisticas/page.tsx`, `lib/storage.ts`, `lib/table-tennis-storage.ts`, `lib/pdf-generator.ts`, `lib/cdu-geofence.ts` |

### Volumen tecnico del cambio

| Indicador | Valor |
| --- | ---: |
| Commits detectados | 1 |
| Archivos modificados o creados | 11 |
| Lineas agregadas | 397 |
| Lineas eliminadas | 273 |
| Archivos nuevos | 2 (`components/entradas-lista.tsx`, `app/piscina/entradas/page.tsx`) |

## 4. Detalle funcional de lo cambiado

| Modulo | Que se cambio | Que se anadio | Beneficio para usuarios |
| --- | --- | --- | --- |
| Estadisticas generales | El total deja de representar solo entradas de gimnasio/piscina cuando el filtro es general. | Suma de actividad con tenis de mesa dentro del mismo corte y campos como `totalTenisMesa`, `usuariosConActividad` y usuarios unicos por servicio. | Los administradores ven una cifra total coherente con el desglose real de servicios. |
| Reportes PDF | Los resumenes de PDF ahora distinguen usuarios registrados, usuarios con actividad y total actividad. | Desglose de gimnasio, piscina y tenis de mesa en reportes completos. | Los informes descargados quedan alineados con lo que se ve en pantalla. |
| Lista de entradas | La antigua vista de entradas de gimnasio se reemplaza por un componente comun. | `EntradasLista`, parametrizado por `gimnasio` o `piscina`, con filtros por fecha, nombre y hora. | Menor duplicacion, interfaz mas consistente y mantenimiento mas simple. |
| Piscina | No habia una ruta dedicada para consultar entradas de piscina. | Nueva pagina `app/piscina/entradas/page.tsx` protegida por roles autorizados. | Facilita auditoria diaria de entradas a piscina por sede. |
| Navegacion | El menu ajusta visibilidad de rutas de entradas segun inventario fijo/dinamico y sede activa. | Enlaces a "Entradas gimnasio" y "Entradas piscina", con redirecciones al cambiar sede. | Evita que usuarios terminen en vistas que no corresponden con la operacion de la sede. |
| Geocerca | La validacion de asistencia usaba principalmente el espacio. | `attendanceSiteForEspacio` ahora tambien recibe sede y aplica coordenadas/radios de San Fernando cuando corresponde. | La marcacion de entrada y salida respeta mejor el contexto real del monitor. |
| Modelo de datos | Las estadisticas no exponian todos los campos necesarios para explicar el total. | Campos opcionales para usuarios registrados, dias con actividad, totales y usuarios unicos por servicio. | Mejor base para dashboards, PDFs, Excel y futuras metricas ejecutivas. |

## 5. Cosas nuevas agregadas

| Elemento nuevo | Ubicacion | Proposito | Observacion |
| --- | --- | --- | --- |
| Componente reutilizable `EntradasLista` | `components/entradas-lista.tsx` | Centralizar consulta y filtrado de entradas por instalacion. | Reduce duplicacion entre gimnasio y piscina. |
| Pagina de entradas de piscina | `app/piscina/entradas/page.tsx` | Permitir revision diaria de registros de piscina. | Usa los mismos permisos que la vista de gimnasio. |
| Campo `totalTenisMesa` en estadisticas | `lib/types.ts`, `lib/storage.ts`, `lib/table-tennis-storage.ts` | Integrar actividad de tenis de mesa al total general. | Hace mas claro el alcance del indicador "Total actividad". |
| Usuarios unicos por servicio | `lib/types.ts`, `lib/storage.ts` | Diferenciar personas activas en gimnasio, piscina y tenis de mesa. | Mejora lectura ejecutiva de adopcion por servicio. |
| Geocerca por sede | `lib/cdu-geofence.ts`, `app/asistencia/page.tsx` | Validar ubicacion segun sede y espacio del monitor. | Especialmente relevante para San Fernando. |

## 6. Apps sin cambios en la ventana

| App | Ultimo commit conocido en `origin/main` | Lectura ejecutiva |
| --- | --- | --- |
| CDR Landing | `c86db89` - 2026-09-12 - Renombrar GymControl CDU a Control de Accesos CDU. | Hub estable durante la semana; no hubo cambios en integraciones, SSO ni UI central. |
| Asistencias Cultura / Deporte | `2d0b68e` - 2026-11-05 - Quitar la seccion de entrega en campo y pintar los datos del formato CRD en negro. | Sin actividad nueva; sigue siendo una app clave por doble uso cultura/deporte. |
| Prestamos Escenarios | `0dfc3ce` - 2026-11-05 - Mostrar el formato CRD en cada peticion y dejar los datos legibles. | Sin actividad nueva; mantiene relacion reciente con flujos CRD. |
| Seguimiento de contratos | `6223c6a` - 2026-10-06 - Permitir un contrato nuevo al terminar el anterior y elegir entre varios. | No integrado formalmente a CDR Landing; conviene decidir si debe entrar al catalogo CDR. |
| Canal Comunicaciones | `44df84f` - 2026-06-16 - Restrict managers to submit and my-requests only. | Sin actividad nueva; revisar eventualmente permisos y SSO por roles. |
| Stock CDU / San Fernando / Cultura | Ultimos commits entre 2026-03 y 2026-06 | Sin actividad reciente; recomendable validar compatibilidad con permisos actuales de CDR. |
| Horarios CDU / Cultura | Ultimos commits entre 2026-04 y 2026-06 | Sin actividad reciente; mantener revision preventiva de enlaces y URLs configuradas. |
| Bitacoras AC / COM | Ultimos commits entre 2025-03 y 2026-05 | Sin actividad reciente; revisar deuda tecnica si siguen siendo apps operativas criticas. |

## 7. Evaluacion de impacto

| Criterio | Evaluacion | Justificacion |
| --- | --- | --- |
| Impacto para administradores | Alto en Control de Accesos CDU | Cambia la lectura del total de actividad y mejora la consistencia entre dashboard, desglose y reportes. |
| Impacto para monitores | Medio | La geocerca por sede/espacio reduce errores al marcar asistencia cuando la operacion no ocurre en el punto base del CDU. |
| Impacto sobre CDR Landing | Indirecto | El hub no cambio, pero una plataforma conectada mejora datos que pueden alimentar reportes ejecutivos del ecosistema. |
| Riesgo funcional | Medio | El cambio toca calculo de metricas, reportes, navegacion y filtros de entradas. |
| Riesgo de permisos | Bajo | Las nuevas vistas mantienen `RouteGuard` con roles autorizados; aun asi se recomienda validar matriz de permisos por rol/sede. |
| Riesgo de datos | Medio | La suma de tenis de mesa depende de prestamos y accesos; requiere revisar duplicados y compatibilidad con registros legacy. |

## 8. Oportunidades de mejora recomendadas

| Prioridad | Mejora recomendada | Motivo | Resultado esperado |
| --- | --- | --- | --- |
| Alta | Agregar pruebas automatizadas para `generateStats` y `generateTableTennisStats`. | La metrica "Total actividad" es ejecutiva y ahora combina fuentes distintas. | Mayor confianza en cifras por servicio, sede y rango de fecha. |
| Alta | Validar con datos reales que prestamos y accesos de tenis de mesa no generen doble conteo no deseado. | El total usa prestamos + accesos; puede haber escenarios donde ambos representen la misma visita. | Indicadores mas precisos para toma de decisiones. |
| Media | Documentar la definicion oficial de "actividad" por servicio. | La operacion necesita distinguir entrada, prestamo, acceso, usuario unico y reporte. | Menos ambiguedad en informes administrativos. |
| Media | Unificar reglas de navegacion por sede en una configuracion declarativa. | Actualmente la visibilidad y redireccion viven en la navegacion. | Menor riesgo de inconsistencias al agregar nuevas sedes o espacios. |
| Media | Mostrar un resumen visible del alcance de la geocerca en pantallas de asistencia por sede. | El radio y punto cambian segun espacio/sede. | Usuarios entienden por que una marcacion fue aceptada o rechazada. |
| Media | Incorporar el estado semanal de apps al dashboard de CDR Landing o a un proceso de release. | Hoy el seguimiento depende del historial Git y de informes periodicos. | Visibilidad continua del ecosistema para directivos y administradores. |
| Baja | Tomar una decision formal sobre `seguimiento_cont`: integrar, documentar como externo o excluir. | Existe en el workspace, pero no aparece en la configuracion formal del hub. | Catalogo de plataformas mas claro y auditable. |

## 9. Conclusiones

1. **La unica app con cambios esta semana fue Control de Accesos CDU (`gym_cdu`)**, con 1 commit en `origin/main`.
2. **No hubo cambios directos en CDR Landing**, por lo que el hub se mantiene estable frente a configuracion de plataformas, SSO y asignacion de accesos.
3. **La mejora principal es la consistencia de reportes:** el total de actividad ahora contempla gimnasio, piscina y tenis de mesa.
4. **La mejora operativa mas visible es la nueva consulta de entradas de piscina**, apoyada por un componente reutilizable que tambien sostiene entradas de gimnasio.
5. **La recomendacion prioritaria** es validar los calculos con pruebas y datos reales, especialmente donde se combinan accesos y prestamos de tenis de mesa.

## 10. Nota metodologica

Este informe se elaboro revisando commits en `origin/main` de los repositorios relacionados con CDR Landing. La clasificacion de apps formales se baso en la configuracion de plataformas del propio hub. No se ejecutaron pruebas funcionales de las aplicaciones porque el alcance solicitado fue de analisis e informe de cambios.
