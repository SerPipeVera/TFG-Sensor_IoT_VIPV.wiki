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

` channels/xxxxxxx/publish/yyyyyyyyyyyyyyy`      -> Donde xxxxxxx es el nº de ID del canal, e yyyyyyyyyyyyyyy es su clave API de escritura del canal, accesible solo por el propietario de la cuenta de ThingSpeak.  */

`#define CANAL1_THINSPEAK_WR_APIKEY "channels/1035442/publish/8NDUTS0CEEN302UK"`   //Cadena del canal 1, a modificar para exportar el proyecto a otra cuenta de ThingSpeak

`#define CANAL2_THINSPEAK_WR_APIKEY "channels/1080517/publish/62D7OVDI6RMUXRRA"` //Idem para el otro canal

***

## Fichero "AppIoT_TFG_VIPV.h"

Fichero de cabecera de la aplicación principal del código. Contiene algunas macros a modificar por el usuario y algunas directivas de compilación parcial. Gracias a estas, se puede conseguir que el compilador genere un código y otro con diferentes funcionalidades del sensor. A continuación, se detallan las de interés, entre las líneas 25 y 60 del fichero:

### Directivas de Compilación
Comentando y descomentando los siguientes defines, se consigue que el proyecto incluya o no algunas de sus funcionalidades. Se recomienda comenzar con las directivas ENABLE_SLEEP, ENABLE_LOWPWR, ENABLE_PULSADOR comentadas para inhabilitarlas, y despues ir descomentándolas y depurándolas sobre la placa para ver su funcionalidad.

`//#define ENABLE_SLEEP`  /* Habilita que el sensor entre en modo ShutDown para ahorrar enegía durante la noche*/

`#define ENABLE_IMPRIMIR_MUESTRAS`  /*Habilita que el sensor transmita mensajes de depuración mediante un puerto COM del ordenador. Para visualizarlo, se recomienda emplear algún emulador como [TeraTerm](https://download.cnet.com/Tera-Term/3000-2094_4-75766675.html) o el monitor serie de Arduino, aunque recomiendo más TeraTerm. Los parámetros de la comunicación USART son: baudrate=115200, 8 bits de longitud, sin paridad y 1 bit de parada. */

`//#define ENABLE_LOWPWR`   /*Habilita que el MCU entre en modo de bajo consumo durante iteraciones ociosas al bucle principal, rebajando su frecuencia de reloj de 4 MHz a 400kHz. Con esto, se consigue una reducción del consumo medio de alrededor del 12%, aunque se ha apreciado en depuración que puede interferir con algunas funciones de muestreo al existir varios procesos secundarios en ejecución, como DMAs, UART, ADC, ejecución del algoritmo de los MEMS, comunicación SPI con el módulo Wi-Fi, etc. Las funciones de bajo consumo se encuentran en el fichero desarrollado _Low_Power.h_*/

`//#define ENABLE_PULSADOR` /*Habilita que el pulsador de usuario de la placa (botón azul) sea empleado para interrumpir la publicación de mensajes recabados, como mecanismo de depuración e interacción con el usuario. */

`#define PUBLI_DATOS_THINGSPEAK`   /*Habilita que el código publique de forma automática las medidas tomadas. Puede emplearse para depurar otras funcionalidades del software sin tener que consumir recursos de la nube o tener el hotspot activado */


### MACROS de Parámetros Importantes
Estos son algunos de los parámetros más importantes a modificar por el usuario de la aplicación, como periodos de los hilos de ejecución:

`#define PERIODO_PUBLI_DATOS         60 `	//**Periodo de publicación de datos a la nube**, en segundos, ha de ser entero

`#define PERIODO_LECTURA_DATOS         1`	//**Periodo de muestreo de los datos**, en segundos, ha de ser entero

`#define PERIODO_RECUPERA_DATOS         20 `	//****Periodo de recuperación de los datos sin publicar**, en segundos, ha de ser entero. 
El [periodo mínimo de ThingSpeak]( https://thingspeak.com/pages/license_faq) para recuperar los datos es de 15 seg  */
										  

`#define T_MEDICION         3 `    //**Tiempo** en ms durante el cual el ADC permanece **midiendo la corriente de cada módulo FV**, para después extraer su media.

`#define T_ESPERA          5`	   //**Tiempo de espera en ms entre permutaciones de los BJT** para tomar las medidas, por si acaso, grande, no hay prisa

`#define NMAX_MODULOS         5`	   // Nº de módulos fotovoltaicos del sensor, NO MODIFICAR!

`#define FACTOR_OPAMP         4.0f `    //Ganancia del amplificador operacional para mejorar rango dinámico del Sensor Hall, definido en el CUBE-MX

`#define SENS_HALL         0.7984f`     //***Sensibilidad corriente tensión del sensor Hall**, obtenido en el ensyo de caraterización de este*/

`#define VREF_ADC 	    3300.0f `   //Tensión de referencia del ADC en mV, se ha intentado modificar por software para aumentar la precisión del ADC, pero sin éxito, no modificar.

`#define NIVELES_ADC     4095.0f` 	//Nº de niveles de los 12b del ADC, configurado desde el CUBE-MX

`#define NMAX_VUELTAS_OCIO  	3`		//Nº máximo de vueltas al bucle de publicación en estado ocioso para meterse al modo de bajo consumo

***

## Fichero "mi_MEMS.h"
Las macros que pueden ser modificadas por el usuario en este fichero se encuentran entre las líneas 30 Y 65. Las frecuencias tomadas para la aplicación se han tomado de [este documento de ST](https://www.st.com/resource/en/user_manual/dm00394369-getting-started-with-motionfx-sensor-fusion-library-in-xcubemems1-expansion-for-stm32cube-stmicroelectronics.pdf). Este documento contiene una explicación mucho más detellada del funcionamiento de las librerías **MotionFX**, como parte del paquete de expansión de X-CUBE-MEMS1. Como empleamos 3 sensores de 3 ejes, el modo de operación del algoritmo es de 9 ejes.

`#define MAGNETOMETRO_CALIBRADO    1 `		//Macro para predefinir si el IMU magnetómetro se encuentra calibrado en Hard Iron a priori (0 ó 1)

> Valores del ensayo de calibración realizado para el magnetómetro. Fue un ensayo de calibración básico de Hard-Iron que podría mejorarse o recalibrarse según el entorno, incluso ver si la transmisión de datos del transceptor le influye al Soft-Iron del magnetómetro. La calibración se lleva a cabo por la función **__Magneto_Sensor_Handler()__**.

`#define MAG_HIOFFSET_X 	-187 `	//Valor de calibración del offset en X del Hard-Iron del magnetómetro, a modificar en futuras calibraciones

`#define MAG_HIOFFSET_Y 	233`	//Valor de calibración del offset en Y del Hard-Iron del magnetómetro, a modificar en futuras calibraciones

`#define MAG_HIOFFSET_Z		91`	//Valor de calibración del offset en Z del Hard-Iron del magnetómetro, a modificar en futuras calibraciones

`#define ALGORITHM_FREQ  50.0f` /* Frecuencia de ejecución del algoritmo en Hz, necesita ser modificada desde el CUBE-MX TIM6. Se ha tomado este valor en base a las recomendaciones del documento anterior de ST*/

`#define ALGO_PERIOD  ((int)(1000.0f / ALGORITHM_FREQ)) `  /* Periodo del algoritmo a partir de la frecuencia anterior [ms] */

`#define MOTION_FX_ENGINE_DELTATIME`  ((float)(1.0f / ALGORITHM_FREQ)) //Periodo de computación del filtro de Kalman en [s], a partir de macro anterior

`#define FREC_CALIB_MAGNETO  40`  //Frecuencia de actualización del código de calibración del magnetómetro [Hz], solo empleado para la calibración del magnetómetro

### Parámetros de calibración del Algoritmo de Fusión
Se recomienda al usuario que vaya a desarrollar el ajuste de estos parámetros que consulte el [documento de ST que explica detalladamente ](https://www.st.com/resource/en/user_manual/dm00394369-getting-started-with-motionfx-sensor-fusion-library-in-xcubemems1-expansion-for-stm32cube-stmicroelectronics.pdf) su funcionalidad. Sus valores ponderarán más desempeño de algunos sensores frente a otros en ciertas circunstancias de movimiento, a la hora de fusionar sus datos en bruto para extraer información. Por así decirse, son análogos a los parámetros de un PID, debe de estudiarse bien los fenómenos que puedan interferir con los diferentes sensores y realizarse ensayos experimentales para dar con una combinación que ofrezca unos buenos resultados. Los valores establecidos para la aplicación se basaron en un par de pruebas hasta que se obtuvieron resultados aceptables, sin llegar a invertir mucho tiempo en esto. 

`#define ATIME_REF   (0.9f)`	//Para ponderar el acelerómetro en bajas aceleraciones externas

`#define MTIME_REF   (0.667f) `  //Para ponderar el magnetómetro en estado dinámico

`#define FRTIME_REF  (1.5f)`    //Para ponderar el acelerómetro en estado dinámico

> Descripción dada por los documentos de ST:

> * Float ATime: 0.5 to 10; if it is low, accelerometer is trusted more in the update phase (see below) in static condition (no motion); it is convenient to set it to a high value if accelerometer is considered unreliable because there are large offset and gain errors.
> * Float MTime: 0.5 to 10; if it is low, magnetometer is trusted more in the update phase (see below) in dynamic condition; it is convenient to set it to a high value if magnetometer is unreliable because of magnetic anomalies or imperfect hard/soft iron compensation. In the static condition, the magnetometer is not trusted.
> * Float FrTime: 0.5 to 10; if it is low, accelerometer is trusted more in the update phase (see below) in dynamic condition (high-g motion); it is convenient to set it to high value to reduce the effect of high-g motion, or if the accelerometer is considered unreliable.
