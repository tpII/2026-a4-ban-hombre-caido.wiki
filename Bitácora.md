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

Se aplicaron las modificaciones sobre las observaciones recibidas del plan de proyecto, ajustando la alineación entre la problemática de adultos mayores, los requerimientos y la estrategia de detección (umbrales fijos y Edge AI en ESP32). Con el documento finalizado, se elaboró el material audiovisual y se grabó la presentación sintetizando los puntos más importantes del proyecto.

## Avances

* Se realizaron las últimas modificaciones sobre el documento del plan de proyecto.
* Se realizó el vídeo de la presentación.
* Se realizó la entrega formal del proyecto.