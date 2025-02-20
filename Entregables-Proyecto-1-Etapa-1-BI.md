# Sección 1. (20%) Documentación del proceso de aprendizaje automático:
[Machine Learning Canvas Proyecto BI.pdf](https://github.com/user-attachments/files/18877133/Machine.Learning.Canvas.Proyecto.BI.pdf)

***

# Sección 2. (20%) Entendimiento y preparación de los datos (a nivel de código y análisis):
## **Justificación del Uso de Oversampling en Noticias Falsas**
Durante el proceso de preparación de datos, se identificó un desbalance de clases en el conjunto de datos original. Como se observa en la distribución, la cantidad de noticias verídicas (clase 1) es superior a la cantidad de noticias falsas (clase 0), con una proporción cercana al 60%-40%. Este desbalance puede afectar el desempeño del modelo, especialmente en tareas donde la detección de la clase minoritaria (noticias falsas) es fundamental para el problema que se intenta resolver.

### Impacto del Desbalance de Clases
Cuando se entrena un modelo de Machine Learning con datos desbalanceados, se pueden presentar los siguientes problemas:

- Sesgo hacia la clase mayoritaria: El modelo tiende a aprender patrones más fuertes en la clase con mayor cantidad de datos (noticias verídicas), lo que puede resultar en una clasificación pobre para la clase minoritaria (noticias falsas).
- Métricas engañosas: Una alta precisión global puede ser engañosa, ya que el modelo puede simplemente predecir la clase mayoritaria con alta frecuencia y aún así obtener una buena precisión sin realmente detectar eficazmente noticias falsas.
- Menor recall en la clase minoritaria: La baja representación de noticias falsas en el entrenamiento provoca que el modelo tenga dificultad en reconocer estas instancias, lo que genera un alto número de falsos negativos (noticias falsas clasificadas incorrectamente como verídicas).

### Aplicación de Oversampling para Balanceo de Clases
Para mitigar estos efectos, se aplicó oversampling a la clase de noticias falsas, generando nuevas instancias sintéticas hasta alcanzar un balance 50%-50% con la clase de noticias verídicas.

- El proceso se realizó con un script propio asistido por ChatGPT, que generó réplicas sintéticas de noticias falsas, asegurando que la distribución de palabras y características clave se mantuviera representativa del conjunto original.
- El nuevo conjunto de datos contenía cantidades iguales de ambas clases, eliminando el sesgo hacia la clase mayoritaria.

### Mejoras Observadas en el Modelo
Después de aplicar el oversampling, se evidenciaron mejoras en el rendimiento del modelo:

- Incremento en recall para la clase de noticias falsas: La capacidad del modelo para detectar noticias falsas aumentó, reduciendo los falsos negativos.
- Reducción del sesgo hacia noticias verídicas: El modelo dejó de priorizar la clasificación de noticias como verídicas y aprendió patrones más robustos para detectar noticias falsas.
- Mejora general en métricas de evaluación: Se observó un incremento de entre 2-3% en las métricas clave (accuracy, F1-score y recall), lo que indica que el modelo ahora clasifica con mayor precisión ambas clases.

***

# Sección 3. (20%) Modelado y evaluación:
## Algoritmo #1: Support Vector Machine (SVM) - Juan Pablo Baron Sandoval
Para la tarea de clasificación de noticias falsas, se utilizó un modelo de clasificación basado en Support Vector Machines (SVM), específicamente Linear Support Vector Classifier (LinearSVC), el cual fue entrenado y evaluado utilizando validación cruzada con k-folds (k=10). Este enfoque permitió garantizar la estabilidad y generalización del modelo al mitigar problemas de sobreajuste y evaluar su rendimiento en diferentes subconjuntos de datos.

***

### **1. Representación de Datos y Elección de TF-IDF**
Dado que el modelo debía procesar texto, fue necesario convertir los datos en una representación numérica adecuada para el aprendizaje automático. Para ello, se utilizó la técnica de TF-IDF (Term Frequency-Inverse Document Frequency), que convierte cada noticia en un vector de características basado en la frecuencia y relevancia de las palabras dentro del corpus. La elección de TF-IDF sobre otras técnicas, como word embeddings o Bag of Words (BoW), se fundamentó en varias razones clave:

- Compatibilidad con SVM: Los modelos basados en Support Vector Machines operan mejor con datos dispersos y de alta dimensionalidad, lo que hace que TF- IDF sea una opción ideal, ya que genera representaciones escasas y bien distribuidas de los textos.
- Evita problemas de frecuencia absoluta: A diferencia de Bag of Words, que solo contabiliza la frecuencia de palabras, TF-IDF ajusta estos valores al asignar menor peso a palabras comunes y mayor peso a términos distintivos en el conjunto de datos.
- Menor complejidad computacional comparado con Word Embeddings: Mientras que word embeddings (como Word2Vec o BERT) requieren entrenamientos adicionales y grandes volúmenes de datos para capturar relaciones semánticas profundas, TF-IDF proporciona una representación eficaz y directa del texto sin depender de modelos preentrenados.

Para maximizar la capacidad del modelo, se utilizó TF-IDF de n-gramas (1,3), permitiendo capturar relaciones tanto de palabras individuales como de pares de palabras en los textos. Se estableció un límite de 6000 características (max_features=6000) tanto para los títulos como para las descripciones, asegurando un balance entre la representatividad de las palabras y la eficiencia computacional.

***

### **2. Modelo de Aprendizaje Automático: Support Vector Machines (SVM) con Kernel Lineal**
El clasificador seleccionado fue LinearSVC, una implementación optimizada de Support Vector Machines para problemas linealmente separables en espacios de alta dimensionalidad. En este caso, cada noticia, después de ser transformada mediante TF-IDF, se representa como un vector en un espacio n-dimensional de características.

_Fundamentos del Algoritmo_: SVM trabaja encontrando el hiperplano óptimo que separa las clases de manera que se maximice el margen entre los puntos de datos más cercanos de cada categoría (vectores de soporte). Dado que después de aplicar TF-IDF, cada noticia se encuentra en un espacio de 6000 dimensiones por cada fuente textual (título y descripción), la SVM busca un hiperplano de n-1 dimensiones que maximiza la separación entre clases en este espacio de alta dimensionalidad.

Para mejorar la generalización del modelo y evitar sobreajuste, se configuraron los siguientes hiperparámetros:

- C=0.5 → Regularización que controla el margen de separación. Un valor más alto haría que el modelo se ajuste demasiado a los datos de entrenamiento, mientras que uno más bajo permitiría mayor margen a costa de errores en clasificación. Se encontró que 0.75 proporcionaba un equilibrio adecuado.
- random_state=42 → Se estableció para garantizar la reproducibilidad de los experimentos.
- dual=False → Se desactivó la formulación dual para mejorar la eficiencia computacional, ya que el número de muestras es mayor que el número de características.
- class_weight={0:1, 1:1.2} → Se ajustó el peso de las clases para compensar el ligero desbalance en los datos originales, otorgando un peso mayor (1.2) a la clase 1 (noticias verídicas) en comparación con la clase 0 (noticias falsas, peso=1). Este ajuste permite que el modelo sea más sensible a la detección de noticias verídicas sin descuidar la clasificación de noticias falsas, logrando un mejor balance en las predicciones y reduciendo posibles sesgos hacia la clase mayoritaria.

***

### **3. Validación y Evaluación del Modelo**
Para evaluar el rendimiento del modelo, se aplicó validación cruzada estratificada con k=10 (StratifiedKFold), asegurando que la distribución de clases se mantuviera en cada partición del conjunto de datos.

Resultados Obtenidos
Las métricas obtenidas en la evaluación del modelo fueron las siguientes:

![image](https://github.com/user-attachments/assets/58cd3f19-a2b5-4300-ac9c-051d7b852ba1)

- Precisión (Precision = 90.10%)
La precisión mide qué porcentaje de las noticias clasificadas como falsas realmente lo son. Un valor alto implica que el modelo comete pocos falsos positivos (es decir, pocas noticias verdaderas son clasificadas erróneamente como falsas).
En este caso, una precisión del 90.63% significa que más del 90% de las noticias detectadas como falsas realmente lo son.

- Recall (Recall = 95.69%)
El recall mide qué porcentaje de las noticias falsas fueron correctamente detectadas por el modelo.
Un recall alto (94.46%) indica que el modelo es muy efectivo detectando noticias falsas, lo cual es crucial en este tipo de problemas, ya que no detectar noticias falsas puede contribuir a la propagación de desinformación.

- F1-Score (F1 = 92.81%)
El F1-score es la media armónica entre precisión y recall, proporcionando una visión equilibrada del desempeño general del modelo.
Con 92.50%, el modelo demuestra ser robusto, logrando un balance adecuado entre minimizar falsos positivos y falsos negativos.

- Accuracy (92.43%)
La precisión global del modelo, considerando ambas clases, demuestra un rendimiento sólido y consistente.

**Matriz de Confusión:**
- Falsos positivos (3440 casos): Noticias verídicas clasificadas incorrectamente como falsas. Aunque este número es relativamente bajo, sigue siendo importante minimizarlo para evitar censurar información veraz.
- Falsos negativos (1412 casos): Noticias falsas clasificadas incorrectamente como verídicas. Un número bajo en este aspecto es clave para evitar la propagación de desinformación.

El modelo demuestra un buen equilibrio entre precisión y recall, minimizando ambos tipos de errores y asegurando que la clasificación sea confiable.

***

# Sección 4. (20%) Resultados: 

***

# Sección 5. (8%) Trabajo en equipo:


