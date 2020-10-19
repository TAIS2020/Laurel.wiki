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