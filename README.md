# Liquidador Cuenca

Herramienta web para convertir el reporte **Costos x Reserva** del sistema Serene (Softur) al formato de **liquidación detallada por servicio** que solicitan las agencias, con el cálculo del descuento pactado.

Todo el procesamiento ocurre en el navegador. Los archivos Excel nunca se suben a ningún servidor.

## Uso

1. Abrir la página.
2. Arrastrar el reporte **Costos x Reserva** (`CostoReserva_ListtoList_*.xlsx`), exportado desde la pantalla CostosReservas con el ícono verde de Excel.
3. Opcionalmente, arrastrar **Facturas Cliente** o **Saldo Cliente** para completar la columna Comprobante automáticamente.
4. Ajustar el porcentaje de descuento y revisar el bloque de verificación.
5. Descargar el Excel.

## Fórmula de cálculo

El importe facturado de cada servicio se calcula como:

```
Total = (Venta − Comisión + IvaVenta + Impuesto) ÷ Cambio Venta
```

Verificado contra liquidaciones impresas y contra los importes facturados en el reporte SaldoCliente.

Dos advertencias sobre los datos de origen:

> La columna `Venta` por sí sola **no** es lo que se factura. En algunos servicios la comisión representa más de la mitad del importe bruto.

> `Venta` viene expresada en la moneda de la reserva, no en la del servicio. La conversión usa `Cambio Venta`, que es la cotización con la que se cargó **ese ítem** — no la de la reserva ni la del comprobante, que difieren. Si el reporte se emite sin esa columna, la herramienta lo detecta y avisa en vez de generar importes sin convertir.

## Códigos de moneda

| Código | Columna de salida |
|---|---|
| `D` | TOTAL U$S (dólar divisa) |
| `B` | USD BILLETES (DOB, dólar billete) |
| `P` | TOTAL $ (ARS) |
| `R` | TOTAL R$ (BRL) |

## Reglas de armado

- **Hotel**: las filas con `Tipo_Serv = HO` indican dónde se aloja el pasajero. Se usan como dato de cabecera (columna NOMBRE HTL) y no se listan como ítem facturable. Cuando una reserva tiene más de un hotel se toma el primero por fecha de entrada.
- **Comprobante**: se cruza por reserva + moneda. Desde *Facturas Cliente* se arma como `Tipo_Comp + Tipo_Fact + Sucursal + Numero`. Una factura no emitida no tiene número — la herramienta lo informa en vez de dejar la celda vacía sin explicación.
- **Servicios en cero**: se excluyen por defecto; hay una opción para incluirlos.

## Agencias

El descuento es configurable por si alguna agencia pactó un porcentaje distinto. Si el reporte se emite sin filtrar por cliente, la herramienta detecta las agencias presentes y puede generar una hoja por cada una.

## Desarrollo

Un único archivo `index.html`, sin build ni dependencias que instalar. Usa [SheetJS](https://sheetjs.com/) desde CDN para leer y escribir Excel.

Para probar cambios localmente basta con abrir `index.html` en el navegador.
