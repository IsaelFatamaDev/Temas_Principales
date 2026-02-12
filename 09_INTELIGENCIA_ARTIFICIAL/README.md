# 📘 Tema 09: Inteligencia Artificial

## Índice
- [9.1 Fundamentos y principios de la IA y sus ramas](#91-fundamentos-y-principios-de-la-ia-y-sus-ramas)
- [9.2 Algoritmos Supervisados y no Supervisados, Indicadores de ML, Servicios Cognitivos](#92-algoritmos-supervisados-y-no-supervisados)

---

## 9.1 Fundamentos y principios de la IA y sus ramas

### ¿Qué es la Inteligencia Artificial?
**Inteligencia Artificial (IA)** es la rama de la informática que busca crear sistemas capaces de realizar tareas que normalmente requieren **inteligencia humana**: aprender, razonar, percibir, entender lenguaje y tomar decisiones.

### Tipos de IA

| Tipo | Descripción | Ejemplo |
|---|---|---|
| **IA Débil (Narrow AI)** | Especializada en una tarea concreta | Siri, ChatGPT, AlphaGo |
| **IA Fuerte (General AI)** | Capaz de cualquier tarea intelectual humana | No existe aún (teórica) |
| **Super IA** | Supera la inteligencia humana en todo | Hipotética |

### Ramas de la IA

```
                    Inteligencia Artificial
                          │
        ┌─────────────────┼─────────────────────┐
        ▼                 ▼                     ▼
  Machine Learning   Procesamiento de      Visión por
  (Aprendizaje       Lenguaje Natural      Computadora
   Automático)       (NLP)                 (Computer Vision)
        │
   ┌────┼────┐
   ▼    ▼    ▼
 Superv  No   Deep
 isado  Superv Learning
        isado
```

| Rama | Descripción | Ejemplos |
|---|---|---|
| **Machine Learning (ML)** | Aprender patrones a partir de datos sin ser programado explícitamente | Predicciones, clasificación, recomendaciones |
| **Deep Learning (DL)** | ML con redes neuronales profundas (múltiples capas) | Reconocimiento de imágenes, voz, texto |
| **NLP (Procesamiento de Lenguaje Natural)** | Entender y generar lenguaje humano | ChatGPT, traductores, chatbots |
| **Computer Vision** | Interpretar imágenes y videos | Reconocimiento facial, OCR, conducción autónoma |
| **Robótica** | Máquinas físicas con IA | Robots industriales, drones |
| **Sistemas Expertos** | Imitan la toma de decisiones de un experto humano con reglas if-then | Diagnóstico médico automatizado |

### Conceptos fundamentales

| Concepto | Descripción |
|---|---|
| **Dataset** | Conjunto de datos usado para entrenar el modelo |
| **Feature (Variable)** | Característica de los datos de entrada (ej: edad, peso) |
| **Label (Etiqueta)** | Valor a predecir (ej: "spam" o "no spam") |
| **Modelo** | Algoritmo entrenado que hace predicciones |
| **Entrenamiento** | Proceso de ajustar el modelo con datos conocidos |
| **Inferencia** | Usar el modelo entrenado para predecir nuevos datos |
| **Overfitting** | El modelo memoriza los datos de entrenamiento (no generaliza) |
| **Underfitting** | El modelo es demasiado simple para capturar los patrones |

---

## 9.2 Algoritmos Supervisados y no Supervisados

### Aprendizaje Supervisado

El modelo aprende de datos **etiquetados** (input + output conocido).

| Tipo | Descripción | Algoritmos | Ejemplo |
|---|---|---|---|
| **Clasificación** | Predecir una categoría | Regresión Logística, Árboles de Decisión, SVM, KNN, Random Forest, Naive Bayes | ¿Es spam o no? ¿Tiene cáncer? |
| **Regresión** | Predecir un valor numérico | Regresión Lineal, Regresión Polinomial, Random Forest Regressor | ¿Cuál será el precio de la casa? |

#### Algoritmos principales

| Algoritmo | Tipo | Descripción |
|---|---|---|
| **Regresión Lineal** | Regresión | Encuentra la recta que mejor se ajusta a los datos. `y = mx + b` |
| **Regresión Logística** | Clasificación | Predice probabilidad de pertenecer a una clase (0 o 1) |
| **Árboles de Decisión** | Ambos | Estructura en forma de árbol con decisiones basadas en condiciones |
| **Random Forest** | Ambos | Conjunto de muchos árboles de decisión (ensemble) |
| **KNN (K-Nearest Neighbors)** | Clasificación | Clasifica según los K vecinos más cercanos |
| **SVM (Support Vector Machine)** | Clasificación | Encuentra el hiperplano que mejor separa las clases |
| **Naive Bayes** | Clasificación | Basado en el Teorema de Bayes, asume independencia entre features |

### Aprendizaje No Supervisado

El modelo aprende de datos **sin etiquetas** (solo inputs, sin outputs conocidos).

| Tipo | Descripción | Algoritmos | Ejemplo |
|---|---|---|---|
| **Clustering** | Agrupar datos similares | K-Means, DBSCAN, Hierarchical | Segmentar clientes por comportamiento |
| **Reducción de dimensionalidad** | Reducir número de variables | PCA, t-SNE | Simplificar datos de alta dimensión |
| **Asociación** | Encontrar relaciones entre items | Apriori, FP-Growth | "Quienes compran pan también compran leche" |

#### K-Means (Clustering)

```
Paso 1: Elegir K centroides aleatorios
Paso 2: Asignar cada punto al centroide más cercano
Paso 3: Recalcular centroides como centro del grupo
Paso 4: Repetir pasos 2-3 hasta convergencia
```

### Aprendizaje por Refuerzo

El modelo aprende por **prueba y error**, recibiendo recompensas o penalizaciones.

| Concepto | Descripción |
|---|---|
| **Agente** | El que toma acciones |
| **Entorno** | El mundo con el que interactúa |
| **Acción** | Lo que el agente puede hacer |
| **Recompensa** | Feedback positivo o negativo |
| **Ejemplo** | Juegos (AlphaGo), robots, conducción autónoma |

### Indicadores de Machine Learning

| Indicador | Descripción | Fórmula |
|---|---|---|
| **Accuracy** | % de predicciones correctas totales | (TP+TN) / Total |
| **Precision** | De los predichos positivos, ¿cuántos son realmente positivos? | TP / (TP+FP) |
| **Recall (Sensibilidad)** | De los realmente positivos, ¿cuántos se identificaron? | TP / (TP+FN) |
| **F1-Score** | Media armónica de Precision y Recall | 2 × (P×R)/(P+R) |
| **AUC-ROC** | Área bajo la curva ROC, capacidad de distinguir clases | 0 a 1 (1 = perfecto) |
| **MSE** | Error cuadrático medio (regresión) | Σ(real - predicho)² / n |
| **MAE** | Error absoluto medio (regresión) | Σ|real - predicho| / n |
| **R²** | Coeficiente de determinación (regresión) | 0 a 1 (1 = ajuste perfecto) |

#### Matriz de Confusión
```
                    Predicción
                  Positivo  Negativo
Real  Positivo │   TP    │   FN    │
      Negativo │   FP    │   TN    │
```
- **TP (True Positive):** Predicho positivo y es positivo ✅
- **TN (True Negative):** Predicho negativo y es negativo ✅
- **FP (False Positive):** Predicho positivo pero es negativo ❌ (Error Tipo I)
- **FN (False Negative):** Predicho negativo pero es positivo ❌ (Error Tipo II)

### Servicios Cognitivos

Son **APIs de IA pre-entrenada** que los proveedores cloud ofrecen para integrar IA sin necesidad de crear modelos desde cero.

| Servicio | Proveedor | Capacidad |
|---|---|---|
| **Azure Cognitive Services** | Microsoft | Visión, Habla, Lenguaje, Decisión |
| **Amazon Rekognition** | AWS | Análisis de imágenes y video |
| **Amazon Comprehend** | AWS | Análisis de texto y sentimiento |
| **Google Vision AI** | GCP | Detección de objetos, OCR |
| **Google Natural Language** | GCP | Análisis de sentimiento, entidades |
| **IBM Watson** | IBM | NLP, asistentes virtuales |

| Categoría | Ejemplos de servicios |
|---|---|
| **Visión** | OCR, detección de objetos, reconocimiento facial |
| **Habla** | Speech-to-Text, Text-to-Speech |
| **Lenguaje** | Traducción, análisis de sentimiento, extracción de entidades |
| **Decisión** | Detección de anomalías, personalización |

---

## 📝 Preguntas frecuentes de examen

1. **¿Cuáles son las ramas de la IA?** → ML, Deep Learning, NLP, Computer Vision, Robótica.
2. **¿Cuál es la diferencia entre supervisado y no supervisado?** → Supervisado usa datos etiquetados; no supervisado no.
3. **¿Qué es clasificación vs regresión?** → Clasificación predice categoría; regresión predice valor numérico.
4. **¿Qué es K-Means?** → Algoritmo de clustering que agrupa datos en K grupos.
5. **¿Qué es Accuracy?** → Porcentaje de predicciones correctas totales.
6. **¿Qué es la Matriz de Confusión?** → Tabla que muestra TP, TN, FP, FN de las predicciones.
7. **¿Qué son los Servicios Cognitivos?** → APIs de IA pre-entrenada de proveedores cloud.
8. **¿Qué es Overfitting?** → El modelo memoriza datos de entrenamiento y no generaliza bien.
