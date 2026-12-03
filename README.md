# Detección de tumores cerebrales en resonancia: CNN propia vs. VGG16

Proyecto Parcial 1P · Aprendizaje Profundo y Reforzado · Universidad de Guayaquil
Carrera de Ciencia de Datos e Inteligencia Artificial · Paralelo 6-1 · Grupo 3

**Integrantes:** Bailón Vera, Guadalupe Elizabeth · Mejía Nazareno, Jean Carlos · Padilla Marmolejo, Juan Irwin · Rodríguez Bautista, Juren David

## Resumen

Replicamos la comparación entre una CNN propia y VGG16 con transferencia de aprendizaje para clasificar resonancias magnéticas cerebrales en 4 clases: glioma, meningioma, hipófisis y sin tumor.

Al revisar el código original encontramos que usaba el conjunto de test como validación. Lo corregimos con una validación propia (15 % del entrenamiento, estratificada, `random_state=42`) y usamos esa réplica corregida como línea base.

**Nuestra versión:** cambiamos una sola variable, la cantidad de capas del VGG16 que se entrenan, con 3 semillas por configuración (42, 133 y 7).

| Config | Capas entrenables |
|---|---|
| A (línea base) | `block5` |
| B | ninguna (extracción de características) |
| C | `block4` + `block5` |

## Datos y artículo original

- Registro de Zenodo: DOI [10.5281/zenodo.15704589](https://doi.org/10.5281/zenodo.15704589), licencia CC BY 4.0.
- Artículo: Mayer,Simone
 
Hartmann, Dennis
 
Auer, Florian
 
Krafft,Tamara

March 30, 2023

- **El dataset no está en este repositorio.** Se descarga de Zenodo y se coloca en `data/`.

## Estructura

```
notebooks/
  01_exploracion.ipynb        exploración de los datos
  02_replica.ipynb            réplica del código original (CNN propia y VGG16)
  03_nuestra_version.ipynb    nuestra versión: configuraciones A, B y C
results/                      métricas, tablas y figuras generadas
informe/                      informe en PDF
presentacion/                 diapositivas en PDF
data/                         dataset (no se sube a Git)
requirements.txt
```

## Cómo reproducir

1. Crear un entorno con Python 3.13 e instalar las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
2. Descargar el dataset de Zenodo y descomprimirlo en https://zenodo.org/records/15704589
3. Ajustar las rutas `train_directory` y `test_directory` al inicio de cada cuaderno. Los cuadernos guardados usan rutas de Kaggle (`/kaggle/input/...`).
4. Ejecutar en orden `01_exploracion`, `02_replica` y `03_nuestra_version`.

Detalles del protocolo:

- Semillas: 42, 133 y 7 (`random`, `numpy` y `tensorflow`).
- Partición: 15 % del entrenamiento como validación, estratificada, `random_state=42`. Índices guardados en `results/idx_train.npy` y `results/idx_val.npy`.
- Imágenes: 150×150, normalizadas dividiendo entre 255.
- Entrenamiento: Adam con learning rate 1e-5, 20 épocas, `ReduceLROnPlateau` y `EarlyStopping` sobre la `val_loss` de la validación propia. El test se usa solo al final.
- Entorno de los resultados: Kaggle, 2 GPU, Python 3.13.16, TensorFlow 2.21.0.

## Resultados (test, 1.121 imágenes, media ± desviación de 3 semillas)

| Config | Accuracy | F1 macro | Recall meningioma |
|---|---|---|---|
| A (`block5`) | 97,02 ± 0,83 % | 0,962 | 0,931 |
| B (extracción) | 83,14 ± 0,93 % | 0,810 | 0,559 |
| C (`block4` + `block5`) | 98,04 ± 0,31 % | 0,975 | 0,954 |

- **B es claramente peor**, sobre todo en meningioma, y no llegó a converger en 20 épocas.
- **A y C quedan muy cerca.** C fue algo mejor en esta corrida, pero con 3 semillas y variaciones entre ejecuciones lo tratamos como una tendencia y no como una diferencia concluyente.
- Las tablas completas, las curvas de entrenamiento y las matrices de confusión están en `results/`.

## Limitaciones

- Solo 3 semillas y una única partición de test.
- Solo 20 épocas: B no convergió y la validación de C seguía mejorando.
- Aun con semillas fijas, los resultados varían entre ejecuciones y equipos por el no determinismo de la GPU y las versiones de las librerías.
- No verificamos si hay imágenes casi duplicadas entre entrenamiento y test.
- El modelo no generaliza a imágenes de otras fuentes: se evaluó solo con este dataset.
- No es un dispositivo médico ni sustituye el criterio de un profesional de la salud.

## App de demostración (extra, no forma parte del experimento)

Aplicación Flask que clasifica una imagen con el modelo de la configuración C exportado a ONNX.

- Código: https://github.com/Kaproc/grupo3-tumores-cerebrales
- En línea: https://grupo3-tumores-app.onrender.com (el plan gratuito se duerme tras un rato sin uso, así que el primer acceso puede tardar).

## Uso de herramientas de inteligencia artificial

[COMPLETAR con exactitud: qué herramientas se usaron y para qué.]
