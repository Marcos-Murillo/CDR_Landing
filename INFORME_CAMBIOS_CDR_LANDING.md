# Informe profesional de cambios - Ecosistema CDR Landing

**Fecha del informe:** 28 de diciembre de 2026  
**Ventana auditada:** 21 de diciembre de 2026 14:03 UTC - 28 de diciembre de 2026 14:01 UTC  
**Fuente de revision:** historial `origin/main` de los repositorios relacionados con CDR Landing y configuracion vigente en `lib/platform-access-config.ts` / `lib/superadmin-platforms.ts`.

## 1. Resumen ejecutivo

Durante la ventana semanal auditada no se detectaron commits nuevos en `origin/main` para CDR Landing ni para las aplicaciones formales conectadas desde la landing. Por lo tanto, no hubo funcionalidades nuevas, ajustes de interfaz, correcciones ni cambios de configuracion incorporados esta semana en las ramas principales revisadas.

El ecosistema se mantiene compuesto por 12 plataformas formales declaradas en CDR Landing. Estas plataformas se operan sobre 11 repositorios funcionales, porque **Asistencias Cultura** y **Asistencias Deporte** comparten el repositorio `Asistencia_cultura`. Tambien se reviso `seguimiento_cont` como repositorio relacionado presente en el workspace, aunque actualmente no aparece como plataforma formal dentro de la configuracion de CDR Landing.

Hallazgo principal de mejora: aunque no hubo cambios nuevos esta semana, se encontro un riesgo tecnico relevante en `BitacoraAC/package.json`, donde existen marcadores de conflicto (`<<<<<<<`, `=======`, `>>>>>>>`) en la rama revisada. Esto puede afectar instalaciones, builds y despliegues de esa app si no se corrige.

## 2. Alcance de aplicaciones relacionadas

| Categoria | Plataforma / aplicacion | Repositorio revisado | Area | Relacion con CDR Landing | Estado de cambios en la semana |
| --- | --- | --- | --- | --- | --- |
| Landing central | CDR Landing | `CDR_Landing` | Cultura y Deporte | Portal central, SSO, asignacion de plataformas y vistas de acceso | Sin commits nuevos |
| Formal | Bitacora AC | `BitacoraAC` | Cultura y Deporte | Plataforma declarada en `PLATFORM_ACCESS` | Sin commits nuevos |
| Formal | Bitacora COM | `bit_com` | Cultura | Plataforma declarada en `PLATFORM_ACCESS` | Sin commits nuevos |
| Formal | Stock Cultura | `stock_cultura` | Cultura | Plataforma declarada en `PLATFORM_ACCESS` | Sin commits nuevos |
| Formal | Horarios Cultura | `Horarios_Cultura` | Cultura | Plataforma declarada en `PLATFORM_ACCESS` | Sin commits nuevos |
| Formal | Asistencias Cultura | `Asistencia_cultura` | Cultura | Plataforma declarada en `PLATFORM_ACCESS`; comparte app con deporte | Sin commits nuevos |
| Formal | Canal Comunicaciones | `CanalComunicaciones` | Cultura y Deporte | Plataforma declarada en `PLATFORM_ACCESS` | Sin commits nuevos |
| Formal | Stock CDU Melendez | `stock-cdu` | Deporte | Plataforma declarada en `PLATFORM_ACCESS` | Sin commits nuevos |
| Formal | Stock CDU San Fernando | `stock-cdu-sanfer` | Deporte | Plataforma declarada en `PLATFORM_ACCESS` | Sin commits nuevos |
| Formal | Horarios CDU | `Horarios_CDU` | Deporte | Plataforma declarada en `PLATFORM_ACCESS` | Sin commits nuevos |
| Formal | Control de Accesos CDU | `gym_cdu` | Deporte | Plataforma declarada en `PLATFORM_ACCESS` | Sin commits nuevos |
| Formal | Asistencias Deporte | `Asistencia_cultura` | Deporte | Plataforma declarada en `PLATFORM_ACCESS`; comparte app con cultura | Sin commits nuevos |
| Formal | Prestamos Escenarios | `Prestamo_Escenarios` | Deporte | Plataforma declarada en `PLATFORM_ACCESS` | Sin commits nuevos |
| Relacionada no formal | Seguimiento de contratos | `seguimiento_cont` | Administrativa / relacionada | Presente en workspace, no declarada como plataforma formal de CDR Landing | Sin commits nuevos |

## 3. Cambios detectados en la ventana

| Repositorio | Commits detectados | Cambios realizados | Elementos anadidos | Impacto operativo |
| --- | ---: | --- | --- | --- |
| `CDR_Landing` | 0 | No se registraron cambios en la landing central | No se anadieron elementos esta semana | Sin impacto nuevo |
| `BitacoraAC` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo; se mantiene riesgo tecnico previo por conflicto en `package.json` |
| `bit_com` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo |
| `stock_cultura` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo |
| `Horarios_Cultura` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo |
| `Asistencia_cultura` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo |
| `CanalComunicaciones` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo |
| `stock-cdu` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo |
| `stock-cdu-sanfer` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo |
| `Horarios_CDU` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo |
| `gym_cdu` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo |
| `Prestamo_Escenarios` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo |
| `seguimiento_cont` | 0 | No se registraron cambios funcionales | No se anadieron elementos esta semana | Sin impacto nuevo |

## 4. Ultimos cambios conocidos por aplicacion

Aunque la semana auditada no tuvo actividad nueva, esta tabla deja una referencia del ultimo cambio conocido en cada repositorio para contextualizar el estado actual.

| Aplicacion / repositorio | Ultimo commit en `origin/main` | Fecha del ultimo commit | Lectura funcional del ultimo cambio conocido |
| --- | --- | --- | --- |
| CDR Landing (`CDR_Landing`) | `c86db89` - Renombrar GymControl CDU a Control de Accesos CDU | 2026-09-12 | Consolidacion de nombre visible para la plataforma de accesos deportivos. |
| Bitacora AC (`BitacoraAC`) | `9f70a41` - Mensaje de confirmacion | 2025-03-25 | Ajustes previos de experiencia/mensajeria; requiere saneamiento tecnico por conflicto en dependencias. |
| Bitacora COM (`bit_com`) | `f87b8b3` - Agregar sistema de estados con colores personalizados | 2026-05-07 | Mejora visual y operativa del seguimiento de estados. |
| Stock Cultura (`stock_cultura`) | `3f6d315` - fix missing Navigation imports | 2026-03-23 | Correccion tecnica para mantener navegacion/importaciones funcionando. |
| Horarios Cultura (`Horarios_Cultura`) | `ec5481d` - feat: formulario multi-horario con boton + para agregar slots | 2026-04-21 | Mejora de captura para multiples horarios. |
| Asistencias Cultura / Deporte (`Asistencia_cultura`) | `f61fe0e` - Agregar la calificacion del Festival Univalluno | 2026-12-10 | Incorporacion de evaluacion por jueces, listas y comparacion de resultados. |
| Canal Comunicaciones (`CanalComunicaciones`) | `44df84f` - Restrict managers to submit and my-requests only | 2026-06-16 | Refuerzo de permisos para rol manager. |
| Stock CDU Melendez (`stock-cdu`) | `05cdd3f` - feat: columnas opcionales en Excel | 2026-06-16 | Exportaciones mas completas con datos opcionales. |
| Stock CDU San Fernando (`stock-cdu-sanfer`) | `1e478ba` - fix: indicar donde registrarse y no precargar la cantidad del prestamo | 2026-12-16 | Mejora de claridad en registro y control explicito de cantidades. |
| Horarios CDU (`Horarios_CDU`) | `0c6d7e1` - Update group page view | 2026-06-16 | Ajuste en la visualizacion de grupos. |
| Control de Accesos CDU (`gym_cdu`) | `57a8aad` - feat: abrir el portafolio de San Fernando al completar el registro | 2026-12-16 | Integracion del flujo de registro con portafolio de San Fernando. |
| Prestamos Escenarios (`Prestamo_Escenarios`) | `0dfc3ce` - Mostrar el formato CRD en cada peticion y dejar los datos legibles | 2026-11-05 | Mayor trazabilidad y legibilidad del formato CRD en solicitudes. |
| Seguimiento de contratos (`seguimiento_cont`) | `6223c6a` - Permitir un contrato nuevo al terminar el anterior y elegir entre varios | 2026-10-06 | Mejora administrativa para continuidad de contratos. |

## 5. Estado actual de integracion CDR

| Eje de integracion | Estado observado | Riesgo / comentario | Recomendacion |
| --- | --- | --- | --- |
| Catalogo de plataformas | CDR Landing mantiene una lista formal en `PLATFORM_ACCESS` con asignacion manual por plataforma | La configuracion central es clara, pero cada app conserva su propio stack y reglas | Mantener `PLATFORM_ACCESS` como fuente unica y documentar el contrato esperado por cada app |
| Roles y permisos | Existen roles por plataforma y mapeo SSO centralizado | El comportamiento real depende de que cada app respete el rol recibido | Crear pruebas de humo para SSO por rol: superadmin, admin y monitor |
| URLs de acceso | `SUPERADMIN_PLATFORMS` define variables de entorno por plataforma | Varias apps dependen de variables externas; una URL faltante puede degradar accesos | Agregar validacion automatica de URLs requeridas antes de despliegue |
| Apps compartidas | Asistencias Cultura y Asistencias Deporte comparten repositorio y URL base | Cambios en una area pueden impactar la otra si no hay pruebas segmentadas | Separar matriz de pruebas por area aunque el codigo sea compartido |
| Repos no formales | `seguimiento_cont` esta presente en workspace, pero no en la configuracion formal de CDR Landing | Puede generar ambiguedad en reportes y priorizacion | Decidir si se integra oficialmente, se reporta como relacionado o se excluye del alcance semanal |

## 6. Oportunidades de mejora priorizadas

| Prioridad | Mejora recomendada | Aplicaciones impactadas | Beneficio esperado | Accion sugerida |
| --- | --- | --- | --- | --- |
| Alta | Corregir marcadores de conflicto en `BitacoraAC/package.json` | `BitacoraAC` | Evita fallos de instalacion, build y despliegue | Resolver el conflicto, validar `npm install` / build y dejar dependencias consistentes |
| Alta | Implementar una verificacion semanal automatica de `lint` y `build` por app formal | Todas las apps CDR | Detecta fallos tecnicos aunque no haya commits recientes | Crear matriz CI por repositorio o script central de auditoria |
| Alta | Agregar pruebas de humo de SSO y redireccion por rol | CDR Landing y apps formales | Reduce riesgo de accesos rotos entre plataformas | Probar login/redirect para superadmin, admin y monitor en apps criticas |
| Media | Homologar gradualmente versiones de Next.js, React, Firebase y JWT | Apps con stacks dispersos | Menor deuda tecnica y menos incompatibilidades entre integraciones | Definir una linea base soportada y migrar por grupos de riesgo |
| Media | Documentar el contrato de plataforma: roles, URL, redirect, campos obligatorios y sede | CDR Landing, Gym CDU, Stock San Fernando, Prestamos, Canal | Facilita mantenibilidad y onboarding | Crear tabla tecnica versionada en el repositorio de CDR Landing |
| Media | Incorporar tablero de salud de plataformas | CDR Landing | Visibilidad de disponibilidad, URL configurada y ultimo cambio | Mostrar estado por app: configurada, accesible, ultimo commit y responsable |
| Media | Separar formalmente apps integradas y apps relacionadas | CDR Landing y `seguimiento_cont` | Reportes mas precisos y menor ambiguedad de alcance | Declarar `seguimiento_cont` como formal, relacionado o fuera de alcance |
| Baja | Normalizar mensajes de commits y changelog por app | Todas las apps CDR | Informes semanales mas claros y trazables | Adoptar convenciones `feat:`, `fix:`, `chore:` y resumen funcional por release |

## 7. Conclusiones

1. **No hubo cambios nuevos en la semana auditada** en las ramas principales de las aplicaciones relacionadas con CDR Landing.
2. **No se anadieron funcionalidades ni componentes nuevos** entre el 21 y el 28 de diciembre de 2026.
3. El ecosistema se mantiene estable, con mayor actividad reciente concentrada antes de esta ventana en `Asistencia_cultura`, `stock-cdu-sanfer` y `gym_cdu`.
4. La principal accion preventiva es **resolver el conflicto pendiente en `BitacoraAC/package.json`** y establecer verificaciones automatizadas de salud para todas las apps CDR.
5. Para los proximos informes, conviene distinguir claramente entre plataformas formales de CDR Landing y repositorios relacionados no integrados, especialmente `seguimiento_cont`.

