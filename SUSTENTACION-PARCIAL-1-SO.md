##  Crear evento  :

Para establecer un elemento de la lista será utilizado el tipo struct. El elemento de la lista tendrá un campo dato y un puntero
tiene que ser del mismo tipo que el elemento. De lo contrario, no podrá apuntar hacia el elemento

![image](https://user-images.githubusercontent.com/28514800/158107297-e4052856-f40a-4ce0-b0d5-10d22105d7b4.png)

## Crear una lista de eventos :

![image](https://user-images.githubusercontent.com/28514800/158108910-202a54e2-8bc4-4f4f-b7f4-5e926fdb0209.png)

## >Listar Eventos :

Verificamos el contenido

Si no hay == "Vacia"

Si hay == eventoNombre

      a= a=>next

![image](https://user-images.githubusercontent.com/28514800/158114588-d05cba4b-a744-4560-a603-a859d339c5fc.png)

## Añadir Nodo :

Creamos el nodo y verificamos que no haya ningun nodo con el mismo  nombre

Verificamos si la bandera esta vacia y si la lista si est vacia procedemos a añadir el nuevo nodo y colocamos los punteros de la lista apuntandole,
despues cambiamos la bandera de isEmpty a 1 paar indicar que no esta vacia

Si no esta vacia agregamos el nuevo nodo al final de la lista

![image](https://user-images.githubusercontent.com/28514800/158116588-93fd4eb4-76a0-424c-a2b9-5aaf66c703c2.png)


## Buscar Elemento :

Con esta funcion buscamos un elemento en la lista enlazada, y devolvemos el nombre al encontrarlo

Creamos un auxiliar que recorrera la lista mediante un while y y con un condicional que verifica el nombre de cada nodo y lo compara con el nombre del auxiliar, al encontrarlo retornara el nodo encontrado

## Eliminar Evento:

uso de un puntero temporal para almacenar la dirección de los elementos a borrar, el elemento a eliminar se encuentra después del elemento actual, apuntar el puntero siguiente del elemento actual en dirección del puntero siguiente del elemento a eliminar, liberar la memoria ocupada por el elemento borrado, actualizar el tamaño de la lista

## Vaciar Lista:

Para Vaciar la lista simplemente tenemos que utilizar el comando "free(this)" 