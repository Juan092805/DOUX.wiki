
En este proyecto Django se definieron reglas esenciales para mantener la calidad y consistencia del código. Estas reglas están organizadas por categorías.

---

## Reglas para Rutas (urls.py)
1. Toda ruta debe estar asociada a una **View**.
2. Las rutas deben usar nombres (`name="..."`) para facilitar el uso con `{% url %}` en los templates.
3. Agrupar rutas relacionadas en un mismo archivo `urls.py` por aplicación.
4. Evitar rutas duplicadas o sin uso.

---

## Reglas para Vistas (views.py)
1. Todas las vistas deben extender desde `base.html` para mantener una interfaz consistente.
2. Cada vista debe devolver un **contexto claro** con los datos necesarios para la plantilla.
3. Separar las vistas en funciones específicas para cada acción (ejemplo: `cart_add`, `cart_remove`).
4. Validar siempre que el usuario esté autenticado antes de acceder a vistas protegidas (usar `@login_required`).

---

## Reglas para Modelos (models.py)
1. Cada modelo debe tener un método `__str__` para mostrar una representación legible.
2. Los campos `slug` deben generarse automáticamente con `slugify` para URLs limpias.
3. Los modelos relacionados deben usar `related_name` para mejorar la claridad en las consultas.
4. Mantener las relaciones protegidas con `on_delete=models.PROTECT` o `CASCADE` según corresponda.

---

## Reglas para Templates
1. Todos los templates deben ser archivos **HTML** ubicados en la carpeta `templates/`.
2. Usar `{% extends "base.html" %}` para heredar la estructura común.
3. Cargar recursos estáticos con `{% load static %}`.
4. Mantener el código HTML limpio, evitando lógica innecesaria en los templates.

---

## Reglas Generales
1. Usar **nombres descriptivos** para variables, funciones y clases.
2. Seguir la indentación de **4 espacios** (PEP8).
3. Dividir el código en aplicaciones (`apps`) cuando crezca la lógica.
4. Comentar funciones y clases clave para mejorar la mantenibilidad.
