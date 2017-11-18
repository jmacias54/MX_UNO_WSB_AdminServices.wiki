[get_tags]

obtener el listado del catalogo de Tags


Request :

POST :

 http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/catalogs/get_tags


response : 


```json
[
    {
        "id": "cdmx",
        "description": "ciudad de mexico"
    },
    {
        "id": "deportes",
        "description": "deportes"
    },
    {
        "id": "mex",
        "description": "mexico"
    },
    {
        "id": "nfl",
        "description": "national football league"
    },
    {
        "id": "pats",
        "description": "patriotas"
    }
]
```


[get_section]

obtener el listado del catalogo de secciones


Request :

POST : 

http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/catalogs/get_section


response : 


```json
[
    {
        "id": "estados ",
        "description": "Estados",
        "friendlyUrl": "estados"
    },
    {
        "id": "noticias",
        "description": "Noticias",
        "friendlyUrl": "noticias"
    },
    {
        "id": "opinion ",
        "description": "Opinion",
        "friendlyUrl": "opinion"
    },
    {
        "id": "programas",
        "description": "Programas",
        "friendlyUrl": "programas"
    }
]
```


[get_users]

obtener el listado del catalogo de usuarios


Request :

POST : 

http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/catalogs/get_users


response : 


```json
[
    {
        "idUser": "avilesf",
        "name": "Fernando Aviles"
    },
    {
        "idUser": "edgar_barrera",
        "name": "Edgar Barrera"
    },
    {
        "idUser": "violeta_rosales",
        "name": "Violeta Rosales"
    }
]
```




[get_categories]

obtener el listado de las categorias sin ningun filtro o parametro


Request :

POST : 

http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/catalogs/get_categories/


response : 


```json
[
    {
        "fcIdCategoria": "aguascalientes",
        "fcDescripcion": "Aguascalientes",
        "fcFriendlyUrl": "aguascalientes",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "alejandra-cullen",
        "fcDescripcion": "Alejandra Cullen",
        "fcFriendlyUrl": "alejandra-cullen",
        "fcRutaDfp": "",
        "fiEstatus": 100,
        "fiRegistros": "1",
        "fcIdSeccion": "opinion"
    },
    {
        "fcIdCategoria": "ana-paula-cinta",
        "fcDescripcion": "Ana Paula Cinta",
        "fcFriendlyUrl": "ana-paula-cinta",
        "fcRutaDfp": "",
        "fiEstatus": 100,
        "fiRegistros": "1",
        "fcIdSeccion": "opinion"
    },
    {
        "fcIdCategoria": "baja-california",
        "fcDescripcion": "Baja California",
        "fcFriendlyUrl": "baja-california",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "baja-california-sur",
        "fcDescripcion": "Baja California Sur",
        "fcFriendlyUrl": "baja-california-sur",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "campeche",
        "fcDescripcion": "Campeche",
        "fcFriendlyUrl": "campeche",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "carlos-elizondo-mayer-serra",
        "fcDescripcion": "Carlos Elizondo Mayer-serra",
        "fcFriendlyUrl": "carlos-elizondo-mayer-serra",
        "fcRutaDfp": "",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "opinion"
    },
    {
        "fcIdCategoria": "chiapas",
        "fcDescripcion": "Chiapas",
        "fcFriendlyUrl": "chiapas",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "chihuahua",
        "fcDescripcion": "Chihuahua",
        "fcFriendlyUrl": "chihuahua",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "coahuila",
        "fcDescripcion": "Coahuila",
        "fcFriendlyUrl": "coahuila",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "colima",
        "fcDescripcion": "Colima",
        "fcFriendlyUrl": "colima",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "cultura",
        "fcDescripcion": "Cultura",
        "fcFriendlyUrl": "cultura",
        "fcRutaDfp": "",
        "fiEstatus": 1,
        "fiRegistros": "100",
        "fcIdSeccion": "noticias"
    },
    {
        "fcIdCategoria": "deportes",
        "fcDescripcion": "Deportes",
        "fcFriendlyUrl": "deportes",
        "fcRutaDfp": "",
        "fiEstatus": 1,
        "fiRegistros": "100",
        "fcIdSeccion": "noticias"
    },
    {
        "fcIdCategoria": "distrito-federal",
        "fcDescripcion": "Ciudad de México",
        "fcFriendlyUrl": "distrito-federal",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "durango",
        "fcDescripcion": "Durango",
        "fcFriendlyUrl": "durango",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "en-la-mira",
        "fcDescripcion": "En La Mira",
        "fcFriendlyUrl": "en-la-mira",
        "fcRutaDfp": "",
        "fiEstatus": 100,
        "fiRegistros": "1",
        "fcIdSeccion": "opinion"
    },
    {
        "fcIdCategoria": "en-tiempo-real",
        "fcDescripcion": "En Tiempo Real",
        "fcFriendlyUrl": "en-tiempo-real",
        "fcRutaDfp": "",
        "fiEstatus": 100,
        "fiRegistros": "1",
        "fcIdSeccion": "opinion"
    },
    {
        "fcIdCategoria": "entretenimiento",
        "fcDescripcion": "Entretenimiento",
        "fcFriendlyUrl": "entretenimiento",
        "fcRutaDfp": "",
        "fiEstatus": 1,
        "fiRegistros": "100",
        "fcIdSeccion": "noticias"
    },
    {
        "fcIdCategoria": "estado-de-mexico",
        "fcDescripcion": "Estado de México",
        "fcFriendlyUrl": "estado-de-mexico",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "estados",
        "fcDescripcion": "Estados",
        "fcFriendlyUrl": "estados",
        "fcRutaDfp": "",
        "fiEstatus": 1,
        "fiRegistros": "100",
        "fcIdSeccion": "noticias"
    },
    {
        "fcIdCategoria": "estilo-de-vida",
        "fcDescripcion": "Estilo De Vida",
        "fcFriendlyUrl": "estilo-de-vida",
        "fcRutaDfp": "",
        "fiEstatus": 1,
        "fiRegistros": "100",
        "fcIdSeccion": "noticias"
    },
    {
        "fcIdCategoria": "guanajuato",
        "fcDescripcion": "Guanajuato",
        "fcFriendlyUrl": "guanajuato",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "guerrero",
        "fcDescripcion": "Guerrero",
        "fcFriendlyUrl": "guerrero",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "hidalgo",
        "fcDescripcion": "Hidalgo",
        "fcFriendlyUrl": "hidalgo",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "internacional",
        "fcDescripcion": "Internacional",
        "fcFriendlyUrl": "internacional",
        "fcRutaDfp": "",
        "fiEstatus": 1,
        "fiRegistros": "100",
        "fcIdSeccion": "noticias"
    },
    {
        "fcIdCategoria": "jalisco",
        "fcDescripcion": "Jalisco",
        "fcFriendlyUrl": "jalisco",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "javier-solorzano",
        "fcDescripcion": "Javier Solórzano",
        "fcFriendlyUrl": "javier-solorzano",
        "fcRutaDfp": "",
        "fiEstatus": 100,
        "fiRegistros": "1",
        "fcIdSeccion": "opinion"
    },
    {
        "fcIdCategoria": "jesus-silva-herzog",
        "fcDescripcion": "Jesús Silva-herzog",
        "fcFriendlyUrl": "jesus-silva-herzog",
        "fcRutaDfp": "",
        "fiEstatus": 100,
        "fiRegistros": "1",
        "fcIdSeccion": "opinion"
    },
    {
        "fcIdCategoria": "maria-amparo-casar",
        "fcDescripcion": "María Amparo Casar",
        "fcFriendlyUrl": "maria-amparo-casar",
        "fcRutaDfp": "",
        "fiEstatus": 100,
        "fiRegistros": "1",
        "fcIdSeccion": "opinion"
    },
    {
        "fcIdCategoria": "martha-anaya",
        "fcDescripcion": "Martha Anaya",
        "fcFriendlyUrl": "martha-anaya",
        "fcRutaDfp": "",
        "fiEstatus": 100,
        "fiRegistros": "1",
        "fcIdSeccion": "opinion"
    },
    {
        "fcIdCategoria": "michoacan",
        "fcDescripcion": "Michoacán",
        "fcFriendlyUrl": "michoacan",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "morelos",
        "fcDescripcion": "Morelos",
        "fcFriendlyUrl": "morelos",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "nacional",
        "fcDescripcion": "Nacional",
        "fcFriendlyUrl": "nacional",
        "fcRutaDfp": "",
        "fiEstatus": 1,
        "fiRegistros": "100",
        "fcIdSeccion": "noticias"
    },
    {
        "fcIdCategoria": "nayarit",
        "fcDescripcion": "Nayarit",
        "fcFriendlyUrl": "nayarit",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "negocios",
        "fcDescripcion": "Negocios",
        "fcFriendlyUrl": "negocios",
        "fcRutaDfp": "",
        "fiEstatus": 1,
        "fiRegistros": "100",
        "fcIdSeccion": "noticias"
    },
    {
        "fcIdCategoria": "nuevo-leon",
        "fcDescripcion": "Nuevo León",
        "fcFriendlyUrl": "nuevo-leon",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "oaxaca",
        "fcDescripcion": "Oaxaca",
        "fcFriendlyUrl": "oaxaca",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "pamela-cerdeira",
        "fcDescripcion": "Pamela Cerdeira",
        "fcFriendlyUrl": "pamela-cerdeira",
        "fcRutaDfp": "",
        "fiEstatus": 100,
        "fiRegistros": "1",
        "fcIdSeccion": "opinion"
    },
    {
        "fcIdCategoria": "pendientitos",
        "fcDescripcion": "Pendientitos",
        "fcFriendlyUrl": "pendientitos",
        "fcRutaDfp": "",
        "fiEstatus": 100,
        "fiRegistros": "1",
        "fcIdSeccion": "opinion"
    },
    {
        "fcIdCategoria": "puebla",
        "fcDescripcion": "Puebla",
        "fcFriendlyUrl": "puebla",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "queretaro",
        "fcDescripcion": "Querétaro",
        "fcFriendlyUrl": "queretaro",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "quintana-roo",
        "fcDescripcion": "Quintana Roo",
        "fcFriendlyUrl": "quintana-roo",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "san-luis-potosi",
        "fcDescripcion": "San Luis Potosí",
        "fcFriendlyUrl": "san-luis-potosi",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "sinaloa",
        "fcDescripcion": "Sinaloa",
        "fcFriendlyUrl": "sinaloa",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "sonora",
        "fcDescripcion": "Sonora",
        "fcFriendlyUrl": "sonora",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "tabasco",
        "fcDescripcion": "Tabasco",
        "fcFriendlyUrl": "tabasco",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "tamaulipas",
        "fcDescripcion": "Tamaulipas",
        "fcFriendlyUrl": "tamaulipas",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "tecnologia",
        "fcDescripcion": "Tecnología",
        "fcFriendlyUrl": "tecnologia",
        "fcRutaDfp": "",
        "fiEstatus": 1,
        "fiRegistros": "100",
        "fcIdSeccion": "noticias"
    },
    {
        "fcIdCategoria": "tlaxcala",
        "fcDescripcion": "Tlaxcala",
        "fcFriendlyUrl": "tlaxcala",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "turismo",
        "fcDescripcion": "Turismo",
        "fcFriendlyUrl": "turismo",
        "fcRutaDfp": "",
        "fiEstatus": 1,
        "fiRegistros": "100",
        "fcIdSeccion": "noticias"
    },
    {
        "fcIdCategoria": "veracruz",
        "fcDescripcion": "Veracruz",
        "fcFriendlyUrl": "veracruz",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "yucatan",
        "fcDescripcion": "Yucatán",
        "fcFriendlyUrl": "yucatan",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    },
    {
        "fcIdCategoria": "zacatecas",
        "fcDescripcion": "Zacatecas",
        "fcFriendlyUrl": "zacatecas",
        "fcRutaDfp": "/UnoTV/noticias/estados/",
        "fiEstatus": 50,
        "fiRegistros": "1",
        "fcIdSeccion": "estados"
    }
]
```

[get_categories]

obtener el listado de las categorias por seccion 


Request :

POST : 

http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/catalogs/get_categories/{idSeccion}

http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/catalogs/get_categories/estados


response : 


```json
[
    {
        "id": "aguascalientes",
        "description": "Aguascalientes",
        "friendlyUrl": "aguascalientes"
    },
    {
        "id": "baja-california",
        "description": "Baja California",
        "friendlyUrl": "baja-california"
    },
    {
        "id": "baja-california-sur",
        "description": "Baja California Sur",
        "friendlyUrl": "baja-california-sur"
    },
    {
        "id": "campeche",
        "description": "Campeche",
        "friendlyUrl": "campeche"
    },
    {
        "id": "chiapas",
        "description": "Chiapas",
        "friendlyUrl": "chiapas"
    },
    {
        "id": "chihuahua",
        "description": "Chihuahua",
        "friendlyUrl": "chihuahua"
    },
    {
        "id": "coahuila",
        "description": "Coahuila",
        "friendlyUrl": "coahuila"
    },
    {
        "id": "colima",
        "description": "Colima",
        "friendlyUrl": "colima"
    },
    {
        "id": "distrito-federal",
        "description": "Ciudad de México",
        "friendlyUrl": "distrito-federal"
    },
    {
        "id": "durango",
        "description": "Durango",
        "friendlyUrl": "durango"
    },
    {
        "id": "estado-de-mexico",
        "description": "Estado de México",
        "friendlyUrl": "estado-de-mexico"
    },
    {
        "id": "guanajuato",
        "description": "Guanajuato",
        "friendlyUrl": "guanajuato"
    },
    {
        "id": "guerrero",
        "description": "Guerrero",
        "friendlyUrl": "guerrero"
    },
    {
        "id": "hidalgo",
        "description": "Hidalgo",
        "friendlyUrl": "hidalgo"
    },
    {
        "id": "jalisco",
        "description": "Jalisco",
        "friendlyUrl": "jalisco"
    },
    {
        "id": "michoacan",
        "description": "Michoacán",
        "friendlyUrl": "michoacan"
    },
    {
        "id": "morelos",
        "description": "Morelos",
        "friendlyUrl": "morelos"
    },
    {
        "id": "nayarit",
        "description": "Nayarit",
        "friendlyUrl": "nayarit"
    },
    {
        "id": "nuevo-leon",
        "description": "Nuevo León",
        "friendlyUrl": "nuevo-leon"
    },
    {
        "id": "oaxaca",
        "description": "Oaxaca",
        "friendlyUrl": "oaxaca"
    },
    {
        "id": "puebla",
        "description": "Puebla",
        "friendlyUrl": "puebla"
    },
    {
        "id": "queretaro",
        "description": "Querétaro",
        "friendlyUrl": "queretaro"
    },
    {
        "id": "quintana-roo",
        "description": "Quintana Roo",
        "friendlyUrl": "quintana-roo"
    },
    {
        "id": "san-luis-potosi",
        "description": "San Luis Potosí",
        "friendlyUrl": "san-luis-potosi"
    },
    {
        "id": "sinaloa",
        "description": "Sinaloa",
        "friendlyUrl": "sinaloa"
    },
    {
        "id": "sonora",
        "description": "Sonora",
        "friendlyUrl": "sonora"
    },
    {
        "id": "tabasco",
        "description": "Tabasco",
        "friendlyUrl": "tabasco"
    },
    {
        "id": "tamaulipas",
        "description": "Tamaulipas",
        "friendlyUrl": "tamaulipas"
    },
    {
        "id": "tlaxcala",
        "description": "Tlaxcala",
        "friendlyUrl": "tlaxcala"
    },
    {
        "id": "veracruz",
        "description": "Veracruz",
        "friendlyUrl": "veracruz"
    },
    {
        "id": "yucatan",
        "description": "Yucatán",
        "friendlyUrl": "yucatan"
    },
    {
        "id": "zacatecas",
        "description": "Zacatecas",
        "friendlyUrl": "zacatecas"
    }
]
```



[get_video_pcode]

obtener el listado de get_video_pcode


Request :

POST : 

http://dev-unotv.tmx-internacional.net/MX_UNO_WSB_AdminServices/rest/catalogs/get_video_pcode


response : 


```json
[
    {
        "fcIdPcode": "unotv",
        "fcPcode": "lzd3AxOukQ3TwKb-ZoZUPJNT2u5u",
        "fiEstatus": 1
    }
]
```