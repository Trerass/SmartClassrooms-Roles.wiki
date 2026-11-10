# SmartClassrooms Roles

Plataforma para un ejercicio de clase. Subes una foto de un salón y devuelve la misma imagen con cada persona remarcada, su rol (estudiante, aseo o seguridad) y el conteo total.

Es un proyecto separado de [SmartClassrooms](https://github.com/Trerass/SmartClassrooms), que sigue siendo la base para el sistema con cámaras.

## Cómo funciona, en corto

```mermaid
flowchart LR
    A[Foto de la galería] --> B[Página web en React]
    B -->|POST /analizar| C[API en FastAPI]
    C --> D[YOLOv8m detecta personas]
    D --> E[Recorte de cada persona]
    E --> F[EfficientNetB0 clasifica el rol]
    F --> G[Imagen anotada y conteo]
    G --> B
```

No hay base de datos ni cuentas de usuario. Cada foto se analiza una vez, se devuelve el resultado y no se conserva.

## Páginas

- [Instalación y uso](Instalacion-y-uso): cómo ponerlo a funcionar.
- [Arquitectura](Arquitectura): las piezas, qué hace cada archivo y por qué está hecho así.
- [Modelos y entrenamiento](Modelos-y-entrenamiento): qué modelos usa, qué tan bien funcionan y cómo entrenar YOLOv8m con roles.
- [Redes neuronales](Redes-neuronales): YOLOv8m y EfficientNetB0 por dentro, embeddings, entrenamiento y pesos.
- [API](API): la petición y la respuesta.
- [Limitaciones](Limitaciones): lo que el sistema no hace o hace mal.

## Estado actual

| Parte | Estado |
|---|---|
| Subir foto y ver personas con su rol | Funciona |
| Tres salones con su capacidad | Funciona |
| Detección con YOLOv8m preentrenado | Funciona |
| Clasificador de roles entrenado | Funciona, 79,7 % de accuracy en prueba |
| YOLOv8m entrenado con los roles | Flujo listo y probado; falta revisar las fotos y entrenar en Colab |
