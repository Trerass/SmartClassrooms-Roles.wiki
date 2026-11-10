# Instalación y uso

## Requisitos

- Python 3.12
- Node.js 20 o superior
- pnpm
- Unos 5 GB libres para TensorFlow y PyTorch

No hace falta GPU para analizar fotos. En un portátil sin GPU, una foto tarda entre unos segundos y unos 20 segundos.

## Poner a funcionar la API

En una terminal, desde la raíz del repositorio:

```powershell
cd vision-service
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app:app --port 8000
```

La primera vez descarga `yolov8m.pt` (unos 50 MB). Cargar los modelos tarda alrededor de un minuto. La API está lista cuando aparece `Application startup complete`.

## Poner a funcionar la página

En otra terminal:

```powershell
cd frontend
pnpm install
pnpm dev
```

Abre `http://localhost:5173`.

Para abrirla desde un celular conectado a la misma red WiFi, usa `pnpm dev --host` y entra con la dirección que muestra la terminal en `Network`.

## Usar la plataforma

1. Elige uno de los tres salones.
2. Pulsa **Subir foto** y escoge una imagen JPG, PNG o WebP de hasta 15 MB.
3. Pulsa **Procesar** y espera. La foto vuelve con un recuadro numerado por persona.
4. A la derecha aparecen el total, el conteo por rol y el porcentaje de la capacidad del salón.
5. En **Recuadros** está cada persona con su número, rol y confianza:
    - marca o desmarca una persona para mostrar u ocultar su recuadro;
    - **Todos** y **Ninguno** muestran u ocultan todos a la vez;
    - al pulsar un recuadro en la foto se resalta su fila en la lista.
6. Pulsa **Quitar foto** para borrar la imagen y su resultado, y subir otro ejemplo.

Los salones son solo espacios de ejemplo: cada uno guarda su propia foto mientras la página siga abierta. Al recargarla se pierden.

Colores de los recuadros:

| Color | Rol |
|---|---|
| Azul | Estudiante |
| Verde | Aseo |
| Rojo | Seguridad |
| Gris | Indeterminado: hay una persona, pero el modelo no está seguro del rol |

## Cambiar los salones

Están en la constante `SALONES` de `frontend/src/app/App.tsx`. Cada uno tiene `id`, `nombre` y `capacidad`.

## Pruebas

GitHub Actions ejecuta las pruebas rápidas y compila la página en cada `push`. Para correrlas a mano, dentro de `vision-service` con el entorno activado:

```powershell
python test_roles_salon.py   # etiquetado y dataset, sin modelos (segundos)
python test_api_errores.py   # errores de la API, sin modelos (segundos)
python test_app.py           # API con los modelos reales (1-2 minutos)
```

Cada una imprime `OK` si todo está bien. Para la página, dentro de `frontend`:

```powershell
pnpm test
```

## Problemas comunes

| Mensaje o síntoma | Causa | Solución |
|---|---|---|
| "El servicio de análisis no está listo" | La API está apagada o sigue cargando | Espera un minuto o enciéndela |
| "No se pudo conectar con el servicio de análisis" | Sin conexión con la API, o pasaron 3 minutos sin respuesta | Revisa que la API siga encendida y reintenta |
| "No se pudo analizar la foto" | Falló el modelo; el detalle queda en la terminal de la API | Reintenta y revisa esa terminal |
| "Formato no admitido" | La foto no es JPG, PNG ni WebP, por ejemplo HEIC | Conviértela a JPG |
| "El archivo no es una imagen válida" | Archivo dañado o que no es una imagen | Usa otra foto |
| "La foto supera los 15 MB" | Archivo muy grande | Usa una versión más liviana |
| No se activa `Activate.ps1` | PowerShell bloquea scripts | `Set-ExecutionPolicy -Scope Process RemoteSigned` en esa terminal |
