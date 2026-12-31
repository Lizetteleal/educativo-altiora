# Educativo Altiora

**Plataforma de análisis, diseño y evaluación curricular para bachillerato**

[**Abrir la plataforma**](https://lizetteleal.github.io/educativo-altiora/) · https://lizetteleal.github.io/educativo-altiora/

Educativo Altiora es una institución ficticia de nivel bachillerato. Desarrollé esta plataforma para relacionar las necesidades de aprendizaje del alumnado con las competencias del plan de estudios, elegir estrategias de enseñanza y revisar los resultados de evaluación.

- **Autora e integrante única del equipo** — Lizette Arroyo Leal
- **Programa** — Maestría en Innovación Docente
- **Asignatura** — Proyectos Institucionales y Concreción Curricular

> [!IMPORTANT]
> Esta demostración utiliza datos ficticios. La aplicación web permite el acceso público y ofrece funciones de edición. Usa únicamente registros de prueba y evita ingresar información personal de estudiantes.

## Módulos de la plataforma

Desde [Inicio](https://lizetteleal.github.io/educativo-altiora/) puedes comprobar la conexión con Google Sheets, consultar el total de registros de cada tabla principal y acceder al formulario de administración.

| Módulo | ¿Qué permite hacer? |
| --- | --- |
| [Alumnos](https://lizetteleal.github.io/educativo-altiora/alumnos.html) | Consultar el desempeño por competencia, filtrar por grupo o necesidad de atención y registrar adaptaciones curriculares. |
| [Estrategias pedagógicas](https://lizetteleal.github.io/educativo-altiora/estrategias.html) | Buscar, agregar y editar actividades vinculadas con una competencia y una asignatura. Cada estrategia incluye propósito, recursos y criterio de evaluación. |
| [Evaluación](https://lizetteleal.github.io/educativo-altiora/evaluacion.html) | Consultar indicadores, aplicar una rúbrica de cuatro niveles y analizar resultados por grupo, competencia y periodo. Permite descargar un archivo CSV. |
| [Plan de estudios](https://lizetteleal.github.io/educativo-altiora/plan-estudios.html) | Explorar una matriz que muestra en qué asignaturas se trabaja cada competencia y filtrar la consulta por semestre. |
| [Formación docente](https://lizetteleal.github.io/educativo-altiora/formacion.html) | Identificar cursos de actualización relacionados con las competencias y asignaturas que imparte el personal docente. |

## Cómo se relacionan los módulos

Los identificadores permiten seguir una misma competencia a lo largo del proyecto. Por ejemplo, si un grupo requiere apoyo en competencia digital, el recorrido sería el siguiente.

1. En **Alumnos**, revisar el desempeño del grupo e identificar quién necesita apoyo.
2. En **Plan de estudios**, localizar las asignaturas donde se trabaja esa competencia.
3. En **Estrategias pedagógicas**, elegir una actividad y consultar el criterio con el que se valorará el aprendizaje.
4. En **Evaluación**, registrar el nivel alcanzado por cada estudiante y comparar los resultados del grupo.
5. En **Formación docente**, buscar un curso que ayude a mejorar la enseñanza de esa competencia.

La relación entre los registros se establece mediante `ID_ALUMNO`, `ID_COMPETENCIA` e `ID_ASIGNATURA`. Compartir identificadores permite comparar los datos entre módulos, aunque cada página puede utilizar una fuente distinta.

## Conexión y almacenamiento

GitHub Pages publica las seis páginas HTML. El código JavaScript de Inicio, Alumnos y Estrategias envía solicitudes a una aplicación web de Google Apps Script. Esta consulta las pestañas de Google Sheets y responde en formato JSON. Las consultas utilizan GET y los formularios de alta y edición utilizan POST.

| Página | Origen y destino de los datos |
| --- | --- |
| Inicio | Consulta las tablas principales de Google Sheets. El formulario de administración permite enviar altas y cambios a la hoja. |
| Alumnos y Estrategias | Consultan Google Sheets y ofrecen formularios para agregar o editar registros. En Estrategias, si falla la conexión, se muestran ejemplos locales o la última consulta y se deshabilita el guardado. |
| Evaluación | Usa datos de ejemplo integrados en la página. Las nuevas capturas se guardan en el navegador cuando el almacenamiento local está disponible. |
| Plan de estudios y Formación docente | Consultan datos integrados en sus archivos HTML. Los cambios en Google Sheets no se reflejan automáticamente en estas páginas. |

**Para conservar las evaluaciones**, usa *Descargar CSV completo* antes de cambiar de navegador, de equipo o de borrar los datos de navegación. Las capturas del módulo Evaluación no se sincronizan automáticamente con el conteo de Inicio.

## Fuentes y referencias (APA 7.ª edición)

GitHub. (s. f.). *¿Qué es GitHub Pages?* Documentación de GitHub. https://docs.github.com/es/pages/getting-started-with-github-pages/what-is-github-pages

Google. (2026a, 3 de septiembre). *Extend Google Sheets*. Google for Developers. https://developers.google.com/apps-script/guides/sheets

Google. (2026b, 3 de septiembre). *Web apps*. Google for Developers. https://developers.google.com/apps-script/guides/web
