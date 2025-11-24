El log que guardará todo lo que sucede en el programa constará de una tabla simple que presenta de 4 columnas, 
<html>
<body>
<!--StartFragment--><html><head></head><body>
Columna | Tipo de Dato | Descripción
-- | -- | --
id | INTEGER | Un número único que sube solo (autoincremento). Es la clave primaria.
timestamp | DATETIME | La fecha y hora exactas en que se registró el evento. Se pone automáticamente.
event_type | TEXT | La categoría principal del evento (ej. "CONNECTION", "GAME_OVER").
details | TEXT | El mensaje completo con la información específica (ej. "Ganador: Pepe").

</body></html><!--EndFragment-->
</body>
</html>