# API

Con la API encendida, la documentación interactiva está en `http://127.0.0.1:8000/docs`.

## `POST /analizar`

Recibe una foto y devuelve las personas contadas por rol.

**Petición:** `multipart/form-data` con el campo `foto`.

```powershell
curl.exe -F "foto=@foto_salon.jpg" http://127.0.0.1:8000/analizar
```

**Respuesta 200:**

```json
{
  "total": 5,
  "ancho": 554,
  "alto": 554,
  "roles": [
    { "rol": "Estudiante", "color": "#1f77b4", "personas": 3 },
    { "rol": "Aseo", "color": "#2ca02c", "personas": 1 },
    { "rol": "Seguridad", "color": "#d62728", "personas": 0 },
    { "rol": "Indeterminado", "color": "#7f7f7f", "personas": 1 }
  ],
  "detecciones": [
    { "rol": "Estudiante", "color": "#1f77b4", "confianza": 0.871, "caja": [0, 188, 183, 517], "objetos": [] },
    { "rol": "Estudiante", "color": "#1f77b4", "confianza": 0.922, "caja": [44, 67, 138, 200], "objetos": [] }
  ]
}
```

En el ejemplo se muestran solo 2 de las 5 detecciones.

| Campo | Significado |
|---|---|
| `total` | Personas detectadas, incluidas las indeterminadas |
| `ancho`, `alto` | Tamaño de la foto en píxeles, ya girada según su EXIF |
| `roles` | Conteo por rol. `Indeterminado` solo aparece si es mayor que 0 |
| `detecciones` | Una por persona, de izquierda a derecha |
| `detecciones[].caja` | `[x1, y1, x2, y2]` en píxeles de la foto: esquina superior izquierda e inferior derecha |
| `detecciones[].confianza` | Confianza del rol, de 0 a 1 |
| `detecciones[].objetos` | Mochila, bolso, laptop o libro detectados dentro de la caja |

**Errores:**

| Código | Cuándo |
|---|---|
| 400 | El archivo está vacío, dañado o no es una imagen |
| 413 | La foto supera los 15 MB |
| 422 | Falta el campo `foto` |
| 500 | Falló el análisis; el detalle queda en el registro de la API |

Si una foto no tiene personas, responde 200 con `total: 0`.
