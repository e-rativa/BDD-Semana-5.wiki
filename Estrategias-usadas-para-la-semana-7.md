## Estrategias usadas para la semana 7

Descripción de las estrategias usadas y cómo se integran estas estrategias en los escenarios de pruebas. Se debe evidenciar en la descripción que se usan las tres estrategias solicitadas: pool de datos a-priori, pool de datos (pseudo) aleatorio dinámico y escenario aleatorio.

Como el trabajo lo requiere trabajamos con los 3 tipos de estrategias de generación de datos a continuación las nombraremos y de cómo las integramos a nuestros escenarios de prueba;
 
#### 1- Datos a-priori:
 
Para la generación de datos “A-priori” utilizamos https://www.mockaroo.com/, en conjunto con el uso de tablas en Cucumber el cual maneja un lenguaje Gherkin  como se muestra en el siguiente paso:

![Image1](https://user-images.githubusercontent.com/78925077/119279973-9029b980-bbf4-11eb-83a8-d599bb275314.PNG)

Donde podemos observar cómo importamos los datos generados desde mockaroo.

#### 2- Pool de datos (pseudo) aleatorio dinámico:
 
Para este tipo de generación de datos utilizamos la librería “faker” para javascript la cual la utilizamos en algunos “steps” para que dinámicamente haga pruebas con datos aleatorios como se muestra en la siguiente imagen en el feature creado:

![Image2](https://user-images.githubusercontent.com/78925077/119280001-cb2bed00-bbf4-11eb-8ea2-65033b80fa99.PNG)

Y la definición del “web-step”:

![Image3](https://user-images.githubusercontent.com/78925077/119280021-edbe0600-bbf4-11eb-940d-1fabe0877bb8.PNG)

Donde podemos observar que escoge una página que se creó en “Ghost” de forma aleatoria y  luego con datos aleatorios dinámicos que cambian cada vez que se ejecutan las pruebas utilizando las utilidades de “faker” de random.words() para el título y el lorem.words() para el contenido de dicha página.
 
#### 3- Escenario aleatorio:
 
Para los escenarios generados aleatoriamente  utilizamos un web step el cual escoge un evento aleatorio y hace su respectiva prueba, a continuación está el escenario del feature que creamos.

![Image4](https://user-images.githubusercontent.com/78925077/119280098-602ee600-bbf5-11eb-8e02-04576794ccaa.PNG)

Se genera una tabla con la cantidad de veces que queremos ejecutar dicho escenario y con el step “And I do a event randomly on post <try>” realizamos un evento aleatorio sobre el post, cómo borrar post, editar título, editar contenido y editar título y contenido como se muestra en el siguiente web step.

![Image5](https://user-images.githubusercontent.com/78925077/119280119-7dfc4b00-bbf5-11eb-8f5d-5b599542e13f.PNG)

Vemos cómo aleatoriamente escoge alguno de los eventos para el post que aleatoriamente escoge.


