# Seguimiento de Fase 4 — PetClinic Cloud

**Fecha de revisión:** 26 de noviembre de 2026  
**Rama base revisada:** `main`  
**Commit base:** `39973c7304706cfd92ff22ea204e34be62f8c677`  
**Repositorio:** https://github.com/SebastianFajardo/PetClinic

## 1. Fuentes revisadas

1. Guía de aprendizaje para el desarrollo del componente práctico — Fase 4, curso Proyecto de grado 202016907 (6 páginas).
2. `PetClinic_Cloud_Documento_Unificado_Fase4.pdf` (41 páginas).
3. Repositorio GitHub, README, configuración raíz, Docker Compose, workflow de CI y archivos representativos del backend y frontend.
4. Diagnóstico de brechas anterior, contrastado con el estado actual del repositorio.

**Fuente pendiente:** no se encontró en la biblioteca accesible un archivo independiente con la *Guía de actividades y Rúbrica de evaluación - Fase 4 Desarrollo de la propuesta Ingenieril*. La guía práctica disponible menciona esa rúbrica en el paso 5, pero sus seis páginas no contienen la matriz de criterios y puntajes de evaluación.

## 2. Requisitos verificables de la guía

La guía práctica establece:

- Ajustar el documento maestro entregado en la fase anterior, incorporando las recomendaciones del tutor y documentando las etapas de la metodología ágil.
- Fortalecer e implementar la metodología y el análisis de requerimientos para desarrollar un prototipo funcional con nivel de maduración tecnológica **TRL 5 como mínimo**.
- Publicar el código del proyecto en GitHub.
- Entregar un video de máximo diez minutos sobre el manejo y funcionamiento del prototipo; los participantes deben mantener la cámara encendida y aparecer durante toda la socialización.
- Trabajar colaborativamente, revisar el producto antes de entregarlo y presentar un único documento maestro por proyecto.
- Participar en el foro de discusión y realizar observaciones constructivas a los trabajos de los compañeros.

La guía fija la ventana de la actividad entre el 25 de octubre y el 22 de noviembre de 2026. La fecha de cierre indicada ya pasó; cualquier ampliación o reprogramación debe confirmarse con el tutor o el curso.

La guía no prescribe en sus seis páginas una tecnología concreta ni exige un identificador CP09. Los casos CP01–CP08 pertenecen al plan de pruebas del documento maestro; no deben presentarse como identificadores impuestos por la guía.

## 3. Estado actual del repositorio

### 3.1 Git y configuración

- Repositorio: https://github.com/SebastianFajardo/PetClinic
- Visibilidad comprobada: **público**.
- Rama predeterminada: `main`.
- Rama adicional existente: `develop/petclinic-cloud`.
- Comparación de referencias: `develop/petclinic-cloud` está 2 commits detrás de `main` y 0 commits adelante. Se toma `main` como referencia actual para este seguimiento.
- Commit de `main` consultado: `39973c7304706cfd92ff22ea204e34be62f8c677` (merge del PR #2).
- Estructura observada: monorepositorio con `apps/api`, `apps/web`, `docs`, `.github/workflows` y `docker-compose.yml`.
- El archivo `apps/web/tsconfig.tsbuildinfo` aparece entre los archivos incorporados por el PR #2; es un artefacto de compilación que conviene revisar y excluir del control de versiones si la configuración lo permite. No se elimina en este cambio.

### 3.2 Tecnologías observadas en el código

| Componente | Evidencia del repositorio |
|---|---|
| Backend | NestJS y TypeScript |
| Frontend | React, TypeScript y Vite |
| Base de datos | PostgreSQL |
| Persistencia | TypeORM |
| Autenticación | JWT y bcryptjs |
| Entorno local | Docker Compose, imagen PostgreSQL 17 |
| Pruebas backend | Jest |

La API configura el prefijo global `/api/v1`, validación global de DTO y guards globales de autenticación JWT y autorización por roles. El registro público crea usuarios con rol `assistant`; no permite que el solicitante se asigne un rol privilegiado.

El módulo principal del backend registra autenticación, propietarios, mascotas, historias clínicas, citas, tratamientos e inventario. No se encontró un módulo backend independiente de reportes en el registro de módulos consultado. La pantalla `ReportsPage` del frontend obtiene colecciones de seis servicios y calcula los indicadores en el cliente. Esto debe describirse como agregación del lado del frontend, no como un servicio de reportes independiente.

### 3.3 Pruebas y CI

- Jest está configurado en `apps/api/jest.config.js`.
- Se observaron pruebas de dominio para citas, inventario, historias clínicas, propietarios, mascotas y tratamientos.
- El workflow `.github/workflows/ci.yml` configura Node.js 22, ejecuta `npm install`, `npm run build` y las pruebas del workspace `@petclinic/api`.
- El workflow se activa con push a `main` o `develop/petclinic-cloud`, y con pull requests dirigidos a esas ramas. Un push a esta rama `work/*` no activa por sí solo ese workflow.
- No existe `package-lock.json` en la raíz (la consulta del archivo devolvió 404). Por tanto, la instalación de CI no está fijada mediante el lockfile de npm.
- Para el commit base consultado no se devolvieron estados de verificación ni ejecuciones de workflow asociadas. Esto no demuestra que el código falle; significa que en esta revisión no hay un resultado de CI que permita afirmar que build y pruebas pasaron.

**No se ejecutaron compilaciones ni pruebas locales en esta revisión.** La lectura remota de archivos y la existencia de pruebas no equivalen a una ejecución satisfactoria.

## 4. Brechas priorizadas frente a la guía y al documento maestro

| Prioridad | Brecha comprobada | Acción requerida |
|---|---|---|
| Crítica | La sección de diseño tecnológico del documento maestro todavía presenta Node.js con Express y MongoDB Atlas como propuesta pendiente; el repositorio implementa NestJS, React/Vite, PostgreSQL y TypeORM. | Actualizar el documento maestro para reflejar la arquitectura y las tecnologías reales. No describir como desplegado aquello que solo esté configurado localmente. |
| Crítica | El documento maestro indica que el prototipo no ha sido construido y deja TRL pendiente, mientras que GitHub ya contiene módulos de software. La existencia del código no demuestra TRL 5. | Sustituir el estado desactualizado por una descripción módulo por módulo y preparar validación integrada en un entorno pertinente. Mantener TRL como pendiente hasta contar con evidencia real y orientación del tutor. |
| Crítica | CP01–CP08 aparecen pendientes en el plan de pruebas del documento maestro; no hay resultados reales adjuntos en las fuentes revisadas. | Ejecutar los casos aplicables y registrar fecha, versión/commit, responsable, datos ficticios, resultado esperado, resultado obtenido, estado, defectos, correcciones y evidencia. No marcar como aprobado un caso no ejecutado. |
| Crítica | El diagnóstico de necesidades conserva tablas y campos de resultados sin diligenciar. El documento plantea al menos 30 participantes y un cuestionario de 18 preguntas. | Si el instrumento ya fue aplicado, incorporar base anonimizada, número real de respuestas válidas, perfiles, frecuencias, porcentajes, gráficos y análisis. Si no se aplicó, no inventar resultados y confirmar con el tutor cómo proceder dado el cierre indicado en la guía. |
| Alta | La descripción de Scrum presenta roles, artefactos y eventos como plan, pero no aporta actas ni resultados de Sprints ejecutados. | Registrar objetivos, backlog seleccionado, tareas, responsables, incremento, revisión, retrospectiva, acuerdos y commits reales de cada Sprint. |
| Alta | El documento maestro conserva pendiente el enlace del repositorio, aunque el repositorio existe y es público. | Incorporar https://github.com/SebastianFajardo/PetClinic en el anexo del documento maestro. Confirmar que el tutor pueda abrirlo. |
| Alta | El enlace del video permanece pendiente. | Grabar el video de máximo diez minutos con las cámaras encendidas durante toda la socialización e incorporar el enlace real. |
| Alta | No está disponible la rúbrica independiente mencionada por la guía. | Adjuntar el PDF oficial de la rúbrica para contrastar los criterios y puntajes exactos antes de cerrar la matriz de cumplimiento. |
| Media | CI no ofrece una ejecución verificable para el commit revisado y no hay lockfile npm. | Incorporar un lockfile generado con la versión de Node/npm acordada, revisar la instalación limpia y obtener una ejecución verde del workflow. |
| Media | `ReportsPage` calcula indicadores en el navegador a partir de listados de API. | Documentar la fuente de cada indicador y probar que los cálculos coincidan con los registros persistidos. No atribuirlos a un módulo backend de reportes. |
| Media | `apps/web/tsconfig.tsbuildinfo` está versionado. | Revisar `.gitignore` y la configuración de TypeScript; retirar el artefacto solo en un cambio separado y verificado. |

## 5. Evidencias que faltan para sustentar la entrega

1. Documento maestro actualizado y coherente con el código.
2. Retroalimentación de Fase 3 del tutor, para demostrar que fue atendida.
3. Rúbrica oficial independiente de Fase 4.
4. Evidencia del diagnóstico: instrumento aplicado, base anonimizada y análisis real de al menos 30 participantes, si esa actividad ya se realizó.
5. Matriz de trazabilidad entre RF/RNF/HU, módulos, criterios de aceptación, casos de prueba y evidencias.
6. Resultados ejecutados de CP01–CP08 y registro de defectos/correcciones.
7. Evidencia reproducible de build, pruebas automatizadas y pruebas integrales.
8. Evidencia de validación del prototipo integrado en un entorno pertinente para evaluar TRL 5.
9. Registro real de Sprints y commits relacionados.
10. Enlace del video final, con duración y condiciones solicitadas por la guía.
11. Evidencia de participación en el foro, según las instrucciones del curso.

## 6. Límites y solicitudes de insumos

Los documentos disponibles permiten revisar requisitos y estado del repositorio, pero no permiten completar ni certificar resultados empíricos. Para actualizar el documento maestro sin reconstruir información ni inventar evidencias se necesitan:

- El PDF independiente de la **Rúbrica de evaluación Fase 4**.
- El archivo editable DOCX del documento maestro; actualmente solo está disponible el PDF de 41 páginas.
- La retroalimentación del tutor correspondiente a Fase 3.
- La base anonimizada y los resultados del cuestionario, si ya se aplicó.
- Actas o registros reales de Sprints.
- Evidencias de ejecución y validación del prototipo, y el enlace del video cuando exista.

## 7. Trabajo realizado en esta revisión

- Se contrastó la guía práctica con el documento unificado y el repositorio.
- Se verificaron la visibilidad y rama predeterminada del repositorio, las referencias Git disponibles, el stack, los módulos principales, el frontend de reportes, la configuración de CI y la existencia de pruebas de dominio.
- Se preparó este seguimiento en una rama independiente basada en `main`.
- No se modificó `main`, no se hizo merge, no se creó un despliegue y no se alteró ni eliminó código existente.
- No se ejecutaron pruebas, migraciones ni validaciones de usuario; no se declara TRL 5.

## 8. Siguiente paso recomendado

Obtener la rúbrica oficial y el DOCX editable del documento maestro. En paralelo, preparar una ejecución reproducible del proyecto desde un checkout limpio para ejecutar build y pruebas; después completar la matriz CP01–CP08 y recopilar evidencia de validación integrada antes de evaluar TRL 5.
