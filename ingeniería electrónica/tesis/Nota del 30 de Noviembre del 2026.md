---
dia: 2026-11-30
tags:
  - proyecto-práctico/Tesis-de-Ingeniería-Electrónica
  - nota/proyecto
---
# Progreso
---
Viendo el código que se tiene actualmente, estoy viendo de analizarlo con un diagrama de secuencia. Suponiendo que todos los sistemas ya están inicializados y que el loop principal del sistema se corre mediante task de [[Free Real Time Operating System (FreeRTOS)|FreeRTOS]]

Además de esto, estuve intentando averiguar como testear mejor el sistema, ya que si se va a agregar sistemas que interactuan entre sí, se necesita saber una base del estado actual, en cuanto rendimiento como la transición del estado interno

Para el primero, el rendimiento, se buscaría crear/usar un [[Profiler|profiler]], este nos permitiría ver en detalle en donde se gasta el tiempo y en que orden, tendré que ver como manejar los [[ingeniería en informática/sisop/Kernel/Interrupción por temporizador|timer]] internos que utiliza FreeRTOS, para tenerlo en cuenta. Para el segundo, se lograría por medio de tests unitarios como Fussy, pero viendo como está organizado el programa actualmente ambos es difícil de testear, por lo que hace que se proponga una mejor arquitectura para simplificar el código actual y mejorar la testeabilidad del sistema

Por el lado del Fussy Testing, estoy manejando la idea de incorporar un Single Event Queue, este sería un punto central en el cual se utiliza, en las [[ingeniería en informática/sisop/Kernel/Interrupción|interrupciones]], insertar en esta [[colección/data structures/Queue|queue]] y luego poder usar cuando se necesite. Esto haría más unificada la inserción de datos al sistema

Esto se presta bien a Fussy Testing ya que todo input del sistema de puede simular como información de esa queue, por lo que con un generador sin tener que insertar esta información desde los sensores, simplificando el proceso y asegurando el orden de la información

Por último, estuve viendo como utilizar [[QEMU|Qemu]] para simular el hardware, y por lo tanto hacer tests en la misma arquitectura, como también para poder simular el comportamiento general del sistema, como un test de integración, validando así los criterios del sistema
