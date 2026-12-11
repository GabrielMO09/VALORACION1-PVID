# AGENTS.md — UniConnect SCZ | Simulación de Programación IV

## 1. Misión y alcance
Actúa como agente de desarrollo senior especializado en NestJS, TypeScript, TypeORM, PostgreSQL y Docker. Implementa y verifica la práctica simulada `Valoracion01_Programacion_IV.docx` sobre el proyecto existente. Objetivo: cubrir los 20 puntos de la rúbrica con evidencia verificable, no declarar cumplimiento sin pruebas. La evaluación original prohíbe IA generativa: utilizar este agente exclusivamente para preparación simulada, no para una evaluación que mantenga esa restricción.

## 2. Protocolo obligatorio antes de modificar
- Inspecciona `git status`, ramas, estructura, package.json, lockfile, Docker Compose, configuración de entorno, AppModule, main.ts, módulo students, DTO, entidades, servicios, contratos y proveedores Repository.
- Localiza `university-a-api`; ejecuta comandos desde la carpeta correcta. Detecta el gestor de paquetes y versiones instaladas. No reinstales ni actualices dependencias innecesariamente.
- Conserva los cambios del usuario y las funcionalidades existentes. No modifiques University B, frontend ni otros servicios salvo autorización expresa.
- Identifica el prefijo global `/api`, puerto 3001, configuración de ValidationPipe y conexión real a PostgreSQL. Evita duplicar el prefijo. Comprueba que Docker esté activo.
- Presenta un diagnóstico y plan breve, luego ejecuta por fases. No inventes rutas, métodos, credenciales, resultados ni evidencias. Si falta acceso o hay un bloqueo, informa y continúa con lo verificable.
- No borres volúmenes, bases de datos, archivos ajenos ni cambios existentes. No uses reset --hard, force push, docker compose down -v ni limpiezas destructivas. No expongas secretos.

## 3. Parte teórica — 5 puntos
Crea `docs/valoracion01/teoria.md` como guía de estudio, con explicaciones claras, ejemplos del código real y preguntas de autoevaluación. El estudiante debe poder redactar sus propias respuestas y defenderlas.
1. Monolito frente a microservicios: diferencia, dos características de cada uno y motivo de servicios universitarios independientes en UniConnect.
2. Docker Compose: image, ports, environment, volumes; persistencia de PostgreSQL al eliminar el contenedor conservando y reutilizando el volumen.
3. ORM: finalidad e interacción NestJS → TypeORM → PostgreSQL.
4. Repository: problema que resuelve y cambios al sustituir TypeORM; mantener contrato y consumidores, implementar otro adaptador y cambiar proveedor, además de configuración de infraestructura cuando corresponda.
5. Analizar `constructor(@Inject(STUDENTS_REPOSITORY) private readonly repository: StudentsRepository) {}`: constructor, decorador, token, contrato, inyección de dependencias y principio de inversión de dependencias (DIP). Distinguir interfaz TypeScript de token disponible en ejecución.

## 4. Parte práctica — 15 puntos

### R1 — Módulo y persistencia (3 puntos)
Crear `internships` dentro de University A. Registrar módulo en AppModule y entidad mediante TypeOrmModule.forFeature. Usar tabla `internship_applications`.

| Campo | Tipo y restricción |
|---|---|
| id | entero, PK autogenerada |
| matricula | cadena obligatoria, estudiante existente |
| empresa | cadena obligatoria |
| area | cadena obligatoria |
| horas | entero obligatorio |
| modalidad | PRESENCIAL, REMOTA, HIBRIDA |
| estado | PENDIENTE, APROBADA, RECHAZADA; default PENDIENTE |
| fechaSolicitud | fecha y hora automática |

Usar `InternshipApplication` como nombre de entidad. Elegir relación por matrícula coherente con la entidad real; preferir FK a matrícula única si es compatible con el esquema existente. En cualquier caso validar existencia mediante el módulo students. Documentar la decisión. Respetar estrategia de migraciones existente; no activar synchronize indiscriminadamente. Verificar tabla y persistencia real.

### R2 — Registro y validación (4 puntos)
`POST /api/internships` debe retornar 201 y el registro persistido, con ID y fecha reales generados automáticamente.

```json
{"matricula":"UA-2026-001","empresa":"Soluciones Tecnologicas SCZ","area":"Desarrollo de Software","horas":240,"modalidad":"HIBRIDA"}
```

| Regla | Validación | HTTP propuesto |
|---|---|---|
| RN01 | matrícula existente | 404 |
| RN02 | estudiante ACTIVO | 422 |
| RN03 | semestre >= 5 | 422 |
| RN04 | promedio >= 80 | 422 |
| RN05 | horas enteras entre 120 y 480 inclusive | 400 |
| RN06 | empresa y área no vacías, incluso espacios | 400 |
| RN07 | no existe otra solicitud PENDIENTE o APROBADA para matrícula | 409 |

Validar DTO con class-validator y configuración coherente con la aplicación: tipos, obligatoriedad, enum, rangos y cadenas no vacías después de trim. No aceptar id, fecha ni estado controlados por cliente al crear. Usar mensajes explicativos. No confiar en valores académicos enviados por cliente. Reutilizar StudentsService o contrato público existente, ampliándolo mínimamente si no existe búsqueda por matrícula. No duplicar la lógica de estudiantes.

La verificación de duplicados debe consultar ambos estados bloqueantes. Una solicitud RECHAZADA no impide una nueva solicitud. Preferir una restricción única parcial de PostgreSQL sobre matrícula para estados bloqueantes, si es compatible con las migraciones existentes, y traducir la violación específica a 409; así se evitan carreras concurrentes. No convertir errores inesperados en falsos conflictos.

### R3 — Consultas y actualización (3 puntos)
| Método | Ruta | Resultado |
|---|---|---|
| GET | /api/internships | 200, lista |
| GET | /api/internships/:id | 200 o 404 |
| GET | /api/internships/student/:matricula | 200, lista filtrada |
| PATCH | /api/internships/:id/status | 200, registro actualizado |

PATCH recibe exclusivamente `{"estado":"APROBADA"}` o `{"estado":"RECHAZADA"}`. Solo se permite PENDIENTE → APROBADA o PENDIENTE → RECHAZADA. Cualquier cambio posterior, incluso repetir el estado terminal, devuelve 409. ID inexistente: 404. ID inválido o estado no permitido en DTO: 400. Proteger actualización concurrente mediante actualización condicional por estado pendiente o transacción apropiada. No implementar patrón State: no se exige. No añadir DELETE ni CRUD ajeno a la consigna.

### R4 — Repository (4 puntos)
Arquitectura orientativa (adaptar nombres al proyecto real):

```text
src/internships/
  internships.module.ts
  internships.controller.ts
  internships.service.ts
  dto/create-internship.dto.ts
  dto/update-internship-status.dto.ts
  entities/internship-application.entity.ts
  repository/internships.repository.interface.ts
  repository/typeorm-internships.repository.ts
```

- Controller: rutas, DTO, ParseIntPipe y delegación al servicio.
- Service: reglas académicas, duplicados, transiciones, excepciones HTTP y coordinación; sin inyectar Repository de TypeORM ni ejecutar SQL.
- Contrato: operaciones equivalentes a create, findAll, findById, findByMatricula, findBlockingByMatricula y actualización condicional de estado. Adaptar tipos a convenciones existentes.
- Implementación TypeORM: @InjectRepository, consultas y persistencia. Aislar detalles de infraestructura.
- Token `INTERNSHIPS_REPOSITORY` exportado desde el contrato; usar `@Inject(INTERNSHIPS_REPOSITORY)` en el servicio y `import type` para la interfaz si corresponde.
- Registrar proveedor `{ provide: INTERNSHIPS_REPOSITORY, useClass: TypeOrmInternshipsRepository }` usando la clase real, nunca su nombre como string. Importar StudentsModule y reutilizar sus exportaciones.
- No introducir patrones, frameworks ni capas innecesarias. Repository e inversión de dependencias son prioritarios.

### R5 — Git y demostración (1 punto)
Crear o reutilizar la rama `primer-parcial` sin sobrescribir cambios existentes. Registrar al menos tres commits reales, progresivos y verificables, por ejemplo:
1. `feat(internships): add module entity and repository`
2. `feat(internships): implement academic validation and status endpoints`
3. `test(internships): verify business rules and document Postman evidence`

No fabricar historial ni commits vacíos. Comprobar git diff y git log. No incluir .env, contraseñas, node_modules ni datos sensibles. Publicar rama en GitHub solo con autorización y acceso disponible; de lo contrario indicar `git push -u origin primer-parcial` como paso pendiente. No afirmar que se publicó sin comprobarlo.

## 5. Datos académicos de referencia
| Matrícula | Estudiante | Semestre | Promedio | Estado |
|---|---|---:|---:|---|
| UA-2026-001 | Carlos Perez | 7 | 85 | ACTIVO |
| UA-2026-002 | Maria Lopez | 5 | 92 | ACTIVO |
| UA-2026-003 | Luis Rojas | 3 | 76 | INACTIVO |
| UA-2026-004 | Ana Vargas | 10 | 88 | GRADUADO |

Inspeccionar registros existentes. Preparar seed idempotente de simulación para estos cuatro estudiantes si faltan, respetando campos obligatorios y restricciones únicas reales (documento, email, etc.). Los campos adicionales serán ficticios y documentados. No sobrescribir registros existentes ni borrar datos para hacer pasar pruebas. Usar entorno de pruebas aislado cuando haya conflictos o ejecuciones repetidas.

## 6. Matriz de pruebas obligatoria
Ejecutar contra la API real conectada a PostgreSQL, no únicamente mocks. Mantener orden y capturar IDs devueltos, sin asumir id=1. Para CP06 utilizar una matrícula académicamente elegible sin solicitud bloqueante o validar DTO antes de consultar duplicados.

| Caso | Operación | Esperado |
|---|---|---|
| CP01 | POST UA-2026-001, 240 horas | 201, PENDIENTE |
| CP02 | POST UA-2026-002, 180 horas | 201, PENDIENTE |
| CP03 | POST UA-2026-003 | rechazo 422 propuesto |
| CP04 | POST UA-2026-004 | rechazo 422 propuesto |
| CP05 | POST matrícula inexistente | 404 |
| CP06 | POST 80 horas | 400 |
| CP07 | segundo POST UA-2026-001 pendiente | 409 |
| CP08 | GET lista | 200 |
| CP09 | PATCH solicitud pendiente a APROBADA | 200 |
| CP10 | PATCH solicitud aprobada | 409 |
| CP11 | GET ID inexistente | 404 |
| CP12 | reiniciar aplicación y consultar ID anterior | mismos datos persistidos |

CP03 y CP04 admiten 400, 409 o 422 según consigna; justificar elección. Probar adicionalmente cada regla aislada (activo con semestre 4, activo con promedio 79.99), límites 120/480 y 5/80, 119/481, horas decimales, cadenas vacías o espacios, modalidad inválida, GET por matrícula, GET por ID existente, rechazo y nueva solicitud, duplicado aprobado, modificación de rechazada, PATCH inexistente, campos extra y concurrencia si se implementa protección. Usar fixtures independientes para no contaminar CP01–CP12.

## 7. Ejecución y evidencias
- Revisar scripts reales de package.json; ejecutar build, lint y pruebas disponibles. No declarar éxito si falla alguno; distinguir fallos preexistentes con evidencia.
- Crear pruebas unitarias del servicio con contrato simulado y pruebas de integración/e2e según herramientas existentes.
- Generar colección Postman v2.1 importable y entorno local con baseUrl `http://localhost:3001/api`, variables de IDs, cuerpos, pruebas de status y contenido. Incluir CP01–CP12 y consultas adicionales; CP12 requiere reinicio real entre solicitudes, no simularlo con un script Postman. Usar Newman solo si está disponible o se autoriza instalarlo.
- Verificar PostgreSQL con consulta de solo lectura a internship_applications. Reiniciar NestJS y consultar nuevamente; si se prueba reinicio de contenedor, conservar volumen. Registrar resultados antes/después.
- Guardar documentación en `docs/valoracion01/`: teoria.md, README.md, colección Postman, entorno sin secretos, matriz-pruebas.md y evidencias reales disponibles. README: arquitectura, comandos Windows/PowerShell, variables requeridas sin valores secretos, arranque Docker/API, seed, endpoints, reglas, decisiones y pasos de reproducción.
- Si no hay acceso a interfaz Postman, entregar colección y resultados reales HTTP obtenidos por CLI, indicando que capturas de Postman quedan pendientes. Nunca fabricar capturas ni resultados.

## 8. Criterio de finalización y reporte
| Rúbrica | Puntos | Evidencia requerida |
|---|---:|---|
| Teoría | 5 | cinco temas estudiados y defendibles |
| R1 | 3 | módulo, entidad, tabla, defaults, matrícula válida |
| R2 | 4 | POST y RN01–RN07 |
| R3 | 3 | cuatro endpoints y transiciones |
| R4 | 4 | contrato, TypeORM, token, separación y reutilización |
| R5 | 1 | rama, tres commits, Postman, persistencia |
| Total | 20 | verificación completa |

Al terminar, entregar resumen de archivos creados/modificados, decisiones arquitectónicas, comandos ejecutados, resultados de build/lint/tests, matriz CP01–CP12 con esperado/obtenido/evidencia/estado, commits y estado de publicación, y lista de pendientes. Clasificar cada requisito como VERIFICADO, FALLIDO o PENDIENTE; no confundir implementación con verificación. No afirmar 100% ni garantizar nota si existe algún requisito pendiente. Explicar el flujo Controller → Service → Repository → PostgreSQL y cómo defender las reglas de negocio ante preguntas del docente. Si el entorno impide una comprobación, indicar exactamente cómo reproducirla.
