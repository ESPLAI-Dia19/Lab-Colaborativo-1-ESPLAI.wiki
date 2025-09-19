 # **Entrega del laboratorio**
## 1. Preparación del repositorio (A)
En Add People, buscamos a nuestros colaboradores y les mandamos petición
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso1.1.png)

Nos vamos al apartado de "Branches", nos vamos a "add rule" y asignamos "main" como target de la regla. 
Nos interesa "Requiere a pull requiest before merging" y asignamos que requiere una aprovación. Y activamos las 2 opciones que aparecen en la imagen:
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso1.2.png)
 
## 2. Creación de Issues iniciales (A)
Dentro del apartado de "Issues" podemos crear uno nuevo, y si nos fijamos a la derecha, podemos asignarle sus respectivos Tags, asignarsela a una persona etc.:
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso2.1.png)
 
## 3. Desarrollo inicial (B, C, D)
Siempre que se haga un push, podemos ver en GitHub como nos aparece en la página principal "Compare pull request". En el caso de que no aparezca, se puede hacer de forma manual accediendo al apartado de "Pull Request" y eligiendo que "branches" queremos comparar
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso3.1.png)

## 4. Revisión de PRs y rechazo simulado
Aqui podemos ver como se ha rechazado una pull request desde el apartado "Files Changed"
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso4.1.png)

Una vista general de los 3 PRs y sus respectivos estados
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso4.2.png)

Aqui vemos como se ha aceptado la pull request después de haber hecho los cambios y vuelto a solicitar revisión:
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso4.3.png)
 
## 5 nuevas Issues
Una vista general de los 3 issues con sus tipos y milestones
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso5.1.png)
 
## 6. Conflicto intencionado
Después de seguir los pasos de intentar mergear 2 ramas que han cambiado la misma línea, la primera rama si se mergea con éxito, pero cuando viene la segunda, salta el conflicto:
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso6.1.png)

Desde el propio GitHub hay un editor Web que nos permite solucionar el conflicto, accediendo al archivo y decidiendo con que lineas quedarnos o si queremos cambiarlo todo. Una vez hecho, se vuelve pedir revisión y nos deja mergear:
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso6.2.png)
 
## 7. Revisiones cruzadas
Aqui podemos ver donde se aprueban los pull request:
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso7.1.png)

Nos aparecen los comentarios y acciones que han habido durante el proceso de "revisión" hasta poder mergear una vez aprovado:
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso7.2.png)
 
## 8. Tag y Release
En la propia página principal, a la derecha tenemos un apartado de "Releases", donde podemos crear una nueva con el "tag" que habiamos aplicado al último commit que hicimos. Podemos preparar un mk que explique los combios que trae esta versión:
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso8.1.png)

Además, desde el apartado de Issues, podemos acceder a "milestones" y agregar una nueva y asignarle Issues para llevar un mejor control de las mejoras que van a realizarse durante esta nueva versión:
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso8.2.png)

## 9. (Opcional) Contribución externa
Forkeamos nuestro repositorio en uno nuevo, clonando el proyecto. Creamos un archivo de [agradecimientos.txt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/agradecimientos.txt), y desde la pagina principal, pinchamos en "Contribute" para solicitar una nueva pull request al repositorio original. Esto abre una pull request que podemos aceptar y mergear.
En rojo aparece subrallado de donde viene esta pull request, que podemos comprobar que viene de otro repositorio:
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso9.1.png)

## 10. Avanzado PRO – GitHub Actions
Entrando a Actions, creamos una vacia, y utilizando YAML, agregamos un [Script](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/tree/main/.github/workflows) que nos permite hacer esta función. Una vez mergeado al proyecto, podemos comporbar como el sistema funciona, comprobando que los archivos no están vacios:
![alt](https://github.com/ESPLAI-Dia19/Lab-Colaborativo-1-ESPLAI/blob/main/img/paso10.1.png)
 



 


