## INTRODUCCIÓN
El clima juega un papel relevante en muchos aspectos de nuestra vida. En el cual influyen parámetros tales como la temperatura, la humedad, la luminosidad entre otros.
El comportamiento del clima ha sido un tema muy primordial desde sus inicios para el ser humano en todas sus actividades. El proyecto está enfocado en el campo Meteorológico. La meteorología tiene un fuerte impacto en las actividades que realizamos día a día. El Termino de la Meteorología se base en el estudio del medio atmosférico que se produce en cada instante del tiempo, para su estudio se miden lo valores de las variables meteorológicas como la temperatura, humedad y luminosidad. El proyecto consiste en la implementación de una aplicación móvil y web para visualizar los datos del clima actual.
Con todos estos datos almacenados en una base de datos y su debido estudio se podrá generar o visualizar los datos en el celular o en la web que ayudaran a guiar al usuario de una manera correcta para saber qué tipos de prendas de vestir usar y que bebidas tomar de acuerdo al clima actual y así el usuario pueda estar prevenido o preparado.
La implementación de una estación meteorológica se implementará con equipos adecuados.

## 1.1.	OBJETIVOS.
### 1.1.1.	Objetivo general.
Diseñar una aplicación móvil y web de estación meteorológica con el fin de obtener una completa medición de las principales variables ambientales (temperatura, humedad y Luminosidad), aplicando el uso de la plataforma de Arduino.

### 1.1.2.	Objetivos específicos.
* Construir una estación meteorológica utilizando una plataforma de hardware libre con lenguaje de programación de           libre distribución que permita recoger las señales de los sensores.

* Guardar un registro de las medidas por los sensores en una base de datos, para análisis posteriores.
* Implementar una aplicación móvil y web que facilite el acceso a los datos de la estación meteorológica.

## 1.2.	Descripción del Proyecto.
La Estación Meteorológica cuenta con una serie de sensores que miden las distintas variables meteorológicas y los instrumentos que se usarán medirán las siguientes variables:
* Temperatura.

* Humedad relativa.

* Luminosidad.

El Arduino Uno servirá como el controlador que hará las lecturas de todos los sensores y se enviarán estos datos vía Ethernet shield al servidor Hostinger.
Estos datos son almacenados en una base de datos MySql y mostrados en una página web. Desde cualquier dispositivo (PC, Tablet, celulares) se podrá acceder a la interfaz web de la estación.
Las lecturas de los sensores meteorológicos son mostradas en la página web o en la aplicación móvil en donde tendrá también la opción de mostrar gráficos  por día, mes, año. Estos datos pueden ser descargados en formato pdf.
Lo que se busca en este proyecto es realizar una estación meteorológica con equipos Open Source como son el Arduino, y que su implementación no sea elevado en comparación con otros equipos.

### 1.2.1.	Alcance
El sistema interactúa con la base de datos guardando los registros de todos los sensores cada 1 minuto. 
De esa manera los datos obtenidos se visualizan para dar a conocer al usuario el clima actual.

### 1.2.2.	Limitaciones
El medio de comunicación para transmitir los datos para su almacenamiento desde Arduino al servidor es mediante Ethernet shield y cable de red (UTP).

## 1.3.	MARCO TEÓRICO
Para poder estudiar los eventos climáticos se debe conocer una serie de conceptos indispensables para comprender las afectaciones climáticas así como las definiciones relacionadas para dichos eventos, como también la temática que abarca la necesidad de implementar plataformas abiertas, de lo cual se desprenden los términos específicos para cada tecnología, la descripción de los principales sistemas disponibles en el mercado, los sensores, las herramientas y la comunicación implementada para permitir el manejo de los datos y variables ambientales.

### 1.3.1.	Estación meteorológica.
Una estación meteorológica es un equipo dedicado a medir y registrar regularmente diversas variables meteorológicas. Las bases de datos generados por estos equipos se utilizan para hacer estudios climáticos, así como para la elaboración de predicciones meteorológicas a partir de modelos numéricos.
En todos los observatorios astronómicos se requieren de estaciones meteorológicas funcionando de la manera más automática y continua posible. Aparte de los parámetros meteorológicos es de particular importancia la determinación de la diferencia de temperatura entre el espejo primario y el ambiente, así como entre el exterior e interior del edificio los cuales afectan de manera directa la eficiencia de los mismos.

### 1.3.2.	Arduino
Arduino es una plataforma embebida de hardware abierto, creada bajo la licencia Creative Commons (CC), por lo cual permite que tanto su diseño como su distribución sean libres. Es decir, puede utilizarse para desarrollar cualquier tipo de proyecto sin tener que adquirir ningún tipo de licencia, por lo cual hace que su coste sea muy inferior a la de otras placas que existen en el mercado, permitiendo también que otras empresas desarrollan sistemas que aumentan sus funcionalidades denominados shields, módulos de propósitos específicos, que se acoplan al sistema central Arduino. Todo esto respaldado por una gran comunidad mundial de usuarios que permiten establecer a Arduino como un estándar en los desarrollos embebidos de los principales centros de investigación, convirtiéndola en la opción más popular para desarrollo de diseños sobre computación.

### 1.3.3.	Arduino UNO
Dentro de la gama de placas de Arduino, la versión UNO es la placa más vendida, debido a su facilidad de integrar todo lo necesario para cualquier proyecto genérico. Se destaca por contar con un microcontrolador; 14 pines que pueden ser configurados como entradas o salidas de tipo digital, y además 6 pines que cumplen la función de entradas análogas. También se destaca por incluir una función de autoreset y una protección extra contra sobrecargas. 
Su nombre hace referencia a la coincidencia de haber sido lanzada simultáneamente con la versión 1.0 del IDE de programación.
(ver imagen)
https://github.com/Rosjipa/weatherApp/blob/master/imagen%201.png 

Elementos de la placa Arduino Uno:
https://github.com/Rosjipa/weatherApp/blob/master/imagen%202.png

### 1.3.4.	Ethernet Shield
El Ethernet Shield le permite a una placa Arduino conectarse a internet. Está basada en el chip Ethernet Wiznet W5100, que es capaz de usar los protocolos TCP y UDP. En modo Servidor soporta hasta cuatro clientes con conexiones simultáneas.
Arduino usa los pines digitales 10, 11, 12, y 13 (SPI) para comunicarse con el W5100 en el Ethernet shield. Si se utilizan con este fin, estos pines no pueden ser utilizados para e/s genéricas.
El shield provee un conector Ethernet estándar RJ45. También incluye LEDs que proveen información sobre la operación del módulo, estos son:
* PWR: indica que el Arduino y el shield están alimentados.

* RX: parpadea cuando el shield recibe datos.

* TX: parpadea cuando el shield envía datos.

El jumper soldado marcado como "INT" puede ser conectado para permitir a la placa Arduino recibir notificaciones de eventos por interrupción desde el W5100, pero esto no está soportado por la librería Ethernet. El jumper conecta el pin INT del W5100 al pin digital 2 de Arduino.
Este shield se coloca directamente sobre el Arduino, y dispone de unos conectores que permiten a su vez, apilar otras placas encima. Entonces, para utilizar este módulo solo hay que montarlo sobre el Arduino, y conectar el Ethernet Shield a un ordenador, a un switch o a un router utilizando un cable Ethernet standard (CAT5 o CAT6 con conectores RJ45). La conexión al ordenador puede requerir el uso de un cable cruzado (aunque muchos ordenadores actuales, pueden hacer el cruce de forma interna). Al shield se le debe asignar una dirección MAC y una IP. Una dirección MAC es un identificador global único para cada dispositivo en particular, asignar una al azar suele funcionar, pero no se debe utilizar la misma para más de una placa.
Una dirección IP válida depende de la configuración de la red. Es posible usar DHCP para asignar una IP dinámica a la placa. Opcionalmente se pueden especificar un Gateway de salida la máscara de subred. La última versión de la Ethernet Shield incluye un slot para microSD, que puede ser accedido desde el Arduino, lo que le permite al módulo almacenar datos de interés.
(ver imagen)
https://github.com/Rosjipa/weatherApp/blob/master/imagen%203.png

### 1.3.5.	Sensores
En este apartado se exponen diferentes tipos de transductores que se utilizan en los instrumentos de medida y se hace especial mención en los tipos de dispositivos que son objeto de este proyecto de monitorización de variables meteorológicas actuales.

### Tipos de sensores
Un sensor es un dispositivo que detecta o mide manifestaciones de cualidades o fenómenos físicos, químicos o biológicos como por ejemplo la energía, velocidad, aceleración, tamaño, cantidad, etc. Un sensor es un dispositivo que transforma la magnitud que se quiere medir, en otra, que facilita su medida. Pueden ser de indicación directa (termómetro de mercurio) o pueden estar conectados a un indicador (posiblemente a través de un convertidor analógico a digital, un ordenador y un display) de modo que los valores medidos puedan ser leídos por un humano y/o almacenados en formato digital.
La medición de temperatura y humedad es un aspecto muy utilizado en la industria en general, así como en la vida diaria de las personas, las aplicaciones electrónicas no se quedan atrás en la medición de esta variable, debido a que la implementación de sistemas electrónicos hace los procesos más eficientes y baratos.
El gran auge de la electrónica en la industria ha llevado al desarrollo de una gran cantidad de dispositivos como los sensores de temperatura y humedad los cuales se pueden encontrar desde los más básicos hasta los más complejos y costosos.
Debido a los requisitos de este proyecto de ahora en adelante nos centraremos en tres tipos de sensores: transductores de temperatura, sensores de humedad relativa y sensores de nivel de agua.
* Sensores de temperatura

La temperatura es un parámetro termodinámico del estado de un sistema qué caracteriza el calor. Por tanto, el sensor de temperatura es un elemento que posibilitará medir la cantidad de calor que hay en un ambiente determinado.
Los sensores de temperatura de contacto son el termopar, el RTD (Resistance Temperature Detector), el termistor y los basados en una unión semiconductora (sensores IC).
El DHT11 es un sensor digital de temperatura y humedad, de bajo costo. Se utiliza un sensor de humedad capacitivo y un termistor para medir el aire circundante, y da una señal digital en el pin de datos (no hay pines de entrada analógica). Es bastante simple de usar, pero requiere sincronización cuidadosa para tomar datos. El único inconveniente de este sensor es que sólo se pueden obtener lecturas una vez cada 2 segundos. La figura muestra el esquema de conexión. Simplemente se conecta el primer pin de la izquierda al Vcc 3-5V, el segundo pin al pin de entrada de datos (En este caso, el pin 2 del Arduino) y el pin del extremo derecho a tierra.

* Características sensor de temperatura DHT11.
(ver imagen)
https://github.com/Rosjipa/weatherApp/blob/master/imagen%204.PNG
Se omite el pin 3, pues no se utiliza. Además, se coloca una resistencia pull up de 10K entre VCC y el pin de datos.
https://github.com/Rosjipa/weatherApp/blob/master/imagen%205.png

* Sensores de humedad relativa

La humedad relativa es la relación entre la cantidad de vapor de agua contenido en el aire y la máxima cantidad que puede contener. Cuanto mayor es la temperatura, mayor es la capacidad del aire para absorber vapor de agua, por lo que esta capacidad depende directamente de la temperatura del aire. La humedad relativa se expresa en porcentaje, así, cuando la humedad relativa llega al 100% significa que el aire está saturado de agua.


## 1.4.	METODOLOGÍA DE DISEÑO.

### 1.4.1.	Definición de la arquitectura principal del sistema.
Debido a la practicidad, modularidad y amplia bibliografía disponible para los dispositivos de la familia Arduino, esta es la tecnología elegida para construir el instrumento es decir la estación meteorológica. La complejidad del sistema y la cantidad de sensores requieren una gran cantidad de memoria, tanto de almacenamiento de código como de RAM operativa, por este motivo, se ha elegido el módulo Arduino Uno.
Como la placa principal del sistema. Este se encargará de la lectura de los sensores, el funcionamiento y cualquier otra función necesaria para la operación del instrumento.

### 1.4.2.	Elección de sensores.
Para los parámetros a medir que se han planteado, se han elegido los siguientes sensores, teniendo en cuenta la disponibilidad de los mismos a través de diferentes distribuidores, así como la disponibilidad de librerías y/o drivers para su implementación. Estos sensores ya vienen calibrados de fábrica y generan señales digitales para facilitar su lectura a través de unm micro controlador, son:
* DHT11: Para obtener datos de humedad y temperatura.
* Fotoresistor: Para medir la luminosidad.

### 1.4.3.	Otros dispositivos.
El sistema utiliza otros dispositivos de apoyo para poder cumplir con todas sus funcionalidades:
* Modulo Ethernet Shield: Provee la capacidad al sistema de operar como un servidor web, además incluye el modulo para poder conectar una memoria microSD para respaldo de datos.
La tabla muestra un resumen de los elementos con los que se implementará el sistema, junto a sus principales características
(ver imagen)
https://github.com/Rosjipa/weatherApp/blob/master/imagen%206.PNG

### 1.4.4.	Herramientas de desarrollo.
Para desarrollar el código se ha utilizado el entorno de compilación oficial del proyecto Arduino.
Este software tiene acceso al puerto serial principal de la placa que se encuentre conectada a la computadora, lo que permite facilitar el proceso de debugging y llevar un control sobre el flujo del programa.
También facilita la carga de códigos en las placas, utilizando el puerto USB para dicha función.
Los programas (O sketches, en el argot utilizado por esta comunidad de desarrolladores) se componen de dos secciones principales:
* Setup, en el que comúnmente se inicializan los objetos y cualquier otro procedimiento necesario para el desempeño del programa, y es la primera función que se ejecuta cuando se inicia el flujo del programa.
* Loop, que contiene la sección de código que se ejecutara continuamente hasta que el micro controlador sea reiniciado. 
Queda a discreción del programador si es necesario añadir otras funciones, pero estas 2 siempre deben incluirse en un sketch para dispositivos arduino.

### 1.4.5.	Comunicación con periféricos
La mayoría de los dispositivos del instrumento utilizan algún protocolo de comunicación con el Arduino Uno, en lugar de conectarse y ser accesados directamente. Para realizar estos procesos, se utilizan las siguientes librerías:
Librería spi.h.
Para utilizar el bus SPI.
include <SPI.h>
Después de la inclusión de la librería, las conexiones del bus se asignan automáticamente a los pines del Arduino Uno, el Shield Ethernet accede a estos pines a través del conector ICSP. 
Bus serial
No es necesario incluir ninguna librería extra, pero debe inicializarse dentro del setup, especificando el número del puerto y la velocidad a la que trabajará.
Serial.begin(9600); 
### 1.4.6.	Sensores.
El uso de las respectivas librerías facilita el proceso de obtención de datos en los dispositivos de salida digital. Para poder utilizar los dispositivos, primero se deben declarar las librerías al inicio del fichero.

include "DHT.h";

Luego hay que crear el objeto con el que se trabajaran las variables de cada dispositivo:

define DHTTYPE DHT11

define DHTPIN 2

DHT dht(DHTPIN, DHTTYPE);

En la parte del setup, estos objetos deben inicializarse:

dht.begin();

Finalmente, en el loop principal, basta con acceder a las funciones predefinidas de la librería para obtener los datos:

t = dht.readTemperature();

h = dht.readHumidity();

## CONCLUSIONES

El Hardware libre es una opción viable para construir instrumentos de naturaleza compleja, mediante la implementación de módulos individuales prefabricados ha sido posible construir una estación meteorológica, capaz de obtener y registrar los parámetros más esenciales en este tipo de dispositivos: Temperatura, Humedad Relativa y Luminosidad.
El instrumento cuenta con un servidor que muestra los datos a través de un navegador de Internet, además la estación meteorológica también es capaz de enviar información a través de la red Internet, hacia el servidor externo que soporte la interacción con este tipo de dispositivos y cuente con el protocolo necesario para manejar los datos transmitidos. Específicamente, el instrumento envía los parámetros medidos hacia el sitio web climaunajma.esy.es.
Es posible mejorar o cambiar el micro controlador, sensores y otros dispositivos, ya que continuamente aparecen nuevas opciones disponibles. Más aun, fabricantes y desarrolladores siempre buscan mantener la compatibilidad de los diferentes dispositivos, lo que minimizaría cualquier problema a la hora de planear una actualización del sistema.

### Los Manuales de Desarrollador, Administrador y Usurio lo podemos encontrar en la siguientes direcciones:

**Manual de Desarrollador y Administrador: https://drive.google.com/open?id=1qdIm8itXfcv181ppE7RI_K9X6EGvosG4XEDcg5q5YdI**

**Manual de Usuario: https://drive.google.com/open?id=0B1WUGzAmRqnOX212X1hkSzladXc**

### Generalidades del Proyecto
**Integrantes:**

* Jimenez Palomino, Rosmery   _(Correo Electrónico: rosjipa2013@gmail.com)_
* Vargas Ochoa, José Luis   _(Correo Electrónico: josvarg2014@gmail.com)_
* Ccasa Lazo, Yesica   _(Correo Electrónico: yesicamariluz05@gmail.com)_



