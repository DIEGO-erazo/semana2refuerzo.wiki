Cobro seguro bancario. Este código simula una terminal de cobro segura que garantiza la precisión en dinero sin perder centavos y maneja los errores por si el usuario escribe texto por accidente.

1. **Bucle indefinido:** Uso un bucle "while True" para pedir precios de productos de forma indefinida hasta que se decida cerrar la caja.

2. **Precisión bancaria:** Para no perder dinero por culpa de los decimales de "float", importé y utilicé la clase "Decimal" del módulo decimal. Así el dinero se suma con total precisión.

3. **Manejo de excepciones:** Metí la conversión del precio dentro de una estructura "try-except ValueError". Si alguien mete texto en lugar de un número, el programa atrapa el error, tira una advertencia y deja que el bucle continúe sin cerrarse bruscamente.

4. **Cierre y salida:** El sistema está programado para romperse con un "break" solo cuando el usuario ingresa exactamente el número "0". Al final, muestro el total acumulado usando un f-string formateado de forma limpia.