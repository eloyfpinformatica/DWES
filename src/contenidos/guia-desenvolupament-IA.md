# Guía de desarrollo con IA

::: warning Aviso importante
Esta guía está basada en mi experiencia desarrollando con agentes y en directrices que he ido aprendiendo de diferentes fuentes. No soy ningún experto en la materia. Seguramente existen formas mejores de hacerlo, quedaos con aquellas cosas que penséis que os puedan servir.
:::

## 1. Preparando el proyecto

A la hora de empezar un proyecto, lo suelo hacer preparando un prompt de generación de archivos de contexto. Para ello lo hago en dos pasos.

En primer lugar, a partir de los requisitos de mi proyecto, genero un primer prompt. Siempre se lo paso al modelo más potente que tenga disponible. Los modelos cambian cada pocos meses, así que lo que sigue es solo un ejemplo: a día de hoy uso Claude (con Sonnet 5.5) o DeepSeek.

Una plantilla de esto podría ser:

```
Estoy preparando un prompt para pasarle a un agente de programación. Quiero que me ayudes a completarlo:

# Objetivo
El objetivo de la aplicación es ...

Por ejemplo, ... (aquí podéis detallar casos de uso)

# Base de datos

La estructura de la base de datos será ...


# Tecnologías

Las tecnologías a utilizar serán ... para el frontend. Si lo consideras oportuno puedes utilizar frameworks de CSS o JS.

Para el backend ...

El entorno de desarrollo será utilizando ... (Docker, servidor VPS, ...)

Utiliza versiones estables y actuales de las tecnologías y los estándares de desarrollo más actualizados. Antes de empezar, consulta la documentación oficial para confirmar cuáles son esas versiones.

# Diseño

- Quiero que tenga un estilo similar a ... (webs de ejemplo)

- Debe tener una experiencia de usuario fluida.

- Debe estar correctamente adaptada tanto para móvil como para escritorio.

- Los colores principales son: (lista de colores en hexadecimal)


# Requisitos

1.
2.
3.
...

# Seguridad y tests
La seguridad es muy importante en esta aplicación. Como mínimo:
- Validación de todas las entradas del usuario.
- Consultas parametrizadas (nada de concatenar SQL).
- Control de acceso por rol en cada ruta y acción.
- Los secretos (claves, contraseñas) solo en variables de entorno, nunca en el código.
- Toma el OWASP Top 10 como referencia.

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

El código lo implementará un agente de programación, no un humano.

Quiero que generes los archivos necesarios para pasar las tareas a los agentes, por ejemplo, puedes crear un tasks.md o un context.md.

En context.md fija las versiones concretas de las tecnologías (por ejemplo, Laravel y PHP).

Antes de hacerlo, hazme las preguntas que consideres.
```

Aquí no preguntará tanto y será más sobre la forma en la que se utilizarán los agentes.

Posteriormente, generará una serie de archivos de contexto que pondremos en la raíz de nuestro proyecto. Normalmente genera:

- `AGENTS.md`
- `context.md`
- `tasks.md`
- `security.md`
- `design-ux.md`
- `tests.md`
- `progress.md`
- `decisions.md`

No hace falta usarlos todos: en un proyecto pequeño bastan `AGENTS.md`, `context.md` y `tasks.md`. Además, `AGENTS.md` se carga en cada sesión, así que debe ser corto y limitarse a apuntar al resto de archivos.

## 2. Trabajando en el código

### Modo de trabajo: plan y build

La siguiente fase es la de empezar a picar código. Para ello elegís con qué entorno de desarrollo queréis hacerlo:

- Visual Studio Code
- Visual Studio Code + extensión (Antigravity, Opencode, ...)
- Directamente en la terminal con opencode, Claude Code o similar
- Otros entornos como Cursor o Codex (un agente de OpenAI que se puede usar desde terminal, aplicación o extensión)

Muchas herramientas (opencode, Claude Code, ...) permiten trabajar en un modo plan y en un modo build. En el modo plan solo leerá contexto y explicará qué hará. En el modo build es cuando empezará a crear el código. Consultad en la documentación de vuestra herramienta cómo se cambia de modo.

Si vuestra herramienta de desarrollo no tiene la opción de seleccionar el modo de trabajo, se lo podéis indicar vosotros. Por ejemplo, `continúa con la siguiente tarea. No implementes nada, dime cuáles serán los pasos que seguirás.` o `no implementes código hasta que haya validado los pasos que realizarás a continuación`.

### Sesiones: una tarea por sesión

Los nuevos modelos permiten contextos mucho más grandes, pero sigo trabajando con sesiones cortas: un contexto muy largo suele degradar la calidad de las respuestas y encarece cada consulta. Los archivos de contexto son los que llevan el estado de una sesión a la siguiente.

Normalmente empiezo cada sesión diciendo: `Lee los archivos de contexto y avísame cuando hayas finalizado`. Posteriormente le digo `Vas a proceder con la tarea X. Dime cuál es el plan que tienes previsto. Todavía no implementes nada`. Si todo encaja, le digo que lo implemente.

Cuando acaba una tarea, que normalmente es cuando todos los tests pasan, le pido que actualice `progress.md` y `decisions.md` (qué se ha hecho, qué decisiones se han tomado y por qué, y qué queda pendiente). Después creo una nueva sesión y empiezo de nuevo.

### Revisión humana

El agente escribe el código, pero la responsabilidad sigue siendo vuestra. Que los tests pasen no significa que el código sea correcto, seguro o mantenible.

- Leed el diff antes de aceptar los cambios.
- Entended lo que se ha generado: si no sabéis explicarlo, pedidle al agente que os lo explique.
- Desconfiad de las dependencias nuevas: comprobad que el paquete existe y que es el que creéis.
- Probad la aplicación a mano, no os fiéis solo de los tests.

## 3. Control de cambios y seguridad

- Es importante que después de implementar cada tarea, hagáis un commit. Decidle al agente que lo haga.
- Trabajad con una rama por tarea o por funcionalidad. Si el agente se desvía, podéis descartarla sin problemas.
- Nunca compartáis con el agente el archivo `.env` ni claves reales, y no los subáis al repositorio (`.gitignore`).
- Revisad qué comandos se le permite ejecutar sin pedir confirmación. Cuanto más amplios sean los permisos, mayor es el riesgo.

## 4. Cuando algo no funciona

- **Alucinaciones.** A veces el agente inventa funciones, opciones de configuración o paquetes que no existen. Si algo no os cuadra, comprobadlo en la documentación oficial.
- **Bucles.** Si el agente lleva varios intentos repitiendo el mismo error, parad. Reformulad el problema, dadle más contexto (el error completo, el archivo implicado) o empezad una sesión nueva.
- **Se desvía de lo pedido.** Volved a la rama anterior, afinad la instrucción y repetid la tarea.

## 5. Otras consideraciones

- Si el proyecto lo estáis haciendo en Laravel, recordadle al agente que utilizáis Sail y que debe instalar Laravel Boost, que es un MCP. Tenéis más información de esto en los apuntes del curso.
- Para la implementación, un modelo que funciona muy bien y consume muy poco es DeepSeek V4.1 Flash.