# Guia desarrollo con IA	

::: warning Avís important
Esta guía está basada en mi experiencia desarrollando con agentes y en directrices que he ido aprendido de diferentes fuentes. No soy ningún experto en la materia. Seguramente existen formas mejores de hacerlo, quedáos con aquellas cosas que penséis que os puedan servir.
:::

## 1. Preparando el proyecto


A la hora de empezar un proyecto, lo suelo hacer preparando un prompt de generación de archivos de contexto. Para ello lo hago en dos pasos.

En primer lugar, a partir de los requisitos de mi proyecto, genero un primer prompt. Siempre se lo paso al mejor modelo que tengo disponible. Actualmente creo que son DeepSeek V4.1 Flash) y Claude (con Sonnet 5.5).

Una plantilla de esto podría ser:

```
Estoy preparando un prompt para pasarle a un agente de programación. Quiero que me ayudes a completarlo:

# Objetivo
El objetivo de la aplicación objetivo es ...

Por ejemplo, ... (aquí podéis detallar casos de uso)

# Base de Datos

Esta es la estructura de la base de datos será ...
 

# Tecnologías

Las tecnologías a utilizar serán ... para el frontend. Si lo consideras oportuno puedes utilizar frameworks de CSS o JS.

Para el backend ...

El entorno de desarrollo será utilizando ... (Docker, servidor VPS, ...)

Es importante que siempre utilices las últimas versiones estables y utilizar los estándares de desarrollo más actualizados.

# Diseño

- Quiero que tenga un estilo similar a ... (webs de ejemplo)

- Debe tener una experiencia de usuario fluida. 

- Debe estar correctamente adaptada tanto para móvil como para escritorio.

- Los colores principales son: (lista de colors en hexadecimal)


# Requisitos

1.
2.
3.
...

# Test
La seguridad es muy importante en esta aplicación.
Realiza tests de cada tarea, comprobando casos extremos.

# Dudas
(plantea aquí tus dudas sobre la arquitectura, diseño, ...)

Hazme las preguntas que consideres necesarias para asegurarte de que has entendido correctamente el proyecto.

```
Después de contestar a las preguntas que realizará el modelo, generará un primer prompt: `prompt_requisitos.md`

A continuación, inicio una nueva conversación con un modelo como el anterior. Le adjunto el `prompt_requisitos.md` y le indico lo siguiente:

```
Te adjunto el prompt de mi próximo proyecto.

Tu rol es el de un desarrollador web senior.

Utilizas los últimos estándares de desarrollo web.

Trabajas con agentes.

Quiero que generes los archivos necesarios para pasar las tareas a los agentes, por ejemplo, puedes crear un tasks.md o un context.md.

Antes de hacerlo, hazme las preguntas que consideres.
```

Aquí no preguntará tanto y será más sobre la forma en la que se utilizarán los agentes.

Posteriormente, generará una serie de archivos de contexto que pondremos en la raíz de nuestro proyecto. Normalmente genera:

- `AGENTS.md`
- `context.md`
- `tasks.md`
- `security.md`
- `design and ux.md`
- `tests.md`
- `progress.md`
- `decissions.md`

## 2. Trabajando en el código

### Modo de trabajo: plan y build

La siguiente fase es la de empezar a picar código. Para ello elegís con qué entorno de desarrollo queréis hacerlo:

- Visual Studio Code 
- Visual Studio Code + extensión (Antigravity, Opencode, ...)
- Directamente en la terminal con opencode, Claude Code o similar
- Otros IDEs como Cursor o Codex

Si utilizáis opencode, tiene la opción de trabajar en modo /plan y modo /build. En el modo plan solo leerá contexto y explicará que hará. En el modo build, es cuando empezará a crear el código.

Si vuestra herramienta de desarrollo no tiene la opción de seleccionar el modo de trabajo, se lo podéis indicar vosotros. Por ejemplo, `continua con la siguiente tarea. No implementes nada, dime cuáles serán los pasos que seguirás.` o `no implementes código hasta que haya validado los pasos que realizarás a continuación`.

### Sesiones: una tarea por sesión

Los nuevos modelos permiten unos contextos mucho más grandes, así que no estoy seguro de si se debe continuar haciendo esto.

Normalmente empiezo cada sesión diciendo: `Los los archivos de contexto y avísame cuando hayas finalizado`. Posteriormente le digo `Vas a proceder con la tarea X. Dime cuál es el plan que tienes previso. Todavía no implementes nada`. Si todo encaja, le digo que lo implemente. 

Cuando acaba una tarea, que normalmente es cuando todos los tests pasan. Creo una nueva sesión y empiezo de nuevo.

## 3. Otras consideraciones

- Si el proyecto lo estáis haciendo en Laravel, recordarle al agente que utilizáis Sail y que debe installar Laravel Booster, que es un MCP. Tenéis más información de esto en los apuntes del curso.
- Es importante que después de implementar cada tarea, hagáis un commit. Lo decir que lo haga el agente. 
- Para la implementación un modelo que funciona muy bien y consume muy poco es DeepSeek V4.1 Flash
