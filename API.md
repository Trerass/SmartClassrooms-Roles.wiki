# API

Con la API encendida, la documentación interactiva está en `http://127.0.0.1:8000/docs`.

| Método y ruta | Para qué |
|---|---|
| `POST /analizar` | Cuenta las personas de una foto por rol |
| `POST /preguntar` | Hace una pregunta al agente |
| `DELETE /analisis/{salon}` | Borra el conteo guardado de un salón |

## `POST /analizar`

Recibe una foto y devuelve las personas contadas por rol.

**Petición:** `multipart/form-data` con estos campos:

| Campo | Obligatorio | Qué es |
|---|---|---|
| `foto` | Sí | La imagen |
| `salon` | No | Id del salón, por ejemplo `38-101`. Si viene y existe, el conteo queda guardado para el agente |

```powershell
curl.exe -F "foto=@foto_salon.jpg" -F "salon=38-102" http://127.0.0.1:8000/analizar
```

**Respuesta 200:**

```json
{
  "total": 5,
  "ancho": 554,
  "alto": 554,
  "roles": [
    { "rol": "Estudiante", "color": "#1f77b4", "personas": 4 },
    { "rol": "Aseo", "color": "#2ca02c", "personas": 1 },
    { "rol": "Seguridad", "color": "#d62728", "personas": 0 }
  ],
  "detecciones": [
    { "rol": "Estudiante", "color": "#1f77b4", "confianza": 0.965, "caja": [0, 188, 183, 517], "objetos": [] },
    { "rol": "Estudiante", "color": "#1f77b4", "confianza": 0.982, "caja": [44, 67, 138, 200], "objetos": [] },
    { "rol": "Aseo", "color": "#2ca02c", "confianza": 0.999, "caja": [200, 3, 370, 427], "objetos": [] },
    { "rol": "Estudiante", "color": "#1f77b4", "confianza": 0.746, "caja": [434, 166, 553, 516], "objetos": [] },
    { "rol": "Estudiante", "color": "#1f77b4", "confianza": 0.951, "caja": [444, 44, 551, 209], "objetos": [] }
  ]
}
```

Es la respuesta real para `foto_salon.jpg` con el modelo actual.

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

## `POST /preguntar`

**Petición:** JSON con la pregunta. Se usan como máximo 500 caracteres.

```powershell
curl.exe -X POST http://127.0.0.1:8000/preguntar -H "Content-Type: application/json" -d '{\"pregunta\": \"¿Qué porcentaje de ocupación tiene el 38-101 y hay alguien de aseo?\"}'
```

**Respuesta 200.** Este es un resultado real, con la foto `fotos_prueba/salon_aseo.webp` procesada como 38-101 (la hora es la del análisis):

```json
{
  "respuesta": "El salón 38-101 tiene una ocupación del 40% (16 de 40 personas). Sí, hay una persona de personal de aseo.",
  "pasos": [
    { "herramienta": "listar_salones", "argumentos": {},
      "resultado": { "salones": [
        { "id": "38-101", "nombre": "Aula 38-101", "capacidad": 40, "tiene_foto_analizada": true },
        { "id": "38-102", "nombre": "Aula 38-102", "capacidad": 35, "tiene_foto_analizada": false },
        { "id": "38-201", "nombre": "Aula 38-201", "capacidad": 45, "tiene_foto_analizada": false } ] } },
    { "herramienta": "contar_personas", "argumentos": { "salon": "38-101" },
      "resultado": { "salon": "38-101", "total": 16,
        "por_rol": { "Estudiante": 15, "Aseo": 1, "Seguridad": 0, "Indeterminado": 0 }, "hora_analisis": "21:03" } },
    { "herramienta": "calcular_ocupacion", "argumentos": { "salon": "38-101" },
      "resultado": { "salon": "38-101", "personas": 16, "capacidad": 40, "ocupacion_pct": 40.0, "supera_capacidad": false, "cupos_libres": 24 } }
  ],
  "limite_alcanzado": false
}
```

| Campo | Significado |
|---|---|
| `respuesta` | Texto final del agente |
| `pasos` | Cada herramienta llamada, en orden, con sus argumentos y su resultado |
| `limite_alcanzado` | `true` si se llegó a 6 herramientas. La respuesta empieza entonces con "(Se alcanzó el límite…)" |

**Errores:**

| Código | Cuándo |
|---|---|
| 400 | La pregunta está vacía |
| 422 | Falta el campo `pregunta` |
| 502 | El modelo de lenguaje no respondió: clave inválida, sin internet o servicio caído |
| 503 | No hay clave configurada (`NVIDIA_API_KEY`) |

## `DELETE /analisis/{salon}`

Borra el conteo guardado del salón. La página lo llama al pulsar **Quitar foto**, para que el agente no responda con datos de una foto que ya no está. Responde 204, exista o no el conteo.
