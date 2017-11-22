
[ get_list_magazine ]

POST:

Request : 

http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/magazine/get_list_magazine


Response : 

```json
[
    {
        "fcIdMagazine": "magazine-deportes",
        "fcDescripcion": "Magazine Deportes",
        "fiRegistros": 5,
        "fiEstatus": 1
    },
    {
        "fcIdMagazine": "magazine-home",
        "fcDescripcion": "Magazine Home",
        "fiRegistros": 15,
        "fiEstatus": 1
    },
    {
        "fcIdMagazine": "magazine-nacional",
        "fcDescripcion": "Magazine Nacional",
        "fiRegistros": 5,
        "fiEstatus": 1
    }
]

```




[ get_list_magazine ]

POST:

Request : 

http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/magazine/get_list_magazine


Response : 

```json
[
    {
        "fcIdMagazine": "magazine-deportes",
        "fcDescripcion": "Magazine Deportes",
        "fiRegistros": 5,
        "fiEstatus": 1
    },
    {
        "fcIdMagazine": "magazine-home",
        "fcDescripcion": "Magazine Home",
        "fiRegistros": 15,
        "fiEstatus": 1
    },
    {
        "fcIdMagazine": "magazine-nacional",
        "fcDescripcion": "Magazine Nacional",
        "fiRegistros": 5,
        "fiEstatus": 1
    }
]

```

[ get_magazine ]

POST  
http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/magazine/get_magazine/{idMagazine}

Request :  
http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/magazine/get_magazine/magazine-home



Response : 

```json
{
    "fcIdMagazine": "magazine-home",
    "fcDescripcion": "Magazine Home",
    "fiRegistros": 15,
    "fiEstatus": 1
}
```



[ get_magazine ]

POST  
http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/magazine/get_magazine/{idMagazine}

Request :  
http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/magazine/get_magazine/magazine-home



Response : 

```json
{
    "fcIdMagazine": "magazine-home",
    "fcDescripcion": "Magazine Home",
    "fiRegistros": 15,
    "fiEstatus": 1
}
```





[save_magazine ]

POST 

Request : http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/magazine/save_magazine

```json
{
    "id_magazine": "magazine-home",
    "lista": [
        {
            "fcIdMagazine": "magazine-home",
            "fcIdContenido": "000ed99e-c939-43ab-9784-733daaa622bd",
            "fcUrlExterna": "/magazine-home/000ed99e-c939-43ab-9784-733daaa622bd",
            "fiOrden": 3
        },
        {
            "fcIdMagazine": "magazine-home",
            "fcIdContenido": "001348e4-42b9-4caf-9eca-cd78ab0ef887",
            "fcUrlExterna": "/magazine-home/001348e4-42b9-4caf-9eca-cd78ab0ef887",
            "fiOrden": 2
        },
        {
            "fcIdMagazine": "magazine-home",
            "fcIdContenido": "001b77ab-3994-425e-bf60-1fd30abdff1c",
            "fcUrlExterna": "/magazine-home/001b77ab-3994-425e-bf60-1fd30abdff1c",
            "fiOrden": 1
        }
    ]
}
```


Rasponse : N/A - Metodo void