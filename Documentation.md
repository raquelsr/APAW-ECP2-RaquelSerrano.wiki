## Entities
Se muestra el diagrama de clases del paquete de entidades:

![](https://github.com/raquelsr/APAW-ECP2-RaquelSerrano/blob/master/docs/ECP-customer-order.png)

Esta aplicación permitirá crear clientes y asociar sus pedidos correspondientes.

# API REST

## Crear un nuevo cliente `POST /customers`
> Admite varias veces el mismo cliente pero no llamadas con el cuerpo vacío o nulo.
> Se permiten hacer dos tipos de peticiones diferentes según el cuerpo de la petición, la diferencia es que puede incluirse pedidos para añadirlos al cliente o no.

Ejemplo sin pedido: `POST /customers {Juan:Calle Francia}`

Ejemplo con pedido: `POST /customers {Juan:Calle Francia:1}` > (Añade el pedido con _id_ 1 al cliente)

|Entrada | Respuesta | Respuestas erróneas|
|:-------|:---------:|--------:|
|`name: String; address: String; (Optional) orderId: Int`|`CREATED (201)`|`BAD REQUEST (400)` Sin cuerpo de la petición: `{"error"="BodyEmptyException"}` ;  _orderId_ no existe: `{"error"="OrderIdNotFoundException"}` ; Valores erróneos: `{"error"="CustomerInvalidException}` ; |


## Consultar un cliente `GET /customers/{id}`

Ejemplo: `GET /customers/1` 
> Devuelve la información del cliente con _id_ 1

|Parámetros | Respuesta | Respuestas erróneas|
|:-------|:---------:|--------:|
|---|`OK (200) {"id":1,"name":"Paco","address":"Calle Francia"}`|`BAD REQUEST (400)`  _id_ no existe `{"error":"CustomerIdNotFoundException"}` ; _id_ no válido `{"error":"CustomerIdInvalidException"}`|

## Crear un nuevo pedido `POST /orders`
> Admite varias veces el mismo pedido pero no llamadas con el cuerpo vacío o nulo.

Ejemplo: `POST /orders {7}`

|Entrada | Respuesta | Respuestas erróneas|
|:-------|:---------:|--------:|
|`amount: BigDecimal`|`CREATED (201)`|`BAD REQUEST (400)` Sin cuerpo de la petición `{"error"="BodyEmptyException"}` ; _amount_ no válido `{"error":"OrderInvalidException"}`|

## Consultar la lista de todos los pedidos `GET /orders`

Ejemplo: `GET /orders`
> Consulta de todos los pedidos.

|Entrada | Respuesta | Respuestas erróneas|
|:-------|:---------:|--------:|
|---|`(200 OK) [{"id":1,"amount":"7"}, {"id":2,"amount":"8"}]`| --- |

## Actualiza parcialmente la información de un cliente `PATCH /customers/{id}`

Ejemplo: `PATCH /customers/1 {Calle Madrid}`
> Actualiza la dirección de un cliente.

|Entrada | Respuesta | Respuestas erróneas|
|:-------|:---------:|--------:|
|`address: String`|`OK (200) {"id":1,"name":"Paco","address":"Calle Madrid"}`|`BAD REQUEST (400)` _id_ no existe `{"error":"CustomerIdNotFoundException"}`; Sin cuerpo en la petición `{"error":"BodyEmptyException"} ; _id_ no válido `{"error":"CustomerIdInvalidException"}`|

## Consultar los pedidos de un cliente `GET /customers/{id}/orders`

Ejemplo: `GET /customers/1/orders`
> Obtener la lista de pedidos de un determinado cliente, se muestra en la respuesta el identificador de los pedidos.

|Parámetros | Respuesta | Respuestas erróneas|
|:-------|:---------:|--------:|
|---|`OK (200) {"pedidos":[1,2,4]}`|`BAD REQUEST (400)` _id_ no existe {"error":"CustomerIdNotFoundException"} ; _id_ no válido `{"error":"CustomerIdInvalidException"}`|

## Borrar un cliente `DELETE /customers/{id}`

Ejemplo: `DELETE /customers/1`

|Entrada | Respuesta | Respuestas erróneas|
|:-------|:---------:|--------:|
|---|`NO_CONTENT (204)`|`BAD REQUEST (400)` _id_ no existe {"error":"CustomerIdNotFoundException"} ; _id_ no válido `{"error":"CustomerIdInvalidException"}`|