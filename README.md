# ParaDeportIA

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25137838.svg)](https://doi.org/10.5281/zenodo.25137838)

Aprende Actividad Física y Deportes Adaptados practicando. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/paradeportia/

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- **Mi ruta**: dominio estimado de cada uno de los 11 resultados de aprendizaje de la guía (texto literal), con la siguiente actividad y su motivo; calibración (aciertos cuando dices «seguro» frente a «dudo»).
- **Práctica adaptativa**: banco de 44 preguntas de las 4 unidades, ligadas a un resultado de aprendizaje y a un nivel de Bloom. Modelo de dominio por RA (Elo simplificado con olvido) y cajas de Leitner para el repaso espaciado; reglas deterministas: repasos vencidos → diagnóstico de RA sin practicar → RA más flojo, con intercalado de unidades. Mismas respuestas, misma ruta. Feedback elaborado inmediato y, opcionalmente, «Explícamelo de otra forma» con IA. Teclado: 1-4 y Enter.
- **Laboratorio de clasificación**: decodificador de clases (T/F, S, BC, WH/SL, B, puntos de baloncesto en silla), calculadora y retos de clases visuales IBSA (B1-B3), reto del quinteto de baloncesto en silla (≤ 14,0 puntos) y 6 casos ficticios tipo «estudio de caso en vídeo» (elegibilidad, clase, factores contextuales).
- **Lenguaje y contexto**: corrector de lenguaje adecuado por código (léxico revisable en español, inglés y portugués), ejercicios de reescritura y clasificación de barreras y facilitadores (CIF). La IA puede proponer una reformulación; el código comprueba que los fragmentos citados existen y que la versión ya no contiene expresiones a evitar.
- **Diseña tu tarea inclusiva**: ficha del trabajo de aprendizaje-servicio con los apartados a-e de la guía, adaptaciones STEP y tipo del espectro de inclusión; revisión de forma por código; opinión de la IA por criterio de la rúbrica con cita literal comprobada y sin notas; métricas de lectura fácil y propuesta de las reglas en lectura fácil (a validar por personas); autoevaluación con los pesos de la rúbrica; descarga en Word.
- **Ensayo de la jornada (simulador de incidencias)**: 8 cartas de incidencias sin clave (eliges hasta dos acciones; valoración por principios: seguridad, dignidad y lenguaje, autonomía, inclusión, comunicación, adaptación STEP) e incidencias a medida de tu ficha generadas por la IA, que valora tu respuesta por principios con cita literal comprobada y narra la consecuencia. Todo lo ensayado forma tu plan de contingencias (Word).
- **Simulacro y nota**: examen de 20/40/50 preguntas con el formato de la guía (4 opciones, error −1/4; V/F, error −1/2; en blanco no resta), escalado a 6 puntos, revisión de fallos; calculadora orientativa de la nota final (60/30/10, promoción, extras, Sobresaliente y Matrícula).
- **Glosario** y **Profesorado**: analítica de ítems con los ficheros anonimizados del alumnado (dificultad, discriminación, distractores que nadie elige), exportación del banco a Moodle XML, GIFT y JSON, y propuesta de ítems nuevos con IA que el código valida y que solo entran si el profesorado los acepta.

## Cómo se usa la IA

Con la propia clave de OpenAI, Google Gemini o Anthropic Claude (se guarda solo en el navegador; cada persona paga su uso). Sin clave funciona todo salvo las opiniones de la IA. **La IA propone y el código comprueba**: cada cita que aporta la IA se busca literalmente en el texto del estudiante (si no aparece, se marca ⚠); las cifras nuevas se señalan; cualquier nota, porcentaje o «aprobado» se retira del comentario; los ítems propuestos se validan por estructura. La IA nunca pone la nota, no redacta la ficha y, en el ensayo, nunca habla en primera persona como una persona con discapacidad.

## Privacidad

Progreso, respuestas, borradores y plan de contingencias se guardan solo en el navegador (IndexedDB). Solo sale texto cuando la persona pide la opinión de la IA, con correos, DNI/NIE y teléfonos enmascarados y tras un aviso previo con muestra. Se pide no escribir nombres ni datos de las personas reales de la jornada. La exportación para el profesorado es voluntaria, con seudónimo aleatorio y sin texto libre.

## Límites

- El banco de preguntas, los casos, las incidencias, el léxico y el glosario son un **borrador redactado para la app a partir de la guía**: el profesorado debe revisarlos antes de usarlos con el alumnado.
- La clasificación (IBSA, clases) es orientativa y no sustituye a la normativa vigente de cada federación.
- La calculadora de nota es orientativa; interpreta «>5» y «>4,5» de la regla de promoción sobre 10. El simulacro escala la nota a 6 puntos.
- El ensayo no sustituye el contacto real ni el criterio del centro; la lectura fácil propuesta debe validarse con personas.
- La analítica de ítems y los datos exportados **no son por sí solos evidencia publicable**: investigar con ellos requiere aprobación del comité de ética (OEP de la UMH), consentimiento informado y RGPD.
- Probado con IA simulada (OpenAI, Gemini y Claude), no con una clave real.

### Bases de aprendizaje
Práctica de recuperación (Roediger y Karpicke, 2006, doi:10.1111/j.1467-9280.2006.01693.x), práctica espaciada (Cepeda et al., 2006, doi:10.1037/0033-2909.132.3.354), práctica intercalada (Rohrer y Taylor, 2007, doi:10.1007/s11251-007-9015-8) y revisión de Dunlosky et al. (2013, doi:10.1177/1529100612453266). DOI comprobados en Crossref.

### Adoptar la app en otra asignatura o universidad
Cambia `src/curriculum.js` (RA, unidades, evaluación, rúbrica, ítems, casos, incidencias, léxico, glosario), ejecuta `python3 build.py` y las pruebas (`node tests/nucleo_test.js` y `python3 tests/smoke_test.py`).

### Roles (CRediT)
Fernando Borrás Rocher: conceptualización, software, validación. Raúl Reina Vaíllo, Alba Roldán Romero y Charlotte Katrien Messiaen De Smet: recursos (Guía Docente y contenidos de la asignatura) y revisión de contenidos (pendiente).

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche), Raúl Reina Vaíllo (Universidad Miguel Hernández de Elche), Alba Roldán Romero (Universidad Miguel Hernández de Elche) y Charlotte Katrien Messiaen De Smet (Centro de Investigación del Deporte, Universidad Miguel Hernández de Elche).

A partir de la Guía Docente 2026-2027 de la asignatura 1618 «Actividad Física y Deportes Adaptados» (Grado en Ciencias de la Actividad Física y del Deporte, UMH).

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573) · Raúl Reina Vaíllo [0000-0003-0279-7802](https://orcid.org/0000-0003-0279-7802) · Alba Roldán Romero [0000-0001-5232-5825](https://orcid.org/0000-0001-5232-5825) · Charlotte Katrien Messiaen De Smet [0000-0002-6363-4145](https://orcid.org/0000-0002-6363-4145)

## Cómo citar

Borrás Rocher, F., Reina Vaíllo, R., Roldán Romero, A. y Messiaen De Smet, C. K. (2026). *ParaDeportIA* (v1.0.1) [Software]. https://doi.org/10.5281/zenodo.25137838

## Licencia

MIT. Véase [LICENSE](LICENSE).
