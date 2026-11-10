# Redes neuronales

El sistema usa dos redes en cadena: **YOLOv8m** encuentra a cada persona y **EfficientNetB0** decide su rol. Cada dato de esta página se sacó de los archivos reales del proyecto: los pesos, el código de `vision-service/roles_salon.py` y las gráficas guardadas al entrenar. Lo que no quedó registrado se indica como **no registrado**.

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
| Tamaño de análisis (`imgsz`) | 960 px | A 640 se perdían estudiantes tapados y una persona con su balde contaba doble; a 1280 aparecían personas falsas (ver [Arquitectura](Arquitectura)) |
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

Los embeddings no se guardan: se calculan en cada análisis y se descartan. Tampoco hay base vectorial ni búsqueda por similitud.

### Entrenamiento

**Datos.** 496 recortes de personas, sacados de fotos de internet y revisados a mano:

| | Estudiante | Aseo | Seguridad | Total |
|---|---|---|---|---|
| Entrenamiento | 202 | 86 | 53 | 341 |
| Validación | 52 | 18 | 11 | 81 |
| Prueba | 41 | 20 | 13 | 74 |

- La división es 70 / 15 / 15 **por foto de origen**: todos los recortes de una misma foto quedan en la misma parte, para que el modelo no se evalúe con personas que ya vio. La semilla es 42.
- Los recortes los hizo YOLO con el subcomando `recortar`. Sus valores por defecto son confianza 0,40 y personas de al menos 96 px. En fotos de aseo y seguridad se descartan las que tienen más de 2 personas y se toma solo la más grande, para no etiquetar a alguien con el rol equivocado. El zip original incluye `yolov8s.pt` y el script de entonces lo usaba por defecto, así que probablemente los recortes se hicieron con ese detector más pequeño. Los argumentos exactos no quedaron registrados.
- **Pesos por clase** (`compute_class_weight("balanced")`): como hay muchos más estudiantes, los errores en las clases pequeñas cuentan más. Con los conteos de entrenamiento resultan 0,563 para estudiante, 1,322 para aseo y 2,145 para seguridad.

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
| Épocas ejecutadas | 15 (no se detuvo antes) | 6 (early stopping) |
| Early stopping | Pérdida de validación, paciencia 3, se recuperan los mejores pesos | Igual |
| Mejor pérdida de validación | ≈ 0,15 | ≈ 0,13 (época 2) |
| Accuracy de validación en la mejor época | ≈ 0,96 (época 14) | ≈ 0,975 (época 2) |

El modelo final se elige por la **pérdida de validación**, nunca por el test. Ganó el **fine-tuning**. Hay tres comprobaciones independientes:
- el optimizador guardado en el modelo tiene tasa 0,00001;
- 11 de sus 314 tensores de pesos difieren de los de la etapa A;
- en el modelo guardado quedan 1.346.611 parámetros marcados como entrenables (las 16 capas descongeladas más la capa final).

![Curvas de la etapa A](imagenes/curvas_base_congelada.png)

![Curvas de la etapa B](imagenes/curvas_fine_tuning.png)

Los valores marcados con ≈ se leyeron de estas gráficas. El historial numérico de cada época no se guardó.

### Resultados en el conjunto de prueba (74 recortes)

| | Antes del fine-tuning | Después (modelo final) |
|---|---|---|
| Aciertos | 56 de 74 | 59 de 74 |
| Accuracy | 0,757 | 0,797 |

Modelo final, por clase:

| Clase | Precisión | Recall | F1 | Recortes |
|---|---|---|---|---|
| Estudiante | 0,865 | 0,780 | 0,821 | 41 |
| Aseo | 0,708 | 0,850 | 0,773 | 20 |
| Seguridad | 0,769 | 0,769 | 0,769 | 13 |

F1 macro: 0,787. El fine-tuning mejoró sobre todo a estudiante: pasó de 29 a 32 aciertos, y bajaron de 7 a 3 los estudiantes confundidos con seguridad.

| Antes | Después |
|---|---|
| ![Matriz antes](imagenes/confusion_antes.png) | ![Matriz después](imagenes/confusion_despues.png) |

En validación el accuracy llegó a 0,96–0,975, pero en prueba es 0,797. Con conjuntos tan pequeños (81 y 74 recortes), unas pocas fotos difíciles mueven mucho la cifra. Más datos, sobre todo de seguridad, darían una medida más estable.

### Cómo se decide el rol

1. La red da una probabilidad para cada rol; las tres suman 1.
2. Se toma el rol con la probabilidad más alta.
3. Si esa probabilidad es menor a **0,60**, la persona queda como **Indeterminado**: se cuenta, pero sin rol.

## 3. Términos que no aplican a este proyecto

| Término | Por qué no aplica | Lo más parecido aquí |
|---|---|---|
| **Temperatura** | Es un parámetro de los modelos que generan texto o eligen al azar entre opciones. Aquí no se genera nada ni hay azar al predecir: el softmax se aplica tal cual y siempre gana la clase más probable | Los umbrales de confianza: 0,40 para detectar y 0,60 para asignar rol |
| **Chunks** | Se usan para partir textos largos antes de dárselos a un modelo de lenguaje. Aquí no se procesa texto | La foto se analiza completa, y cada persona se recorta por separado para el clasificador |
| **Tokens, prompts, contexto** | Son conceptos de modelos de lenguaje | No hay ninguno en el proyecto |

## 4. Archivos de pesos

| Archivo | Tamaño | Qué es | Dónde está |
|---|---|---|---|
| `clasificador_roles.keras` | 27,9 MB | Clasificador final (arquitectura, pesos y optimizador) | En el repositorio |
| `class_names.json` | 51 bytes | Orden de las clases: estudiante, persona_aseo, persona_seguridad | En el repositorio |
| `yolov8m.pt` | 52,1 MB | Detector de personas | Se descarga solo la primera vez |
| `pesos_base_congelada.weights.h5` | 16,9 MB | Pesos de la etapa A, guardados por si ganaba | Solo en el zip original |
| `yolov8s.pt` | 22,6 MB | Detector más pequeño, usado para hacer los recortes | Solo en el zip original |
| `roles_yolo.pt` | — | YOLOv8m entrenado con los roles | Todavía no existe; ver [Modelos y entrenamiento](Modelos-y-entrenamiento) |

## 5. Rendimiento medido

En un portátil sin GPU (AMD Ryzen 5 7520U, 8 núcleos), analizar una foto con las dos redes tardó entre 11 y 16 segundos. Cargar ambos modelos al arrancar la API tarda alrededor de un minuto.

## 6. No registrado

- Los argumentos usados en `recortar` y el detector con que se hicieron los recortes.
- El tamaño de batch con que se entrenó el clasificador. El script usa 32 por defecto, y las épocas de las gráficas coinciden con los valores por defecto (15 y 8), pero no hay registro de los argumentos usados.
- El tiempo de entrenamiento y el equipo donde se hizo.
- El historial numérico por época: solo existen las gráficas.
