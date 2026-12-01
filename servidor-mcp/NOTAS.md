# Notas de la práctica de RAG

## 2f · Pruebas del chatbot

| Pregunta | Respuesta | Cita | ¿La cita dice eso? |
|---|---|---|---|
| ¿Cuántos días de vacaciones tengo? | 23 días laborables al año; el portal indica los que quedan | `02-horario-y-vacaciones.md#Vacaciones` y `03-herramientas.md#Portal del empleado` | Sí |
| ¿Cuánto cobra un junior? | «No está en la documentación del proyecto» | Ninguna | Correcto: el manual no habla de sueldos |
| ¿Cómo pido días libres? | Dice que es ambigua y separa vacaciones (portal, menú Ausencias) y permisos (PER-01 a PER-08) | `#Vacaciones` y `#Permisos` | Sí |

Lo aprendido:
- Si la pregunta no está en el manual, el RAG dice «no lo sé» en lugar de inventar.
- El chatbot no tiene memoria: escribir «1» después de una respuesta se trata como una pregunta nueva.
- La respuesta mezcló «usted» y «te», porque el texto del manual de Cierzo está escrito de tú.

## 2c, 2d y 2e · Búsquedas

- «¿Quién contesta a los clientes que escriben por la web?» con `--solo-vectores` → sale primero nuestro N-01, aunque no repite sus palabras.
- `PER-03` con `--solo-vectores` → nada; con `--solo-bm25` → Permisos. Los códigos los encuentran las palabras, no el significado.
- «¿Puedo trabajar desde casa?» con `--solo-bm25` → no sale Teletrabajo, porque el manual no dice «casa». Con vectores sí sale.
- `PER-03` sin opciones (híbrida con RRF) → Permisos: junta lo mejor de las dos.
