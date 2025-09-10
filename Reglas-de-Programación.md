## Para Modelos
- Todo modelo debe heredar de `models.Model`.  
- Cada modelo debe tener un campo `created_at` y `updated_at`.  

## Para Vistas
- Toda vista debe estar asociada a una URL en `urls.py`.  
- Todas las vistas deben extender `base.html`.  

## Para Rutas
- Toda ruta debe tener un nombre único (`name="..."`).  

## Para Templates
- Todos los templates deben estar en formato `.html`.  
- Usar bloques `{% block content %}` para extender plantillas.  
---