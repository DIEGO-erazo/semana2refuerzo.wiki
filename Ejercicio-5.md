Privacidad de usuario. Este programa agarra el nombre y apellido de una persona, los invierte y les cambia el formato letra por letra para proteger su privacidad según las normativas.

1. **Separar e invertir:** Uso la función ".split()" para separar el nombre completo en una lista de palabras. Después, aplico un rebanado con paso negativo "[::-1]" para darle la vuelta y que el apellido quede primero.

2. **Bucles anidados:** Implementé dos bucles "for" uno dentro del otro. El primer "for" se encarga de recorrer las palabras de la lista invertida, y el segundo "for" (el anidado) va recorriendo cada una de las letras de esa palabra específica.

3. **Formato con puntos:** Dentro del bucle de las letras, voy sumando cada letra a una cadena y le agrego un punto "." siempre y cuando no sea la última letra de la palabra, logrando el formato separado que pide el examen.