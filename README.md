

# Clasificador-imagenes-

# Clasificador de Imágenes con Redes Neuronales (Proyecto 3er Parcial)

Este proyecto consiste en un modelo de aprendizaje por transferencia (Transfer Learning) utilizando **MobileNetV2** en TensorFlow/Keras para reconocer 3 clases de objetos personalizados a partir de fotografías tomadas con un teléfono celular.

## 📋 Clases Seleccionadas y Dataset
Para este proyecto se recolectó un dataset propio compuesto por 30 imágenes de cada una de las siguientes clases (90 imágenes en total):
1. **Barril** (~30 fotos)
2. **Faraon** (~30 fotos)
3. **Kuromi** (~30 fotos)

*Las fotografías fueron tomadas desde diferentes ángulos, condiciones de iluminación y fondos para mejorar la generalización del modelo.*

## 🚀 Modelo y Entrenamiento
* **Arquitectura:** MobileNetV2 (con pesos preentrenados de ImageNet y capas superiores congeladas) + GlobalAveragePooling2D + Capa de salida Dense con activación Softmax.
* **Épocas:** 8
* **Tamaño de lote (batch size):** 16
* **Entorno:** Google Colab con soporte de GPU T4.

## 📊 Resultados y Evaluación

### Gráfica de Exactitud (Accuracy)
El modelo entrenó muy rápido y convergió de manera óptima.
* **Exactitud de validación final:** 100% (1.00)

### Matriz de Confusión
La matriz de confusión en el conjunto de validación (20% de los datos) demuestra que no hubo equivocaciones ni falsas clasificaciones entre los objetos:

<img width="547" height="435" alt="Grafica_exactitud" src="https://github.com/user-attachments/assets/0d270d43-8220-43a2-bb5c-c3820a7bd21f" />
<img width="537" height="438" alt="Matriz" src="https://github.com/user-attachments/assets/45d2049e-c243-4eb8-a344-088138fcc9ff" />
## 📸 Pruebas con Imágenes Nuevas
Se evaluó el modelo con 5 fotografías completamente nuevas (que no pertenecían al dataset original) para comprobar su efectividad, logrando identificar exitosamente los objetos con un alto porcentaje de confianza.
