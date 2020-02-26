## Manejo de Memoria

**Sistema Operativo:** Interfaz para construir software, administración de recursos de la maquina, interactua con las funciones del dispositivo, administración de la memoria, maneja los procesos.

_Multiprogramacion:_ Varios programas que corren a la vez. Cada programa se ejecuta en un espacio y tiempo determinado. El proceso da cambios para las funciones en ejecución.

La memoria RAM requiere administración para distribuir las acciones. Para esto se utiliza el administrador de memoria.

_Static relocation:_ El sistema operativo busca y modifica las referencias en la memoria dependiendo de la posición que haya adquirido. Se modifica cuando el espacio que ocupa un elemento en un programa se encuentra ocupado en la memoria, lo mueve al siguiente espacio disponible.

**Address spaces:** Sección de memoria únicamente asignada a un programa. Se guía por una base y un limite con una relocalizacion dinámica. Se implementa el swapping.

_Swapping:_ Cuando el limite de la memoria llega al máximo, al ingresar un nuevo elemento se intercambia por uno de los elementos que no están en uso para poder ejecutar el programa. 

**Memoria virtual:** Cada programa tiene su propio espacio, el cual se separa en paginas. Se cargan a la memoria física los elementos de la memoria virtual que se necesitan en el momento mediante swapping, esto para que el programa vaya fuido. La memoria virtual es mas grande que la memoria física, el MMU realiza este proceso. 

_Memory layout:_ La estructura de la memoria de un programa, varia según el lenguaje y otras características. 

**Stack:** Cuando se llama a una función se crea un nuevo frame, el conjunto de estos se llama _stack frame_ y es lo que compone el stack y se inserta en la pila. Cuando la ejecución de dicha función termina, se elimina el frame. Cada stack frame contiene las variables automáticas (variables locales), el numero de linea y la variable que ocupa los parámetros. El stack realiza el manejo de la memoria. En la pila solo se pueden guardar variables con tamaños conocidos. 

_[Se les llama variables automáticas porque son transparentes para el programador]_

**Heap:** Sección del proceso de un layout de la memoria. El programador interactua directamente con el heap mediante un API, dependiendo del lenguaje (malloc, calloc, realloc, free). Se utiliza para bloques grandes de memoria que requieran retenerse durante largos periodos.

Punteros: Con los punteros el programador puede manipular la memoria. Un puntero guarda una dirección de memoria, es una variable cuyo valor es una dirección, apunta a otra dirección. 

`|0x000A | counter | 5`    **int** counter = 5;

`|0x000E |ptrCounter | 0x000A`     **int*** ptrCounter = 8 counter;

_Bad value:_ valor default de un puntero, cuando no se inicializa.

_El operador *_ : identifica un puntero. 

`count << ptrCounter << endl;` = dirección en la memoria (0x000A)

`cout << *ptrCounter << endl;` = contenido al que apunta (5)

_Shallow copy:_ copia de la direccion de memoria, no da el valor.

`int value = 5;`

`int *pointer = &value;`

`pointer2 = pointer;`

_Deep copy:_ copia el valor al que apunta.

`pointer2 = malloc(sizeof(int));  //indica el tamaño de la nueva casilla`

`*pointer2 = *pointer;`

Una expresión como `int vec[5]` reserva un bloque contiguo de memoria (array)

**Referencia:** es similar a un puntero

`int temp = 25;`

`int& reference = temp; `   guarda el espacio de la memoria de temp

**Paso de parámetros:**

_Por valor:_ la función llamada recibe una copia independiente de la variable, la original no se ve afectada

_Por referencia:_ la función recibe una referencia o puntero del parámetro, se pueden observar los cambios hechos al completar la función. 










