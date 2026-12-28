# Plan: estructura de "Open Multilanguage"

## Contexto

Estado al 20-12-2026: el repositorio está en GitHub (`darsiov/open-multilanguage`, rama `main`) con un README provisional y este plan. La Fase 0 está en curso: todavía faltan la visión, la licencia, el learning log y la configuración de Python y del CI.

El proyecto tiene dos objetivos, en este orden:

1. **Carrera (prioridad):** construir un portafolio que sirva para puestos junior de **datos y de backend en Python**, dependiendo cada vez menos de Claude.
2. **Producto:** una app gratuita y de código abierto para aprender idiomas por cuenta propia, con un tutor de IA personalizado y un modo para profesores.

Decisiones tomadas:

- **Rol objetivo:** datos y backend en Python.
- **Proyectos:** Open Multilanguage **absorbe** la tarea de Notion "Proyecto de datos: análisis de mis lecciones de inglés". Esa tarea pasa a ser la Fase 1 y su "tutor con la API de Claude" pasa a ser la Fase 4.
- **IA (2026-12-25):** solo modelos locales; ningún dato se envía a empresas de IA. Queda detrás de una interfaz. El modelo y la herramienta para ejecutarlo se deciden en la Fase 4 con un ADR.
- **Alcance (2026-12-25):** inglés, francés, alemán y portugués. No enseña idiomas con alfabeto no latino, no desarrolla la expresión oral y no certifica el nivel. Detalle en `docs/vision.md`.
- **Demo (2026-12-25):** habrá una demo pública para el portafolio, con datos falsos y tutor simulado. Se hace en la Fase 6.
- **Pendiente:** cómo accede el profesor a los datos del alumno si la app corre en local. Se decide a más tardar en la Fase 5.
- **Método:** mixto. Ver "Reglas de trabajo".

**La idea central:** los datos de tus propias lecciones (errores, vocabulario, sesiones) son la base de la app. El tutor es "personalizado" porque usa ese historial. Así, el análisis de datos y el backend forman un solo proyecto coherente que se puede contar bien en una entrevista.

## Reglas de trabajo (cómo usar a Claude sin depender de él)

| Lo escribes tú (Claude solo da pasos, pistas y revisión) | Claude puede generarlo (y te lo explica) |
|---|---|
| Esquema SQL, consultas, modelo de datos | `pyproject.toml`, `.gitignore`, configuración de ruff y pytest |
| Lógica de dominio (repetición espaciada, perfil de errores) | Flujo de CI en GitHub Actions, Dockerfile |
| Endpoints de la API y sus tests | Plantillas de README, de issues y de PR |
| Análisis con pandas y conclusiones | Plantillas de HTML/CSS |
| Prompts del tutor y decisiones de diseño (ADR) | Datos de ejemplo falsos o anonimizados |
| Contenido de `docs/vision.md` | Correcciones de estilo de tus documentos, sin cambiar el contenido |

- Cada tarea es un **issue de GitHub** con una etiqueta `tú` o `asistido`.
- Antes de pedir ayuda, intentas al menos 20–30 minutos con la documentación oficial.
- `docs/learning-log.md`: una entrada corta por sesión que dice qué aprendiste, dónde te atascaste y qué le pediste a Claude. Sirve como evidencia y para preparar entrevistas.
- Regla de oro (la misma de tu Notion): todo lo que esté en el repo tienes que poder explicarlo sin ayuda.

## Stack

- **Python 3.12** con **uv** (entorno y dependencias), **ruff** (lint y formato), **pytest**.
- **SQL:** primero SQLite con SQL escrito a mano; después PostgreSQL con Docker en la Fase 3. SQLAlchemy solo después de dominar el SQL a mano.
- **Análisis:** pandas, Jupyter y un dashboard en Looker Studio o Power BI. Más adelante, una página de estadísticas dentro de la app.
- **Backend:** FastAPI y Pydantic.
- **Frontend:** mínimo, con Jinja2 y HTMX. Así no hace falta aprender un framework de JavaScript y el foco se queda en Python.
- **IA:** una interfaz `TutorProvider` con un `FakeProvider` para los tests. El proveedor real será un modelo local; cuál y con qué herramienta (por ejemplo, Ollama) se decide en la Fase 4.
- **Licencia:** AGPL-3.0. Es libre y evita que alguien ofrezca la app como servicio cerrado. Si prefieres algo más simple, MIT. Se decide en la Fase 0.
- El README principal va en inglés y hay un `README.es.md`.

## Estructura del repositorio

```
open-multilanguage/
├── README.md / README.es.md / LICENSE / pyproject.toml / .gitignore
├── docs/
│   ├── vision.md            # para quién es, qué problema resuelve y qué NO hace
│   ├── decisions/           # ADRs: 0001-stack.md, 0002-licencia.md, ...
│   └── learning-log.md
├── data/
│   ├── raw/                 # ignorado por git (tus datos reales)
│   └── sample/              # datos anonimizados que sí se publican
├── sql/
│   ├── schema.sql
│   └── queries/             # 01_errores_frecuentes.sql, ...
├── analysis/                # notebooks de pandas
├── src/open_multilanguage/
│   ├── db/                  # conexión y repositorios
│   ├── domain/              # lecciones, errores, vocabulario, repetición espaciada
│   ├── etl/                 # limpiar y cargar el CSV
│   ├── tutor/               # TutorProvider, prompts, contexto del alumno
│   ├── api/                 # FastAPI
│   └── web/                 # plantillas Jinja2 y HTMX
├── tests/
└── .github/workflows/ci.yml
```

## Fases (cada una termina con algo que se puede mostrar)

**Fase 0: Fundamentos (≈1 semana)**
`git init`, repositorio público en GitHub, licencia, `docs/vision.md` (lo escribes tú), ADR 0001 (stack), uv, ruff, pytest y CI en verde con un test trivial.
*Para el CV:* Git, flujo con issues y PRs, CI.

**Fase 1: Datos de tus lecciones (= Fase 1 de tu Notion)**
Exportar Sheets a CSV, revisarlo con awk, diseñar `sql/schema.sql` (lo diseñas tú y Claude lo revisa), escribir de 10 a 15 consultas con preguntas reales, notebook en pandas, dashboard y versión anonimizada en `data/sample/`.
*Para el CV:* SQL, pandas, visualización y storytelling con datos.

**Fase 2: ETL y núcleo del dominio**
`etl/` carga y limpia el CSV de forma automática y con tests. En `domain/` va la repetición espaciada (algoritmo SM-2, escrito por ti) y el "perfil de errores" del alumno.
*Para el CV:* código Python testeado, diseño de módulos.

**Fase 3: API backend**
FastAPI con CRUD de lecciones, errores y vocabulario, más un endpoint de "repasos de hoy". Migración a PostgreSQL con Docker Compose y tests de la API.
*Para el CV:* APIs REST, PostgreSQL, Docker.

**Fase 4: Tutor de IA**
ADR sobre el modelo local y la herramienta para ejecutarlo, incluidos los requisitos mínimos de hardware, e implementación del `TutorProvider`. El tutor recibe tu perfil de errores y los repasos pendientes como contexto. Reglas de IA responsable: los datos se quedan siempre en local, se informa con transparencia qué computadora hace falta y el tutor corrige y explica en lugar de hacer la tarea.
*Para el CV:* integración con LLMs, diseño de prompts y evaluación.

**Fase 5: Modo profesor**
Decidir cómo accede el profesor a los datos del alumno. Grupos y alumnos. El profesor ve el progreso y los errores comunes del grupo reutilizando las consultas de la Fase 1, y puede exportar.
*Para el CV:* autenticación, roles, analítica aplicada.

**Fase 6: Publicación**
Demo pública para el portafolio, con datos falsos y el tutor simulado (`FakeProvider`): no usa IA real ni expone datos de nadie, y lo avisa en pantalla. La app completa se instala y corre en local.
Facilitar la instalación para que pueda hacerla alguien que no sabe usar la terminal, porque la idea también es democratizar el aprendizaje de idiomas con alfabeto latino. Cómo hacerlo se decide en esta fase.
Además, `CONTRIBUTING.md`, capturas en el README, una publicación o artículo contando el proyecto y la honestidad sobre sus límites (es un piloto con un solo alumno, como ya anotaste en Notion).

## Primeros pasos concretos (después de aprobar)

1. Guardar en memoria las decisiones (rol objetivo, método mixto, proyecto unificado, proveedor pendiente).
2. Con tu permiso, actualizar la página de Notion para que apunte a este plan unificado.
3. Fase 0: tú haces `git init`, creas el repositorio en GitHub y escribes `docs/vision.md`. Claude genera `pyproject.toml`, `.gitignore` y `ci.yml`, y te los explica línea por línea.
4. Crear los issues de las Fases 0 y 1 en GitHub con sus etiquetas.

## Verificación (criterio de "fase terminada")

- CI en verde (`uv run ruff check`, `uv run pytest`).
- El README de la fase explica qué se hizo y muestra cómo ejecutarlo.
- Entrada en `learning-log.md`.
- Prueba de entrevista: Claude te hace 3 o 4 preguntas sobre el código de la fase y las respondes sin mirar.
