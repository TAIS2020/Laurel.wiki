## create-review
### Petición
POST /item/<id_item>/reviews
```json
{
	"item_id": 1,
	"score": 5,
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
## create-answer
### Petición
POST /item/<id_item>/questions/<id_question>/answer
```json
{
	"message": "Up to 120 characters",
	"user_id": 461549
}
```
### Respuesta
Status code: 200 / 404 / 500
```json
{
	"message": "ok"
}
```
## create-item & update-item
### Petición
POST /item
PUT /item/<id_item>
```json
{
	"name": "Item name up to 50 characters",
	"description" : "description up to 1000 characters",
	"price": 100.00,
	"in_stock": 50,
	"photos": [
		{
			"url": "https://image-host/idphoto1"
		},
		{
			"url": "https://image-host/idphoto2"
		}
	]
}
```
### Respuesta
Status code: 200 / 404 / 500
```json
{
	"message": "ok"
}
```
## delete-item
### Petición
**DELETE** /item/<id_item>
### Respuesta
Status code: 200 / 404 / 500
```json
{
	"message": "ok"
}
```
## get-item
### Petición
**GET** /item/<id_item>
### Respuesta
Status code: 200 / 404 / 500
```json
{
	"item_id": 451239,
	"name": "Item name up to 50 characters",
	"description" : "description up to 1000 characters",
	"price": 100.00,
	"in_stock": 50,
	"photos": [
		{
			"url": "https://image-host/idphoto1"
		},
		{
			"url": "https://image-host/idphoto2"
		}
	]
}
```