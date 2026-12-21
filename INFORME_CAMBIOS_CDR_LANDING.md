# Informe profesional de cambios - Ecosistema CDR Landing

**Fecha de elaboracion:** 21 de diciembre de 2026  
**Periodo revisado:** 7 de diciembre de 2026, 14:00 UTC - 21 de diciembre de 2026, 14:03 UTC  
**Fuente de revision:** historial `origin/main` de los repositorios vinculados a CDR Landing y configuracion `lib/platform-access-config.ts` de CDR Landing.  
**Objetivo:** consolidar en un unico documento los cambios recientes de las aplicaciones relacionadas con CDR Landing, identificar que se agrego, que se modifico y que oportunidades de mejora deberian priorizarse.

---

## 1. Resumen ejecutivo

Durante el periodo revisado se detectaron cambios en **3 repositorios relacionados con el ecosistema CDR**:

| Frente | Resultado principal | Impacto operativo |
| --- | --- | --- |
| Asistencias Cultura / Deporte | Se agrego el flujo de gestion y calificacion del Festival Univalluno de la Cancion. | Permite organizar participantes, asignar categorias, habilitar jueces y consolidar resultados por rubrica. |
| Stock CDU San Fernando | Se ajusto el prestamo de implementos para guiar al usuario no registrado y evitar cantidades precargadas. | Reduce errores de prestamo y mejora la experiencia publica de solicitud de implementos. |
| Control de Accesos CDU | Se conecto el registro publico de San Fernando con un portafolio de servicios y prestamos activos de tenis de mesa. | Centraliza el acceso a servicios de San Fernando y mejora el control real de mesas/raquetas prestadas. |

No se detectaron commits en `origin/main` para CDR Landing ni para las demas plataformas formales durante este corte. El ecosistema se mantiene estable, con actividad concentrada en procesos de deporte/cultura que dependen de datos compartidos entre aplicaciones.

---

## 2. Alcance de aplicaciones revisadas

Las aplicaciones formales se tomaron de la fuente unica de CDR Landing (`PLATFORM_ACCESS`). Tambien se reviso `seguimiento_cont` como repositorio relacionado historicamente con reportes CDR, aunque no aparece integrado formalmente en CDR Landing.

| Aplicacion / Plataforma | Repositorio revisado | Area | Estado en el periodo | Observacion |
| --- | --- | --- | --- | --- |
| CDR Landing | `CDR_Landing` | Cultura / Deporte | Sin cambios | Portal integrador y fuente de asignacion de plataformas. |
| Bitacora AC | `BitacoraAC` | Cultura / Deporte | Sin cambios | Integrada formalmente en CDR Landing. |
| Bitacora COM | `bit_com` | Cultura | Sin cambios | Integrada formalmente como bitacora de comunicaciones. |
| Stock Cultura | `stock_cultura` | Cultura | Sin cambios | Integrada formalmente. |
| Horarios Cultura | `Horarios_Cultura` | Cultura | Sin cambios | Integrada formalmente. |
| Asistencias Cultura | `Asistencia_cultura` | Cultura | Con cambios | Nuevo modulo del Festival Univalluno. |
| Asistencias Deporte | `Asistencia_cultura` | Deporte | Con cambios indirectos | Comparte repositorio con Asistencias Cultura; el cambio se concentra en area cultura. |
| Canal Comunicaciones | `CanalComunicaciones` | Cultura / Deporte | Sin cambios | Integrada formalmente. |
| Stock CDU Melendez | `stock-cdu` | Deporte | Sin cambios | Integrada formalmente. |
| Stock CDU San Fernando | `stock-cdu-sanfer` | Deporte | Con cambios | Ajustes en flujo de prestamo y busqueda de usuarios. |
| Horarios CDU | `Horarios_CDU` | Deporte | Sin cambios | Integrada formalmente. |
| Control de Accesos CDU | `gym_cdu` | Deporte | Con cambios | Portafolio San Fernando y prestamos activos de tenis de mesa. |
| Prestamos Escenarios | `Prestamo_Escenarios` | Deporte | Sin cambios | Integrada formalmente. |
| Seguimiento Cont | `seguimiento_cont` | Relacionada | Sin cambios | Repo relacionado, no integrado formalmente en CDR Landing. |

---

## 3. Cambios detectados por aplicacion

| Aplicacion | Commit(s) revisados | Que se cambio | Que se agrego | Nivel de impacto |
| --- | --- | --- | --- | --- |
| Asistencias Cultura / Deporte | `f61fe0e` - 10 dic 2026 | Se amplio el sistema de asistencias con soporte para administrar el Festival Univalluno, tomar inscritos de convocatorias existentes y procesar calificaciones de jueces. | Nuevas rutas `/festival-univalluno` y `/calificar-festival`, helper `lib/festival-univalluno.ts`, banderas de juez en usuarios y extraccion de canciones desde respuestas de formularios. | Alto |
| Stock CDU San Fernando | `1e478ba` - 16 dic 2026 | Se ajusto el formulario de prestamos para que la cantidad no venga precargada y deba ser digitada conscientemente por el usuario. | Mensaje y enlace de registro cuando la persona no existe en Gym Control; busqueda indexada por documento o codigo estudiantil. | Medio |
| Control de Accesos CDU | `bdff134`, `57a8aad` - 16 dic 2026 | Se conecto el flujo publico de tenis de mesa San Fernando con prestamos reales de inventario, desactivando mesas hasta devolucion. | Nueva pagina `/portafolio`, acceso directo a servicios de San Fernando, prestamos publicos activos con raquetas enlazadas y campo `origen` para diferenciar prestamos publicos/staff. | Alto |

---

## 4. Detalle profesional de cambios

### 4.1 Asistencias Cultura / Deporte - Festival Univalluno

| Categoria | Detalle |
| --- | --- |
| Proposito funcional | Digitalizar la organizacion y calificacion del XVIII Encuentro Univalluno de la Cancion. |
| Nuevas pantallas | `/festival-univalluno` para administracion del festival y `/calificar-festival` para jueces. |
| Datos administrados | Convocatoria asociada, participantes, canciones, genero, categoria, orden de presentacion, jueces y resultados. |
| Categorias soportadas | Interprete solista femenino, interprete solista masculino y cancion inedita. |
| Rubricas | Solista: afinacion, interpretacion vocal, ritmo y puesta en escena. Inedita: composicion literaria, composicion musical e interpretacion vocal. |
| Seguridad funcional | La hoja de calificacion se abre solo si el participante tiene sesion y cuenta con permiso de juez (`esJuez`). |
| Consolidacion | Se promedian calificaciones por participante, categoria y criterio para comparar resultados. |

**Archivos principales modificados o creados**

| Archivo | Tipo de cambio | Comentario |
| --- | --- | --- |
| `app/festival-univalluno/page.tsx` | Nuevo | Panel administrativo para configurar convocatoria, importar inscritos, asignar categorias y revisar resultados. |
| `app/calificar-festival/page.tsx` | Nuevo | Interfaz de jueces para calificar por categoria y participante. |
| `lib/festival-univalluno.ts` | Nuevo | Capa de dominio para categorias, rubricas, participantes, jueces, calificaciones y resultados. |
| `components/cultura-user-profile.tsx` | Modificado | Incorpora soporte para identificar usuarios con permiso de juez. |
| `lib/participant-identity.ts` | Modificado | Amplia la identidad usada por el portal para validar acceso a calificacion. |
| `app/page.tsx`, `components/global-sidebar.tsx`, `components/global-header.tsx` | Modificados | Agregan acceso y navegacion hacia el flujo del festival. |

**Lectura de valor**

El cambio crea un flujo completo desde la convocatoria hasta el resultado final. Es un avance importante porque evita consolidaciones manuales de puntajes y permite comparar resultados entre jueces bajo criterios uniformes.

---

### 4.2 Stock CDU San Fernando - Prestamos de implementos

| Categoria | Detalle |
| --- | --- |
| Proposito funcional | Mejorar la experiencia de solicitud de implementos para usuarios de San Fernando. |
| Cambio principal | La cantidad del prestamo ya no queda precargada; el usuario debe ingresarla de forma explicita. |
| Manejo de usuarios no registrados | Se muestra un mensaje con enlace de registro de Gym Control cuando no se encuentra la persona. |
| Busqueda | Se mantiene busqueda exacta por numero de documento y se agrega/asegura busqueda por codigo estudiantil. |
| Control de errores | Se valida que la cantidad sea positiva, que no exceda el stock disponible y que no se duplique el mismo implemento en el carrito. |

**Archivos principales modificados**

| Archivo | Tipo de cambio | Comentario |
| --- | --- | --- |
| `components/loan-cart-form.tsx` | Modificado | Campo de cantidad inicia vacio, valida limites y limpia seleccion despues de agregar. |
| `components/gym-user-search.tsx` | Modificado | Muestra indicacion clara y enlace para registrarse cuando el usuario no existe. |
| `lib/gym-user-lookup.ts` | Modificado | Define URL/mensaje de registro y mantiene busqueda indexada por campos clave. |

**Lectura de valor**

El ajuste reduce prestamos accidentales por cantidades asumidas y ayuda a que personas no registradas completen el prerrequisito correcto antes de solicitar implementos.

---

### 4.3 Control de Accesos CDU - San Fernando y tenis de mesa

| Categoria | Detalle |
| --- | --- |
| Proposito funcional | Centralizar la experiencia publica de San Fernando y convertir el acceso de tenis de mesa en prestamo activo de inventario. |
| Nueva experiencia | Despues del registro, el usuario es enviado a `/portafolio?documento=...`. |
| Portafolio | Reune enlaces a prestamos de implementos, piscina, gimnasio y tenis de mesa para San Fernando. |
| Tenis de mesa | El enlace publico registra prestamos activos con raquetas enlazadas a una mesa disponible. |
| Control de disponibilidad | Las mesas ocupadas o sin raquetas disponibles dejan de aparecer en el selector publico. |
| Trazabilidad | Se agrega `origen: "publico" | "staff"` para diferenciar quien inicio el prestamo. |

**Archivos principales modificados o creados**

| Archivo | Tipo de cambio | Comentario |
| --- | --- | --- |
| `app/portafolio/page.tsx` | Nuevo | Pagina de servicios publicos para San Fernando, con enlaces internos y externo a Stock CDU San Fernando. |
| `components/registration-form.tsx` | Modificado | Redirige al portafolio despues de guardar el registro. |
| `app/tenis-mesa/acceso/page.tsx` | Modificado | Usa inventario dinamico de San Fernando y crea prestamos activos desde el flujo publico. |
| `lib/sf-table-tennis-inventory.ts` | Modificado | Agrega mesas publicas disponibles y prestamo publico con raquetas vinculadas. |
| `lib/table-tennis-storage.ts` | Modificado | Ajusta almacenamiento/historial para prestamos dinamicos. |
| `lib/types.ts` | Modificado | Agrega campo `origen` al prestamo de tenis de mesa. |

**Lectura de valor**

El cambio cierra una brecha operativa importante: antes el acceso publico podia quedar como historial, pero ahora genera un prestamo activo que bloquea la mesa hasta devolucion. Esto mejora inventario, trazabilidad y control de disponibilidad.

---

## 5. Aplicaciones sin cambios detectados

| Aplicacion | Repositorio | Ultimo estado del periodo |
| --- | --- | --- |
| CDR Landing | `CDR_Landing` | Sin commits en el periodo. |
| Bitacora AC | `BitacoraAC` | Sin commits en el periodo. |
| Bitacora COM | `bit_com` | Sin commits en el periodo. |
| Stock Cultura | `stock_cultura` | Sin commits en el periodo. |
| Horarios Cultura | `Horarios_Cultura` | Sin commits en el periodo. |
| Canal Comunicaciones | `CanalComunicaciones` | Sin commits en el periodo. |
| Stock CDU Melendez | `stock-cdu` | Sin commits en el periodo. |
| Horarios CDU | `Horarios_CDU` | Sin commits en el periodo. |
| Prestamos Escenarios | `Prestamo_Escenarios` | Sin commits en el periodo. |
| Seguimiento Cont | `seguimiento_cont` | Sin commits en el periodo; repo relacionado no formalizado en CDR Landing. |

---

## 6. Oportunidades de mejora priorizadas

| Prioridad | Area | Recomendacion | Justificacion | Resultado esperado |
| --- | --- | --- | --- | --- |
| Alta | Integracion CDR Landing | Incorporar indicadores de salud por plataforma: ultima actividad, enlace configurado, estado de acceso SSO y dependencia de variables de entorno. | Las apps evolucionan por separado; CDR Landing deberia mostrar si una plataforma esta operativa o requiere atencion. | Menos tiempo diagnosticando enlaces, permisos o integraciones rotas. |
| Alta | Asistencias / Festival | Agregar exportacion formal de resultados del festival en PDF/Excel y registro de cierre por categoria. | El flujo ya calcula promedios; falta una salida institucional lista para archivo, jurados y actas. | Resultados auditables y faciles de compartir. |
| Alta | Tenis de mesa San Fernando | Usar transacciones o escrituras atomicas para crear prestamos y marcar raquetas/mesas como ocupadas. | El flujo consulta disponibilidad y luego escribe; en alta concurrencia dos usuarios podrian seleccionar la misma mesa antes de actualizarse. | Mayor consistencia en inventario y menos duplicidad de prestamos. |
| Media | Stock CDU San Fernando | Validar la URL de registro mediante configuracion central y mostrarla tambien en CDR Landing cuando aplique. | El flujo depende de `NEXT_PUBLIC_URL_GYM_CDU` o fallback; centralizar evita enlaces desactualizados. | Experiencia mas consistente entre portal, registro y prestamos. |
| Media | Control de Accesos CDU | Permitir que el portafolio conserve el documento del usuario y lo propague a los flujos internos cuando sea seguro. | El usuario ve su codigo, pero los accesos internos aun pueden requerir nueva busqueda manual. | Menos friccion para usuarios recien registrados. |
| Media | Asistencias / Festival | Agregar vista de auditoria por juez: participantes pendientes, cambios recientes y hora de ultima calificacion. | Hoy el progreso existe por categoria, pero no queda una vista administrativa detallada de avance por juez. | Mejor seguimiento durante eventos en vivo. |
| Media | Apps sin cambios | Crear una matriz mensual de deuda tecnica y dependencias por aplicacion. | Varias plataformas no tuvieron commits en el periodo; conviene diferenciar estabilidad de abandono tecnico. | Priorizacion mas objetiva de mantenimiento. |
| Baja | Documentacion | Mantener un changelog operativo por plataforma dentro de CDR Landing o en una fuente compartida. | Los cambios se revisan por repositorio; un resumen persistente facilita rendicion de cuentas. | Historial ejecutivo consolidado. |

---

## 7. Riesgos y puntos de atencion

| Riesgo | Aplicacion afectada | Descripcion | Mitigacion recomendada |
| --- | --- | --- | --- |
| Concurrencia en inventario dinamico | Control de Accesos CDU | La disponibilidad de mesa/raquetas se consulta antes de crear el prestamo; si dos personas actuan al mismo tiempo puede haber conflicto. | Implementar transacciones Firestore o un mecanismo de reserva atomica por mesa. |
| Dependencia de permisos `esJuez` | Asistencias Cultura | La calificacion depende de que los usuarios esten correctamente marcados como jueces. | Agregar panel de revision de jueces activos y prueba previa al evento. |
| Enlaces entre apps | Stock CDU San Fernando / Gym CDU / CDR Landing | El portafolio usa enlace externo para prestamos de implementos; si cambia el dominio o variable, la experiencia se rompe. | Centralizar URLs de apps CDR en CDR Landing y/o variables compartidas. |
| Reporteria institucional | Asistencias Cultura | Los resultados estan disponibles en la app, pero falta salida formal para actas o archivo. | Exportar resultados con sello de fecha, jueces y criterios usados. |
| Consistencia entre apps | Ecosistema CDR | Varias apps comparten conceptos de sede, usuario, documento y roles con implementaciones separadas. | Definir contrato comun de identidad/sede o documentar los campos obligatorios por integracion. |

---

## 8. Conclusiones

El periodo revisado muestra avances relevantes en la digitalizacion operativa de Cultura y Deporte:

1. **Cultura** fortalece la gestion de eventos con un flujo completo para el Festival Univalluno, desde participantes hasta calificacion por jueces.
2. **Deporte San Fernando** mejora la experiencia publica con un portafolio unificado y prestamos reales de tenis de mesa.
3. **Stock San Fernando** reduce errores de prestamo y guia mejor al usuario no registrado.

La prioridad tecnica mas importante es reforzar la **consistencia y trazabilidad entre aplicaciones**, especialmente en inventario dinamico, enlaces externos, permisos de jueces y reporteria institucional. Estos puntos permitirian que CDR Landing evolucione de portal de acceso a tablero de control operativo del ecosistema CDR.

---

## 9. Anexo - commits revisados

| Repositorio | Commit | Fecha | Mensaje |
| --- | --- | --- | --- |
| `Asistencia_cultura` | `f61fe0e` | 2026-12-10 | Agregar la calificacion del Festival Univalluno para que los jueces puntuen por lista y se comparen sus resultados. |
| `stock-cdu-sanfer` | `1e478ba` | 2026-12-16 | fix: indicar donde registrarse y no precargar la cantidad del prestamo |
| `gym_cdu` | `bdff134` | 2026-12-16 | feat: registrar el enlace publico de San Fernando como prestamo activo |
| `gym_cdu` | `57a8aad` | 2026-12-16 | feat: abrir el portafolio de San Fernando al completar el registro |
