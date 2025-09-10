Welcome to the DOUX wiki!
# Página Principal

## DOUX - E-commerce de Ropa Streetwear
**Integrantes del equipo:**
- **Juan Manuel Castellanos** (Arquitecto)
- **Juan Pablo Betancourt**

DOUX es una plataforma de comercio electrónico especializada en **ropa streetwear** de Medellín, inspirada en marcas locales como *Undergold*. Nuestro objetivo es brindar una experiencia digital atractiva y segura para que los usuarios descubran, compren y conecten con la cultura urbana de Medellín.

**Enlaces a las secciones de la Wiki:**
- [Entregable](Entregable)
- [Guía de Estilo de Programación](Guía-de-Estilo-de-Programación)
- [Reglas de Programación](Reglas-de-Programación)
- [Funcionalidades Interesantes](Funcionalidades-Interesantes)
- [Pantallazos](Pantallazos)

---

# Entregable

## 1. Logo del equipo
*(Aquí se inserta la imagen del logo del equipo cuando esté listo, por ejemplo con `![Logo DOUX](ruta/logo.png)`)*

## 2. Modelo Verbal Definitivo
El proyecto consiste en un **sistema web en Django** con base de datos SQLite3 que permitirá:  
- Visualizar productos de ropa streetwear.  
- Gestionar compras con carrito y facturación.  
- Administrar productos desde un panel interno.  

**Actores involucrados:**
- **Usuario final**: consulta catálogo, compra productos, deja reseñas.  
- **Administrador**: gestiona productos, ventas y reportes.  

**Alcance:**
- Marketplace especializado en moda urbana.  
- Gestión de inventario y ventas.  
- Facturación básica.  
- Login diferenciado para usuarios y administradores.  

**Beneficios:**
- Promueve marcas emergentes locales.  
- Brinda un canal digital seguro y moderno.  
- Facilita compras rápidas desde cualquier dispositivo.  

## 3. Diagrama de Clases
*(Se recomienda incluir aquí una imagen con el diagrama, ejemplo con `![Diagrama de Clases](ruta/diagrama_clases.png)`)*  

Las clases principales del dominio son:  
- **Usuario** (atributos: nombre, email, contraseña, rol).  
- **Producto** (atributos: nombre, precio, stock, descripción).  
- **Carrito** (atributos: id, total, usuario).  
- **Orden** (atributos: id, fecha, estado, usuario).  
- **Factura** (atributos: id, pdf, orden).  
- **Reseña** (atributos: comentario, rating, producto, usuario).  

## 4. Diagrama de Arquitectura (MVT)
*(Incluir diagrama visual con `![Diagrama MVT](ruta/arquitectura.png)`)*  

- **Modelo (Model):** Clases Usuario, Producto, Carrito, Orden, Factura, Reseña.  
- **Vista (View):** Controladores en Django (views.py) para cada módulo.  
- **Template (Template):** HTML + CSS + JS para interfaz de usuario.  
- **Base de Datos:** SQLite3.  

---

# Guía de Estilo de Programación

1. **Lenguaje:** Python 3.11, Django 4.x.  
2. **Estilo:** Seguir PEP8.  
3. **Nombres de variables y métodos:** en inglés, en minúscula, con guiones bajos (`snake_case`).  
4. **Nombres de clases:** usar `CamelCase`.  
5. **Estructura de carpetas:**  
   - `models/` → modelos de datos  
   - `views/` → controladores  
   - `templates/` → frontend (HTML)  
   - `static/` → CSS, JS, imágenes  

---

# Reglas de Programación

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

# Funcionalidades Interesantes

1. **Búsqueda de productos por nombre**  
   Archivo: `views.py` (línea 45 en adelante).  

2. **Top 3 productos más vendidos**  
   Archivo: `views.py` (línea 80 en adelante).  

3. **Generación de factura en PDF**  
   Archivo: `utils/pdf_generator.py` (línea 10 en adelante).  

4. **Top 4 productos más comentados**  
   Archivo: `views.py` (línea 120 en adelante).  

---

# Pantallazos
*(Aquí se insertan capturas de pantalla de la aplicación, por ejemplo con:)*  

- Catálogo de productos:  
  `![Catálogo](ruta/catalogo.png)`  
- Carrito de compras:  
  `![Carrito](ruta/carrito.png)`  
- Panel de administrador:  
  `![Admin](ruta/admin.png)`  
