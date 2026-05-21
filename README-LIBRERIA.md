# Sistema de Gesti&oacute;n - Librer&iacute;a Per&uacute;

Sistema b&aacute;sico de gesti&oacute;n integral para emprendimientos de librer&iacute;as en Per&uacute;, desarrollado en HTML puro con base de datos local (IndexedDB). Considera las reglas tributarias de SUNAT relacionadas con el IGV (18%).

## Funcionalidades

### Gesti&oacute;n de Inventario
- Registro de productos con nombre, categor&iacute;a, costo de compra y margen de ganancia.
- C&aacute;lculo autom&aacute;tico del precio de venta en base al costo y margen.
- Control de stock disponible.
- Indicador de compra con/sin factura.
- C&aacute;lculo autom&aacute;tico del IGV cr&eacute;dito fiscal para compras con factura.
- B&uacute;squeda y filtrado de productos.

### Gesti&oacute;n de Ventas
- B&uacute;squeda r&aacute;pida de productos para vender.
- Registro de cantidad de productos vendidos.
- C&aacute;lculo autom&aacute;tico de subtotal y total.
- Posibilidad de modificar manualmente el total final.
- Descuento autom&aacute;tico de stock.
- Registro de medio de pago: **Yape**, **Efectivo** o **Tarjeta**.
- Anulaci&oacute;n de ventas con devoluci&oacute;n de stock.
- Resumen diario por medio de pago.

### Gesti&oacute;n Financiera
- Registro de ingresos adicionales (servicios, etc.).
- Registro de egresos/gastos.
- Cierre de caja diario con previsualizaci&oacute;n.
- Resumen diario de ventas, ingresos, egresos y saldo final.

### Reportes
- Reporte diario con detalle de productos vendidos, costos, ingresos y ganancia.
- Flujo de caja mensual con saldo acumulado.
- Descarga en formato **Excel (.xlsx)** para ambos reportes.

### IGV / SUNAT
- C&aacute;lculo del IGV D&eacute;bito Fiscal (ventas).
- C&aacute;lculo del IGV Cr&eacute;dito Fiscal (compras con factura).
- Determinaci&oacute;n del IGV a pagar a SUNAT.
- Detalle mensual de IGV por producto.

## Reglas del IGV Implementadas

- **Tasa IGV**: 18% (16% IGV + 2% IPM) seg&uacute;n normativa SUNAT.
- **Compras con factura**: Generan cr&eacute;dito fiscal (IGV a favor).
- **Compras sin factura**: No generan cr&eacute;dito fiscal.
- **IGV a pagar** = IGV de Ventas &minus; IGV Cr&eacute;dito Fiscal (compras con factura).
- Si el cr&eacute;dito fiscal excede al d&eacute;bito fiscal, el saldo a favor se arrastra.

## Requisitos

- Navegador web moderno (Chrome, Firefox, Edge, Safari).
- No requiere servidor ni instalaci&oacute;n.
- Los datos se almacenan localmente en el navegador usando IndexedDB.

## Uso

1. Abrir `index.html` en un navegador web.
2. Registrar los productos en el m&oacute;dulo de **Inventario**.
3. Realizar ventas desde el m&oacute;dulo de **Ventas**.
4. Gestionar ingresos y egresos en **Finanzas**.
5. Generar y descargar reportes en **Reportes**.
6. Consultar la situaci&oacute;n del IGV en **IGV / SUNAT**.

## Tecnolog&iacute;as

- **HTML5** + **CSS3** + **JavaScript** (Vanilla)
- **IndexedDB** como base de datos local
- **SheetJS (xlsx)** para exportaci&oacute;n a Excel (cargado desde CDN)

## Nota

Los datos se almacenan localmente en el navegador. Se recomienda no borrar los datos del navegador para no perder la informaci&oacute;n. Para respaldo, utilice la funci&oacute;n de descarga de reportes en Excel peri&oacute;dicamente.
