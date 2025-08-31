# DL_Proyecto_MendietaJeiner_Clasificacion

Este proyecto implementa y compara modelos de deep learning para la clasificación de aves indias usando transfer learning.

## Ruta elegida y Dataset

- **Ruta**: Clasificación de imágenes de aves indias usando modelos preentrenados.
- **Dataset**: ["Indian Birds"](https://www.kaggle.com/datasets/ichhadhari/indian-birds) de Kaggle (Licencia: CC0 1.0 Universal).  
    Solo se utilizan tres clases seleccionadas del dataset original.

## Cómo ejecutar

1. **Abrir el notebook**  
     Abre `notebooks/DL_Proyecto_MendietaJeiner_Clasificacion.ipynb` en Google Colab o Jupyter Notebook.
2. **Seleccionar GPU**  
     Si usas Colab, ve a `Entorno de ejecución > Cambiar tipo de entorno de ejecución > Acelerador de hardware: GPU`.

## Cómo entrenar y evaluar

1. Ejecuta todas las celdas del notebook en orden.
2. El flujo incluye:
     - Descarga y preparación automática del dataset desde Kaggle.
     - Preprocesamiento y creación de DataLoaders.
     - Entrenamiento de modelos (ResNet-50, MobileNetV3-Large, EfficientNet-B0) en dos fases: head y fine-tuning.
     - Evaluación en el set de test y selección del mejor modelo según F1 macro.

## Cómo generar la tabla y el gráfico de métricas

- Al finalizar el entrenamiento y evaluación, el notebook genera automáticamente:
    - Una tabla comparativa de métricas (accuracy, F1, etc.) para cada modelo.
    - Gráficos de curvas de entrenamiento y matrices de confusión.
- Los resultados se guardan en la carpeta `results/`.

## Requisitos

- Python 3.8+
- PyTorch
- torchvision
- timm
- scikit-learn
- matplotlib
- pandas
- kagglehub

Instalación de dependencias principales:
```bash
pip install timm kagglehub scikit-learn matplotlib pandas
```
