Auditoría de registros. Este script audita una secuencia numérica simulando un filtro que ignora los datos que están corruptos y se detiene inmediatamente si detecta una amenaza de seguridad.

1. **Rango exacto:** Utilizo un bucle "for" combinado con "range(1, 51)" para recorrer exactamente los 50 registros que me pide el ejercicio.

2. **Filtro con continue:** Uso el operador de residuo "% 3 == 0" para saber si el registro es múltiplo de 3 (lo que simula un dato corrupto). Si es así, uso la sentencia "continue" para saltarme esa iteración sin imprimir absolutamente nada.

3. **Protocolo de parada con break:** Puse un "if" para evaluar si el número es igual a 42 (la brecha de seguridad). Si se cumple, ejecuto un "break" para detener por completo todo el programa en ese mismo instante.

4. **Procesamiento normal:** Para todos los demás números que no entran en los filtros anteriores, el programa imprime un mensaje limpio diciendo "Procesando registro ID:" junto con su número.