
En este proyecto se implementaron 4 funcionalidades principales:

---

## 1. Wishlist (Favoritos)  
- **Archivo:** `views.py`  
- **Función:** `wishlist_toggle`
- Permite a los usuarios añadir o eliminar productos de su lista de deseos.  
- Los productos añadidos se muestran en la vista `/wishlist/`.

---

## 2. Búsqueda de productos por nombre  
- **Archivo:** `views.py`  
- **Función:** `search` 
- Permite buscar productos por **nombre, descripción o categoría**.  
- Implementada en la barra de búsqueda de la interfaz.

---

## 3. Historial de Compras del Usuario  
- **Archivo:** `views.py`  
- **Función:** `order_history` 
- Muestra una tabla con:  
  - **Pedido**  
  - **Fecha**  
  - **Estado de pago**  
  - **Estado de preparación**  
  - **Total**  
- Disponible en la sección **Mi Cuenta** del usuario.

---

## 4. Carrito de Compras  
- **Archivo:** `views.py`  
- **Funciones:** `cart_add`, `cart_remove`, `cart_update`, `cart` 
- Funcionalidades:  
  - Agregar productos al carrito.  
  - Actualizar cantidades (+/-).  
  - Eliminar productos.  
  - Calcular subtotal y total.  
  - Proceder al pago → se genera un pedido en el historial.  

---


---