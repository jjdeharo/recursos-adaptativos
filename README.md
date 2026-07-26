# Recursos educativos adaptativos bayesianos

Protocolo y ejemplos para crear recursos educativos que se adaptan al alumno usando inferencia bayesiana y entropía de Shannon.  
Acceso: **https://jjdeharo.github.io/recursos-adaptativos/**

---

## Qué es esto

Un recurso educativo adaptativo bayesiano es una aplicación que modifica su comportamiento en función de las respuestas del alumno. En lugar de seguir una secuencia fija, el sistema mantiene una estimación probabilística sobre el estado de aprendizaje y selecciona en cada momento la acción más informativa: la pregunta que más reduce la incertidumbre, la explicación más adecuada al nivel estimado, el ejercicio con mayor utilidad pedagógica.

El protocolo recogido en este sitio define cómo diseñar e implementar ese mecanismo de forma rigurosa. Cualquier modelo de IA puede generar un recurso concreto a partir de él.

Para una introducción divulgativa al método, antes de entrar en la documentación técnica, puedes leer el [artículo de presentación](https://educacion.bilateria.org/metodologia-para-la-creacion-de-sistemas-educativos-adaptativos-bayesianos).

---

## Crear un recurso con IA

1. Descarga el archivo [`especificacion_operativa_ia.md`](especificacion_operativa_ia.md)
2. Adjúntalo a cualquier modelo de IA (Claude, GPT-4, Gemini…)
3. Escribe el prompt:

   > Lee el documento adjunto e implementa el recurso siguiendo las reglas operativas aplicables al tipo de recurso solicitado.

El modelo pedirá al docente el tema, el curso, el tipo de recurso y la finalidad antes de diseñar nada. El propio documento incluye una plantilla para anticipar esa información.

El resultado es siempre un recurso web estático (HTML + CSS + JS), listo para usar sin servidor. Puede organizarse en un único archivo o en varios, según convenga para su claridad y mantenimiento.

La calidad del recurso no depende solo del algoritmo. También depende de cómo estén definidas las hipótesis, categorías, dificultades, conceptos y errores, y de que el banco tenga cobertura suficiente y <strong>redundancia local</strong>: varias preguntas alternativas en cada zona relevante. Si esa base está mal conformada o una categoría solo tiene un ítem útil, la adaptación puede sesgarse o volverse repetitiva aunque la regla de selección sea correcta.

---

## Documentación matemática

Los fundamentos matemáticos detallados del sistema están disponibles en [`matematicas.html`](https://jjdeharo.github.io/recursos-adaptativos/matematicas.html) e incluyen:

- Derivación completa de la regla de Bayes aplicada al estado del alumno
- Modelo IRT 3PL con análisis del parámetro de discriminación (incluida la discriminación efectiva $a\,(1-c_q)$ para igualar la pendiente máxima entre formatos con distinto azar) y la curva característica del ítem
- Entropía de Shannon: propiedades y ejemplos numéricos
- Ganancia esperada de información: desarrollo paso a paso y conexión con la información mutua
- Derivación del umbral de parada $H_{\text{stop}}$
- Justificación de la convención de escala θ/b (factor 2)
- Ejemplo numérico completo de una sesión adaptativa
- Hipótesis no jerárquicas y límites del modelo

---

## Protocolo completo

La documentación técnica y pedagógica está disponible en [`documentacion.html`](https://jjdeharo.github.io/recursos-adaptativos/documentacion.html) e incluye:

- Fundamentos de la inferencia bayesiana aplicada a la educación
- Modelo IRT de tres parámetros para calcular verosimilitudes dinámicas
- Selección adaptativa de preguntas por máxima ganancia de información (entropía de Shannon)
- Criterios de finalización basados en incertidumbre
- Mecanismos de recuperación automática
- Instrucciones completas de implementación para modelos de IA
- Plantilla para que el docente aporte el contexto educativo

---

## Ejemplos de aplicación

### Test adaptativo bayesiano
**https://jjdeharo.github.io/bayes-test/**  
Evaluación diagnóstica que selecciona preguntas según la ganancia esperada de información. Estima el nivel del alumno (básico, medio o avanzado) y ofrece una interpretación pedagógica al finalizar.  
Repositorio: [github.com/jjdeharo/bayes-test](https://github.com/jjdeharo/bayes-test)

### Itinerario adaptativo bayesiano
**https://jjdeharo.github.io/bayes-itinerario/**  
Recurso de aprendizaje que adapta el recorrido, las explicaciones y las actividades al estado estimado del alumno a lo largo de la sesión.  
Repositorio: [github.com/jjdeharo/bayes-itinerario](https://github.com/jjdeharo/bayes-itinerario)

### Laboratorio de combinatoria
**https://jjdeharo.github.io/labcom/**  
Práctica adaptativa que mantiene una distribución bayesiana independiente por cada habilidad implicada (lectura del enunciado, pasos de resolución…) y ajusta el tipo y la dificultad de los problemas al diagnóstico de cada dimensión.  
Repositorio: [github.com/jjdeharo/labcom](https://github.com/jjdeharo/labcom)

---

## Estructura del proyecto

```
recursos-adaptativos/
├── index.html                                        Página principal del sitio
├── documentacion.html                                Protocolo completo (versión web)
├── especificacion_operativa_ia.md                    Especificación breve para adjuntar a IA
├── matematicas.html                                  Fundamentos matemáticos (versión web)
├── CAMBIOS_METODOLOGIA.md                            Registro de cambios metodológicos relevantes
└── README.md                                         Este documento
```

---

## Estadísticas de uso

El sitio recoge únicamente estadísticas de uso **agregadas**, con un sistema
propio alojado en `bilateria.org`, para saber cuánto se consulta. No se
almacenan direcciones IP ni se usan cookies de analítica.

Cómo está montado:

- las diez páginas llevan los metadatos `analytics-endpoint`,
  `analytics-stats-url` y `analytics-site-id`, y cargan `js/analytics.js`;
- todas comparten el mismo `site_id`, así que navegar entre ellas cuenta como
  una sola visita (enfriamiento de 30 minutos por navegador); en el panel se
  distinguen por la URL;
- la petición es JSONP y se inyecta **después** del evento `load`, con un
  timeout de 4 s: si el servidor falla o se cuelga, la página no se retrasa;
- no se cuenta nada en `localhost`, `127.0.0.1` ni con `file://`.

**Las cifras no se muestran nunca en la interfaz.** No hay contador, ni badge,
ni enlace al panel: la respuesta del servidor se descarta. Lo único visible es
el aviso de «Privacidad» del pie, en los tres idiomas.

---

## Licencias

- Contenido: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- Código: [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html)

---

## Autor

Juan José de Haro · [bilateria.org](https://bilateria.org)
