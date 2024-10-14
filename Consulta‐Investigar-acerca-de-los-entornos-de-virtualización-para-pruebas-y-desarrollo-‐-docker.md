# Entornos de Virtualización para pruebas y desarrollo-Docker

-Cuando hablamos de un entorno de virtualización nos referimos a desarrollar un entorno informático virtual que simula el hardware de un ordenador real, lo que nos permite ejecutar ya sea aplicaciones o sistemas operativos, de manera aislada, en un solo hardware físico.

Esta particularidad nos permite en primer lugar realizar pruebas con diferentes sistemas operativos sin afectar al sistema operativo principal, esto se lo hace comúnmente, además de que si se llega a realizar estos procesos en equipo, estos entornos informáticos virtuales son fáciles de clonar y así poder compartirlo con los demás miembros para que se trabaje con la misma configuración. 
Actualmente se usan plataformas que ayudan a estos entornos para hacerlos mas productivos a través del uso de contenedores, tal cual es el caso de : _LinuxContainers(LXC), Podman, Docker, entre otros._

## _¿Qué es Docker?_

-Docker es un software de código abierto el cual nos permite desplegar, crear, actualizar y gestionar aplicaciones dentro de contenedores virtuales, estos contenedores son componentes estabilizados y que se pueden ejecutar, básicamente combinan el código fuente de la aplicación con el sistema operativo principal.

Docker llega a ser una herramienta de gran apoyo dentro de los entornos de virtualización, puesto que como lo mencionamos, sus contenedores trabajan con el sistema operativo principal, por lo que, no será necesario recrear un sistema operativo para desarrollar o poner a prueba aplicaciones, sino que se podrá realizar directamente, esto mejora en gran medida los entornos de virtualización, por que al no crear un sistema operativo se reduce el uso de la utilización de la RAM y otros componentes.
Algunos de los usos de Docker son la seguridad en Docker, y los conocidos Dockerfiles.

## _Bibliografía:_ 

-García de Zuñiga Fernan, 17-04-2024, Entornos de desarrollo basados en virtualización: Problemas, soluciones y ventajas, ARSYS, [Entornos de desarrollo basados en virtualización | Blog de Arsys](https://www.arsys.es/blog/entornos-desarrollo-virtualizacion#:~:text=B%C3%A1sicamente%2C%20consiste%20en%20la%20instalaci%C3%B3n,directamente%20en%20la%20m%C3%A1quina%20host.), 11-10-2024.
 
-Arboleda Lizbeth, septiembre-2022, Aplicación del sistema de contenedores Docker, como alternativa a sistemas de virtualización para mejorar el testeo de aplicaciones en un entorno de desarrollo C#, Universidad Técinca de Ambato, https://repositorio.uta.edu.ec/jspui/handle/123456789/36645, 11-10-2024. 

-Blanch Alberto, 05-06-2024, ¿Qué es Docker y qué ventajas tiene trabajar con sus contenedores?, ARSYS,  [Qué es Docker: ventajas trabajar con sus contenedores | Blog de Arsys](https://www.arsys.es/blog/docker-ventajas-contenedores#:~:text=La%20ventaja%20de%20Docker%20resulta,configuraci%C3%B3n%20sobre%20la%20que%20se), 11-10-2024.
