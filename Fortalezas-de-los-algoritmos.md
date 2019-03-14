<div align="justify">

## Algoritmo utilizado por el OSPF
Algoritmo de trayectoria más corta primero (shorted path first algorithm) es el algoritmo utilizado por el OSPF. 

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

***

## Algoritmo utilizado por el EIGRP

El EIGRP utiliza el algoritmo DUAL para evitar los loops de enrutamiento.
El algoritmo utilizado es el Actualización Difusa (DUAL) ,  usado para obtener la loop-libertad en cada instante en un cómputo de la ruta y así calcular la trayectoria más corta hacia un destino dentro de una red.  Esto les permite a todos los routers involucrados en una topología cambiar para sincronizarse al mismo tiempo. Los routers que no se ven afectados por los cambios de topología no se incluyen en el recálculo. El tiempo de convergencia con DUAL compite con el de cualquier otro protocolo de ruteo existente.

EIGRP utiliza el algoritmo de actualización por difusión (DUAL) para brindar la ruta más óptima sin bucles y las mejores rutas de respaldo sin bucles.

Para comprender el algoritmo DUAL es necesario conocer los siguientes términos

**1. Sucesor y distancia factible(FD):** Un sucesor es un router vecino utilizado para reenviar paquetes y la distancia factible es la ruta más barata hacia la red de destino.

La siguiente figura muestra la topología EIGRP DUAL.

<div align="center"><img src="http://i64.tinypic.com/wi97pe.png"></a>
<div align="left">

Con el comando **show ip route** obtenemos la información de la distancia factible y el sucesor. Ver la siguiente figura.

<div align="center"><img src="http://i63.tinypic.com/15d6sgg.png"></a>
<div align="left">

**2. Sucesores factibles (FS), condición de factibilidad y distancia notificada:**
Cuando hay un cambio en la topología, el DUAL puede converger inmediatamente debido a que puede usar rutas de respaldo a otras redes sin tener que calcular otra vez el DUAL, a las rutas de respaldo se les llama sucesores factibles y estas tampoco tienen bucles.

Para que una ruta alternativa pueda ser un sucesor factible debe cumplir la condición de factibilidad. La condición de factibilidad se cumple cuando la distancia notificada (RD) desde un vecino hasta una red es menor que la distancia factible desde el router local hasta la red de destino. La distancia notificada es la métrica que un router informa a un vecino sobre su propio costo hacia esa red.

<div align="center"><img src="http://i63.tinypic.com/oansbq.png"></a>
<div align="left">


