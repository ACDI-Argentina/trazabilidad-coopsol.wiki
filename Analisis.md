## Introducción
Existe la necesidad por parte de Coopsol de registrar algunos datos y operaciones sobre una blockchain, debido a las caracteristicas intrinsecas este tipo de redes.
En el caso en cuestión se esta proponiendo el uso de [LACCHAIN](https://www.lacchain.net/), una red permisionada construida sobre [Hyperledge Besu](https://besu.hyperledger.org/en/stable/). Cómo caracteristica interesante de la misma esta su bajo costo por transacción, además de la participacion de otros actores de interés dentro del ecosistema desarrollando soluciones similares.

Luego de una charla inicial, se decidió comenzar con un registro en blockchain de productores y colmenas, y luego expandir a otras funcionalidades relacionadas con los movimientos de la miel desde el apiario hasta el producto envasado.

## Datos de interés a registrar de los productores: 
* Nombre y apellido / Razón social
* Cantidad de colmenas
* Apiarios. (gelocalización, # colmenas,..)
* Fecha de inicio de actividades.
* Documentos que respalden lo anterior y se crean convienentes de incluir (Imagenes, o pdfs).
  
Otros a considerar
* CUIT
* Localidad
* Codigo RENAPA


Actualmente se cuenta con un sistema de gestión de productores y movimientos desarrollado por la Universidad Nacional de Santiago del Estero
y hay que evaluar estrategias de integración con el mismo. El mismo se encuentra desarrollado en .NET, hay que investigar si existen librerías 
para la comunicación con blockchain en dicho lenguaje, o si es mejor desarrollar un middleware que exponga un API.

## Casos de uso
  * Registrar productor (Integrado al sistema mencionado anteriormente)
  * Actualización de datos del productor. Debería ser autómatico al igual que el punto anterior.
  * Consultar datos de productor desde una web pública

## Arquitectura orientativa.
* Smart Contract (Solidity)- Podriamos tener varios, uno para registro de productores, otro para registrar los movimientos de la miel, etc.
* Proyecto para visualizar datos públicos de productores. Aplicación web que consulta la blockchain utilizando web3.
* Integración del software actual con el smart contract. 

![arquitectura](trazabilidad-coopsol.drawio.png)

