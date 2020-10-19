## create-review
### Petición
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