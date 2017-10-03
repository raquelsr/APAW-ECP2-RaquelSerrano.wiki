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
|---|`OK (200) {"id":1,"name":"Paco", "address":"Calle Francia", "date":"Calendar"}`|`BAD REQUEST (400)` {"error":"CustomerIdNotFoundException"}
{"error":"RequestInvalidException"}|