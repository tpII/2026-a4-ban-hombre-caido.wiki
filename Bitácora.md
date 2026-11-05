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

# 11/10/2026

## Avances
* Se realizaron las últimas modificaciones del informe de avance y se realizó la entrega del mismo.

# 15/10/2026
## Preguntas 
**¿Cuáles fueron los comentarios del informe de avance entregado?**

* Explicar el código a alto nivel (con nombres de funciones) sin atarse al lenguaje. Omitir el código de la web y solo explicar cómo se construyó.
* Mantener la numeración oficial de las secciones, agregar epígrafes numerados a todas las imágenes/tablas y reemplazar el término "tiempo real" por una definición precisa.
* Incluir un diagrama de arquitectura de software (comunicaciones y protocolos) y un esquema de hardware de conexiones con los voltajes de cada módulo.

# 21/10/2026
## Preguntas 
**¿Cuál es el estado actual de avance del proyecto con respecto al hardware y software?**

* Se realizó el armado físico del prototipo en placa. Se llevó a cabo la soldadura e interconexión del ESP32 con los componentes del circuito (sensores y periféricos), verificando la continuidad de las conexiones y el suministro de voltaje en cada módulo.
* Se inició la investigación sobre la lógica y el procesamiento de datos del sensor para la detección de caídas. Se exploraron distintos enfoques algorítmicos (basados en umbrales de aceleración/presión y patrones cinemáticos) para determinar la solución óptima a implementar en el dispositivo.

# 29/10/2026
## Preguntas 
**¿Qué resultados se obtuvieron al probar la plataforma Edge Impulse con datasets externos para el desarrollo del algoritmo?**

Al evaluar la plataforma Edge Impulse utilizando datasets de proyectos existentes, las pruebas arrojaron resultados insatisfactorios debido a imprecisiones en el etiquetado original de las caídas y a representaciones gráficas de las señales que no coincidieron con los patrones cinemáticos esperados. Estos resultados obligan a reevaluar la estrategia de obtención y procesamiento de datos.

## Avances
*Evaluación de datasets externos en Edge Impulse: Se probó la importación de datasets de proyectos de terceros en Edge Impulse, identificando inconsistencias en el etiquetado original al no delimitar con claridad las caídas frente a las actividades de la vida diaria.

*Análisis de patrones cinemáticos: Al procesar las señales en la plataforma, las curvas gráficas obtenidas diferían de los patrones esperados para una caída real, dificultando la distinción entre eventos verdaderos y falsos positivos.

![alt](url)https://media.discordapp.net/attachments/1542614972167749789/1565792324716593264/3d1a1d64-1328-4725-a1ce-08cafba4ffaa.png?ex=6aecc8bd&is=6aeb773d&hm=d75c3f705c0ea58b41b1c1d57e8d37ace8828aa28be9766f72a1c53291a02833&=&format=webp&quality=lossless