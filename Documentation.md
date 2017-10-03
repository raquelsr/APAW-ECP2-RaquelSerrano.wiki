## Entities
Se muestra el diagrama de clases del paquete de entidades:

![](https://github.com/raquelsr/APAW-ECP2-RaquelSerrano/blob/master/docs/ECP-customer-order.png)

Esta aplicación permitirá crear clientes y asociar sus pedidos correspondientes.

# API REST

## Crear un nuevo cliente `POST /customers`
> Admite varias veces el mismo cliente pero no llamadas con nombre o dirección vacíos.

Ejemplo: `POST /customers {name="Juan", address="Calle Francia"}`

|Entrada | Respuesta | Respuesta sin campos|
|:-------|:---------:|--------:|
|`name: String; address: String`|`CREATED (201)`|`BAD REQUEST (400)` Sin Name: `{"error"="CustomerNameFieldInvalidException"}` Sin Address: `{"error"="CustomerAddressFieldInvalidException"}`|


## Consultar un cliente `GET /customers/{id}`
> Admite varias veces el mismo cliente pero no llamadas con nombre o dirección vacíos.

Ejemplo: `GET /customers/1`

|Parámetros | Respuesta | Respuesta si id no existe id no entero|
|:-------|:---------:|--------:|
|---|`OK (200) {"id":1,"name":"Paco", "address":"Calle Francia", "date":"Calendar"}`|`BAD REQUEST (400)` {"error":"CustomerIdNotFoundException"} {"error":"RequestInvalidException"}|

## Crear un nuevo pedido del cliente `POST /customers/{id}/orders`
> Admite varias veces el mismo pedido pero no llamadas con id inválido.

Ejemplo: `POST /customers/{id}/orders {amount = 7}`

|Entrada | Respuesta | Respuesta si id no existe id no entero|
|:-------|:---------:|--------:|
|`amount: BigDecimal`|`CREATED (201)`|`BAD REQUEST (400)` {"error":"CustomerIdNotFoundException"} {"error":"RequestInvalidException"}|

## Actualizar la dirección de un cliente `PATCH /customers/{id}`
> Admite varias veces el mismo pedido pero no llamadas con id inválido.

Ejemplo: `PATCH /customers/1 {address = Calle Madrid, orders = {1,date,8}}`

|Entrada | Respuesta | Respuesta si id no existe id no entero|
|:-------|:---------:|--------:|
|`address: String`|`CREATED (201)`|`BAD REQUEST (400)` {"error":"CustomerIdNotFoundException"} {"error":"RequestInvalidException"} Sin Address: `{"error"="CustomerAddressFieldInvalidException"}`|

## Consultar un pedido de un cliente `GET /customers/{id}/orders/{id}`
> Admite todo menos id inválido

Ejemplo: `GET /customers/1/orders/2`

|Parámetros | Respuesta | Respuesta si id no existe id no entero|
|:-------|:---------:|--------:|
|---|`OK (200) {"id":"2", "date":"Calendar", "amount":"7"}`|`BAD REQUEST (400)` {"error":"CustomerIdNotFoundException"} {"error":"RequestInvalidException"}|

## Borrar un cliente `DELETE /customers/{id}`

Ejemplo: `DELETE /customers/1`

|Entrada | Respuesta | Respuesta si id no existe id no entero|
|:-------|:---------:|--------:|
|---|`OK (200)`|`BAD REQUEST (400)` {"error":"CustomerIdNotFoundException"}|