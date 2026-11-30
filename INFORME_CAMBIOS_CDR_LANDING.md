# Informe profesional de cambios - Ecosistema CDR Landing

**Fecha de corte:** 2026-11-30 14:02 UTC  
**Ventana analizada:** 2026-11-23 14:02 UTC a 2026-11-30 14:02 UTC  
**Fuente de revisión:** historial Git de `origin/main` en las apps conectadas a CDR Landing  
**Repositorio hub:** `CDR_Landing`

## 1. Resumen ejecutivo

Durante la semana analizada, el ecosistema conectado a CDR Landing tuvo actividad en una sola aplicación formal: **Control de Accesos CDU** (`gym_cdu`). No se detectaron commits nuevos en CDR Landing ni en las demás plataformas integradas por SSO, dashboards o asignación de accesos.

Los cambios de la semana se concentraron en dos frentes:

| Frente | Resultado principal | Impacto operativo |
| --- | --- | --- |
| Estadísticas de uso | Se agregó filtrado por día, semana, mes, año y rango personalizado. | Los administradores pueden consultar cifras y gráficas por periodos concretos, no solo históricos completos. |
| Geolocalización de asistencia | Se amplió a 300 m el radio permitido para gimnasio y piscina. | Reduce bloqueos por precisión GPS/Wi-Fi en esos espacios, manteniendo reglas más estrictas para tenis de mesa y otros puntos. |

## 2. Alcance de apps revisadas

Las plataformas se tomaron desde la configuración formal de CDR Landing (`lib/platform-access-config.ts`, `lib/superadmin-platforms.ts` y `app/dashboard/plataformas/page.tsx`). `seguimiento_cont` se revisó como repositorio relacionado disponible en el workspace, pero actualmente no aparece como plataforma formal conectada en CDR Landing.

| App / módulo en CDR Landing | Repositorio revisado | Área | Integración observada | Commits en la ventana | Estado semanal |
| --- | --- | --- | --- | ---: | --- |
| CDR Landing | `CDR_Landing` | Hub | Login, dashboard, SSO, superadmin y resumen de plataformas | 0 | Sin cambios nuevos |
| Bitácora AC | `BitacoraAC` | Cultura y Deporte | Acceso por SSO / plataforma superadmin | 0 | Sin cambios nuevos |
| Bitácora COM | `bit_com` | Cultura | Acceso por SSO / plataforma superadmin | 0 | Sin cambios nuevos |
| Stock Cultura | `stock_cultura` | Cultura | Acceso por URL configurada y asignación manual | 0 | Sin cambios nuevos |
| Horarios Cultura | `Horarios_Cultura` | Cultura | Acceso por URL configurada y asignación manual | 0 | Sin cambios nuevos |
| Asistencias Cultura | `Asistencia_cultura` | Cultura | Acceso por SSO y resumen de asistencias | 0 | Sin cambios nuevos |
| Canal Comunicaciones | `CanalComunicaciones` | Cultura y Deporte | SSO con roles nativos de canal | 0 | Sin cambios nuevos |
| Stock CDU Meléndez | `stock-cdu` | Deporte | Acceso por URL configurada y asignación manual | 0 | Sin cambios nuevos |
| Stock CDU San Fernando | `stock-cdu-sanfer` | Deporte | Acceso por URL configurada y sede | 0 | Sin cambios nuevos |
| Horarios CDU | `Horarios_CDU` | Deporte | Acceso por URL configurada y asignación manual | 0 | Sin cambios nuevos |
| Control de Accesos CDU | `gym_cdu` | Deporte | SSO, asignación por sede/espacio y resumen de control | 2 | Con cambios relevantes |
| Asistencias Deporte | `Asistencia_cultura` | Deporte | Acceso por SSO y módulo compartido de asistencias | 0 | Sin cambios nuevos |
| Préstamos Escenarios | `Prestamo_Escenarios` | Deporte | SSO hacia administración de escenarios | 0 | Sin cambios nuevos |
| Seguimiento de contratos | `seguimiento_cont` | Relacionado | No integrado formalmente en CDR Landing | 0 | Sin cambios nuevos / fuera de integración formal |

## 3. Cambios detectados en la semana

| Fecha | App | Commit | Tipo | Descripción | Archivos principales |
| --- | --- | --- | --- | --- | --- |
| 2026-11-24 | Control de Accesos CDU | `f7b4487` | Feature operacional | Amplía a 300 m el radio de asistencia para gimnasio y piscina. Tenis de mesa conserva su punto de 30 m y los demás espacios siguen usando la regla base del CDU. | `lib/cdu-geofence.ts` |
| 2026-11-26 | Control de Accesos CDU | `b935646` | Feature de analítica | Agrega filtros de estadísticas por día, semana, mes, año y rango personalizado; propaga el periodo a métricas, gráficas, PDF y Excel. | `app/estadisticas/page.tsx`, `lib/storage.ts`, `lib/table-tennis-storage.ts` |

## 4. Detalle funcional de lo cambiado

| Módulo | Qué se cambió | Qué se añadió | Beneficio para usuarios |
| --- | --- | --- | --- |
| Estadísticas generales | La pantalla ahora mantiene estado de periodo (`todo`, `dia`, `semana`, `mes`, `anio`, `rango`) y recarga datos cuando cambia el periodo. | Botón de periodo, diálogo de selección, presets de fecha, rango manual y etiquetas visibles del periodo activo. | Facilita reportes administrativos por cortes concretos sin manipular datos manualmente. |
| Cálculo de métricas | `generateStats` ahora filtra entradas, usuarios activos y actividad de tenis de mesa por rango de fechas. | Filtro centralizado de fechas para gimnasio, piscina y tenis de mesa; ajuste de usuarios demográficos según actividad real del periodo. | Las cifras por género, estamento, facultad y programa quedan alineadas con el periodo consultado. |
| Gráficas históricas | Cuando hay filtro de fecha, las series por día ya no se limitan a los últimos 30 registros. | Conserva el recorte de 30 días solo para el histórico completo. | Permite visualizar rangos largos seleccionados sin perder días intermedios. |
| Exportaciones | El diálogo de PDF y Excel hereda el periodo activo de estadísticas. | Fechas precargadas para reportes y exportaciones según el filtro aplicado. | Reduce errores entre lo que se ve en pantalla y lo que se descarga. |
| Geocerca de asistencia | Gimnasio y piscina dejan de usar estrictamente el radio base de 100 m del CDU. | Nuevo sitio `GYM_POOL_SITE` con radio de 300 m derivado de `CDU_RADIUS_METERS + 200`. | Menos rechazos por variación de GPS dentro de zonas amplias del complejo deportivo. |
| Reglas por espacio | `attendanceSiteForEspacio` diferencia tenis de mesa, gimnasio/piscina y regla base. | Gimnasio y piscina usan radio ampliado; tenis de mesa mantiene punto propio de 30 m. | Mantiene controles más precisos donde son necesarios y mayor tolerancia donde aplica. |

## 5. Apps sin cambios en la ventana

| App | Último commit conocido en `origin/main` | Lectura ejecutiva |
| --- | --- | --- |
| CDR Landing | `c86db89` - 2026-09-12 - Renombrar GymControl CDU a Control de Accesos CDU. | Hub estable durante la semana; no hubo cambios en integraciones ni UI central. |
| Asistencias Cultura / Deporte | `2d0b68e` - 2026-11-05 - Quitar la sección de entrega en campo y pintar los datos del formato CRD en negro. | Sin actividad nueva; sigue siendo una app clave por doble uso cultura/deporte. |
| Préstamos Escenarios | `0dfc3ce` - 2026-11-05 - Mostrar el formato CRD en cada petición y dejar los datos legibles. | Sin actividad nueva; mantiene relación reciente con flujos CRD. |
| Seguimiento de contratos | `6223c6a` - 2026-10-06 - Permitir un contrato nuevo al terminar el anterior y elegir entre varios. | No integrado formalmente a CDR Landing; conviene decidir si debe entrar al catálogo CDR. |
| Canal Comunicaciones | `44df84f` - 2026-06-16 - Restrict managers to submit and my-requests only. | Sin actividad nueva; revisar eventualmente permisos y SSO por roles. |
| Stock CDU / San Fernando / Cultura | Últimos commits entre 2026-03 y 2026-06 | Sin actividad reciente; recomendable validar compatibilidad con permisos actuales de CDR. |
| Horarios CDU / Cultura | Últimos commits entre 2026-04 y 2026-06 | Sin actividad reciente; mantener revisión preventiva de enlaces y URLs configuradas. |
| Bitácoras AC / COM | Últimos commits entre 2025-03 y 2026-05 | Sin actividad reciente; revisar deuda técnica si siguen siendo apps operativas críticas. |

## 6. Evaluación de impacto

| Criterio | Evaluación | Justificación |
| --- | --- | --- |
| Impacto para administradores | Alto en Control de Accesos CDU | Los filtros por periodo cambian la forma de consultar estadísticas y preparar reportes. |
| Impacto para monitores | Medio | El radio ampliado reduce fricción al marcar asistencia en gimnasio y piscina. |
| Impacto sobre CDR Landing | Indirecto | CDR Landing no cambió, pero una de sus plataformas conectadas mejora su operación y reportabilidad. |
| Riesgo funcional | Medio | El filtrado por periodo toca métricas, demografía, gráficas y exportaciones; requiere validación con datos reales. |
| Riesgo de seguridad/permisos | Bajo a medio | La geocerca ampliada mejora usabilidad, pero también amplía el área válida para marcación de asistencia. |

## 7. Oportunidades de mejora recomendadas

| Prioridad | Mejora recomendada | Motivo | Resultado esperado |
| --- | --- | --- | --- |
| Alta | Agregar pruebas de cálculo para `generateStats` y `generateTableTennisStats` con rangos de fecha. | Los cambios afectan indicadores administrativos y usuarios únicos por periodo. | Mayor confianza en reportes y reducción de regresiones. |
| Alta | Validar en campo el radio de 300 m para gimnasio y piscina. | La ampliación depende de condiciones reales de GPS/Wi-Fi y distribución física del CDU. | Balance entre facilidad de marcación y control operativo. |
| Media | Mostrar en la UI el rango efectivo que se exportará a PDF/Excel antes de descargar. | Aunque se precargan fechas, una confirmación explícita reduce errores administrativos. | Mejor trazabilidad entre consulta en pantalla y archivo exportado. |
| Media | Centralizar configuración de radios por espacio en una estructura editable o documentada. | Actualmente los radios viven en código; futuros ajustes requieren despliegue. | Cambios operativos más controlados y auditables. |
| Media | Incluir `seguimiento_cont` en una decisión formal de producto: integrar, documentar como externo o excluir. | Está disponible en el workspace, pero no aparece en la configuración CDR Landing. | Catálogo de plataformas más claro para administradores. |
| Baja | Crear un tablero de "actividad semanal por app" en CDR Landing o en el proceso de release. | Hoy el seguimiento depende del historial Git y reportes manuales/semanales. | Visibilidad ejecutiva continua del ecosistema. |

## 8. Conclusiones

1. **La única app con cambios esta semana fue Control de Accesos CDU (`gym_cdu`)**, con 2 commits en `origin/main`.
2. **No hubo cambios directos en CDR Landing**, por lo que el hub se mantiene estable frente a la configuración de plataformas y SSO.
3. **La mejora más relevante es analítica:** los administradores ya pueden filtrar estadísticas por periodos definidos y exportar reportes coherentes con ese rango.
4. **La mejora operativa principal es la geocerca ampliada para gimnasio y piscina**, que debe validarse en campo para confirmar que reduce bloqueos sin debilitar el control.
5. **La recomendación prioritaria** es acompañar estos cambios con pruebas automatizadas de estadísticas y validación real de ubicación.

## 9. Nota metodológica

Este informe se elaboró revisando commits en `origin/main` de los repositorios relacionados con CDR Landing. La clasificación de apps formales se basó en la configuración de plataformas del propio hub. No se ejecutaron pruebas funcionales de las aplicaciones porque el alcance solicitado fue de análisis e informe de cambios.
