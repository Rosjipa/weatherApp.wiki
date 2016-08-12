INTRODUCCIÓN
El clima juega un papel relevante en muchos aspectos de nuestra vida. En el cual influyen parámetros tales como la temperatura, la humedad, la luminosidad entre otros.
El comportamiento del clima ha sido un tema muy primordial desde sus inicios para el ser humano en todas sus actividades. El proyecto está enfocado en el campo Meteorológico. La meteorología tiene un fuerte impacto en las actividades que realizamos día a día. El Termino de la Meteorología se base en el estudio del medio atmosférico que se produce en cada instante del tiempo, para su estudio se miden lo valores de las variables meteorológicas como la temperatura, humedad y luminosidad. El proyecto consiste en la implementación de una aplicación móvil y web para visualizar los datos del clima actual.
Con todos estos datos almacenados en una base de datos y su debido estudio se podrá generar o visualizar los datos en el celular o en la web que ayudaran a guiar al usuario de una manera correcta para saber qué tipos de prendas de vestir usar y que bebidas tomar de acuerdo al clima actual y así el usuario pueda estar prevenido o preparado.
La implementación de una estación meteorológica se implementará con equipos adecuados.













1.1.	OBJETIVOS.
1.1.1.	Objetivo general.
Diseñar una aplicación móvil y web de estación meteorológica con el fin de obtener una completa medición de las principales variables ambientales (temperatura, humedad y Luminosidad), aplicando el uso de la plataforma de Arduino.
1.1.2.	Objetivos específicos.
	Construir una estación meteorológica utilizando una plataforma de hardware libre con lenguaje de programación de libre distribución que permita recoger las señales de los sensores.

	Guardar un registro de las medidas por los sensores en una base de datos, para análisis posteriores.

	Implementar una aplicación móvil y web que facilite el acceso a los datos de la estación meteorológica.
1.2.	Descripción del Proyecto.
La Estación Meteorológica cuenta con una serie de sensores que miden las distintas variables meteorológicas y los instrumentos que se usarán medirán las siguientes variables:
	Temperatura.

	Humedad relativa.

	Luminosidad.
El Arduino Uno servirá como el controlador que hará las lecturas de todos los sensores y se enviarán estos datos vía Ethernet shield al servidor Hostinger.
Estos datos son almacenados en una base de datos MySql y mostrados en una página web. Desde cualquier dispositivo (PC, Tablet, celulares) se podrá acceder a la interfaz web de la estación.
Las lecturas de los sensores meteorológicos son mostradas en la página web o en la aplicación móvil en donde tendrá también la opción de mostrar gráficos  por día, mes, año. Estos datos pueden ser descargados en formato pdf.
Lo que se busca en este proyecto es realizar una estación meteorológica con equipos Open Source como son el Arduino, y que su implementación no sea elevado en comparación con otros equipos.
1.2.1.	Alcance
El sistema interactúa con la base de datos guardando los registros de todos los sensores cada 1 minuto. 
De esa manera los datos obtenidos se visualizan para dar a conocer al usuario el clima actual.
1.2.2.	Limitaciones
El medio de comunicación para transmitir los datos para su almacenamiento desde Arduino al servidor es mediante Ethernet shield y cable de red (UTP).
1.3.	MARCO TEÓRICO
Para poder estudiar los eventos climáticos se debe conocer una serie de conceptos indispensables para comprender las afectaciones climáticas así como las definiciones relacionadas para dichos eventos, como también la temática que abarca la necesidad de implementar plataformas abiertas, de lo cual se desprenden los términos específicos para cada tecnología, la descripción de los principales sistemas disponibles en el mercado, los sensores, las herramientas y la comunicación implementada para permitir el manejo de los datos y variables ambientales.
1.3.1.	Estación meteorológica.
Una estación meteorológica es un equipo dedicado a medir y registrar regularmente diversas variables meteorológicas. Las bases de datos generados por estos equipos se utilizan para hacer estudios climáticos, así como para la elaboración de predicciones meteorológicas a partir de modelos numéricos.
En todos los observatorios astronómicos se requieren de estaciones meteorológicas funcionando de la manera más automática y continua posible. Aparte de los parámetros meteorológicos es de particular importancia la determinación de la diferencia de temperatura entre el espejo primario y el ambiente, así como entre el exterior e interior del edificio los cuales afectan de manera directa la eficiencia de los mismos.
1.3.2.	Arduino
Arduino es una plataforma embebida de hardware abierto, creada bajo la licencia Creative Commons (CC), por lo cual permite que tanto su diseño como su distribución sean libres. Es decir, puede utilizarse para desarrollar cualquier tipo de proyecto sin tener que adquirir ningún tipo de licencia, por lo cual hace que su coste sea muy inferior a la de otras placas que existen en el mercado, permitiendo también que otras empresas desarrollan sistemas que aumentan sus funcionalidades denominados shields, módulos de propósitos específicos, que se acoplan al sistema central Arduino. Todo esto respaldado por una gran comunidad mundial de usuarios que permiten establecer a Arduino como un estándar en los desarrollos embebidos de los principales centros de investigación, convirtiéndola en la opción más popular para desarrollo de diseños sobre computación.
1.3.3.	Arduino UNO
Dentro de la gama de placas de Arduino, la versión UNO es la placa más vendida, debido a su facilidad de integrar todo lo necesario para cualquier proyecto genérico. Se destaca por contar con un microcontrolador; 14 pines que pueden ser configurados como entradas o salidas de tipo digital, y además 6 pines que cumplen la función de entradas análogas. También se destaca por incluir una función de autoreset y una protección extra contra sobrecargas. 
Su nombre hace referencia a la coincidencia de haber sido lanzada simultáneamente con la versión 1.0 del IDE de programación.
(ver imagen)
https://github.com/Rosjipa/weatherApp/blob/master/imagen%201.png 
