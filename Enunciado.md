# Ejercicio 2: Fútbol virtual

Parte 1: Equipos y jugadores
Como parte de la implementación de un deporte virtual de equipo (una especie de fútbol
simplicado), se representan atributos de los jugadores, a los que se asigna un valor
numérico (p.ej. se dice que el jugador Pepe tiene 5 en potencia). A partir de estos valores,
se obtienen los valores de atributos que se denen para los equipos, y que sirven a la
hora de decidir el resultado de un partido virtual. Los jugadores se dividen en defensores
y delanteros. Todos los jugadores tienen los siguientes atributos:
visión del juego
visión de los compañeros
potencia
habilidad en los pases
Para los defensores se agrega quite, para los atacantes se agrega anotación.
Para los equipos se establecen estos atributos, para cada uno se indica la forma de
calcularlo:

potencia: es la potencia del jugador más potente del equipo1.
precisión: suma para cada jugador de su precisión, que es (3 * valor intrínseco +
pases del jugador)
El valor intrínseco de un jugador se dene así: para defensores es su valor de quite,
para delanteros es su valor de anotación.
visión: suma para cada jugador de su valor de visión general.
La visión general de un jugador se dene así: para defensores se suma visión de
los compañeros + visión del juego, para delanteros se suman visión del juego +
pases.
A su vez, los equipos se organizan en ligas. Cada equipo pertenece a exactamente una
liga.
Modelar la situación descripta de forma tal de poder preguntar
1. los tres atributos indicados para un equipo.
2. el equipo con más visión de una liga.
Parte 2: Mercado de pases
En esta parte se introducen al modelo los representantes de jugadores. En este modelo,
el dueño del pase de un jugador puede ser, o bien un equipo o bien un representante.
Además de los equipos, una liga puede tener como integrantes a uno o varios representantes.
Cada representante está interesado en algunos jugadores, más precisamente, aquellos
que satisfacen al menos un pedido que se le hizo al representante. Hay que modelar
tres tipos de pedidos: por potencia, por visión o combinados. Para cada pedido por
potencia se establece un nivel mínimo, un jugador satisface un pedido si su nivel de
potencia es mayor o igual al mínimo del pedido. Para pedidos por visión es similar.
Para cada pedido combinado se establecen un valor mínimo y uno máximo. un jugador
satisface un pedido combinado si la suma de habilidad en los pases, precisión y visión
está entre el mínimo y el máximo del pedido. Por otro lado, un representante preere
descartar un jugador, si este no satisface ninguno de sus pedidos.
Asímismo, los equipos también están interesados en jugadores, y hay otros jugadores
que preeren descartar. A este efecto, consideramos tres tipos de equipos
Equipo lírico: le interesan jugadores cuya precisión supere en al menos en dos
unidades, el promedio de la precisión de los jugadores actuales del equipo. Preere
descartar aquellos jugadores para los que la suma de precisión y visión da 5 puntos
o menos.
1Desafío: pensar cómo resolver la potencia si se dene como la suma de la potencia de los dos
jugadores más potentes del equipo.
Página 3 de 13
09/07/2017  Objetos 1. TPI. UNQ. 2016
Equipo rústico: le interesa un jugador si no hay, entre los jugadores actuales del
equipo, más de tres que tienen más potencia que el candidato. Preere descartar
un jugador si tiene más habilidad en los pases que potencia.
Equipo organizado: le interesa un jugador si al menos dos valores de entre su
valor intrínseco, su habilidad en los pases y su visión, son de 8 o más. Preere
descartar un jugador si entre los mismos tres atributos, hay al menos dos que no
superan los 5 puntos.
Se pide:
1. poder preguntarle a un jugador si está en riesgo laboral, o sea si el dueño de su
pase preere descartarlo.
2. poder preguntarle a un jugador cuáles son sus posibles destinos dentro de su liga,
que es la liga de la que el dueño de su pase es integrante. Los posibles destinos de
un jugador son los integrantes de la liga a los que les interesa el jugador.
3. poder preguntarle a un equipo si puede hacer tratos con un representante. La
condición es que haya al menos dos jugadores del equipo que le interesen al
representante, y al menos dos jugadores que maneja el representante que le interesen
al equipo.
4. poder preguntarle a un equipo si está equilibrado. La condición es que al menos
5 de los jugadores del equipo le interesen al equipo, y que preera descartar a no
más de dos jugadores en su plantilla.