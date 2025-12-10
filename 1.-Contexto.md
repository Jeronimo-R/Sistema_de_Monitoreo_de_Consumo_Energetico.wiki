# Problemática

En la actualidad, los hogares enfrentan un aumento constante en el consumo energético debido al uso creciente de electrodomésticos y dispositivos electrónicos, pero la mayoría de las personas no conoce con precisión cuánto consumen ni cómo sus hábitos impactan la factura mensual, el sistema eléctrico y el medio ambiente. 

Esta falta de información provoca decisiones poco eficientes, sobrecarga la red (lo que puede causar fallas, fluctuaciones de voltaje y necesidad de activar plantas térmicas contaminantes) y dificulta identificar usos inusuales o fallas en los aparatos del hogar. Por ello, se vuelve necesario disponer de herramientas accesibles que permitan medir, visualizar y analizar el consumo en tiempo real, con el fin de fomentar la conciencia energética, reducir costos, mejorar la eficiencia y contribuir al bienestar social y ambiental.

# Objetivos

## Objetivo general

Desarrollar un sistema domótico de monitoreo energético en tiempo real para la medición, recolección, análisis y visualización de datos, con el fin de promover el ahorro y el uso responsable de la energía.

## Objetivos específicos

* Investigar los componentes adecuados para la realización del prototipo.
* Diseño del circuito y esquemas esenciales.
* Impresión y diseño de la PCB del circuito final.
* Integración de hardware, para obtener datos exactos y confiables.
* Validación, realizar pruebas y simulaciones para verificar el funcionamiento.

# Alcance del proyecto

Este proyecto, se centra principalmente en su uso cotidiano en los hogares, enfocándose en el monitoreo individual de cada dispositivo. 

# Cronograma

* Semana 1 (20 - 26 de octubre): Preparación.

Investigaremos, analizaremos y compararemos aquellos componentes que necesitamos para la realización del proyecto. Esto incluye investigar cómo estarán armados nuestros circuitos y toda la parte del hardware. Luego con estos conocimientos previos procederemos a indagar en diferentes sitios web de compra como lo puede ser Mercado libre, Amazon o Aliexpress  para comparar los diferentes precios del mercado y buscar la mejor economía y calidad para el proyecto. Además evaluaremos cuáles componentes demoran más en llegar y si vamos a comprar algunos de forma física.

* Semana 2 (27 octubre - 2 de noviembre): Proceso y ensamblaje.

Junto con las investigaciones y conocimientos de cómo vamos a hacer y armar nuestro proyecto de manera específica, procederemos a hacer el ensamblaje del hardware y la programación del microcontrolador ESP-32 y en general el desarrollo de nuestro circuito.
 
* Semana 3 (3 - 9 de noviembre): Proyección de errores y funcionamiento del hardware.

Continuaremos trabajando en el ensamblaje y correcto desarrollo del hardware. Miraremos si está funcionando todo de manera eficiente o si es necesario cambiar algunos componentes o mejorar el circuito. 

* Semana 4 (10-16 de noviembre): Programación del software.

Iniciaremos a programar en una aplicación web para que el ESP-32 pueda enviar la información analógica del consumo energético (Corriente y tensión) de los dispositivos  a información digital en la aplicación que transformará los datos de potencia hora a un valor económico en Colombia por medio de una base de datos. Además del análisis de las horas pico, las horas valle, diferentes notificaciones, gráficas y la integración de la inteligencia artificial que sea capaz de predecir futuros consumos, daños, y hábitos de consumo en el hogar.

* Semana 5 (17-23 de noviembre): Diseño PCB y mejoras del software.

Se realizara el diseño de la PCB en Kicad con todas las conexiones necesarias y de forma optima, para posteriormente imprimirla. Por otra parte se seguirá programando la aplicación, viendo si hay inconvenientes, errores y opciones de mejora. 

* Semana 6 (24-30 de noviembre): Ensamble final y soldadura.

Con la PCB ya lista, se procederá a soldar los componentes e implementar en el case para tener la parte de hardware totalmente finalizada.

* Semana 7 (1-7 de diciembre): Pruebas e integración.

Con el hardware y el software listo haremos la unión o el ensamblaje de las dos partes y realizaremos las  pruebas finales del hardware y  el software, conectando diferentes dispositivos y evaluando sus datos, comportamiento, y consumo energético. Haremos las correcciones y mejoras finales antes de la presentación.