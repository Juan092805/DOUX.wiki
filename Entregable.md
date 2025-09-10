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