## Diagrama de Despliegue

La infraestructura va a estar desplegada en la nube distribuida en 2 equipos EC2 ubuntu 18, una RDS con Postgress y una cola SQS. 
Estas máquinas estaran en la region de Norte de Virginia y no contaran con alta disponibilidad ya que solo sera desplegado en la zona de disponibilidad 1.

En uno de los EC2, se instalará la página web que permita crear solicitudes y consultar resultados mientras en el el otro equipo estaran los workers y las APIs.

Las APIs generan sus propios informes, videos e imagenes, los cuales quedan almacenados en el FileSystem y el worker se encarga de registrar la ubicación de los mismos en la RDS para al final ser consumidos por el módulo de consultar resultados.

[![https://github.com/jmartipu/FocusGroup/wiki/Diagrama_de_DespliegueAplicacion.png](https://github.com/jmartipu/FocusGroup/wiki/Diagrama_de_DespliegueAplicacion.png)
](https://github.com/jmartipu/FocusGroup/wiki/Diagrama_de_DespliegueAplicacion.png)