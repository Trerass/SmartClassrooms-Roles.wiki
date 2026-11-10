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
  "roles": [
    { "rol": "Estudiante", "color": "#1f77b4", "personas": 3 },
    { "rol": "Aseo", "color": "#2ca02c", "personas": 1 },
    { "rol": "Seguridad", "color": "#d62728", "personas": 0 },
    { "rol": "Indeterminado", "color": "#7f7f7f", "personas": 1 }
  ],
  "imagen": "data:image/jpeg;base64,..."
}
```

| Campo | Significado |
|---|---|
| `total` | Personas detectadas, incluidas las indeterminadas |
| `roles` | Conteo por rol. `Indeterminado` solo aparece si es mayor que 0 |
| `imagen` | Foto anotada, lista para usar en una etiqueta `<img>` |

**Errores:**

| Código | Cuándo |
|---|---|
| 400 | El archivo está vacío, dañado o no es una imagen |
| 413 | La foto supera los 15 MB |
| 422 | Falta el campo `foto` |
| 500 | Falló el análisis; el detalle queda en el registro de la API |

Si una foto no tiene personas, responde 200 con `total: 0`.
