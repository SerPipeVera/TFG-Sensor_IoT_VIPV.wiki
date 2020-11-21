
# Bienvenid@ a la Wiki del proyecto de Sensor IoT para VIPV!

El contenido de las siguientes páginas pretende ayudar al usuario del dispositivo desarrollado a comprender, modificar y mejorar el funcionamiento del sensor IoT para la medida del recurso solar sobre automóviles. El proyecto de software se encuentra desarrollado sobre la plataforma de STMCUBE-IDE, siendo también exportable a otros entornos. El código de la aplicación implementado hace uso del paquete de librerías XCLD-GEN sobre la placa de desarrollo B-L475E-IOT01A, ambas de ST. Se recomienda al lector interesado que consulte la memoria del Trabajo Final de Grado para obtener una información mucho más detallada de todo el proyecto, publicada en el siguiente enlace (enlace todavía no disponible)

## Introducción

El código implementado se basa en el uso de una serie de librerías, algunas por cuenta del autor, y dos grupos de ellas proporcionadas por STMicroelectronics. La red inalámbrica empleada es Wi-Fi a un hotspot determinado, haciendo uso del protocolo MQTT con conexión al broker online disponible por la plataforma IoT de [ThingSpeak](https://thingspeak.com/). Dicho punto de conexión, se encuentra configurado en el código para que sea buscado por el módulo Wi-Fi por sus parámetros:
* SSID: "WIFI_TFGSVM"
* Password: "Heliodorum98"
* Nivel de cifrado: WPA2

Estos conjuntos de librerías o paquetes de expansión software son:

**X-CUBE-CLD-GEN**. Este paquete de librerías contiene toda clase de ficheros y directorios para implementar aplicaciones de IoT sobre algunas de las placas de desarrollo de . Además, ofrece la posibilidad de proyectos preconfigurados de conexión con plataformas IoT como son AWS, Ubidots, Exosite y GroveStreams. Ofrece librerías para el uso de los protocolos REST y MQTT. El paquete de expansión se encuentra disponible en el siguiente [enlace](https://www.st.com/en/embedded-software/x-cube-cld-gen.html). El proyecto de ejemplo del que se partió como base de la comunicación inalámbrica y la publicación de datos se encuentra contenido en el siguiente directorio dentro de las librerías de X-CLD-GEN:
> _en.x-cube-cld-gen\STM32CubeExpansion_Cloud_CLD_GEN_V1.0.0\Projects\B-L475E-IOT01\Applications\Cloud\GenericMQTT\SW4STM32\B-L475E-IOT01_GenericMQTT_

**X-CUBE-MEMS1**. ST ofrece una serie de librerías precompiladas (librerías estáticas .a) para diferentes aplicaciones de sus MEMS. Estas, permiten extraer datos de movimiento, orientación, velocidad, inclinación, reconocimiento de gestos... a partir de la fusión y filtrado de los datos en bruto de algunos componentes, como son el giroscopio y acelerómetro LSM6DSL, y el magnetómetro digital LIS3MDL. Gracias al uso de estas librerías que hacen uso del filtro de Kalman y de la fusión de datos de los sensores, a partir de algebra trigonométrica (mejor no entrar en ella), se extraen los datos de inclinaciones sobre los ejes X e Y respecto al plano horizontal, y la orientación magnética del sensor respecto al norte. Las librerías se pueden importar desde la interfaz de CUBE-MX aunque también están disponibles en este [enlace](https://www.st.com/en/embedded-software/x-cube-mems1.html).

## Materiales
Para el desarrollo del dispositivo, se han empleado una serie de componentes que componen el sistema electrónico digital. El componente principal es la placa de desarrollo ([B-L475E-IOT01A](https://os.mbed.com/platforms/ST-Discovery-L475E-IOT01A/)), el cual contiene un microcontrolador de STM con toda una serie de periféricos. El resto de componentes empleados se encuentran detallados en la memoria del Trabajo Final de Grado, publicada en el siguiente enlace:  (enlace todavía no disponible)

Además de dicha memoria, todos los archivos del proyecto (proyectos de simulación, de fabricación de PCB, datos de ensayos realizados, códigos...) se encuentran anexados en el siguiente enlace: [Anexo Material Sensor IoT VIPV](https://1drv.ms/u/s!Ao970LXq6wi2oxadf0IO76O5TrwR?e=pMnSlM)

## Futuros trabajos
Aunque el proyecto se encuentre en un estado plenamente funcional y concluido de acuerdo con los objetivos que se marcaron, se pueden plantear alguna serie de mejoras sobre éste de cara a mejorar sus prestaciones aún más. Algunos de los posibles futuros trabajos que se plantean sobre el sensor (a parte de realizar la correspondiente campaña de medidas sobre vehículos en circulación) son:
* Cambiar la estrategia de conexión inalámbrica a otras redes como son BLE, LoRa o SigFox. Las redes WAN LoRa y SigFox se descartaron en su momento por no disponer del transceptor adecuado por la placa para LoRa (no incluía esta modulación al no ser el transceptor 
* Exportar el proyecto a otro servidor de IoT en la nube. A pesar de que ThingSpeak es gratuito, ofrece algunas limitaciones a estudiantes con su cuenta gratuita. Una posible solución, sería adquirir uno de sus [https://thingspeak.com/prices](licencias de uso), o bien usar otras plataformas más profesionales que ofrezcan mayores prestaciones como AWS, Microsoft Azure IoT Hub, Google Cloud, IBM IoT, CiscoIoT Cloud, Ubidots, Exosite, GroveStreams, y un largo etc.

## Contacto
Para cualquier consulta, duda o comentario sobre el proyecto, no dudes en ponerte en contacto conmigo, cualquier clase de feedback es bienvenido! 

Contacto:

Email-> serveramz@hotmail.com

LinkedIn-> [Sergio Vera Muñoz](https://www.linkedin.com/in/sergioveramunoz/)