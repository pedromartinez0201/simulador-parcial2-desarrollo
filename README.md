# Simulador Parcial 2 — Desarrollo de Software

Simulador de multiple choice, verdadero/falso, una o más respuestas y relacionar, para practicar el Parcial 2 de Desarrollo de Software (UTN FRSF).

**Temas:** GIT, JDBC, MVC / Swing, Maven, Pruebas y Spring Boot. 185 preguntas. 29 están copiadas tal cual de los parciales 2024 y 2025 y llevan la etiqueta del examen (se dejaron afuera las de Swing/AWT).

## Cómo usarlo

- **Online:** abrí la página de GitHub Pages del repo (link en la descripción del repositorio).
- **Local:** descargá el repo y abrí `index.html` en el navegador. No necesita instalar nada.

Elegís los temas, el origen (**Todas** o **Solo de examen**, que muestra únicamente las preguntas textuales de parciales), la cantidad de preguntas y si querés la corrección inmediata o al final (modo examen). Al terminar ves la nota, el resultado por tema y podés repetir solo las que fallaste.

## Cómo agregar o corregir preguntas

Todas las preguntas están en [`preguntas.js`](preguntas.js). Cada una es una línea:

```js
// Multiple choice: la opción correcta va SIEMPRE primera (el simulador las mezcla)
['git','¿Qué comando crea una nueva versión?',['`git commit`','`git add`','`git push`'],'Explicación que se muestra al responder.'],

// Verdadero / falso
['maven','Maven es de código abierto.',true,'Explicación.'],

// Con código (quinto elemento, usá \n para los saltos de línea)
['jdbc','¿Qué está mal?',['Los índices empiezan en 1','Otra opción'],'Explicación.','ps.setInt(0, 5);'],

// Una o más respuestas: ok son los índices de las correctas
['maven','Coordenadas de un proyecto:',{o:['`pom`','`groupId`','`version`','`artifactId`'],ok:[1,2,3]},'Explicación.'],

// Relacionar: cada par es la combinación correcta
['git','Relaciona cada comando:',{pairs:[['Confirma cambios','`git commit`'],['Añade al staging','`git add`']]},'Explicación.'],

// Pregunta textual de un examen (sexto elemento): sale también en "Solo de examen"
['git','¿Con qué comando git envío…?',['`git push`','`git add`'],'Explicación.','',{ex:E24}],
```

`E24`, `E25` y `EB` son las etiquetas "Parcial 2024", "Parcial 2025" y "Parcial 2024 y 2025". Las preguntas de relacionar y de una o más dan puntaje parcial, como en el campus.

- Temas válidos: `git`, `jdbc`, `mvc`, `maven`, `pruebas`, `spring`.
- Lo que va entre `` `backticks` `` se muestra como código.
- Si usás comillas simples dentro del texto, escapalas: `\'`.

Para aportar: hacé un fork, editá `preguntas.js` y mandá un pull request. Si algo de una pregunta está mal, abrí un issue.

> Las respuestas siguen lo que dicen los apuntes de la cátedra, aunque en algún caso (por ejemplo `ddl-auto` de Hibernate) la realidad sea distinta. Esos casos están aclarados en la explicación.
