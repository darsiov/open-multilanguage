# Herramientas necesarias para la realización del proyecto.

## Fecha y estado



## Contexto

El proyecto necesita una base de datos donde guardar los datos del usuario, una API para conectar lo que corra en local y lo que muestre la web, un lenguaje de programación predeterminado para el backend y demás herramientas que se irán probando a medida que se avance en el proyecto.


## Decisión

Se implementarán las siguientes herramientas al proyecto:

### Herramientas

Las herramientas fueron elegidas por recomendación, se validará su utilidad en las distintas fases del proyecto.

 - Python 3.12: El lenguaje de programación que mejor domino y tiene más librerias de visualización de datos. 
 - uv: Un paquete de Python y manejador de proyectos extremadamente rápido.
 - ruff: Es un formateador de código, lint e isort a la vez, es decir, te ayuda a corregir errores, borrar variables o librerias no usadas además de ordenarlas alfabeticamente.
 - pytest: Para escribir y ejecutar pruebas.
 - SQLite y PostgreSQL: La base de datos relacional de codigo abierto y gratuito, útil para tener una base de datos local y luego en un servidor. Mis datos no cambian de formato, sin embargo necesito cruzarlos para hacer un análisis correspondiente, errores frecuentes, valoración promedio, ejercicios realizados en totalidad, etc. 
 - FastAPI: Para crear la API que conecta lo que corra en local y lo que muestre la web.

## Consecuencias y posibles alternativas

- Python 3.12: Se pierde la velocidad y eficiencia de lenguajes como C++.
- uv: Un tercero tiene que instalar uv localmente si quiere probar el proyecto, la alternativa más usual es pip, que es mucho más lenta.
- ruff: se ahorra instalar 3 herramientas como Black+Flake8+isort.
- pytest: Probablemente tendré que aprender Plugins.
- SQLite: No se podría implementar la herramienta de los profesores, una buena alternativa es PostgreSQL, una base de datos más robusta, por último, no se uso MongoDB u otras bases de datos no relacionales ya que los datos a recopilar en esta aplicación no cambian de formato frecuentemente y más aún, se necesita cruzar información.


