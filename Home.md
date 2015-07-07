Incluir en la pagina html
`<script src="ProjUtmWgs84.js"></script>`

***

## Para convertir coordenadas wgs84 (lat,lon) a coordenadas umt(metros)
Invocar Metodo `.wgs84_to_utm(lat,on)` por ejemplo:
`var result=$ProjUtmWgs84.wgs84_to_utm(19.33,-99.65);`
`result` sera igual a `{x:431722.41, y:2137470.08,zone:14 ,hemisphere:"N" , res:true, msg:"calculated"}`

## Para convertir coordenadas coordenadas umt(metros) a wgs84 (lat,lon)
Invocar Metodo `.utm_to_wgs84(easting,norting,zone,hemisferio)` por ejemplo:
`var result=$ProjUtmWgs84.utm_to_wgs84(431722.41,2137470.08,14,"N");`
`result` sera igual a `{lat:19.33, lon:-99.65, res:true, msg:"calculated"}`


