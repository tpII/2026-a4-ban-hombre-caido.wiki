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

---
