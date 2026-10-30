# 1. El sitio no recoge estadísticas de uso

Fecha: 2026-10-30 · Estado: aceptado

## Contexto

Desde julio de 2026 (commit `6383f16`) las diez páginas del sitio enviaban cada
visita a un contador propio en bilateria.org (`track.php`), mediante
`js/analytics.js` y las etiquetas `meta` `analytics-endpoint`,
`analytics-stats-url` y `analytics-site-id`. Con la visita iban la dirección de
la página y la de procedencia. No usaba cookies ni guardaba la IP, y un aviso
de privacidad del pie lo explicaba en los tres idiomas.

La evaluación con la rúbrica VCER de la guía «Vibe coding responsable» puntúa
con 0 el punto de datos personales si el recurso lleva analítica, sea propia o
ajena. Además, la dirección de procedencia puede delatar el aula virtual o la
plataforma desde la que se abre el sitio.

## Decisión

Se retira toda la analítica: `js/analytics.js`, las etiquetas `meta`
`analytics-*` y la carga del script en las diez páginas. El aviso de
«Privacidad» del pie se mantiene, reescrito en los tres idiomas para describir
lo que hace ahora el sitio: no recoge datos de las visitas ni usa cookies, el
navegador solo guarda el idioma y el tema elegidos, y las páginas con fórmulas
cargan MathJax desde jsDelivr. El apartado del README que explicaba el
contador pasa a llamarse «Privacidad» y dice lo mismo.

## Alternativas descartadas

- **Mantener el contador propio con el aviso de privacidad.** Aunque no usaba
  cookies ni guardaba la IP, seguía enviando la dirección de la página y la de
  procedencia a un servidor, y la rúbrica VCER puntúa con 0 cualquier
  analítica.
- **Quitar también el aviso de privacidad.** Se conserva porque decir que no se
  recoge nada también informa a quien lo consulta.

## Consecuencias

- Ya no hay cifras de uso del sitio.
- Los datos del contador siguen en el alojamiento de IONOS
  (`/app/estadistica/recursos-adaptativos/`) y en el panel central de
  estadísticas. Archivarlos y borrarlos del servidor es una tarea aparte.
- En los navegadores de quienes visitaron el sitio queda la clave
  `analytics:last-visit:recursos-adaptativos` de `localStorage` (solo la hora
  de la última visita, que nunca sale del navegador). No se borra desde el
  código porque no envía nada y añadir código para limpiarla no aporta.
- Si se añade una dependencia externa nueva, hay que actualizar el aviso de
  privacidad de las diez páginas y el README.
