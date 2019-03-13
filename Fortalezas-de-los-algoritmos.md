## Algoritmo utilizado por el OSPF
Algoritmo de trayectoria más corta primero( shorted path first algorithm) es el algoritmo utilizado por el OSPF. 

El algoritmo Dijkstra calcula la trayectoria más corta hacia todos los destinos conocidos. Algunos de los paso del algoritmo son:
1. En la inicialización o debido a un cambio en la información de routing, el router genera un anuncio link-state. Este anuncio representa la colección de todos los link-states en ese router.

2. Todos los routers intercambian link-states mediante flooding. Los routers que reciben una actualización de link-state, deben almacenar un respaldo en su base de datos de link-state y después distribuir la actualización a los demás routers. Esto quiere decir que cada router calcula el algoritmo SPF y establece su propio costo hacia cada destino en la topología.

3. Cuando la base de datos de cada router se completa, el router calcula, por medio de Dijkstra,un árbol buscando la trayectoria más corta a todos los destinos.

4. Los destinos, el costo perteneciente y el siguiente salto forman parte de la tabla de IP Routing.

5. Cuando ocurre un cambio en la red, se comunica por medio de los paquetes link-state, hecho esto el algoritmo Dijkstra se recalcula y encuentra la trayectoria más corta.

<div align="center"><img src="http://i66.tinypic.com/aka7ua.png"></a>
<div align="left">
El protocolo OSPF llegó a solucionar algunos de los problemas presentados con el protocolo RIP. Algunos de los problemas solucionados y fortalezas son:
* En OSPF no hay limitación con el conteo de saltos.

* Mejora en la utilización de máscaras de subred con longitud variable (VLSM) para la la asignación de una dirección IP.

* Mejoramiento en la convergencia y balanceo de carga.

* Autenticación de ruteo por medio de varios métodos de autenticación de contraseñas.
