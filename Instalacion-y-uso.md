# Instalación y uso

## Requisitos

- Python 3.12
- Node.js 20 o superior
- pnpm
- Unos 5 GB libres para TensorFlow y PyTorch
- Para el asistente: conexión a internet y una clave gratuita de NVIDIA NIM

No hace falta GPU. En un portátil sin GPU, analizar una foto tarda entre unos segundos y unos 20 segundos.

## 1. Instalar la API

En una terminal, desde la raíz del repositorio:

```powershell
cd vision-service
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

> En Windows, si `pip install` falla con un error de rutas demasiado largas, crea el entorno en una ruta corta, por ejemplo `py -3.12 -m venv C:\venvs\salones`, y usa `C:\venvs\salones\Scripts\python.exe` en lugar de `python`.

## 2. Configurar la clave del modelo de lenguaje

1. Crea una clave en [build.nvidia.com](https://build.nvidia.com). Empieza por `nvapi-`.
2. Dentro de `vision-service`, copia la plantilla:

   ```powershell
   copy .env.example .env
   ```

3. Abre `.env` y pon tu clave en `NVIDIA_API_KEY`.

`.env` está en `.gitignore`: **nunca se sube al repositorio**. También sirve definir la clave como variable de entorno (`$env:NVIDIA_API_KEY="nvapi-..."`).

Sin clave, la subida y el análisis de fotos funcionan igual. Solo el asistente responde "Falta la clave del modelo".

## 3. Encender la API y la página

Terminal 1, en `vision-service` con el entorno activado:

```powershell
uvicorn app:app --port 8000
```

La primera vez descarga `yolov8m.pt` (unos 50 MB). Cargar los modelos tarda alrededor de un minuto. La API está lista cuando aparece `Application startup complete`.

Terminal 2:

```powershell
cd frontend
pnpm install
pnpm dev
```

Abre `http://localhost:5173`. Para abrirla desde un celular en la misma red WiFi, usa `pnpm dev --host` y entra con la dirección que aparece en `Network`.

## Usar la plataforma

La página tiene dos pestañas.

### Fotos

1. Elige uno de los tres salones.
2. Pulsa **Subir foto** y escoge una imagen JPG, PNG o WebP de hasta 15 MB.
3. Pulsa **Procesar** y espera. La foto vuelve con un recuadro numerado por persona, y el conteo queda disponible para el asistente.
4. A la derecha aparecen el total, el conteo por rol y el porcentaje de la capacidad del salón.
5. En **Recuadros** aparece cada persona con su número, rol y confianza:
    - marca o desmarca una persona para mostrar u ocultar su recuadro;
    - **Todos** y **Ninguno** muestran u ocultan todos a la vez;
    - al pulsar un recuadro en la foto se resalta su fila en la lista.
6. **Quitar foto** borra la imagen, su resultado y el conteo que usaba el asistente.

| Color | Rol |
|---|---|
| Azul | Estudiante |
| Verde | Aseo |
| Rojo | Seguridad |
| Gris | Indeterminado: hay una persona, pero el modelo no está seguro del rol |

### Asistente

Escribe una pregunta o usa una de las sugerencias, por ejemplo *"¿Qué salón está más lleno?"*. Debajo de cada respuesta, el desplegable **herramientas usadas** muestra cada herramienta que llamó el agente, con sus argumentos y su resultado.

El asistente solo conoce los salones que ya tienen una foto procesada. Los conteos viven en la memoria de la API: si se reinicia, hay que volver a procesar las fotos.

### Por consola, sin la página

Dentro de `vision-service`:

```powershell
python agente.py --foto 38-101=fotos_prueba/salon_aseo.webp "¿Qué tan lleno está el 38-101?"
python casos_agente.py    # los 5 casos de prueba; escribe casos_agente_salida.md
```

## Cuaderno explicativo

`vision-service/explicacion_proyecto.ipynb` explica el proyecto con ejemplos que se ejecutan: la arquitectura, cómo se analiza una imagen (píxeles y convoluciones), YOLO con IoU y NMS, EfficientNet con softmax y umbral, el entrenamiento y el ciclo del agente, con animaciones. Ábrelo con el kernel del entorno virtual (`pip install ipykernel` si hace falta). Las celdas del agente necesitan internet y la clave en `.env`.

## Cambiar los salones

Están en dos lugares, que deben coincidir: la constante `SALONES` de `frontend/src/app/App.tsx` y la de `vision-service/agente.py`. Cada salón tiene `id`, `nombre` y `capacidad`.

## Dataset

El dataset no está en el repositorio, porque son imágenes de internet que no se pueden redistribuir. Para reentrenar, pide a tu equipo los zips `SmartClassrooms_escenas.zip` y `SmartClassrooms_recortes.zip`. Descomprímelos dentro de `vision-service`: cada uno crea su carpeta en `data_roles/`. Después ejecuta `python roles_salon.py dividir`.

Para usar la plataforma no hace falta el dataset: el clasificador entrenado sí está en el repositorio.

## Pruebas

GitHub Actions ejecuta las pruebas rápidas y compila la página en cada `push`. Para correrlas a mano, dentro de `vision-service` con el entorno activado:

```powershell
python test_agente.py        # ciclo del agente con un LLM simulado, sin clave (segundos)
python test_roles_salon.py   # pipeline de datos, sin modelos (segundos)
python test_api_errores.py   # errores de la API, sin modelos (segundos)
python test_app.py           # API con los modelos reales (1-2 minutos)
```

Cada una imprime `OK` si todo está bien. Para la página, dentro de `frontend`, `pnpm test`.

## Problemas comunes

| Mensaje o síntoma | Causa | Solución |
|---|---|---|
| "Falta la clave del modelo" | No hay `NVIDIA_API_KEY` | Configúrala (paso 2) y reinicia la API |
| "El modelo de lenguaje no respondió" | Clave inválida, sin internet o NVIDIA no disponible | Revisa la clave y la conexión, y reintenta |
| "No se pudo conectar con el asistente" o "El asistente no está disponible" | La API está apagada o sigue cargando | Enciéndela o espera un minuto |
| El asistente dice que un salón no tiene foto | No se procesó o la API se reinició | Procesa la foto otra vez en **Fotos** |
| "El servicio de análisis no está listo" | La API está apagada o sigue cargando | Espera un minuto o enciéndela |
| "No se pudo conectar con el servicio de análisis" | Sin conexión con la API, o pasaron 3 minutos sin respuesta | Revisa que la API siga encendida y reintenta |
| "No se pudo analizar la foto" | Falló el modelo; el detalle queda en la terminal de la API | Reintenta y revisa esa terminal |
| "Formato no admitido" | La foto no es JPG, PNG ni WebP, por ejemplo HEIC | Conviértela a JPG |
| "El archivo no es una imagen válida" | Archivo dañado o que no es una imagen | Usa otra foto |
| "La foto supera los 15 MB" | Archivo muy grande | Usa una versión más liviana |
| `UnicodeEncodeError` al ejecutar `roles_salon.py` | La consola de Windows no imprime el símbolo ✓ | Antes, `$env:PYTHONIOENCODING="utf-8"` |
| `Could not import module "app"` | `uvicorn` se ejecutó fuera de `vision-service` | Entra a `vision-service` y repite |
| No se activa `Activate.ps1` | PowerShell bloquea scripts | `Set-ExecutionPolicy -Scope Process RemoteSigned` en esa terminal |
