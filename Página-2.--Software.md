El proyecto software se encuentra estructurado de forma que sea comprensible para los usuarios mediante abundantes comentarios, mensajes de depuración por consola y el uso de macros. A continuación, se detallan algunas de estas para ayudar al usuario a realizar modificaciones sobre el software de la forma más rápida posible, en los ficheros de cabecera del directorio _Core/Inc_.

## Fichero "main.h"

Cabecera fundamental de todo el proyecto, contiene numerosas referencias a otros ficheros con includes, pero de interés real para el usuario, son las siguientes macros a partir de la línea 36:

Conexión con el broker MQTT: para la aplicación, se ha empleado el [broker proporcionado por ThingSpeak](https://www.mathworks.com/help/thingspeak/mqtt-basics.html). Se ha de completar la siguiente cadena para que las librerías MQTT se conecten al broker "HostName=xxxxxxxxxxxxxxxxxx;HostPort=xxxxxx;ConnSecurity=xxxx;MQClientId=xxxxxxxxxx;"

 Para la aplicación desarrollada, se ha completado con lo provisto por ThingSpeak: 
  - URL Broker = mqtt.thingspeak.com
  - Puerto de conexión = 1883
  - Nivel de seguridad en la conexión MQTT = 0
  - ID del dispositivo conectado =  Cliente_BLIOTA


`#define CREDENCIALES_SERV_IOT     "HostName=mqtt.thingspeak.com;HostPort=1883;ConnSecurity=0;MQClientId=Cliente_BLIOTA;"` //cadena del broker a conectar por el protocolo MQTT, a modificar por el usuario

`#define MI_SSID_WIFI  "WIFI_TFGSVM"`  //SSID del hotspot Wi-Fi al que se conecta la aplicación, a modificar por el usuario, con " " incluidas.

`#define MI_PSWRD_WIFI "Heliodorum98"` //contraseña del hotspot Wi-Fi al que se conecta la aplicación, idem 

`#define MI_SCRTYLVL  WIFI_ECN_WPA2_PSK`  //nivel de cifrado del hotspot Wi-Fi al que se conecta la aplicación, idem 


/* Cadenas de identificación de los canales 1 y 2 de publicación de datos en ThingSpeak. Deben seguir la siguiente forma:
 channels/xxxxxxx/publish/yyyyyyyyyyyyyyy      -> Donde xxxxxxx es el nº de ID del canal, e yyyyyyyyyyyyyyy es su clave API de lectura del canal, accesible solo por el propietario de la cuenta de ThingSpeak.  */

`#define CANAL1_THINSPEAK_WR_APIKEY "channels/1035442/publish/8NDUTS0CEEN302UK"`   //Cadena del canal 1, a modificar para exportar el proyecto a otra cuenta de ThingSpeak

`#define CANAL2_THINSPEAK_WR_APIKEY "channels/1080517/publish/62D7OVDI6RMUXRRA"` //Idem para el otro canal

## Fichero "main.h"
