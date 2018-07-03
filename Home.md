# Bienvenido a: Construir Actions para Google Assistant!
Actions on Google es una plataforma de desarrollador que le permite crear software para ampliar la funcionalidad del Asistente de Google, el asistente personal virtual de Google, en más de 500 millones de dispositivos, incluidos altavoces inteligentes, teléfonos, automóviles, televisores, auriculares y más.

Los usuarios recurren al Asistente de Google en una conversación para realizar tareas, como comprar alimentos o reservar un viaje (para obtener una lista completa de lo que es posible ahora, consulte el directorio de Acciones). Como desarrollador, puede usar Acciones en Google para crear y administrar fácilmente experiencias de conversación efectivas entre los usuarios y su propietario servicio de terceros.

Este codelab es parte de un tutorial de varios módulos. Cada módulo se puede tomar de forma independiente o en secuencia de aprendizaje con otros módulos. En cada módulo, le proporcionaremos instrucciones de principio a fin sobre cómo crear Actions desde los requisitos de software hasta cómo probar su código. También enseñaremos los conceptos necesarios y las mejores prácticas para implementar Actions que brinden a los usuarios experiencias conversacionales de alta calidad.

Este codelab cubre conceptos de nivel principiante para desarrollar con Actions on Google. No necesita tener ninguna experiencia previa con la plataforma para seguir este codelab.

## Que construirás:

En este codelab, creará un Action conversacional simple con estas características:

* Los usuarios pueden iniciar una conversación llamando explícitamente a su Action por su nombre, que luego responde con un mensaje de saludo.
* Una vez en la conversación, se les solicita a los usuarios que proporcionen su color favorito. Su Action analiza la entrada del usuario para extraer la información que necesita (es decir, el parámetro de color).
* Si se proporciona un color, su Action procesa el parámetro de color para generar automáticamente un "número de la suerte" para enviar de vuelta al usuario y la conversación finaliza.
* Si no se proporciona color, su Action envía al usuario indicaciones adicionales hasta que se extrae el parámetro.
* Los usuarios pueden abandonar la conversación explícitamente en cualquier momento.
