# Modelos y entrenamiento

## Lo que funciona hoy

| Etapa | Modelo | Origen |
|---|---|---|
| Detectar personas | YOLOv8m | Preentrenado con COCO, se descarga solo |
| Clasificar el rol | EfficientNetB0 con transfer learning | Entrenado con fotos de la web |

### Resultados del clasificador

Medidos con 74 recortes de prueba que el modelo no vio al entrenar.

| Clase | Precisión | Recall | F1 | Recortes |
|---|---|---|---|---|
| Estudiante | 0,865 | 0,780 | 0,821 | 41 |
| Aseo | 0,708 | 0,850 | 0,773 | 20 |
| Seguridad | 0,769 | 0,769 | 0,769 | 13 |

Accuracy: **0,797**. F1 macro: **0,787**. Con tan pocos recortes, sobre todo de seguridad, estas cifras son orientativas.

![Matriz de confusión](https://raw.githubusercontent.com/Trerass/SmartClassrooms-Roles/main/vision-service/data_roles/modelo/confusion_despues.png)

## Reentrenar el clasificador

Dentro de `vision-service`, con el dataset en `data_roles/`:

```powershell
python roles_salon.py descargar
python roles_salon.py recortar    # después borra a mano los recortes incorrectos
python roles_salon.py dividir
python roles_salon.py entrenar
```

## Entrenar YOLOv8m con los roles

Es la alternativa a las dos etapas: YOLOv8m encuentra a la persona y da su rol en un solo paso. No necesita TensorFlow y es más rápido. Hay que comprobar si acierta tanto como el sistema actual.

### 1. Conseguir y etiquetar las fotos

```powershell
python roles_salon.py descargar --por-busqueda 150   # opcional: más fotos
python roles_salon.py etiquetar
```

**No ejecutes `recortar` después de descargar**: borra los recortes ya revisados.

`etiquetar` detecta a todas las personas de cada foto y les asigna el rol de la carpeta en la que está la foto. Se puede repetir sin perder la revisión hecha. Con las fotos actuales salen 285 fotos útiles: 111 de estudiantes, 116 de aseo y 58 de seguridad.

### 2. Revisar a mano

Abre `data_roles/revision_yolo/` y borra las fotos con recuadros malos o con alguien que no tenga el rol de esa carpeta. Por ejemplo, un profesor en `estudiante`.

Esto importa porque una persona con el rol equivocado le enseña mal al modelo.

### 3. Armar el dataset

```powershell
python roles_salon.py dividir-yolo
tar -a -cf yolo.zip -C data_roles yolo
```

### 4. Entrenar en Google Colab

Colab se usa por la GPU. Sin ella, cada época tarda alrededor de una hora. Sube `yolo.zip` a un cuaderno con GPU y ejecuta:

```python
!pip install -q ultralytics==8.4.201
!unzip -q yolo.zip
!yolo detect train model=yolov8m.pt data=/content/yolo/data.yaml imgsz=640 epochs=80 batch=16 patience=20 freeze=10 name=roles exist_ok=True
```

Al terminar, la salida indica dónde quedó `best.pt`. Descárgalo a `vision-service`.

### 5. Comparar

```powershell
python roles_salon.py comparar --pesos best.pt
```

Muestra el error medio de rol por foto de cada sistema. **Menos es mejor.** El sistema actual da 0,413 con las fotos sin revisar.

La comparación favorece un poco al sistema actual, porque los recuadros de prueba salen de su mismo detector. Prueben también con fotos de salones reales.

### 6. Activar el modelo ganador

Copia `best.pt` como `vision-service/data_roles/modelo/roles_yolo.pt` y reinicia la API. Para volver a las dos etapas, borra ese archivo.

Con YOLO con roles, las detecciones con confianza entre 0,25 y 0,50 cuentan como personas con rol **Indeterminado**.
