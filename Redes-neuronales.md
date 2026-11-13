# Redes neuronales

La herramienta de visión del agente usa dos redes en cadena: **YOLOv8m** encuentra a cada persona y **EfficientNetB0** decide su rol. Encima de ellas, el agente usa un modelo de lenguaje, que se describe en [Agente](Agente).

Cada dato de esta página se sacó de los archivos reales del proyecto: los pesos, el código de `vision-service/roles_salon.py`, el dataset y las gráficas guardadas al entrenar. Lo que no quedó registrado se indica como **no registrado**.

| | YOLOv8m | EfficientNetB0 + capa de roles |
|---|---|---|
| Tarea | Detectar personas (y objetos) en la foto | Clasificar el rol de cada persona |
| Parámetros | 25.902.640 | 4.053.414 |
| Entrenado por | Ultralytics, con COCO (80 clases) | Este proyecto, con transfer learning desde ImageNet |
| Entrada | Foto completa, reescalada a 960 px | Recorte de una persona, a 224 × 224 px |
| Salida | Cajas con clase y confianza | 3 probabilidades: estudiante, aseo, seguridad |
| Archivo | `yolov8m.pt` (52,1 MB) | `clasificador_roles.keras` (27,9 MB) |
| Librería | Ultralytics 8.4.201 sobre PyTorch 2.15.0 | Keras 3.15.1 sobre TensorFlow 2.21.0 |

## 1. YOLOv8m: detección de personas

**Origen de los pesos.** El proyecto no entrenó YOLO: usa los pesos oficiales de Ultralytics. Según los metadatos del propio archivo `yolov8m.pt`, se entrenaron con este dataset y esta configuración:

| Dato | Valor |
|---|---|
| Dataset | `coco.yaml` (COCO, 80 clases) |
| Épocas | 500 |
| Tamaño de imagen | 640 px |
| Batch | 16 |
| Optimizador | SGD, tasa inicial 0,01, momentum 0,937 |
| Versión y fecha del archivo | 8.0.0.dev0, 31 de diciembre de 2022 |

**Arquitectura.** 23 bloques y 295 módulos en total; la última capa es `Detect`. Hace 79,3 GFLOPs por imagen a 640 px.

**Cómo se usa en este proyecto** (`analizar_salon`):

| Parámetro | Valor | Por qué |
|---|---|---|
| Tamaño de análisis (`imgsz`) | 960 px | A 640 se perdían estudiantes tapados y una persona con su balde contaba doble; a 1280 aparecían personas falsas |
| Confianza mínima | 0,40 | Por debajo, más detecciones falsas |
| Tamaño mínimo de persona | 16 px de lado | En fotos de baja resolución, las personas del fondo miden 20–40 px |
| Supresión de duplicados (NMS, IoU) | 0,7 | Valor por defecto de Ultralytics; no se cambia |
| Máximo de detecciones | 300 | Valor por defecto de Ultralytics |

De las 80 clases de COCO se usan la 0 (`person`) para contar, y la 24 (mochila), 26 (bolso), 63 (laptop) y 73 (libro) solo como información en la lista de recuadros. Esos objetos no cambian el rol.

## 2. EfficientNetB0: clasificación del rol

### Arquitectura

Las capas, tal como están guardadas en `clasificador_roles.keras`:

| Capa | Tipo | Parámetros | Qué hace |
|---|---|---|---|
| `input_layer_1` | Entrada | 0 | Recorte de 224 × 224 × 3 (RGB, valores de 0 a 255) |
| `augmentation` | Aumento de datos | 0 | Solo actúa al entrenar (ver abajo) |
| `efficientnetb0` | Red base, 238 capas | 4.049.571 | Preentrenada con ImageNet. Incluye su propia normalización (`rescaling`, `normalization`), así que recibe píxeles de 0 a 255 |
| `gap` | GlobalAveragePooling2D | 0 | Resume la imagen en un vector de 1280 números |
| `dropout` | Dropout | 0 | Apaga al azar el 30 % de esos números al entrenar, para evitar memorizar |
| `clasificador` | Dense, softmax | 3.843 | 1280 × 3 pesos + 3 sesgos → probabilidad de cada rol |

En la inferencia, cada persona se recorta con un 8 % de margen alrededor de su caja y se redimensiona a 224 × 224. Todos los recortes de una foto se pasan juntos a la red.

### Embeddings

El **embedding** de cada persona es el vector de **1280 números** que sale de la capa `gap`. Es la "descripción" que la red hace de la persona: ropa, colores, objetos y postura, en forma de números. La capa final solo combina esos 1280 números para dar las 3 probabilidades.

Los embeddings no se guardan: se calculan en cada análisis y se descartan. Tampoco hay base vectorial ni búsqueda por similitud. El agente no los usa: solo recibe el conteo final.

### Entrenamiento

**Datos.** 754 recortes de personas, sacados de fotos de internet y revisados a mano:

| | Estudiante | Aseo | Seguridad | Total |
|---|---|---|---|---|
| Entrenamiento | 217 | 166 | 150 | 533 |
| Validación | 45 | 35 | 30 | 110 |
| Prueba | 44 | 36 | 31 | 111 |

- La división es 70 / 15 / 15 **por foto de origen**: todos los recortes de una misma foto quedan en la misma parte, para que el modelo no se evalúe con personas que ya vio. Las fotos se ordenan por un hash fijo de su nombre, así que el test se mantiene aunque se agreguen fotos.
- Las fotos de `data_roles/solo_train.txt` (salones reales y guardias elegidos a mano) van siempre a entrenamiento.
- Los recortes los hace YOLOv8m con el subcomando `recortar`. Sus valores por defecto son confianza 0,40 y personas de al menos 96 px. En fotos de aseo y seguridad se descartan las que tienen más de 2 personas y se toma solo la más grande, para no etiquetar a alguien con el rol equivocado.
- **Pesos por clase** (`compute_class_weight("balanced")`): los errores en las clases con menos ejemplos cuentan más. Con los conteos de entrenamiento resultan 0,819 para estudiante, 1,070 para aseo y 1,184 para seguridad.

**Aumento de datos.** Solo al entrenar, cada recorte se modifica al azar. No se usa volteo vertical ni cambios fuertes de color, porque el color del uniforme es una pista útil.

| Transformación | Rango |
|---|---|
| Volteo horizontal | Sí o no |
| Rotación | ±6 % de una vuelta (unos ±22°) |
| Zoom | ±10 % |
| Brillo | ±15 % |
| Contraste | hasta 15 % |

**Dos etapas.**

| | Etapa A: base congelada | Etapa B: fine-tuning |
|---|---|---|
| Qué se entrena | Solo la capa `clasificador` | La capa `clasificador` y las 20 últimas capas de la base, salvo sus 4 BatchNorm |
| Optimizador | Adam, tasa 0,001 | Adam, tasa 0,00001 |
| Función de pérdida | Entropía cruzada categórica | Igual |
| Épocas máximas | 15 | 8 |
| Épocas ejecutadas | 15 (no se detuvo antes) | 8 (no se detuvo antes) |
| Early stopping | Pérdida de validación, paciencia 3, se recuperan los mejores pesos | Igual |
| Pérdida de validación al final | ≈ 0,15, y seguía bajando | ≈ 0,13, y seguía bajando |
| Accuracy de validación al final | ≈ 0,95 | ≈ 0,94, plana desde la época 1 |

El modelo final se elige por la **pérdida de validación**, nunca por el test. Ganó el **fine-tuning**. Dos comprobaciones en el modelo guardado:
- el optimizador guardado tiene tasa 0,00001, la de la etapa B;
- quedan 1.346.611 parámetros marcados como entrenables: las 16 capas descongeladas de la base más la capa final.

![Curvas de la etapa A](imagenes/curvas_base_congelada.png)

![Curvas de la etapa B](imagenes/curvas_fine_tuning.png)

Los valores con ≈ se leyeron de estas gráficas: el historial numérico de cada época no se guardó. Como la pérdida de validación seguía bajando al terminar las dos etapas, quizá más épocas habrían ayudado un poco.

### Resultados en el conjunto de prueba (111 recortes)

| | Antes del fine-tuning | Después (modelo final) |
|---|---|---|
| Aciertos | 100 de 111 | 101 de 111 |
| Accuracy | 0,901 | 0,910 (IC 95 %: 0,856–0,964) |
| F1 macro | 0,901 | 0,911 |

Las cifras de "antes" salen de la matriz de confusión que guardó el entrenamiento. Los pesos de esa etapa no están en el repositorio. Las de "después" se midieron otra vez con el modelo del repositorio, y coinciden con su matriz guardada.

Modelo final, por clase:

| Clase | Precisión | Recall | F1 | Recortes |
|---|---|---|---|---|
| Estudiante | 0,974 | 0,841 | 0,902 | 44 |
| Aseo | 0,892 | 0,917 | 0,904 | 36 |
| Seguridad | 0,861 | 1,000 | 0,925 | 31 |

El fine-tuning solo cambió la fila de estudiante: los confundidos con seguridad bajaron de 5 a 3, y los confundidos con aseo subieron de 3 a 4. Aseo y seguridad quedaron igual.

| Antes | Después |
|---|---|
| ![Matriz antes](imagenes/confusion_antes.png) | ![Matriz después](imagenes/confusion_despues.png) |

### Cómo se decide el rol

1. La red da una probabilidad para cada rol; las tres suman 1.
2. Se toma el rol con la probabilidad más alta.
3. Si esa probabilidad es menor a **0,60**, la persona queda como **Indeterminado**: se cuenta, pero sin rol.

En el test, 102 de los 111 recortes superan 0,60, y en ellos el modelo acierta el 95,1 %.

## 3. Términos de modelos de lenguaje

Con el agente, el proyecto ya incluye un modelo de lenguaje. Estos términos aplican **solo al agente**, no a las redes de visión.

| Término | En este proyecto |
|---|---|
| **Temperatura** | El agente usa `temperature=0`: siempre elige la opción más probable, así que la misma pregunta da respuestas repetibles. Las redes de visión no tienen temperatura: su softmax se aplica tal cual |
| **Prompt** | Las instrucciones del sistema (`SISTEMA` en `agente.py`) más la pregunta del usuario |
| **Tokens y contexto** | Cada vuelta del ciclo envía el historial completo: instrucciones, pregunta, pedidos de herramientas y sus resultados. Son pocos mensajes, lejos del límite del modelo |
| **Herramientas (tool calling)** | Los esquemas JSON de `listar_salones`, `contar_personas` y `calcular_ocupacion` |
| **Chunks y embeddings de texto** | No aplican: son de RAG, y aquí no hay documentos que partir ni buscar |

## 4. Archivos de pesos

| Archivo | Tamaño | Qué es | Dónde está |
|---|---|---|---|
| `clasificador_roles.keras` | 27,9 MB | Clasificador final (arquitectura, pesos y optimizador) | En el repositorio |
| `class_names.json` | 51 bytes | Orden de las clases: estudiante, persona_aseo, persona_seguridad | En el repositorio |
| `yolov8m.pt` | 52,1 MB | Detector de personas | Se descarga solo la primera vez |
| `pesos_base_congelada.weights.h5` | — | Pesos de la etapa A, guardados por si ganaba | Se genera al entrenar; no se sube (`.gitignore`) |
| `roles_yolo.pt` | — | YOLOv8m entrenado con los roles | No existe; ver [Modelos y entrenamiento](Modelos-y-entrenamiento) |
| Modelo de lenguaje | — | `nvidia/nemotron-3.5-super-vl-120b-a12b` | En los servidores de NVIDIA; no se descarga |

## 5. Rendimiento medido

En un portátil sin GPU (AMD Ryzen 5 7520U, 8 núcleos), analizar una foto con las dos redes tardó entre 11 y 16 segundos. Cargar ambos modelos al arrancar la API tarda alrededor de un minuto.

## 6. No registrado

- El historial numérico por época: solo existen las gráficas.
- El tamaño de batch con que se entrenó. El script usa 32 por defecto, y las épocas de las gráficas coinciden con los valores por defecto (15 y 8), pero no hay registro de los argumentos usados.
- El equipo donde se entrenó el modelo actual.
