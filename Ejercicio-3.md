Sensor IoT industrial. Este código toma las lecturas de temperatura de un sensor de fábrica y decide qué alertas o estados mostrar dependiendo del valor que reciba.

1. **Almacenar datos:** Primero creé una lista vacía y usé un bucle "for" que se repite 5 veces para pedir las temperaturas con input() y guardarlas todas juntas usando ".append()".

2. **Evaluar con match-case:** Recorro la lista con otro bucle "for" y uso la estructura "match-case" para revisar el valor de cada temperatura de forma directa y limpia.

3. **Casos críticos:** Configuré el "case 0:" para que muestre la alerta de punto de congelación y el "case 100:" para la alerta de punto de ebullición.

4. **Operador ternario interno:** Para cualquier otra temperatura (el caso por defecto "case _:"), metí un operador ternario en una sola línea que revisa si el valor está entre 10 y 30 grados para poner "Estado: Estable", o de lo contrario poner "Estado: Crítico".