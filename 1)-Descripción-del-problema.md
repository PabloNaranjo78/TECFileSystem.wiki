Tec File System es un programa que pretende realizar la implementación de una base de datos NOSQL en un sistema de archivos distribuido, esto mediante un sistema de archivos basados en registros, este sistema se construye por medio de una arquitectura llamada "Share Disk Architecture", la cual está compuesta de:

* Los Disk Nodes que se encargan de almacenar los datos del cliente, en cada uno se instalará una aplicación llamada TECFS-Disk, el cual se asegura de que todos los Lisk Nodes tengan un mismo tamaño fijo, los bloques del Disk Node almacenan la información de los libros (archivos txt) y la metadata (para realizar búsquedas sobre una colección de libros).

* El Controller Node que se encarga de gestionar el almacenamiento y la lectura de los libros almacenados en el raid.

El funcionamiento de estos se visualiza mediante una aplicación llamada ceRobot que proporciona los libros que se encuentren almacenados en la carpeta especificada y los inserta en el raid, además de otra aplicación llamada ceSearch, la cual recibe una palabra y devuelve los libros que coincidan con la palabra especificada.