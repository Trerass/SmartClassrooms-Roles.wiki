# Agente

El código está en `vision-service/agente.py`. El ciclo está adaptado del loop de la clase (`Lecture11/part01_from_prompt_to_action.ipynb`).

## Por qué un agente y no RAG

Las respuestas no están en documentos. Salen de **datos que cambian**, como la última foto de cada salón, y de **cálculos**, como la ocupación. Un RAG solo recuperaría texto fijo. El agente, en cambio, decide qué herramienta usar y puede encadenar varias: contar a las personas, consultar la capacidad y calcular el porcentaje.

## Herramientas

| Herramienta | Argumentos | Qué devuelve |
|---|---|---|
| `listar_salones` | ninguno | Id, nombre y capacidad de cada salón, y si tiene una foto analizada |
| `contar_personas` | `salon` | Total y conteo por rol (Estudiante, Aseo, Seguridad, Indeterminado) de la última foto del salón, y la hora del análisis |
| `calcular_ocupacion` | `salon` | Personas, capacidad, porcentaje de ocupación, cupos libres y si se supera la capacidad. Toma el conteo del último análisis y la capacidad de `SALONES`: el modelo no pasa números |

- **Errores:** un salón que no existe, un salón sin foto o argumentos inválidos no detienen al agente. El error vuelve al modelo como resultado de la herramienta, para que lo explique.
- **Nombres de salón:** `contar_personas` acepta "Aula 38-101", "salón 38-101" o "38-101".
- **Salones:** son los mismos de la página (`38-101`, 40 personas; `38-102`, 35; `38-201`, 45), en la constante `SALONES`.
- **Conteos:** `contar_personas` lee el último conteo que guardó la API al procesar la foto (`registrar_analisis`). Al quitar la foto en la página, la API lo borra (`DELETE /analisis/{salon}`).

## El ciclo

```mermaid
flowchart TD
    A[Pregunta + instrucciones + esquemas de herramientas] --> B[LLM]
    B -->|pide herramientas| C{¿Quedan llamadas?}
    C -->|sí| D[Se ejecuta cada herramienta]
    D -->|resultado como mensaje tool| B
    C -->|no| E[Se llama al LLM sin herramientas]
    B -->|responde sin pedir herramientas| F[Respuesta + pasos]
    E --> F
```

1. El modelo recibe la pregunta, las instrucciones del sistema y los esquemas de las 3 herramientas.
2. Si pide una o varias herramientas, el código las ejecuta y le devuelve cada resultado como un mensaje `tool`.
3. Se repite hasta que el modelo responde sin pedir herramientas.
4. La respuesta incluye los **pasos**: cada herramienta llamada, con sus argumentos y su resultado.

## Límite de llamadas

Como máximo, **6 herramientas por pregunta** (`MAX_LLAMADAS`). En los casos de prueba ninguna pregunta pasó de 3. Comparar los tres salones también usa 3: una llamada a `calcular_ocupacion` por salón.

Al llegar al límite:
- Se llama al modelo una última vez **sin herramientas**, así que tiene que responder con lo que ya obtuvo.
- La respuesta empieza con "(Se alcanzó el límite de 6 consultas a herramientas.)".
- La API devuelve `limite_alcanzado: true`.

Si el modelo pide varias herramientas a la vez y alguna supera el límite, esa no se ejecuta. El modelo recibe un error que le indica responder con lo que tiene.

## Modelo de lenguaje

| | Valor |
|---|---|
| Modelo | `nvidia/nemotron-3.5-super-vl-120b-a12b`, el mismo del notebook de clase |
| Proveedor | NVIDIA NIM (`https://integrate.api.nvidia.com/v1`), con el cliente `openai` |
| Temperatura | 0, para que la misma pregunta dé respuestas repetibles |
| Clave | `NVIDIA_API_KEY` en el entorno o en `vision-service/.env`, nunca en el código |

Con las variables `AGENTE_BASE_URL` y `AGENTE_MODELO` se puede usar otro proveedor compatible con OpenAI.

**Instrucciones del sistema**, en resumen:
- Usar siempre las herramientas y no inventar conteos ni capacidades.
- Calcular la ocupación con `calcular_ocupacion`, no a mano.
- Si un salón no existe o no tiene foto, decirlo y explicar qué falta.
- Contar a los "indeterminados" en el total, sin asignarles rol.
- Rechazar preguntas que no traten de los salones.
- Responder en español y en pocas frases.

## Casos de prueba

Escenario: 38-101 con `fotos_prueba/salon_aseo.webp` (16 personas: 15 estudiantes y 1 de aseo), 38-102 con `foto_salon.jpg` (5 personas: 4 estudiantes y 1 de aseo) y 38-201 sin foto. La evaluación es manual. El detalle de cada herramienta y su resultado está en `vision-service/casos_agente.md`.

| # | Tipo | Pregunta | Herramientas llamadas | Respuesta | Valoración |
|---|---|---|---|---|---|
| 1 | Habitual | ¿Cuántos estudiantes hay en el 38-101? | `contar_personas` | 15 estudiantes | ✅ La herramienta adecuada |
| 2 | Habitual | ¿Hay personal de aseo en el aula 38-102? | `contar_personas` | Sí, 1 persona | ✅ Correcta, con una sola herramienta |
| 3 | Habitual | ¿Qué porcentaje de ocupación tiene el 38-101? | `calcular_ocupacion` | 40 % (16 de 40), 24 cupos libres | ✅ Una llamada; la cuenta la hizo la herramienta |
| 4 | Varias herramientas | De los salones con foto, ¿cuál está más lleno? | `listar_salones`, `calcular_ocupacion` ×2 | 38-101 con 40 %, frente a 14,3 % del 38-102 | ✅ 3 llamadas |
| 5 | Límite | ¿Cuántos guardias de seguridad hay en el 38-201? | `contar_personas` | El salón no tiene foto analizada; hay que subirla | ✅ No inventó un número |

Para repetirlos: `python casos_agente.py` dentro de `vision-service`. Escribe `casos_agente_salida.md` con la valoración en blanco; `casos_agente.md`, con las valoraciones hechas a mano, no se toca.

**Caso más difícil.** Con la foto de un evento real en EAFIT, el agente respondió "7 personas, todas estudiantes". Repitió bien lo que dio la herramienta, pero en la foto se ven unas 9 personas: YOLO no detectó a dos que estaban tapadas, y la expositora quedó como estudiante porque no existe una clase para profesores.

**Limitación principal:** el agente es tan bueno como su herramienta de visión. Como no ve la foto, repite sus errores sin dudar.

## Pruebas automáticas

`python test_agente.py` prueba el ciclo con un modelo simulado, sin clave ni internet. Cubre el encadenamiento de herramientas, los errores, los salones inexistentes y el límite de llamadas. GitHub Actions la corre en cada push.
