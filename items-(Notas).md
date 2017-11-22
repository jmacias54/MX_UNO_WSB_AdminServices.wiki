items

[get_no_notas]


POST: 
http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/items/get_no_notas/{date}

Request:

http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/items/get_no_notas/2017-11-21

Response : 


```json
2

```


[get_list_items]

Request :

POST: 

http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/items/get_list_items


```json
{
  "type": "seccion",
  "id": "noticias",
  "status": "",
  "limit": 10,
  "page": 1
}


```


response : 


```json

[
    {
        "id": "001348e4-42b9-4caf-9eca-cd78ab0ef887",
        "title": "Test Nota 01",
        "description": "Descripción Test Nota 01",
        "date": "2017-11-21 15:15:12.0",
        "typeItem": "imagen",
        "image": "105374-Principal.jpg",
        "idSection": "noticias",
        "idCategories": "nacional",
        "descCategories": "Nacional",
        "descSection": "Noticias",
        "urlItem": "test-nota-5",
        "status": "PUB",
        "user": "avilesf"
    },
    {
        "id": "002c9241-777f-45b9-b13d-de9502fe0528",
        "title": "Titulo de la nota test 5",
        "description": "Descripción de la nota 5",
        "date": "2017-11-11 12:36:23.0",
        "typeItem": "imagen",
        "image": "105374-Principal.jpg",
        "idSection": "noticias",
        "idCategories": "negocios",
        "descCategories": "Negocios",
        "descSection": "Noticias",
        "urlItem": "test-nota-5",
        "status": "PUB",
        "user": "avilesf"
    }
]

```

[get_list_items_search]

Request :

POST: 

http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/items/get_list_items_search


```json
{
	"type": "categoria",
	"id": "nacional",
	"status": "",
	"title": "Test Nota 01",
	"limit": 10,
	"page": 1
}

```


response : 


```json

 [
    {
        "id": "001348e4-42b9-4caf-9eca-cd78ab0ef887",
        "title": "Test Nota 01",
        "description": "Descripción Test Nota 01",
        "date": "2017-11-21 15:15:12.0",
        "typeItem": "imagen",
        "image": "105374-Principal.jpg",
        "idSection": "noticias",
        "idCategories": "nacional",
        "descCategories": "Nacional",
        "descSection": "Noticias",
        "urlItem": "test-nota-5",
        "status": "PUB",
        "user": "avilesf"
    }
]

```



[get_list_items_filter]

Request :

POST:

 http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/items/get_list_items_filter


```json
{
	"type": "categoria",
	"id": "nacional",
	"status": "",
	"dateFrom": "",
	"dateTo": "",
	"limit": 10,
	"page": 1
}
```


response : 


```json

[
    {
        "id": "001348e4-42b9-4caf-9eca-cd78ab0ef887",
        "title": "Test Nota 01",
        "description": "Descripción Test Nota 01",
        "date": "2017-11-21 15:15:12.0",
        "typeItem": "imagen",
        "image": "105374-Principal.jpg",
        "idSection": "noticias",
        "idCategories": "nacional",
        "descCategories": "Nacional",
        "descSection": "Noticias",
        "urlItem": "test-nota-5",
        "status": "PUB",
        "user": "avilesf"
    }
]
```

