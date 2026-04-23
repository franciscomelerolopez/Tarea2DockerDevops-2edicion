### Tarea 1 Creando imágenes

- Tal y como se observa en la captura adjunta con el comando docker commit podemos crear una imagen a partir de un contenedor
![Captura1](capturas/Captura1.JPG)
![Captura2](capturas/Captura2.JPG)
![Captura3](capturas/Captura3.JPG)


## Tarea 2 Dockerfile
Tal y como se observa en la captura adjunta con el comando docker history.
![Captura4](capturas/Captura4.JPG)

## Tarea 2 LImpieza imágenes

![Captura5](capturas/Captura5.JPG)
![Captura6](capturas/Captura6.JPG)
Las imagenes anteriores quedan en el sistema como imágenes huérfanas sin nombre (desreferenciada), ya que reutilizado el mismo tag. Para borrarlas puedo usar docker image prune

## Tarea 3 Volumen persistentes-Base de datos

He realizado docker con mysql, ya que postgres me dio problema al arrancar, y no tenía tiempo para la práctica
![Captura7](capturas/Captura7.JPG)
![Captura8](capturas/Captura8.JPG)

## Tarea 4 Bind mount
![Captura9](capturas/Captura9.JPG)

## Tarea 5 Auditando imágenes (opcional)
![Captura10](capturas/Captura10.JPG)

## Tarea 6 Creando redes privadas
![Captura11](capturas/Captura11.JPG)
![Captura12](capturas/Captura12.JPG)
![Captura13](capturas/Captura13.JPG)
![Captura14](capturas/Captura14.JPG)
He arrancado uno en modo demonio, he creado otro contenedor (origen) y le he instalado la herramienta ping y hace ping. Además, demuestros las IP asignada a la red y los equipos.

## Tarea 7 Red one

Para cuando necesitamos un contenedor sin IP, para ejecutar scripts de procesamiento de datos sensibles, aislamiento total, generar llaves, etc.
![Captura15](capturas/Captura15.JPG)

## Tarea 8 Multi-network (opcional)

![Captura16](capturas/Captura16.JPG)
![Captura17](capturas/Captura17.JPG)

## Tarea 9 DockerCompose con bonux
![Captura18](capturas/Captura18.JPG)


## Tarea 10 DockerCompose profiles (opcional)
![Captura19](capturas/Captura19.JPG)

