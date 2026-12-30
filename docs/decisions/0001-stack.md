# ADR 0001: Herramientas necesarias para la realización del proyecto

## Fecha y estado

- **Fecha:** 30/12/2026
- **Estado:** Aceptado

## Contexto

El proyecto necesita una base de datos donde guardar los datos del usuario, una API para conectar lo que corre en local con lo que se muestra en la web, un lenguaje de programación principal para el backend y otras herramientas que se irán probando a medida que avance el proyecto.

## Decisión

Se usarán las siguientes herramientas en el proyecto. Fueron elegidas por recomendación, y su utilidad se validará en las distintas fases del proyecto.

- **Python 3.12:** es el lenguaje de programación que mejor domino y el que tiene más librerías de visualización de datos.
- **uv:** un gestor de paquetes y de proyectos de Python extremadamente rápido.
- **ruff:** formateador de código, *linter* y ordenador de importaciones (como isort) a la vez. Es decir, ayuda a corregir errores, a borrar variables o librerías no usadas y a ordenar las importaciones alfabéticamente.
- **pytest:** para escribir y ejecutar pruebas.
- **SQLite y PostgreSQL:** bases de datos relacionales, de código abierto y gratuitas. SQLite sirve para tener la base de datos en local al principio; PostgreSQL, para llevarla después a un servidor. Los datos no cambian de formato, pero necesito cruzarlos para hacer los análisis correspondientes: errores frecuentes, valoración promedio, ejercicios realizados en total, etc.
- **FastAPI:** para crear la API que conecta lo que corre en local con lo que se muestra en la web.

## Consecuencias y posibles alternativas

- **Python 3.12:** se pierde la velocidad y la eficiencia de lenguajes como C++.
- **uv:** quien quiera probar el proyecto tiene que instalar uv en su equipo. La alternativa más habitual es pip, que es mucho más lento.
- **ruff:** evita instalar tres herramientas por separado (Black, Flake8 e isort).
- **pytest:** probablemente tendré que aprender a usar *plugins*.
- **SQLite:** no permite implementar el modo profesor; por eso, más adelante se pasará a PostgreSQL, una base de datos más robusta. No se usó MongoDB ni otras bases de datos no relacionales porque los datos que recopila la aplicación no cambian de formato con frecuencia y, además, hay que cruzar información.
