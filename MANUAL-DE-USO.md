# Manual de uso

1. Ejecuta python main.py.
2. *Activos* → crea el instrumento (Acción, CDT, Bono o TES). CDT: tasa E. A., plazo y fecha de inicio.
   Bono/TES: valor nominal, tasa de cupón y vencimiento.
3. *Operaciones* → registra la compra o venta con la comisión del bróker.
4. *Pagos* → registra dividendos (acciones) o intereses / capital (renta fija).
5. *Activos* → actualiza el precio de mercado (acciones, bonos y TES). El CDT se valora solo por intereses causados.
6. *Resumen* → consulta el valor invertido, el valor actual, la rentabilidad y la distribución.

Formato: fechas AAAA-MM-DD; números sin separador de miles (usa coma o punto para decimales).

## Importar desde CSV

1. *Guardar plantilla CSV* y llénala con los movimientos de tu bróker (Trii u otro).
2. Un activo nuevo necesita tipo_activo; CDT/Bono/TES además tasa (%), plazo_dias o valor_nominal y fecha_ref.
3. *Importar desde CSV*. Si alguna fila falla, no se importa nada y se muestran las filas a corregir.

## Acciones en dólares y estado de cuenta

- En *Operaciones* elige Moneda = USD y escribe la TRM del día. La comisión admite pesos o porcentaje (0,21%).
- En *Pagos, un dividendo en dólares se registra con *dividendo por acción (US$) y la TRM: monto = acciones × US$ × TRM.
- *Estado de cuenta* muestra, por activo, cada movimiento con el saldo acumulado y el resultado total.

Ejemplo (Nike): compra de 20 acciones a US$ 127 (TRM 4.548,50) → saldo −$ 11.577.452; dividendos de US$ 0,34 por acción
(TRM 4.646,08 y 4.177,58); venta a US$ 110 (TRM 3.971,38) → saldo final −$ 2.780.415.