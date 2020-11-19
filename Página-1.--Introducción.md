# Bienvenido a la Wiki del proyecto de Sensor IoT para VIPV!

## Introducción

El contenido de las siguientes páginas pretende ayudar al usuario del dispositivo desarrollado a comprender, modificar y mejorar el funcionamiento del  sensor IoT desarrollado para la medida del recurso solar. El proyecto de software se encuentra desarrollado para la plataforma de STMCUBE-IDE, siendo también importable a otros entornos. El código implementado se basa en el uso de una serie de librerías, algunas por cuenta del autor, y dos grupos de ellas proporcionadas por STMicroelectronics. Estos conjuntos de librerías o paquetes de expansión software son:

**X-CUBE-CLD-GEN**. Este paquete de librerías contiene toda clase de ficheros y directorios para implementar aplicaciones de IoT sobre algunas de las placas de desarrollo de . Además, ofrece la posibilidad de proyectos preconfigurados de conexión con plataformas IoT como son AWS, Groove disponible en el siguiente [enlace](https://www.st.com/en/embedded-software/x-cube-cld-gen.html)

**X-CUBE-MEMS1**. ST ofrece una serie de librerías precompiladas (librerías estáticas .a) para diferentes aplicaciones de sus MEMS (Microelectromechanic Systems). Estas, permiten extraer datos de movimiento, orientación, velocidad, inclinación, reconocimiento de gestos... a partir de la fusión y filtrado de los datos en bruto de algunos componentes, como son el giroscopio y acelerómetro LSM6DSL, y el magnetómetro digital LIS3MDL. Gracias al uso de estas librerías que hacen uso del filtro de Kalman y de la fusión de datos de los sensores, a partir de algebra trigonométrica (mejor no entrar en ella), se extraen los datos de inclinaciones sobre los ejes X e Y respecto al plano horizontal, y la orientación magnética del sensor respecto al norte. Las librarías se pueden importar desde la interfaz de CUBE-MX aunque también estan disponibles en este [enlace](https://www.st.com/en/embedded-software/x-cube-mems1.html)


acerar al lector interesado o al usuario del dispositivo a Próximamente, se completará el contenido de estas páginas para ayudar a futuros investigadores del proyecto a .

Hasta entonces, un poco de paciencia, lo bueno se hace esperar!

Un saludo!
