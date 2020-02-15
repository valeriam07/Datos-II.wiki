## Manejo de Memoria

**Sistema Operativo:** Interfaz para construir software, administración de recursos de la maquina, interactua con las funciones del dispositivo, administración de la memoria, maneja los procesos.

_Multiprogramacion:_ Varios programas que corren a la vez. Cada programa se ejecuta en un espacio y tiempo determinado. El proceso da cambios para las funciones en ejecución.

La memoria RAM requiere administración para distribuir las acciones. Para esto se utiliza el administrador de memoria.

_Static relocation:_ El sistema operativo busca y modifica las referencias en la memoria dependiendo de la posición que haya adquirido. Se modifica cuando el espacio que ocupa un elemento en un programa se encuentra ocupado en la memoria, lo mueve al siguiente espacio disponible.

**Address spaces:** Sección de memoria únicamente asignada a un programa. Se guía por una base y un limite con una relocalizacion dinámica. Se implementa el swapping.

_Swapping:_ Cuando el limite de la memoria llega al máximo, al ingresar un nuevo elemento se intercambia por uno de los elementos que no están en uso para poder ejecutar el programa. 

**Memoria virtual:** Cada programa tiene su propio espacio, el cual se separa en paginas. Se cargan a la memoria física los elementos de la memoria virtual que se necesitan en el momento mediante swapping, esto para que el programa vaya fuido. La memoria virtual es mas grande que la memoria física, el MMU realiza este proceso. 

Memory layout: La estructura de la memoria de un programa, varia según el lenguaje y otras características. 











