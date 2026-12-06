# 02/09/2026

## Preguntas
**¿Qué problemática se abordará?**

Se determinó enfocar el sistema en el cuidado de adultos mayores que viven solos, funcionando como una medida de seguridad y alerta temprana ante posibles accidentes.

## Avances
* Se realizó una investigación sobre proyectos similares enfocados en Sistemas de Monitoreo de Área Corporal (BAN) y Detección de "Hombre Caído".
* Se inició la redacción del plan de proyecto, en el cual se especificó la problemática y el objetivo del proyecto.

***

# 03/09/2026

## Preguntas

**¿Cuál es el alcance definitivo del proyecto y en qué aspecto debemos enfocarnos en esta etapa?**

Inicialmente se asumió que el algoritmo de detección de caídas ya estaba resuelto, por lo que el enfoque se puso en desarrollar el entorno del dispositivo: una jerarquía de alertas con diferentes niveles de urgencia, comunicación entre dos placas ESP32 (emisor y receptor usando ESP-NOW y MQTT), un buzzer para pitidos y un mini modelo de IA. Luego del feedback con el cliente, se redefinió el alcance: el objetivo principal en esta etapa es investigar, desarrollar y seleccionar el mejor algoritmo y la lógica del dispositivo detector según las necesidades del proyecto.

## Avances

* Se redujo y definió el alcance del hardware a un único ESP32, el cual estará integrado en el dispositivo portátil que llevará el usuario.
* Se estableció que la comunicación del dispositivo se realizará a través del protocolo MQTT utilizando el modelo publicador/suscriptor.
* Se definió el sistema de alarmas como una serie de alertas funcionales destinadas a notificar a todas aquellas personas que necesiten conocer el estado actual del usuario portador.

***

# 06/09/2026

## Preguntas

**¿Cómo es el flujo de trabajo para integrar un modelo de Edge AI (TinyML) en el ESP32 y cómo afecta a la programación del dispositivo?**

Se investigó el ciclo de vida de un proyecto TinyML. Se determinó que la IA no reemplaza el código de lectura de los sensores, sino que actúa como un clasificador intermedio. El desarrollo consta de cuatro etapas fundamentales: 1) recolección de datos en bruto con el hardware para armar un dataset; 2) entrenamiento del modelo en la nube (AutoML); 3) compresión del modelo a lenguaje C++ (mediante herramientas como TensorFlow Lite Micro); y 4) despliegue en el dispositivo embebido como una librería estándar.

## Avances

* Se documentó el flujo de implementación de Edge AI y se identificó a Edge Impulse como la plataforma principal para el entrenamiento y optimización del modelo.
* Se definió la estructura lógica del código final: el bucle principal se limitará a leer el sensor, entregar los datos al modelo de IA local para obtener una predicción, y, en caso de detectar una anomalía, disparar los actuadores (buzzer) y la transmisión de alertas por MQTT.

***

# 10/09/2026

## Preguntas

**¿Cómo se estructurará la lógica del método de detección de caídas?**

En un principio se evaluó utilizar una lógica basada en una máquina de estados, donde las transiciones se definían mediante la expresión matemática del sensor MPU6050 y una complementación con IA. Se pensaba que la máquina de estados aportaría mayores soluciones para evitar los falsos positivos. Sin embargo, luego de la puesta en común con el cliente, se entendió que el requerimiento apunta a un resultado más binario: "Caído" o "No caído".

## Avances

* Se redefinió la arquitectura del proyecto, decidiendo descartar el enfoque de la máquina de estados.
* Se estableció una nueva lógica de detección basada en definir umbrales fijos para identificar los escenarios extremos (caídas evidentes).
* Se determinó que un modelo de Edge AI será el encargado de analizar y tomar decisiones sobre las zonas "grises" (situaciones dudosas o movimientos inusuales que no superen los umbrales de forma clara).

---
# 12/09/2026

## Preguntas

**¿Cuáles fueron los ajustes finales aplicados al plan de proyecto y cómo se estructuró la presentación?**

El profesor indicó que la IA debía incorporarse como objetivo principal del proyecto, utilizando ambos sensores. También solicitó incluir la investigación sobre las perturbaciones del BMP180 y la calibración del MPU6050, y simplificar el diagrama de comunicación MQTT.

## Avances

* Se realizaron las últimas modificaciones sobre el documento del plan de proyecto.
* Se realizó el vídeo de la presentación.
* Se realizó la entrega formal del plan de proyecto.

---
# 17/09/2026

## Preguntas

**¿Cuáles fueron las correcciones sugeridas por el profesor?**

Se ajustó el alcance de las especificaciones del proyecto, en especial la integración de la IA como objetivo primario y se corrigieron detalles del plan de proyecto.

## Avances

* Se revisaron las observaciones junto con el profesor y se aclaró el alcance esperado del proyecto.
* Se ajustaron los objetivos y las especificaciones del plan para incorporar Edge AI como parte central de la solución.
* Se identificaron los aspectos pendientes de investigación sobre ambos sensores y las modificaciones necesarias en el diagrama MQTT.

---
# 22/09/2026

## Preguntas

**¿Cómo se calibran los sensores?**

El MPU6050 requiere estimar y corregir los errores de sus mediciones mediante lecturas en reposo y en una posición conocida, considerando la gravedad en el acelerómetro. El BMP180 utiliza coeficientes de calibración de fábrica para compensar sus lecturas por temperatura. Además, se puede establecer una presión inicial de referencia para estimar cambios de altura.

## Avances

* Se investigaron los procedimientos de calibración y referencia de ambos sensores. Se definió realizar una prueba inicial para obtener las correcciones del MPU6050 y establecer la referencia del BMP180. Queda pendiente implementar estas rutinas y comprobar las mediciones.

# 24/09/2026

## Preguntas

**¿Cómo se comprobó la comunicación MQTT del ESP32?**

Se realizaron pruebas utilizando Mosquitto como broker en una notebook y la aplicación móvil MQTT Client. Se verificó el envío y la recepción de mensajes mediante la publicación y suscripción a distintos tópicos.

**¿Qué entorno se utilizó para programar el ESP32 y qué dificultades surgieron?**

Inicialmente se utilizó Arduino IDE y luego se migró a Visual Studio Code con la extensión PlatformIO por comodidad de trabajo. Durante la migración surgieron dificultades para integrar el código descargado de GitHub, ya que PlatformIO generaba una carpeta adicional en lugar de utilizar directamente la raíz del repositorio.

## Avances

* Se configuró el entorno de desarrollo y se logró cargar código al ESP32. 
* Se comprobó el funcionamiento de la comunicación MQTT mediante el envío y la recepción de mensajes. 
* Se identificó la necesidad de ajustar la estructura del proyecto para integrar PlatformIO con el repositorio de GitHub.

---
# 30/09/2026

## Preguntas

**¿Qué pruebas se realizaron con el hardware de sensado?**

Se llevaron a cabo pruebas de funcionamiento individuales para los sensores del proyecto: el módulo inercial MPU6250 y el barómetro BMP180. 

**¿Cuáles fueron los resultados de las lecturas iniciales?**

Ambos sensores funcionaron perfectamente en sus respectivos buses I2C. Se logró leer la información de cada uno de ellos de manera independiente y se imprimieron por consola los valores brutos medidos en tiempo real, sin presentar errores de comunicación.

## Avances

* Se validó exitosamente el funcionamiento del hardware periférico MPU6250 y BMP180 conectado al ESP32. 
* Se implementaron códigos de prueba individuales que permitieron visualizar las mediciones por consola. 
* Se confirmó que la comunicación I2C es estable y que los sensores responden adecuadamente, dejando el sistema listo para comenzar con la etapa de calibración de offsets.

---
# 05/10/2026

## Preguntas

**¿Cómo se realizó el procedimiento de calibración del módulo inercial?**

Para calibrar la IMU, se programó un estado inicial donde el dispositivo debe permanecer inmóvil sobre una superficie estable durante 1 a 2 minutos al encenderse. Durante este tiempo, se toman múltiples muestras promediadas para compararlas con los valores teóricos de reposo: 0 °/s para todos los ejes del giroscopio, 0 m/s² para los ejes X e Y del acelerómetro, y aproximadamente 9,81 m/s² para el eje Z. La diferencia entre el valor medido y el teórico se calcula como un offset que luego se resta a cada lectura en el funcionamiento normal.

<p align="center">
  <img width="350" alt="Ejes-MPU6050" src="https://github.com/user-attachments/assets/bcbc3986-5fd8-437b-959b-871d0dff1c7e" />
</p>

**¿Qué comportamiento se observó al intentar establecer la referencia del barómetro BMP180?**

Se registró una presión media de entre 1020 y 1021 hPa, pero se detectaron fluctuaciones y ruido de medición que simulaban variaciones de altura superiores a los movimientos físicos reales (movimientos de apenas 5 cm). Por este motivo, se decidió no usar una corrección de offset estática como en la IMU, sino establecer una presión de referencia inicial promediando lecturas en reposo al arrancar.

**¿De qué manera influye el comportamiento del barómetro en el algoritmo de detección?**

Debido a las fluctuaciones ambientales observadas, se determinó que el BMP180 actuará como una fuente de información complementaria y no como el criterio único o principal para confirmar una caída. La detección se basará principalmente en los cambios de aceleración y orientación registrados por el módulo inercial.

## Avances

* Se implementó exitosamente la rutina de calibración inicial por software, permitiendo calcular y aplicar los offsets necesarios para corregir las lecturas del acelerómetro y giroscopio. 
* Se analizó el comportamiento del barómetro BMP180, identificando su sensibilidad al ruido ambiental y definiendo una estrategia de referenciación dinámica al encendido. 
* Se determinó que esta calibración estabiliza los datos recolectados, dejando el prototipo en condiciones para iniciar las futuras pruebas de campo controladas.

---

# 08/10/2026

## Avances

* Se inició la redacción del Informe de Avance.

---

# 11/10/2026

## Avances
* Se realizaron las últimas modificaciones del informe de avance y se realizó la entrega del mismo.

---

# 15/10/2026
## Preguntas 
**¿Cuáles fueron los comentarios del informe de avance entregado?**

* Explicar el código a alto nivel (con nombres de funciones) sin atarse al lenguaje. Omitir el código de la web y solo explicar cómo se construyó.
* Mantener la numeración oficial de las secciones, agregar epígrafes numerados a todas las imágenes/tablas y reemplazar el término "tiempo real" por una definición precisa.
* Incluir un diagrama de arquitectura de software (comunicaciones y protocolos) y un esquema de hardware de conexiones con los voltajes de cada módulo.

---

# 21/10/2026
## Preguntas 
**¿Cuál es el estado actual de avance del proyecto con respecto al hardware y software?**

* Se realizó el armado físico del prototipo en placa. Se llevó a cabo la soldadura e interconexión del ESP32 con los componentes del circuito (sensores y periféricos), verificando la continuidad de las conexiones y el suministro de voltaje en cada módulo.
* Se inició la investigación sobre la lógica y el procesamiento de datos del sensor para la detección de caídas. Se exploraron distintos enfoques algorítmicos (basados en umbrales de aceleración/presión y patrones cinemáticos) para determinar la solución óptima a implementar en el dispositivo.

---

# 29/10/2026

## Preguntas 
**¿Qué resultados se obtuvieron al probar la plataforma Edge Impulse con el dataset de la universidad de Málaga para el desarrollo del algoritmo?**

Al evaluar la plataforma Edge Impulse utilizando el dataset UMA ADL FALL, las pruebas arrojaron resultados insatisfactorios. Se detectó una superposición masiva de características entre las clases, derivada de imprecisiones en el etiquetado original y de representaciones gráficas de las señales que no coinciden con los patrones cinemáticos esperados por nuestro hardware. Esto genera un modelo deficiente y propenso a falsos negativos, lo que nos obliga a descartar estos datos externos y reevaluar la estrategia hacia la recolección de datos propios.
[Dataset de referencia (Figshare)](https://figshare.com/articles/dataset/UMA_ADL_FALL_Dataset_zip/4214283)

## Avances
- **Evaluación de datasets externos y separabilidad de clases:** Se probó la importación del dataset de terceros en Edge Impulse. Al generar las características (*Feature explorer*), se observó una severa falta de separabilidad entre los clústeres de la clase "caída" (puntos azules) y la clase "normal" (puntos naranjas). Esta mezcla evidencia inconsistencias en el etiquetado original, al no delimitar con claridad el impacto de las caídas frente a los movimientos bruscos de las actividades de la vida diaria (ADL).

<div align="center">
  <img src="https://github.com/user-attachments/assets/7155bcda-2277-4c14-9b22-95aa7c3f0e56" alt="espectral features" style="width: 70%; height: auto;" />
</div>


- **Análisis de rendimiento y patrones cinemáticos:** Al procesar las señales y entrenar el modelo, se obtuvo una precisión global engañosa del 87.5%. Al revisar la matriz de confusión, se evidenció un desempeño inaceptable para la detección de emergencias: la clase "caída" solo logró un 68.2% de aciertos, arrojando un alarmante 31.8% de falsos negativos (caídas reales clasificadas como estado normal). Las curvas obtenidas difieren de los patrones esperados, dificultando la distinción entre eventos verdaderos y falsos positivos.

<div align="center">
  <img alt="training output" src="https://github.com/user-attachments/assets/53ae6d73-a7f2-4b7b-904c-5c51c2ebcf26" />
</div>

---

# 02/11/2026

## Preguntas 
**¿Qué resultados se obtuvieron al probar la plataforma Edge Impulse con el dataset "SisFall" de la Universidad de Colombia para el desarrollo del algoritmo?**

Al evaluar la plataforma Edge Impulse utilizando el dataset público SisFall, los resultados continuaron siendo inviables para su implementación en nuestro dispositivo. A pesar de contar con un volumen de datos mucho mayor (más de 17 horas de registros), la red neuronal arrojó una alta tasa de falsos positivos durante las pruebas de campo. El ESP32 clasificaba movimientos bruscos e incluso estados de reposo como caídas. Este comportamiento errático confirma que las firmas inerciales capturadas con el hardware de terceros difieren sustancialmente del comportamiento real de nuestro prototipo, descartando el uso de este dataset.
[Dataset de referencia (SisFall)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5298771/)

## Avances
- **Evaluación del dataset SisFall y separabilidad de clases:** Se importó el nuevo conjunto de datos a Edge Impulse, procesando un total de 284,162 ventanas de entrenamiento. Al generar el Feature explorer, se volvió a evidenciar una superposición crítica entre los clústeres de la clase "caída" (azul) y "normal" (naranja). La incapacidad de separar claramente ambos estados mediante análisis espectral demuestra que los datos no son representativos para nuestro hardware específico.

<img alt="spectral features" src="https://github.com/user-attachments/assets/75e368cb-7133-4cc2-80ad-ad765338bbe6" />

- **Análisis de rendimiento:** El resultado del entrenamiento arrojó una precisión global del 80.1% con una pérdida (loss) de 1.18. Al analizar la matriz de confusión, se observó que la clase "normal" presentaba un preocupante 22.2% de falsos positivos (actividades rutinarias clasificadas erróneamente como caídas). Este déficit de precisión justifica el comportamiento errático observado en las pruebas de campo con el ESP32, reconfirmando la necesidad imperativa de recolectar un dataset propio.

<div align="center">
  <img width="839" height="900" alt="output training" src="https://github.com/user-attachments/assets/55784231-0a4d-490c-82e9-4c7ec06217e3" />
</div>

---

# 02/11/2026

## Preguntas 
**¿Qué resultados se obtuvieron al probar la plataforma Edge Impulse con el dataset "SisFall" de la Universidad de Colombia para el desarrollo del algoritmo?**

Al evaluar la plataforma Edge Impulse utilizando el dataset público SisFall, los resultados continuaron siendo inviables para su implementación en nuestro dispositivo. A pesar de contar con un volumen de datos mucho mayor (más de 17 horas de registros), la red neuronal arrojó una alta tasa de falsos positivos durante las pruebas de campo. El ESP32 clasificaba movimientos bruscos e incluso estados de reposo como caídas. Este comportamiento errático confirma que las firmas inerciales capturadas con el hardware de terceros difieren sustancialmente del comportamiento real de nuestro prototipo, descartando el uso de este dataset.
[Dataset de referencia (SisFall)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5298771/)

## Avances
- **Evaluación del dataset SisFall y separabilidad de clases:** Se importó el nuevo conjunto de datos a Edge Impulse, procesando un total de 284,162 ventanas de entrenamiento. Al generar el Feature explorer, se volvió a evidenciar una superposición crítica entre los clústeres de la clase "caída" (azul) y "normal" (naranja). La incapacidad de separar claramente ambos estados mediante análisis espectral demuestra que los datos no son representativos para nuestro hardware específico.

---

# 05/11/2026

## Preguntas 
**¿Cuál fue la estrategia adoptada tras descartar los datasets externos y qué resultados iniciales se obtuvieron?**

Ante la ineficacia de los datos de terceros —cuyas metodologías de prueba y hardware diferían drásticamente de nuestro entorno—, se tomó la decisión de generar un conjunto de datos (dataset) propio utilizando nuestro prototipo. Se delimitó el problema capturando una muestra inicial acotada de 20 simulaciones de acciones cotidianas (ADL) y 20 simulaciones de caídas. Tras resolver incompatibilidades de formato y magnitud en los datos de los sensores mediante scripts de Python, el modelo fue reentrenado en Edge Impulse. Al utilizar exclusivamente telemetría generada por nuestro dispositivo, el sistema logró detectar las caídas de forma correcta, validando que la arquitectura es funcional incluso con una muestra reducida.

**¿Qué resultados se obtuvieron de los CSV generados con el propio hardware?**

Al procesar los archivos CSV generados por el dispositivo, los resultados validaron la hipótesis del equipo: la firma inercial y barométrica del propio hardware es fundamental para un entrenamiento efectivo. A diferencia de los datasets externos, los datos propios mostraron una separabilidad de clases casi perfecta, permitiendo que la red neuronal alcanzara un 100% de precisión en la validación, sin pérdida (loss de 0.00) y eliminando por completo los falsos positivos. Este hito confirma que la arquitectura de hardware y la metodología de recolección de datos elegida son viables y efectivas para el problema.

## Avances
- **Generación de dataset propio:** Se organizó una sesión de simulaciones físicas controladas para capturar datos nativos directamente desde el ESP32, acotando el experimento inicial a 40 pruebas en total (20 caídas y 20 movimientos de la vida diaria). Esto permitió garantizar que la red neuronal aprenda de las firmas inerciales exactas que el hardware va a percibir en el entorno real.

- **Preprocesamiento y corrección de magnitud (Python):** Durante el formateo de la telemetría a archivos CSV, se detectó un inconveniente crítico con las lecturas del barómetro (BMP180). Los valores absolutos de presión presentaban una magnitud demasiado grande en comparación con los datos del acelerómetro y el giroscopio, lo que podía desbalancear los pesos durante el entrenamiento de la IA. Para optimizar los tiempos de desarrollo y evitar tener que repetir las simulaciones físicas, se desarrollaron scripts en Python que procesaron los archivos CSV existentes, estandarizando el formato y ajustando la escala de los valores de presión.

- **Entrenamiento y validación en Edge Impulse:** Una vez corregidos los archivos CSV, se procedió a importar los datos curados a Edge Impulse. Aprovechando las herramientas gráficas de la plataforma para la extracción de características (DSP), el modelo fue reentrenado desde cero. A diferencia de las pruebas anteriores, el sistema ahora reacciona con coherencia, demostrando que la red neuronal es capaz de aprender y clasificar eventos correctamente basándose en los datos crudos de nuestro propio hardware.

- **Análisis de separabilidad de datos propios:** Una vez preprocesados e importados los CSV en Edge Impulse (760 ventanas de entrenamiento), se generaron las características espectrales. El Feature explorer demostró una clara y contundente separación entre los clústeres de la clase "caída" (puntos azules) y "no_caída" (puntos naranjas). A diferencia del dataset de Málaga y SisFall, la ausencia de superposición confirma que los datos recolectados con el ESP32 poseen la fidelidad necesaria para diferenciar un evento crítico de una actividad normal.

<div align="center">
  <img alt="espectral" src="https://github.com/user-attachments/assets/e4dfa538-e095-4c57-8471-72930b31f795" />
</div>

- **Entrenamiento y métricas de validación:** El modelo se entrenó con los nuevos datos curados y los resultados de validación arrojaron métricas ideales. La precisión global alcanzó un 100.0%, con una pérdida (loss) de 0.00.

- **Matriz de confusión y rendimiento:** El análisis de la matriz de confusión refleja un 100% de exactitud tanto para la detección de caídas como para la clasificación de estados normales ("no_caída"), eliminando por completo el problema de falsos positivos que afectaba a los modelos anteriores. Adicionalmente, el rendimiento estimado en el dispositivo (On-device performance) muestra un tiempo de inferencia sumamente bajo (1 ms) y un consumo de recursos mínimo (1.4K de RAM y 15.1K de Flash), lo cual es ideal para el despliegue final en el ESP32 mediante FreeRTOS.

<div align="center">
  <img alt="output training" src="https://github.com/user-attachments/assets/d30e9a86-754d-4e89-94ce-fece6980cb68" />
</div>

## Análisis de las Pruebas de Campo

Aunque las métricas de Edge Impulse muestran una precisión de validación del 100%, desde una perspectiva de ingeniería es fundamental interpretar este resultado con cautela, ya que no refleja la pericia real del modelo en un entorno de producción. A partir de las pruebas de campo en tiempo real, se extrajeron las siguientes conclusiones críticas:

*   **Riesgo de sobreajuste por escasez de datos:** El 100% de acierto se obtuvo sobre un dataset sumamente pequeño (solo 40 pruebas físicas). El modelo ha aprendido a memorizar perfectamente estas firmas inerciales específicas, pero aún carece de la variabilidad necesaria para generalizar todas las formas posibles en las que una persona puede caer.
*   **Falsos negativos en caídas de baja energía:** Durante las pruebas físicas de campo, se detectó que el sistema es muy eficaz identificando caídas abruptas, pero en ocasiones pasa por alto caídas más leves o amortiguadas (falsos negativos). Esto se debe a que la recolección de datos se realizó simulando caídas sobre un colchón a nivel del suelo; instintivamente, estas pruebas se ejecutaron con un perfil de aceleración e impacto ligeramente más pronunciado y forzado que el de una caída natural, sesgando la sensibilidad del modelo hacia impactos fuertes.
*   **Alta especificidad en actividades cotidianas:** Por el contrario, el modelo demostró una robustez sobresaliente al no confundir movimientos normales con emergencias. Al sentarse, acostarse o agacharse, el sistema no emitió ningún falso positivo. Este éxito se atribuye a que los tiempos de grabación para las acciones cotidianas ("no_caída") fueron más prolongados que los de las caídas, proporcionándole a la red neuronal un volumen temporal de datos mucho más rico y estable para definir la línea base de normalidad.
*   **Conclusión operativa:** El prototipo funciona y la viabilidad de la Edge AI está comprobada. No obstante, para llevar el dispositivo a una etapa de despliegue confiable en adultos mayores, el próximo paso ineludible es escalar masivamente el dataset propio, incluyendo una mayor diversidad de intensidades y tipos de caídas para calibrar correctamente la sensibilidad del algoritmo.

---

# 06/11/2026
## Avances

* Se inició la redacción del Informe de Avance 2.

---
# 08/11/2026
## Avances

* Se realizaron las últimas modificaciones al informe y se realizó la entrega del mismo.

# 12/11/2026
## Avances

Se recibió la devolución del profesor sobre el informe de avance, destacando los siguientes puntos:
*   **Riesgo de *overfitting*:** 100% de exactitud y pérdida 0.00 en Edge Impulse (760 ventanas sobre 40 grabaciones: 20 caídas y 20 cotidianas).
*   **Latencia *end-to-end*:** Inferencia estimada de 1 ms a revisar; para el informe final medir el tiempo total desde el impacto hasta la central de monitoreo (requisito < 1 s).
*   **Redacción:** Corregir expresiones en primera persona.

# 24/11/2026
## Avances
* Se registraron 24 nuevas muestras para ampliar el conjunto de datos (12 de caídas y 12 de actividades cotidianas/no caídas), atendiendo las observaciones sobre generalización del modelo.
* Se realizó la medición de latencia del sistema para verificar el cumplimiento de los tiempos de respuesta requeridos.

# 3/12/2026
## Avances

*  Se realizó la demostración de detección de caídas en clase, validando el funcionamiento del sistema en vivo.

# 4/12/2026
## Avances
* Se realizó una nueva medición de latencia con el objetivo de refinar y mejorar la precisión del registro de tiempos del sistema.


# 5/12/2026
## Avances

* Se realizó el reentrenamiento del modelo incorporando las nuevas muestras al conjunto de datos existente, con el objetivo de ampliar la variabilidad del entrenamiento y reducir el riesgo de sobreajuste.
* Se verificó el correcto funcionamiento del sistema tras integrar el nuevo modelo, comprobando la respuesta adecuada de la clasificación.
* Se comenzó a redactar el informe final.




