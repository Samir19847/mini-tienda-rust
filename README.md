# Mini-tienda en Rust

Proyecto de práctica para aprender Rust: un sistema de ventas por consola con menú interactivo.

## Qué hace
- Registrar productos y cambiar su nombre.
- Encolar pedidos de venta, descontinuación y deshacer, y procesarlos en orden de llegada.
- Ver los pedidos pendientes y el inventario actual.
- Mostrar mensajes de error claros según el tipo de fallo.

## Temas de Rust que practica
- Módulos y encapsulación (campos privados, getters, constructores que validan).
- `Vec` (inventario y pila de historial) y `VecDeque` (cola de pedidos).
- `enum` con datos, `match`, `Option` y `Result`.
- Errores propios (`ErrorTienda`) y el operador `?`.
- `trait` (`Describible`) y `&dyn Trait`: una sola función describe errores, productos y pedidos.
- Ownership y borrowing aplicados a `String`.

## Cómo ejecutarlo
Necesitás tener Rust instalado.

    cargo run

## Limitaciones conocidas
- Los datos solo viven mientras el programa corre (no se guardan en disco).
- Se pueden registrar dos productos con el mismo nombre.

## Próximos pasos
- Evitar nombres duplicados con `HashMap`.
- Manejar errores genéricos con `From` y `Box<dyn Error>`.
- Guardar y cargar el inventario en JSON (`serde`).
- Exponerlo como API con Axum y conectarlo con n8n.

## Nota sobre cómo se hizo
Proyecto de aprendizaje guiado con apoyo de IA para enunciados, revisión de código y estructura del menú.
