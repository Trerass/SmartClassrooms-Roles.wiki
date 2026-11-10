# Arquitectura

Son dos procesos: una página web y una API. No hay base de datos, colas ni servicios externos. Para tres salones y una foto a la vez no hace falta más.

```mermaid
flowchart LR
    subgraph Navegador
        W[React + Vite]
    end
    subgraph API["API (FastAPI, puerto 8000)"]
        R["/analizar"]
        M{"¿Existe roles_yolo.pt?"}
        DE["Dos etapas: YOLOv8m + EfficientNetB0"]
        YR["YOLOv8m con roles"]
        D[Arma la respuesta]
    end
    W -->|"foto (multipart)"| R
    R --> M
    M -->|No| DE
    M -->|Sí| YR
    DE --> D
    YR --> D
    D -->|"JSON: conteo y caja de cada persona"| W
```

En desarrollo, Vite reenvía las peticiones a `/analizar` hacia `http://127.0.0.1:8000`, así que la página y la API se ven como un solo sitio.

## Recorrido de una foto

1. La página envía el archivo a `POST /analizar`.
2. La API rechaza archivos de más de 15 MB o que no sean imágenes.
3. La imagen se abre y se corrige su rotación, porque los celulares la guardan aparte en los datos EXIF.
4. YOLOv8m analiza la foto a 960 px y encuentra a las personas con confianza de al menos 0,40. Se ignoran las de menos de 16 píxeles de lado. A 640 px se perdían estudiantes tapados al fondo y una persona con su balde contaba doble; a 1280 px aparecían personas que no existen.
5. Cada persona se recorta y EfficientNetB0 la clasifica. Si la confianza del rol es menor a 0,60, queda como **Indeterminado**, pero sigue contando en el total.
6. La API devuelve el conteo y, para cada persona, su caja, rol y confianza, numeradas de izquierda a derecha.
7. La página dibuja los recuadros sobre la foto original, así se pueden mostrar u ocultar uno por uno sin volver a llamar a la API.

Las fotos se analizan una a la vez porque YOLO no es seguro entre hilos. Si llegan dos, la segunda espera.

## Archivos

| Archivo | Qué hace |
|---|---|
| `frontend/src/app/App.tsx` | Toda la página: salones, subida y resultados |
| `frontend/vite.config.ts` | Servidor de desarrollo y reenvío a la API |
| `vision-service/app.py` | La API: valida la foto, elige el modelo y arma la respuesta |
| `vision-service/roles_salon.py` | Descarga, etiquetado, entrenamiento, inferencia y dibujo; también funciona por línea de comandos |
| `vision-service/data_roles/modelo/` | Clasificador entrenado y sus clases |
| `vision-service/test_app.py` | Prueba de la API con los modelos reales |
| `vision-service/test_roles_salon.py` | Prueba del etiquetado y del dataset |

No están en el repositorio: el dataset (imágenes de la web que no se pueden redistribuir) y `yolov8m.pt` (se descarga solo).

## Por qué está hecho así

| Decisión | Motivo |
|---|---|
| Sin base de datos | El ejercicio solo necesita analizar una foto y mostrarla |
| Sin Docker | TensorFlow y PyTorch hacen una imagen enorme, y se ejecuta en un solo PC |
| Dos etapas | El clasificador ve a cada persona ampliada, y YOLO ya viene entrenado con muchísimas personas |
| Modelo elegido por la existencia de un archivo | Permite probar YOLO con roles y volver atrás con solo borrar un archivo |
| Salones en el código | Son tres fijos; no justifican una pantalla de administración |
