# Seguimiento de Fase 4 — PetClinic Cloud

**Fecha de revisión:** 3 de diciembre de 2026  
**Rama de trabajo:** `work/phase4-followup-2026-12-03`  
**Rama de continuidad:** `work/phase4-followup-2026-11-26`  
**Repositorio:** https://github.com/SebastianFajardo/PetClinic

## 1. Fuentes consultadas

- Guía oficial disponible: *Guía de aprendizaje para el desarrollo del componente práctico — Fase 4 — Práctica Simulada*, curso Proyecto de grado 202016907, 6 páginas.
- Documento unificado: `PetClinic_Cloud_Documento_Unificado_Fase4.pdf`, 41 páginas.
- Repositorio GitHub: README, configuración raíz, paquetes de API y web, estructura de `apps/api`, `apps/web`, `docs`, workflow de CI y ramas.
- Seguimiento anterior: `docs/seguimiento-fase-4-2026-11-26.md`.
- Diagnóstico: `docs/diagnostico-brechas-fase-4.md`.

**Documento todavía faltante:** la guía práctica remite a una *Guía de actividades y Rúbrica de evaluación - Fase 4 Desarrollo de la propuesta Ingenieril*, pero ese PDF independiente no aparece entre los archivos accesibles. Se necesita adjuntar ese archivo para contrastar los criterios y puntajes exactos. No se sustituyó por una rúbrica supuesta.

## 2. Requisitos académicos confirmados

La guía práctica exige: (1) ajustar el documento maestro con la retroalimentación de Fase 3 y documentar las etapas de la metodología ágil; (2) implementar un prototipo funcional con TRL 5 como mínimo; (3) publicar el código en GitHub; y (4) entregar un video de máximo diez minutos en el que todos los participantes aparezcan con cámara encendida durante la socialización. También solicita un único documento maestro por proyecto y participación en el foro.

La ventana indicada por la guía fue del 25 de octubre al 22 de noviembre de 2026. Ya terminó al corte de esta revisión. Cualquier extensión o mecanismo de entrega posterior debe confirmarse con el tutor/curso.

El documento unificado define el alcance del prototipo: autenticación y roles, propietarios, mascotas, historias clínicas, citas, tratamientos, inventario e informes básicos. Excluye diagnóstico automático y sustitución del criterio veterinario; las pruebas deben usar datos ficticios. Plantea un cuestionario de al menos 15 preguntas y muestra mínima de 30 participantes. Sus apartados de diagnóstico deben diligenciarse con datos reales, no estimaciones.

## 3. Estado del repositorio y ramas

- Repositorio público: https://github.com/SebastianFajardo/PetClinic
- Rama predeterminada: `main`, commit observado `39973c7304706cfd92ff22ea204e34be62f8c677`.
- `develop/petclinic-cloud`: 2 commits detrás de `main`, 0 adelante.
- `work/phase4-followup-2026-11-26`: 1 commit adelante de `main`, 0 detrás; contiene el seguimiento anterior.
- Se creó `work/phase4-followup-2026-12-03` a partir de la rama de continuidad anterior. No se modificó `main`, no se hizo merge y no se desplegó nada.

## 4. Stack y estructura observados

El README y los manifiestos confirman:

| Componente | Tecnología |
|---|---|
| API | NestJS, TypeScript |
| Web | React, TypeScript, Vite |
| Base de datos | PostgreSQL |
| Persistencia | TypeORM |
| Autenticación | JWT y bcryptjs |
| Pruebas API | Jest |
| Entorno local | Docker Compose |

La raíz es un workspace npm con `apps/api` y `apps/web`. Los scripts raíz ofrecen `dev:api`, `dev:web`, `build`, `lint` y `test`. El paquete web define build con `tsc -b && vite build`; el paquete API define build Nest y pruebas Jest.

El README enumera módulos de propietarios, mascotas, citas, historias clínicas, tratamientos, inventario e informes. El seguimiento anterior advierte que los indicadores de informes se agregan en el cliente y que no se había identificado un módulo backend independiente de reportes; esta distinción debe mantenerse al describir la arquitectura.

## 5. Verificación CI actualizada

Se consultó la colección de ejecuciones de GitHub Actions, que devuelve 193 ejecuciones históricas. Las ejecuciones más recientes visibles corresponden al 19 de noviembre de 2026:

- Push de `main`, commit `39973c7304706cfd92ff22ea204e34be62f8c677`: **success**. [Ver ejecución](https://github.com/SebastianFajardo/PetClinic/actions/runs/44598715619).
- Pull request de `develop/petclinic-cloud`, commit `fb7ccbad6becd478b2741edc55bf52f8d97c2d09`: **success**. [Ver ejecución](https://github.com/SebastianFajardo/PetClinic/actions/runs/44598680079).

Esto corrige la incertidumbre del seguimiento anterior: sí hay ejecuciones exitosas del workflow en esos commits. No son ejecuciones del commit nuevo de esta rama ni prueban el estado de cambios posteriores al 19 de noviembre. El workflow ejecuta Node 22, `npm install`, `npm run build` y `npm run test --workspace @petclinic/api`. No ejecuta lint ni pruebas del frontend. No se observó `package-lock.json` en la raíz, por lo que la instalación no está fijada por lockfile.

No se ejecutaron pruebas locales, migraciones ni validaciones manuales durante esta revisión. La existencia de ejecuciones verdes antiguas no equivale a verificar el commit de esta rama.

## 6. Diagnóstico priorizado

| Prioridad | Brecha | Acción concreta |
|---|---|---|
| Crítica | Documento maestro aún describe tecnologías propuestas (Express/MongoDB) distintas del stack implementado. | Actualizar el DOCX maestro usando NestJS, React/Vite, PostgreSQL y TypeORM; validar cada afirmación contra el código. |
| Crítica | Documento maestro deja el prototipo como no construido y TRL pendiente; el repositorio contiene implementación, pero no evidencia de validación TRL 5. | Documentar estado real por módulo y preparar validación integrada en entorno pertinente. No declarar TRL 5 sin registros y resultados verificables. |
| Crítica | Matriz CP01–CP08 sin resultados reales en el documento consultado. | Ejecutar los casos aplicables y registrar fecha, commit, responsable, datos ficticios, esperado, obtenido, estado, defectos y evidencia. |
| Crítica | Diagnóstico de usuarios sin resultados diligenciados; el documento exige al menos 30 participantes. | Incorporar base anonimizada, conteos, perfiles, frecuencias, porcentajes y análisis solo si el instrumento fue aplicado. |
| Alta | No hay registro verificable de Sprints ejecutados en los archivos consultados. | Incorporar actas reales, objetivos, backlog, incremento, revisión, retrospectiva, acuerdos y commits. |
| Alta | Falta la rúbrica independiente y retroalimentación del tutor de Fase 3. | Adjuntar ambos insumos para cerrar trazabilidad de evaluación y mejoras. |
| Alta | Documento maestro conserva pendiente el enlace del video. | Grabar video ≤10 minutos con todos los participantes visibles y añadir enlace real. |
| Media | Workflow no ejecuta lint ni pruebas del frontend y no se observa lockfile npm. | En una tarea posterior, revisar instalación reproducible y ampliar CI con verificaciones acordadas, sin cambiar tecnología ni scripts sin validación. |
| Media | Artefacto `apps/web/tsconfig.tsbuildinfo` aparece versionado según el inventario anterior. | Revisar configuración y `.gitignore`; tratar su retiro como cambio independiente con verificación. |

## 7. Trabajo realizado en esta ejecución

- Se releyeron las dos fuentes académicas accesibles y el seguimiento previo.
- Se inspeccionaron README, manifiestos npm, estructura de aplicaciones, configuración CI y ramas.
- Se verificaron dos ejecuciones exitosas de CI del 19 de noviembre de 2026.
- Se creó esta rama de trabajo desde `work/phase4-followup-2026-11-26`.
- Se preparó este informe de seguimiento como nuevo artefacto documental.
- No se modificó código funcional, no se ejecutaron pruebas locales y no se asignó nivel TRL.

## 8. Insumos requeridos para avanzar sin inventar información

1. PDF independiente de la rúbrica de evaluación Fase 4.
2. DOCX editable del documento maestro de 41 páginas.
3. Retroalimentación del tutor de Fase 3.
4. Base anonimizada y resultados del cuestionario, si ya se aplicó.
5. Actas o registros reales de Sprints.
6. Evidencias de pruebas integrales y entorno de validación, si existen.
7. Enlace del video cuando esté grabado.

## 9. Siguiente paso técnico

Obtener un checkout reproducible de esta rama y ejecutar instalación limpia, build y pruebas disponibles. Registrar por separado cada comando, resultado y commit; luego completar la matriz de pruebas con resultados reales.