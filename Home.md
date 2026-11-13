# SmartClassrooms Roles

Proyecto final de SI3003 Inteligencia Artificial (EAFIT), **opción B: agente con herramientas**.

**Integrantes:** Jerónimo Contreras, Cristian Bolaños, Miguel Bernal.

Un asistente responde en español preguntas sobre la ocupación de tres salones: cuántas personas hay, si hay personal de aseo o de seguridad y qué tan lleno está cada uno. Para responder, un modelo de lenguaje llama a herramientas. Una de ellas usa un sistema de visión propio, que cuenta a las personas de la foto de cada salón y clasifica su rol (estudiante, aseo o seguridad).

Es un proyecto separado de [SmartClassrooms](https://github.com/Trerass/SmartClassrooms), que sigue siendo la base para el sistema con cámaras.

## Cómo funciona, en corto

```mermaid
flowchart LR
    F[Foto del salón] -->|POST /analizar| V[Visión: YOLOv8m +<br/>EfficientNetB0]
    V --> C[(Último conteo<br/>de cada salón)]
    P[Pregunta] -->|POST /preguntar| L[LLM en NVIDIA NIM]
    L -->|pide herramienta| H[listar_salones<br/>contar_personas<br/>calcular_ocupacion]
    C --> H
    H -->|resultado| L
    L --> R[Respuesta + pasos]
```

El modelo de lenguaje nunca ve las fotos: solo recibe los números que devuelven las herramientas. No hay base de datos ni cuentas de usuario. De cada salón se guarda en memoria solo el último conteo, nunca la foto.

## Páginas

- [Instalación y uso](Instalacion-y-uso): cómo ponerlo a funcionar, incluida la clave del modelo de lenguaje.
- [Agente](Agente): herramientas, ciclo, límite de llamadas y los cinco casos de prueba.
- [Arquitectura](Arquitectura): las piezas, qué hace cada archivo y por qué está hecho así.
- [Modelos y entrenamiento](Modelos-y-entrenamiento): el dataset, el clasificador de roles y cómo reentrenarlo.
- [Redes neuronales](Redes-neuronales): YOLOv8m y EfficientNetB0 por dentro, embeddings, entrenamiento y pesos.
- [API](API): las peticiones y las respuestas.
- [Limitaciones](Limitaciones): lo que el sistema no hace o hace mal.

## Estado actual

| Parte | Estado |
|---|---|
| Agente con 3 herramientas y límite de 6 llamadas | Funciona; 5 casos de prueba documentados |
| Chat con el agente en la página (pestaña **Asistente**) | Funciona; muestra las herramientas usadas en cada respuesta |
| Subir la foto de un salón y ver personas con su rol | Funciona |
| Detección con YOLOv8m preentrenado | Funciona |
| Clasificador de roles | Funciona: 0,910 de accuracy y 0,911 de F1 macro en 111 recortes de prueba |
| Cuaderno explicativo (`explicacion_proyecto.ipynb`) | Explica todo el proyecto con ejemplos que se ejecutan |
