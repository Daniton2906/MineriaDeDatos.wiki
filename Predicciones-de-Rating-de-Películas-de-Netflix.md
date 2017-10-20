![](https://d2ygrtdi28m8fp.cloudfront.net/corporateAssets/Netflix_Logo_DigitalVideo_0701.jpg)
### Introducción:

Con el paulatino crecimiento de sitios web de streaming como Netflix, cada día son más las personas que cuentan con un servicio de este tipo, y con el basto catálogo que tienden a ofrecer, surge la seria duda de qué película podría ser del gusto del usuario. Considerando que una persona cuenta con una serie de preferencias, el sitio web le permite estar constantemente calificando los filmes que la plataforma ofrece, teniendo un sistema (hasta hace poco) de cinco estrelllas, siendo estas un medidor de qué tanto le gustó al usuario dicho filme.

Con la minería de datos resulta posible entonces el predecir cual será el gusto de una persona dado su historial de preferencias, y dado el contexto en que la plataforma se ve, resulta provechoso tanto para los usuarios como para Netflix el que la página pueda recomendar favorablemente a su público respecto a los filmes que podrían o no gustarle.

### Descripción de los datos:

Este datatset fue construido para una competición que organizó Netflix llamada Netflix Prize, la cual consistía en que cada equipo creara algoritmos que predijeran los raitings de las películas. Para mas detalles acerca del premio ver http://www.netflixprize.com
Este dataset contiene mas de 100 millones de raitings de 480 mil usuarios de Netflix escogidos de manera aleatoria y
anónima  de mas de 17  mil películas.
Los datos fueron recolectados entre Octubre de 1998 y Diciembre de 2005. Los raitings son asignados mediante estrellas,
que son enteros desde el 1 hasta el 5. Para proteger la privacidad de los usuarios, sus nombres fueron reemplazados por
id generados de manera aleatoria. La fecha de cada raiting, el título y el año de lanzamiento de cada película también
fueron provistos.

### Exploración de los datos:

Este dataset contiene 6 tablas, de las cuales combined_data_x contiene informacion de las peliculas y su valoración. Esta
se distribuye de la siguiente manera, la primera línea corresponde al id de una película seguido de una columna. Cada
línea que le sigue contiene el raiting que un usuario le dio y la fecha en el siguiente formato:
CostumerID, Rating, Date.
Esto se puede apreciar en la siguiente imagen:
![](http://i44.photobucket.com/albums/f18/alv17/foto_zpsq1znx2hy.png)

El id de la película es 1 mientras que por ejeplo en primer usuario 1488844 votó 3 estrellas el 6 de Septiembre de 2005

### Temática o problemática central y describir cómo se abordará inicialmente:

El proyecto se enfocará en el catálogo de filmes que la platatorma de straming Netflix ofrece, y junto a ello con el historial de calificaciones que cada usuario le ha dado a las películas que ha visto considerando además la fecha en que se hizo. Con esto se buscará predecir cómo es que una persona calificará un filme dada una serie de evaluaciones que realizó.

Para la plataforma resulta importante el poder recomendar correctamente a sus usuarios qué filme ver, sin embargo los gustos resultan inestables por lo que cosas vagas como temáticas comunes o géneros en partícular pueden no ser información suficiente, ya que nes probable que alguien que le haya gustado “Star Wars” no tenga la misma opinión de una obra como “Battlefield Earth”, siendo que ambas cintas son de ciencia ficción.

Sin embargo, resulta favorable el que Netflix cuente con un sistema constante de calificación, en que cada vez que un usuario ve una cinta, se le de la opción de ponerle una nota de uno a cinco, lo que permite tener un historial de opiniones de gran parte de los usuarios que visitan la plataforma. Así, lo que se pretende es predecir la posible calificación que un usuario le dará a una película dada la opinión que gente con gustos parecidos ha tenido.

Por ejemplo: Si una serie de usuarios calificó el día 9/8/2005 unas películas de la siguiente forma:
* Star Wars : 5/5
* The Godfather: 3/5
* Bee Movie: 4/5
* Shrek: 1/5
* Shrek 2: 5/5

Y un usuario nuevo calificó ese mismo día unos filmes de la siguiente manera:
* Star Wars : 5/5
* The Godfather: 3/5
* Forest Gump: 2/5
* Bee Movie: 4/5
* Shrek: 1/5

Es bastante probable que el 9 de agosto del 2005 el usuario le hubiera puesto a “Shrek 2” un 5/5. Por lo que el sitio debería recomendar esta cinta dado el historial de preferencias de la persona.

Este algoritmo sige la idea de recomendación básica en que una persona está sujeta a pensar parecido a una serie de personas con gustos similares, tal como uno toma influencia de la opinión de un amigo al hablar bien de un filme, el plan es que el mismo juicio del público que visita constantemente Netflix sirva para hacer que más y más gente llege a filmes que podrían ser de su agrado. Y así es como se pretende abordar la problemática tal que se pueda pronosticar todas las posibles calificaciones de todos los usuarios del detaset para todas las películas que se encuentran registradas en el sitio.

![Evaluaciones por película](http://gdurl.com/kyH8)