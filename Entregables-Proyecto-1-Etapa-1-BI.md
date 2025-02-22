[Presentación video](https://www.canva.com/design/DAGfxTrgXDM/qBe44lwduUqid-TeRW1piw/view)

# Sección 1. (20%) Documentación del proceso de aprendizaje automático:
[Machine Learning Canvas Proyecto BI.pdf](https://github.com/user-attachments/files/18877133/Machine.Learning.Canvas.Proyecto.BI.pdf)
***

# Sección 2. (20%) Entendimiento y preparación de los datos (a nivel de código y análisis):
## **Entendimiento de los datos**
Se trabajó con un set de 57’063 datos. Cada uno de ellos representa una noticia, que a su vez tiene tiene asociada las siguientes características:
-	ID (string): dato cuyo valor en todas las noticias es ‘ID’
-	Label (binario): 0 si la noticia es falsa, 1 de lo contrario
-	Título (string): contiene el título de noticia
-	Descripción (string): contiene la descripción de la noticia
-	Fecha (date): contiene la fecha en que la noticia fue emitida

Dentro de este conjunto de noticias, 23905 de ellas son falsas y el restante (33158) son verdaderas. Por otro lado, en promedio, un título de una noticia contiene aproximadamente 95 caracteres y las descripciones varían entre 0 y 1400 caracteres. Cabe destacar que las noticias verdaderas tienen, en promedio, un título más corto que las noticias falsas y estas últimas tienden a tener una descripción más corta. Las anteriores características se detallaron con la intención de encontrar patrones que pudiesen verse a simple vista sobre las noticias verídicas y las noticias falsas; sin embargo, se halló que no tienen atributos altamente diferentes que pudieran identificarse a simple vista. 

Teniendo en cuenta que el objetivo de los modelos es predecir si una noticia es falsa o verdadera, se tienen en cuenta los atributos de Titulo, Descripción y Label para el entrenamiento delos modelos, pues son datos de los que se puede inferir patrones en las palabras para cumplir con el fin de clasificación. Así pues, los atributos de ID y Fecha de una noticia son descartados, debido a que no aportan información relevante para cumplir con la tarea (por ejemplo, que una noticia sea falsa o verdadera no depende de la fecha en la que haya sido elaborada).

## **Calidad de los datos**
En cuanto a la **completitud** de los datos, se destaca que 16 noticias no contienen un título. Todas estas noticias están marcadas como falsas, por lo que se decidió conservarlas en lugar de eliminarlas (que una noticia no contenga un titular da paso a sospechas sobre su veracidad). Por otro lado, en total se hallaron 875 noticias **duplicadas**. Como los datos duplicados afectan el aprendizaje de los modelos, se decidió remover aquellos datos redundantes. De manera similar, se identificó un **duplicado parcial**; es decir, una noticia con el mismo nombre y descripción, pero diferente Label. Ya que esta es una ocurrencia que puede afectar considerablemente el rendimiento de los modelos, se optó por eliminar ambos datos del data set.

## **Preparación de los datos**
El proceso de preparación de datos consistió en los siguientes pasos:
1.	Limpieza de datos
2.	Preprocesamiento de datos

**Limpieza de datos:**
En esta fase se eliminaron los duplicados totales y duplicados parciales, con el fin de que la redundancia de información o las inconsistencias no impactaran de manera negativa a los modelos. 

**Preprocesamiento de datos:**
En esta fase se optó por tokenizar, lematizar, normalizar y vectorizar la información, ya que era una forma de transformar los datos me manera que sirviera como input para casi cualquier tipo de modelo. En la tokenización se dividieron todas las palabras y símbolos de los títulos y las noticias, para que cada una de ellas pudiera ser trabajada por aparte. En la lematización, cada una de las palabras se redujo a su forma base o lema, con el fin de que todas conservaran un formato parecido en cuanto a su conjugación, pero sin perder su semántica. En la normalización, se removieron los símbolos de puntuación y acentuación, el formato establecido fue la letra minúscula, los números escritos en su representación simbólica se cambiaron por su representación en letras y se eliminaron las palabras vacías, ya que esto ayuda a reducción de ambigüedad y a la optimización de recursos computacionales. Finalmente, la vectorización consistió en elaborar una representación numérica de las palabras de los títulos y descripciones que ya habían tokenizadas, lematizadas y normalizadas. Esta representación fue clave porque determinó el formato en el que los datos ingresarían a los demás modelos.  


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
Para todos los algoritmos se probo sobre alrededor de 47k datos ya que otros 17k jamas fueron presentados al modelo para verificar su correcta generalizacion en los tres algoritmos al poner al modelo a predecir sobre estos 17k.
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

![image](https://github.com/user-attachments/assets/6c5a3eae-27e1-4d84-b98f-3a5e642f8b2b)

- Precisión (Precision = 89.50%)
La precisión mide qué porcentaje de las noticias clasificadas como falsas realmente lo son. Un valor alto implica que el modelo comete pocos falsos positivos (es decir, pocas noticias verdaderas son clasificadas erróneamente como falsas).
En este caso, una precisión del 90.63% significa que más del 90% de las noticias detectadas como falsas realmente lo son.

- Recall (Recall = 95.21%)
El recall mide qué porcentaje de las noticias falsas fueron correctamente detectadas por el modelo.
Un recall alto (94.46%) indica que el modelo es muy efectivo detectando noticias falsas, lo cual es crucial en este tipo de problemas, ya que no detectar noticias falsas puede contribuir a la propagación de desinformación.

- F1-Score (F1 = 92.27%)
El F1-score es la media armónica entre precisión y recall, proporcionando una visión equilibrada del desempeño general del modelo.
Con 92.50%, el modelo demuestra ser robusto, logrando un balance adecuado entre minimizar falsos positivos y falsos negativos.

- Accuracy (91.78%)
La precisión global del modelo, considerando ambas clases, demuestra un rendimiento sólido y consistente.

**Matriz de Confusión:**
- Falsos positivos (2707casos): Noticias verídicas clasificadas incorrectamente como falsas. Aunque este número es relativamente bajo, sigue siendo importante minimizarlo para evitar censurar información veraz.
- Falsos negativos (1161 casos): Noticias falsas clasificadas incorrectamente como verídicas. Un número bajo en este aspecto es clave para evitar la propagación de desinformación.

El modelo demuestra un buen equilibrio entre precisión y recall, minimizando ambos tipos de errores y asegurando que la clasificación sea confiable.
***

## Algoritmo #2: Naïve Bayes - María José Amorocho
Para el segundo modelo de clasificación, se usó el algoritmo de Naive Bayes implementando la clase `MultinomialNB`. El modelo es entrenado usando validación cruzada con k-fold (donde, en este caso, el data set se divide en 10 subconjuntos y se entrena 10 veces.  

### **1. Modelo de Aprendizaje: Naïve Bayes**
Teniendo en cuenta que el volumen de los datos y la vectorización hecha decidió implementarse Naive Bayes porque es un algoritmo que permite tener un consumo de memoria aceptable, es relativamente rápido y es eficiente con el procesamiento de textos vectorizados usando representaciones TF-IDF. Además, no se ve influenciado por los sobreajustes, lo que permite tener un mejor modelo. 

_Fundamentos del Algoritmo_: en términos generales, Naïve Bayes es un clasificador probabilístico que se basa en el Teorema de Bayes, utilizado sobre todo en clasificación de textos. Este algoritmo supone que todas las características son independientes ente sí, lo que hace que los cálculos sean más sencillos. En este caso, para clasificar si una noticia es verdadera o no, este algoritmo tiene en cuenta el número de noticias falsas del data set, el número de noticias verdaderas del data set, el conteo de cada palabra en noticias de cada clase (verdadera o falsa) y un parámetro Alpha, que representa el suavizado de Laplace. Este parámetro sirve para evitar inconvenientes cuando una palabra no ha aparecido antes y se intenta determinar la probabilidad de que pertenezca a una noticia falsa o verdadera. Lo común es usar Alpha = 1. Un valor de Alpha cercano a cero indicaría un suavizado ligero; es decir que los datos están bien distribuidos y hay suficientes ejemplos de cada palabra tanto en noticias falsas como verdaderas. Por otro lado, un valor mayor a 1 suavizaría las probabilidades, lo que quiere decir que fue necesario forzar una probabilidad mínima para las palabras no observadas.

Para mejorar los resultados del modelo se ajustó el parámetro Alpha usando la clase GridSearchCV. En este caso, el valor óptimo de Alpha fue de 0.1 lo que quiere decir que los datos tienen buena cobertura y no necesitas mucho suavizado. 


### **2. Validación y Evaluación del Modelo**
Para evaluar el rendimiento del modelo se aplicó validación cruzada estratificada, con k=10. A continuación se muestran los resultados obtenidos usando validación cruzada.
 
![image](https://github.com/user-attachments/assets/ef9b0efc-ee78-48ea-835e-72fc2f265750)

* **Accuracy**: la exactitud del modelo fue de 0.8976, lo que quiere decir que el modelo clasificó correctamente aproximadamente el 89.76% de las noticias o en otras palabras, que el modelo clasifica correctamente 9 de cada 10 noticias (aproximadamente).

* **Precisión**: la precisión del modelo es de 0.8482. Esto significa que, de todas las predicciones de noticias falsas que hizo el modelo, el 84.82% de ellas realmente eran falsas. Como la precisión es alta (mayor al 80%) se puede decir que el modelo no generó un número significativo de falsos positivos; es decir, que el modelo clasificó una gran cantidad de noticias falsas como verdaderas.

* **Recall**: la sensibilidad del modelo es de 0.9757, lo que quiere decir que de todas las noticias falsas que había en el data set, el modelo logró clasificar el 97% de ellas correctamente (como falsas). En otras palabras, solo el 3% de las noticias falsas fueron clasificadas como verdaderas por el modelo.

* **F1-Score**: esta métrica fue de 0.9075. El resultado sugiere que el modelo, en general, es bueno, pues logró balancear la clasificación de noticias falsas y evitar falsos positivos (clasificar noticias verdaderas como falsas). 

En cuanto a la matriz de confusión, se puede notar lo siguiente:
-	Hubo 4233 noticias falsas que fueron clasificadas erróneamente como verdaderas (falsos positivos)
-	Hubo 588 noticias verdaderas que fueron clasificadas erróneamente como falsas (falsos negativos)

Finalmente, respecto a la interpretación por clase se hacen las siguientes observaciones:
-	**Para noticias falsas**: si el modelo clasifica una noticia como falsa, hay un 97% de probabilidad de que así sea. No obstante, no es capaz de detectar un 19% de las noticias que realmente son falsas.
-	**Para las noticias verdaderas**: si el modelo clasifica una noticia como verdadera, hay un 85% de probabilidad de que así sea. Igualmente, detecta de manera correcta el 98% de las noticias verdaderas. 

## Algoritmo #3: Random Forest - Julián Mondragón  
Para el tercer modelo de clasificación, se utilizó **Random Forest**, un modelo de ensamble basado en múltiples árboles de decisión. Este enfoque ayuda a reducir el sobreajuste y mejorar la generalización del modelo.  

### **1. Modelo de Aprendizaje: Random Forest**  
Se optó por **Random Forest** debido a su capacidad para manejar grandes volúmenes de datos y capturar relaciones no lineales entre las características. Además, es menos sensible a datos ruidosos en comparación con otros algoritmos de aprendizaje supervisado.  

**Fundamentos del Algoritmo**: Random Forest es un método de ensamble que combina múltiples árboles de decisión para mejorar la precisión y robustez del modelo. Cada árbol es entrenado con un subconjunto aleatorio de datos, y la predicción final se obtiene mediante votación mayoritaria.  

Luego de realizar pruebas con diferentes cantidades de estimadores en el modelo **Random Forest**, se determinó que con **n = 100** se obtenía un buen F1-score, mientras que incrementarlo más allá de este valor generaba mejoras marginales en el rendimiento del modelo.  

Debido a que un mayor número de estimadores incrementa significativamente el costo computacional, se decidió mantener n = 100 como el valor óptimo, garantizando un equilibrio entre precisión y eficiencia sin necesidad de aumentar innecesariamente los recursos de cómputo.

El modelo final fue entrenado con estas configuraciones y validado utilizando **validación cruzada con k-fold (k=10)**.  

### **2. Validación y Evaluación del Modelo**  
Para evaluar el rendimiento de **Random Forest**, se aplicó validación cruzada y se obtuvieron los siguientes resultados:  

#### **Resultados de Cross-Validation en datos de entrenamiento**  
- **Accuracy**: 0.9322  
- **Precision**: 0.9135  
- **Recall**: 0.9591  
- **F1-Score**: 0.9358  

#### **Matriz de Confusión**  
![image](https://github.com/user-attachments/assets/2f84ddac-9213-46e6-9b0d-83a270dc9239)

#### **Reporte de Clasificación en Cross-Validation**  
| Clase | Precisión | Recall | F1-Score | Soporte |
|-------|----------|--------|----------|---------|
| **0 (Noticias Falsas)** | 0.95 | 0.90 | 0.93 | 22825 |
| **1 (Noticias Verdaderas)** | 0.91 | 0.96 | 0.94 | 24237 |

- **Accuracy Total**: 93.22%  
- **Tiempo total de entrenamiento**: 9.36 minutos  

---

### **3. Resultados en el Conjunto de Prueba Final**  
El modelo fue evaluado en el conjunto de prueba final para verificar su desempeño en datos no vistos. Se obtuvieron los siguientes resultados:  

| Métrica | Valor |
|---------|-------|
| **Accuracy** | 0.93 |
| **Precision** | 0.94 |
| **Recall** | 0.93 |
| **F1-Score** | 0.93 |

**Interpretación de los Resultados:**  
- El modelo logra un **93% de precisión general**, lo que significa que clasifica correctamente la mayoría de las noticias.  
- La **precisión del 94%** indica que cuando predice que una noticia es verdadera, es muy probable que realmente lo sea.  
- El **recall del 93%** sugiere que el modelo identifica correctamente la mayoría de las noticias falsas.  

En comparación con otros modelos, **Random Forest** mostró un mejor rendimiento general, balanceando precisión y recall. Se sugiere utilizar este modelo para la detección de noticias falsas en producción.  


***

# Sección 4. (20%) Resultados:
 
## Descripción de los resultados obtenidos
### Análisis de métricas en la detección de noticias falsas
El proyecto implementó tres modelos de Machine Learning para la clasificación de noticias falsas: Support Vector Machine (SVM), Naïve Bayes y Random Forest. Se evaluó su desempeño utilizando métricas clave como accuracy, precisión, recall y F1-score, con el objetivo de determinar cuál modelo es más efectivo en la detección de desinformación y cómo sus resultados pueden ser aprovechados por la organización.

El modelo Support Vector Machine (SVM) obtuvo una accuracy de 0.9178, con una precisión de 0.8950, un recall de 0.9521 y un F1-score de 0.9227. SVM logró un buen equilibrio entre precisión y recall, indicando que tiene una alta capacidad para identificar correctamente noticias falsas y minimizar falsos negativos. Sin embargo, el número de falsos positivos sigue siendo significativo, lo que implica que algunas noticias verdaderas pueden ser erróneamente clasificadas como falsas. Este modelo es adecuado para minimizar la omisión de noticias falsas, asegurando que la mayoría sean detectadas, aunque a costa de generar ciertas alarmas innecesarias en noticias reales.

El algoritmo Naïve Bayes obtuvo una accuracy de 0.8976, con una precisión de 0.8482, un recall de 0.9757 y un F1-score de 0.9075. Destaca por su alto recall, lo que significa que detecta la mayoría de las noticias falsas. Sin embargo, su precisión es la más baja entre los tres modelos, indicando que clasifica erróneamente muchas noticias verdaderas como falsas. Este modelo es útil en contextos donde es preferible asegurar que todas las noticias falsas sean identificadas, incluso si algunas noticias reales son marcadas incorrectamente como falsas.

Por su parte, el modelo Random Forest fue el que obtuvo los mejores resultados en términos generales, con una accuracy de 0.9322, una precisión de 0.9135, un recall de 0.9591 y un F1-score de 0.9358. Este modelo logra minimizar tanto los falsos positivos como los falsos negativos, manteniendo un excelente equilibrio entre precisión y recall. Esto lo convierte en la opción más confiable para detectar noticias falsas sin comprometer demasiado la veracidad de noticias auténticas. Su buen desempeño en todas las métricas lo posiciona como el modelo más adecuado para ser implementado en entornos donde se requiera un balance óptimo entre minimizar la desinformación y evitar daños colaterales a medios legítimos.

El análisis comparativo indica que Naïve Bayes es ideal para asegurar que casi ninguna noticia falsa pase desapercibida, pero con una mayor tasa de falsos positivos. SVM mantiene un equilibrio aceptable, aunque con un leve sesgo hacia clasificar erróneamente algunas noticias verdaderas como falsas. Random Forest es el modelo más robusto y balanceado, ofreciendo la mejor combinación entre precisión y recall, lo que lo convierte en la opción más confiable para la detección de noticias falsas.

Contribución de los modelos a los objetivos del negocio
El objetivo principal de este proyecto es detectar noticias falsas de manera eficiente, permitiendo a la organización combatir la desinformación. Con base en las métricas analizadas, Random Forest es el modelo que mejor cumple con este propósito, ya que ofrece un excelente equilibrio entre precisión y recall, reduciendo el impacto de noticias clasificadas erróneamente.

### ¿Cómo estos resultados aportan a la organización?

- Minimización de la desinformación: Un modelo con alto recall como Naïve Bayes es útil para asegurarse de que pocas noticias falsas pasen desapercibidas.
- Reducción del daño a medios legítimos: Un modelo con alta precisión, como Random Forest, minimiza los falsos positivos, evitando que noticias verídicas sean erróneamente clasificadas como falsas.
- Mejor toma de decisiones: Implementar estos modelos en sistemas de monitoreo de noticias puede ayudar a los usuarios a identificar tendencias en la propagación de noticias falsas, permitiendo una mejor toma de decisiones en organismos de control y medios de comunicación.
- Automatización eficiente: La capacidad de procesar grandes volúmenes de datos en poco tiempo permite a las plataformas de verificación de noticias escalar su impacto y responder rápidamente a la difusión de desinformación.

## Análisis de las palabras seleccionadas
![image](https://github.com/user-attachments/assets/72d7d9d3-300c-4686-8f02-8c757709e8b6)

La palabra más repetida tanto en noticias verdaderas como en noticias falsas es 'gobierno' y en proporciones relativamente similares. No obstante, palabras como 'iniciativa', 'segun' y 'podria' hacen parte del top 10 de las palabras más frecuentes en noticias  falsas, por lo que podrían seleccionarse para seleccionar noticias no verídicas. 
Estas palabras son claves para la organización precisamente porque, para una noticia que contenga en gran proporción estas palabras, puede sospecharse de su veracidad y su análisis podría considerarse como prioritario para detectar a tiempo si es falsa o no. Mientras se determina esto, podría ser útil marcar la noticia como 'veracidad no confirmada' y que los consumidores se enteren sobre el tipo de información que están leyendo. 

## Archivo con datos por predecir
[particion_prueba_estudiantes.csv](https://github.com/user-attachments/files/18926305/particion_prueba_estudiantes.csv)


***

# Sección 5. (8%) Trabajo en equipo:

## 1. Roles y Responsabilidades  

### Líder de Proyecto – Juan Pablo Barón  
- Coordinó el equipo y definió el cronograma de trabajo.  
- Organizó reuniones semanales para seguimiento del avance.  
- Gestionó la entrega final del proyecto.  
- **Tiempo dedicado:** 8 horas.  

### Ingeniera de Datos – María José Amorocho  
- Realizó el preprocesamiento de los datos, incluyendo limpieza y tokenización con NLTK.  
- Implementó técnicas de balanceo de datos para mejorar la calidad del modelo.  
- Analizó la distribución de datos y seleccionó características relevantes. 
- Realizo la presentacion final del equipo. 
- **Tiempo dedicado:** 9 horas.  

### Ingeniero de Software – Julián Mondragón  
- Evaluó el rendimiento de los modelos con métricas como precisión, recall y F1-score.  
- Creó gráficos con Matplotlib y Seaborn para visualizar los resultados.  
- Documentó el código y realizó pruebas para asegurar el correcto funcionamiento.  
- Documento las actas de equipo para el registro de las reuniones y los avances.
- **Tiempo dedicado:** 6 horas.  

---

## 2. Reuniones del Equipo  

Para garantizar una correcta ejecución del proyecto, el equipo realizó las siguientes reuniones clave:  

### **Reunión de Lanzamiento y Planeación (Día 1)**  
- Se definieron los roles y responsabilidades de cada integrante.  
- Se estableció el cronograma de trabajo y fechas de pre-entregas.  
- Se discutieron las estrategias iniciales para abordar el problema.  
- Se realizo el modelo CANVAS asignado.

### **Reuniones de Seguimiento (2 veces por semana)**  
- Se realizaron reuniones cortas de **30-45 minutos** para evaluar avances y resolver bloqueos.  
- Se revisaron los resultados parciales de los modelos y se ajustaron estrategias.  
- Se asignaron nuevas tareas según el progreso de cada integrante.  

### **Reunión de Finalización (Día 6)**  
- Se integraron todos los componentes del proyecto.  
- Se verificó la calidad del modelo y la implementación en el notebook.  
- Se identificaron mejoras para futuras entregas y se preparó la documentación final.  

---

## 3. Algoritmos Trabajados  

Se probaron los siguientes algoritmos de machine learning para predecir si una noticia era falsa o verdadera:  

- **Support Vector Machines (SVM)**: Maneja bien datos con alto número de dimensiones.  
- **Naive Bayes**: Algoritmo basado en probabilidad, eficiente para clasificación de textos.  
- **Random Forest**: Modelo de ensamble que mejoró la precisión.  

El mejor modelo resultó ser **Random Forest**, con una precisión del 93% y un F1-score de 0.93.  

---

## 4. Retos Enfrentados y Soluciones  

| **Reto** | **Solución** |
|----------|-------------|
| Data Leakage | Se testeo el modelo sobre datos usados para entrenar, generando un sobreajuste y estadisticas incoherentes. |
| Carga de datos lenta | Se optimizó el procesamiento utilizando spacy. |
| Overfitting en algunos modelos | Se ajustaron hiperparámetros de los modelos. |

---

## 5. Uso de ChatGPT  
- Generación de código base para preprocesamiento con NLTK.  
- Optimización de hiperparámetros mediante recomendaciones de configuración.  
- Explicación de errores y sugerencias para mejorar la implementación del modelo.  
- Ideas para mejorar la visualización de resultados.  

---

## 6. Distribución de Puntos (100 en total)  

| **Integrante** | **Puntos Asignados** |
|---------------|---------------------|
| Juan Pablo Barón | 33 |
| María José Amorocho | 34 |
| Julián Mondragón | 33 |

---

## 7. Puntos a Mejorar para la Siguiente Entrega  
- Mejor distribución de carga en etapas tempranas para evitar acumulación al final.  
- Más reuniones cortas para mejorar la comunicación.  
- Documentar mejor cada parte del código para facilitar futuras mejoras.  


***
# Video del Proyecto

Video: https://github.com/user-attachments/assets/d262b8f7-53fc-479f-8cb3-75cb75828405
Link de YT del video: https://youtu.be/UN4rYo_hRhc