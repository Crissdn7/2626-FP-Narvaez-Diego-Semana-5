## Gestión de Restaurante - Programación Orientada a Objetos
**Estudiante:** Diego Cristofer Narváez Alvarado

## Descripción del proyecto
Este sistema ha sido desarrollado como parte de la asignatura de Programación Orientada a Objetos. El objetivo principal es la implementación de un sistema básico de gestión para un restaurante, permitiendo registrar productos (como platos o bebidas) y clientes de forma organizada. El software demuestra la capacidad de estructurar datos y lógica mediante clases, atributos y métodos, asegurando una correcta gestión de la información.

## Estructura del proyecto
El proyecto está organizado siguiendo una estructura modular para facilitar el mantenimiento y la escalabilidad:
![img.png](img.png)

## Tipos de Datos Utilizados
Para asegurar la integridad de la información, se han aplicado los tipos de datos básicos de Python en los atributos de las clases:

**str:** Utilizado para nombres y textos descriptivos.

**int:** Utilizado para identificadores numéricos (ej. IDs de cliente).

**float:** Utilizado para valores monetarios (precios de productos).

**bool:** Utilizado para estados lógicos (ej. disponibilidad de un producto).

Se implementaron listas como tipo de dato compuesto para almacenar y gestionar múltiples instancias de Producto y Cliente.

## Reflexión sobre el proyecto
El desarrollo de este sistema me ha permitido entender la importancia de aplicar buenas prácticas en la estructura de un software. Un aspecto fundamental ha sido el uso del método constructor __init__, el cual es esencial en la programación orientada a objetos.

El método __init__ actúa como el punto de partida para cada objeto; es el responsable de asignar los valores iniciales a los atributos y asegurar que cada instancia (ya sea un producto o un cliente) nazca con la información correcta y los tipos de datos definidos. Al usar __init__ junto con el tipado de datos (como str, int, float, bool), logré garantizar que el estado interno de mis clases sea consistente desde el momento en que se crean los objetos en main.py.

Además, el uso de identificadores descriptivos (como agregar_producto o registrar_cliente) facilita enormemente la legibilidad del código. La estructura modular, combinada con la inicialización correcta mediante __init__, es la clave para separar la responsabilidad de los datos (modelos) de la lógica de procesamiento (servicios), cumpliendo así con los principios fundamentales de un diseño de software escalable y profesional.