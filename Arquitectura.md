# Arquitectura

Son dos procesos: una página web y una API. Además, la API usa un servicio externo: el modelo de lenguaje en NVIDIA NIM. No hay base de datos ni colas. Para tres salones y una foto a la vez no hace falta más.

```mermaid
flowchart LR
    subgraph Navegador
        W[React + Vite<br/>pestañas Fotos y Asistente]
    end
    subgraph API["API (FastAPI, puerto 8000)"]
        R["POST /analizar"]
        V["Visión: YOLOv8m + EfficientNetB0"]
        C[("ANALISIS<br/>último conteo por salón")]
        Q["POST /preguntar"]
        AG["agente.py<br/>ciclo + 3 herramientas"]
        X["DELETE /analisis/{salon}"]
    end
    NIM["LLM en NVIDIA NIM"]
    W -->|"foto + salón"| R --> V
    V -->|"conteo por rol"| C
    R -->|"cajas y roles"| W
    W -->|pregunta| Q --> AG
    AG <-->|"mensajes y pedidos de herramientas"| NIM
    AG -->|contar_personas| C
    AG -->|"respuesta + pasos"| W
    W -->|"al quitar la foto"| X --> C
```

En desarrollo, Vite reenvía `/analizar`, `/preguntar` y `/analisis` a `http://127.0.0.1:8000`, así que la página y la API se ven como un solo sitio.

## Recorrido de una foto

1. La página envía el archivo y el id del salón a `POST /analizar`.
2. La API rechaza archivos de más de 15 MB o que no sean imágenes.
3. La imagen se abre y se corrige su rotación, porque los celulares la guardan aparte, en los datos EXIF.
4. YOLOv8m analiza la foto a 960 px y encuentra a las personas con una confianza de al menos 0,40. Se ignoran las de menos de 16 píxeles de lado. A 640 px se perdían estudiantes tapados al fondo y una persona con su balde contaba doble; a 1280 px aparecían personas que no existen.
5. Cada persona se recorta y EfficientNetB0 la clasifica. Si la confianza del rol es menor a 0,60, queda como **Indeterminado**, pero sigue contando en el total.
6. Si la petición trae un salón válido, la API guarda **solo el conteo** de ese salón y la hora en el diccionario `ANALISIS` de `agente.py`. Reemplaza al anterior. La foto no se guarda.
7. La API devuelve el conteo y, para cada persona, su caja, rol y confianza, numeradas de izquierda a derecha.
8. La página dibuja los recuadros sobre la foto original. Así se pueden mostrar u ocultar uno por uno sin volver a llamar a la API.

Las fotos se analizan una a la vez porque YOLO no es seguro entre hilos. Si llegan dos, la segunda espera.

## Recorrido de una pregunta

1. La página envía la pregunta a `POST /preguntar`. La API la recorta a 500 caracteres.
2. `agente.preguntar` le pasa al modelo de lenguaje la pregunta, las instrucciones y los esquemas de las herramientas.
3. Cuando el modelo pide una herramienta, la API la ejecuta localmente y le devuelve el resultado. Esto se repite hasta que responde o se alcanza el límite de 6 herramientas.
4. La página muestra la respuesta y, en un desplegable, los pasos: herramienta, argumentos y resultado.

Al modelo de lenguaje solo le llegan la pregunta y los números de las herramientas. **Nunca recibe la foto.** El detalle está en [Agente](Agente).

## Archivos

| Archivo | Qué hace |
|---|---|
| `frontend/src/app/App.tsx` | Toda la página: salones, subida, resultados y chat con el asistente |
| `frontend/vite.config.ts` | Servidor de desarrollo y reenvío a la API |
| `vision-service/app.py` | La API: `/analizar`, `/preguntar` y `/analisis/{salon}` |
| `vision-service/agente.py` | Agente: herramientas, esquemas, instrucciones, ciclo con límite y uso por consola |
| `vision-service/casos_agente.py` | Corre los 5 casos de prueba y escribe `casos_agente_salida.md` |
| `vision-service/roles_salon.py` | Descarga, recorte, partición, entrenamiento, inferencia y dibujo; también funciona por línea de comandos |
| `vision-service/explicacion_proyecto.ipynb` | Cuaderno que explica el proyecto con ejemplos y animaciones |
| `vision-service/.env.example` | Plantilla de la clave del modelo de lenguaje |
| `vision-service/data_roles/modelo/` | Clasificador entrenado, sus clases, matrices de confusión y curvas |
| `vision-service/data_roles/solo_train.txt` | Fotos que siempre van a train |
| `vision-service/test_*.py` | Pruebas: agente, API, pipeline de datos y modelos reales |

No están en el repositorio:
- el dataset, porque son imágenes de la web que no se pueden redistribuir;
- `yolov8m.pt`, que se descarga solo;
- `.env`, con la clave.

## Por qué está hecho así

| Decisión | Motivo |
|---|---|
| Agente y no RAG | Las respuestas dependen de datos que cambian (la última foto) y de cálculos, no de documentos |
| El LLM no ve la foto | Privacidad, y la visión propia ya da el conteo. El LLM solo razona con números |
| Herramienta de cálculo aparte | Los modelos de lenguaje se equivocan en cuentas; `calcular_ocupacion` es exacta |
| Cliente compatible con OpenAI | El mismo código sirve para NVIDIA NIM u otro proveedor, cambiando dos variables |
| Conteos en memoria y sin base de datos | Solo importa el último conteo de cada salón; al reiniciar se vuelven a procesar las fotos |
| Sin Docker | TensorFlow y PyTorch hacen una imagen enorme, y se ejecuta en un solo PC |
| Dos etapas de visión | El clasificador ve a cada persona ampliada, y YOLO ya viene entrenado con muchísimas personas |
| Salones en el código | Son tres fijos; no justifican una pantalla de administración |
