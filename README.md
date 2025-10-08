# Sistema de Venta de Productos Tecnológicos

## Descripción breve del sistema
El sistema de venta de productos tecnológicos permitirá gestionar la información relacionada con productos, clientes, empleados y ventas dentro de una tienda.
A través de una interfaz desarrollada en Windows Forms, el sistema se conectará a una base de datos mediante Entity Framework Core, permitiendo realizar operaciones de alta, baja, modificación y consulta (CRUD) sobre las entidades principales.

## Objetivos del sistema
- Facilitar la gestión de productos tecnológicos (altas, bajas, modificaciones y consultas).
- Permitir el registro y control de ventas realizadas a los clientes.
- Generar reportes simples sobre las ventas y el stock de productos.
- Mantener la información organizada mediante una estructura en capas (presentación, negocios y datos).

## Funcionalidades principales
### CRUDs (Altas, Bajas, Modificaciones, Consultas)
1. **Gestión de Productos:**
- Alta de nuevos productos (nombre, categoría, precio, stock).
- Modificación y baja de productos existentes.
- Consulta general de productos registrados.

2. **Gestión de Clientes:**
- Alta de nuevos clientes (nombre, correo, teléfono).
- Modificación y baja de datos de clientes.
- Consulta de clientes registrados.
### Reportes previstos
1. **Reporte de Ventas por Cliente:**
Muestra el total de compras realizadas por cada cliente en un período determinado.
2. **Reporte de Stock de Productos:**
Lista los productos con bajo stock o sin unidades disponibles.

## Integración por capas
El sistema estará organizado en tres capas principales mediante bibliotecas de clases: 
1. **Capa de Presentación (UI):**
Desarrollada en Windows Forms. Contendrá los formularios para interactuar con el usuario (pantallas de productos, clientes, ventas, reportes, etc.).
2. **Capa de Negocio (BLL):**
Contendrá la lógica de negocio del sistema. Validará los datos antes de enviarlos a la base de datos y se comunicará con la capa de datos.
3. **Capa de Datos (DAL):**
Se implementará con Entity Framework Core, encargada de realizar las operaciones CRUD sobre la base de datos.

**Ejemplo de integración:**
Cuando el usuario agrega un nuevo producto desde el formulario:
1. El formulario (UI) envía los datos al método correspondiente de la capa de negocio.
2. La capa de negocio valida la información (por ejemplo, que el precio no sea negativo).
3. Después llama a la capa de datos, que utiliza Entity Framework Core para guardar el registro en la base de datos.
