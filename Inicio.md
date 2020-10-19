# Integrantes

* Diego Rodríguez
* Margo Guzman
* Miguel Cortés
* Yssa Gharibeh

# Descripción

Laurel es una plataforma de e-commerce en donde los usuarios se registran como compradores y/o vendedores, creando un catálogo de productos, manejando inventarios y con una pasarela de pago y opción de envío sin ninguna intervención de terceros.

# Canvas

![canvas](https://user-images.githubusercontent.com/7977317/96335746-58e0a200-1040-11eb-9e6f-eca0d6f8e71c.png)

# Casos de uso

![casos de uso](https://user-images.githubusercontent.com/7977317/96390534-bed14480-117a-11eb-9232-be53b85692cd.png)

# Diagrama de componentes

![componentes](https://raw.githubusercontent.com/TAIS2020/Laurel/main/images/Laurel%20-%20diagramas-components.svg)

# Firmas de las interfaces

## create-review
### Petición
```json
{
	"item_id": 1,
	"score": 5, // 1 to 5
	"comment": "Free text upt to 120 characters"
}
```
### Respuesta

Status code: 200 / 404 / 500

```json
{
	"message": "ok"
}
```