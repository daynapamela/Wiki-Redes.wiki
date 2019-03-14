<div align="justify">
Desarrollado en 1985 para solucionar el conteo de saltos limitado de RIPV1. IGRP es patentado por CISCO y fue desarrollado para sustituir el protocolo RIP. CISCO ya no soporta este protocolo por lo tanto se desarrolló su versión mejorada, el EIGRP.

El protocolo de enrutamiento EIGRP pertenece a la clase de protocolos internos utilizados para enrutar información dentro de redes bajo una misma administración.

Es un protocolo de enrutamiento de vector de distancia optimizado combinado con el algoritmo de estado de enlace.

***

### Entre sus características tenemos:
* Permite a la RAM de los routers mantener la información de la ruta y topología.
* Guarda información de rutas en varias tablas y bases de datos.
* Aprende de forma dinámica las rutas de otros routers directamente conectados.

***

### Métricas usadas por IGRP:
* Ancho de banda (usada por defecto)
* Retraso(usada por defecto)
* Confiabilidad
* Carga

***

### El protocolo EIGRP tiene cuatro componente básicos:
* Recuperación/detección de vecino.
* Protocolo de transporte confiable.
* Máquina de estados finitos DUAL.
* Módulos dependientes del protocolo.

***

### Algunas de las ventajas de EIGRP son:
* Uso muy bajo de recursos de red durante el funcionamiento normal. Solamente los paquetes hello se transmiten en una red estable.
* Cuando ocurre un cambio, solo se propagan los cambios de la tabla de ruteo, no la tabla de ruteo completa. Esto reduce la carga que el mismo protocolo de ruteo coloca en la red.
* Tiempos de convergencia rápidos para los cambios en la topología de red (en algunas situaciones, la convergencia puede ser casi instantánea).

