## Reunión

Colección: `meetings`

Estructura:
```
{
  "title": "Jam",
  "description": "Lluvia de ideas para Luxi",
  "observations": "",
  "locations": ["America/Argentina/Buenos_Aires", "Europe/Madrid"],
  "datetime": [
    "2021-08-09 11:00:00",
    "2021-08-09 12:00:00",
    "2021-08-09 15:00:00"
  ],
  "participants": [
    {
      "email": "juanperez@email.com",
      "vote": "2021-08-09 11:00:00"
    },
    {
      "email": "mariamendez@email.com",
      "vote": "2021-08-09 15:00:00"
    }
  ]
}

```

Datos derivados:
- La duración de la reunión (duration)

Todos los datos derivados se tienen que calcular en el cliente y no se tienen que guardar en Firestore.