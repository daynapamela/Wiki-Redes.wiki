<div align="justify">
El diagrama de red que se muestra a continuación ilustra el modo en que DUAL converge. El ejemplo hace hincapié sólo en el destino N. Cada nodo muestra su coste a N (en los saltos). Las flechas muestran el sucesor del nodo. Entonces, por ejemplo, C usa A para llegar a N y el costo es 2.

<div align="center">

<img src="http://i67.tinypic.com/2emliyq.png" border="0" alt="Image and video hosting by TinyPic"></a>

<div align="justify">
Si se produce un error en el link entre A y B, B envía una consulta informando a sus vecinos que ha perdido su sucesor factible. D recibe la interrogación y la determina si tiene algunos otros sucesores factibles. Si esto no sucede, se tiene que iniciar un cálculo de ruta e ingresar el estado activo. Sin embargo, en este caso, C es un sucesor posible porque su costo (2) es menor que el costo actual de D (3) al destino N. D puede cambiar a C como su sucesor. Tenga en cuenta que A y C no participaron porque no fueron afectadas por el cambio.
Hagamos que un cálculo de ruta tenga lugar. En este escenario, supongamos que el link entre A y C falla. C determina que perdió a su sucesor y que no tiene a otros posibles sucesores. D no se considera un sucesor factible debido a que su métrica promocionada (3) es mayor al actual costo C (2) para alcanzar el destino N. C debe realizar un cálculo de ruta para el destino N. C envía una petición a su único vecino D. D responde ya que su sucesor no se modificó. D no necesita realizar un cálculo de ruta. Cuando el C recibe la contestación que sabe que todos los vecinos han procesado las noticias sobre el error al N. en este momento, el C puede elegir su nuevo sucesor factible D con un coste de (4) para alcanzar el destino N. Observe que A y B eran inafectados por el cambio de la topología y D necesitó contestar simplemente al C.

<div align="center"><img src="http://i68.tinypic.com/2d94lyu.png" border="0" alt="Image and video hosting by TinyPic"></a>
