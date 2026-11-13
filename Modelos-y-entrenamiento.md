# Modelos y entrenamiento

El agente no se entrena: usa un modelo de lenguaje preentrenado (ver [Agente](Agente)). Lo que sí se entrenó es el **clasificador de roles**, que es parte de la herramienta de visión.

| Etapa | Modelo | Origen |
|---|---|---|
| Responder preguntas | `nvidia/nemotron-3.5-super-vl-120b-a12b` | Preentrenado, se usa por NVIDIA NIM |
| Detectar personas | YOLOv8m | Preentrenado con COCO, se descarga solo |
| Clasificar el rol | EfficientNetB0 con transfer learning | Entrenado con fotos de la web |

## Dataset

| | Estudiante | Aseo | Seguridad | Total |
|---|---|---|---|---|
| Fotos descargadas (`escenas/`) | 387 | 374 | 317 | 1.078 |
| Recortes revisados (`recortes/`, `.jpg`) | 306 | 237 | 211 | 754 |
| Train | 217 | 166 | 150 | 533 |
| Validation | 45 | 35 | 30 | 110 |
| Test | 44 | 36 | 31 | 111 |

Conteos de los archivos `SmartClassrooms_escenas.zip` y `SmartClassrooms_recortes.zip`, con la partición que genera `dividir`.

- **Fuente:** búsquedas en español e inglés por rol (`SEARCHES` en `roles_salon.py`, con DuckDuckGo). Se sumaron fotos de guardias elegidas a mano y fotos de salones reales.
- **Recortes:** YOLOv8m recorta a cada persona con un margen del 8 %. Se descartan las personas de menos de 96 px de lado y las fotos de aseo o seguridad con más de 2 personas, porque no se sabe cuál tiene el rol.
- **Revisión a mano:** se borraron dibujos, recortes sin persona o sin rol visible, personas de otra clase y niños de colegio, porque el sistema es para salones universitarios.
- **Partición 70 / 15 / 15 por foto de origen:** los recortes de una misma foto nunca quedan en dos conjuntos distintos. Las fotos se ordenan por un hash fijo de su nombre, así que agregar fotos solo mueve las del borde y el test se mantiene entre entrenamientos.
- **Siempre a train:** las fotos de `data_roles/solo_train.txt` (salones reales y guardias elegidos a mano), porque son escasas y conviene que el modelo aprenda de ellas. No inflan la nota: simplemente no están en el test.

## Resultados del clasificador

Medidos con el modelo del repositorio sobre los 111 recortes de test, que el modelo no vio al entrenar.

| Modelo | Aciertos | Accuracy (IC 95 %) | F1 macro |
|---|---|---|---|
| Clase mayoritaria (siempre "estudiante") | 44 de 111 | 0,396 | 0,189 |
| Antes del fine-tuning | 100 de 111 | 0,901 | 0,901 |
| **Modelo final (fine-tuning)** | **101 de 111** | **0,910 (0,856–0,964)** | **0,911** |

Modelo final, por clase:

| Clase | Precisión | Recall | F1 | Recortes |
|---|---|---|---|---|
| Estudiante | 0,974 | 0,841 | 0,902 | 44 |
| Aseo | 0,892 | 0,917 | 0,904 | 36 |
| Seguridad | 0,861 | 1,000 | 0,925 | 31 |

![Matriz de confusión](https://raw.githubusercontent.com/Trerass/SmartClassrooms-Roles/main/vision-service/data_roles/modelo/confusion_despues.png)

- **Lo que más pesó fue la calidad de los datos.** El primer modelo, con 496 recortes y otro test de 74, tenía 0,797. Más fotos de aseo y seguridad, la revisión a mano y el cambio de niños de colegio por universitarios lo llevaron a 0,910. Como el test cambió, la comparación es orientativa.
- **El fine-tuning aporta poco aquí:** un recorte más (de 100 a 101).
- **Errores que quedan (10):**
  - 7 estudiantes tomados como personal: 4 como aseo y 3 como seguridad. Suelen ser personas de pie, de espaldas o con chaqueta oscura.
  - 3 de aseo: 2 tomados como seguridad y 1 como estudiante. Suelen ser personas limpiando con ropa de calle.
  - Ningún guardia se pierde (31 de 31), pero 5 de las 36 veces que el modelo dice "seguridad" se equivoca.
- **Con el umbral de 0,60:** 102 de 111 recortes lo superan, y en ellos la accuracy es 0,951. Los otros 9 quedarían como Indeterminado.

> El README de una versión anterior decía 0,919 (0,892 antes del fine-tuning). Esas cifras no coinciden con el modelo ni con las matrices que hay en el repositorio. Las de esta página coinciden con las matrices de confusión guardadas en `data_roles/modelo/` y se midieron otra vez con el modelo del repositorio.

## Reentrenar el clasificador

Dentro de `vision-service`, con el dataset en `data_roles/`:

```powershell
python roles_salon.py descargar                 # --clases para bajar solo algunas
python roles_salon.py recortar --solo-nuevas    # sin --solo-nuevas rehace todo y se pierde la revisión a mano
#   >>> revisa a mano data_roles/recortes/ <<<
python roles_salon.py dividir                   # partición fija 70/15/15
python roles_salon.py entrenar                  # fases 1 y 2; métricas y gráficas en data_roles/modelo/
```

En CPU, el entrenamiento tarda unos 5 minutos.

## Alternativa: YOLOv8m con los roles

En vez de dos etapas, YOLOv8m encontraría a la persona y daría su rol en un solo paso. Está implementado en `roles_salon.py` (`etiquetar`, `dividir-yolo` y `comparar`), pero **no se entrenó**. Si existe `data_roles/modelo/roles_yolo.pt`, la API lo usa en lugar de las dos etapas.

Pasos:
1. `python roles_salon.py etiquetar`, y revisar a mano `data_roles/revision_yolo/`.
2. `python roles_salon.py dividir-yolo`, y comprimir `data_roles/yolo` para subirlo a Google Colab con GPU.
3. En Colab:

   ```python
   !pip install -q ultralytics==8.4.201
   !unzip -q yolo.zip
   !yolo detect train model=yolov8m.pt data=/content/yolo/data.yaml imgsz=640 epochs=80 batch=16 patience=20 freeze=10 name=roles exist_ok=True
   ```

4. `python roles_salon.py comparar --pesos best.pt` muestra el error medio de rol por foto de cada sistema. Menos es mejor.
5. Si gana, copiar `best.pt` como `data_roles/modelo/roles_yolo.pt` y reiniciar la API. Para volver atrás, se borra ese archivo.
