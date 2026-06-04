# ATR
Reporte de errores
aunque lo primero que hago es correr el programa normalemnte para despues revisar el codiga en la linea que da error, luego utilizo el debug
para revisar bien el programa.




1.- el primer error es un SyntaxError: expected ':' en la linea 3 que se soluciona agrgarando los : al final, bastante comun.
2.- habia un error en linea 25, suma no estaba dentro de la funcion for siendo un error de indentacion, se soluciono agragando 4 espacios.
3.- el return no devolvia porque promedio tenia p mayuscula, solo la cambie a minuscula.
4.-hay un error de indentacion en la linea 45, elif promedio >60, se soluciono agrgrando un =.
5.- tambien un error de type error, que se relaciona con la linea 13 y 66, se soluciono poniendo un float y el imput dentro de un float.
6.-de las ultimas lineas la que suma el promedio tenia un error de type, teniendo que añadir un str para convertirlo a string y asi poder imprimirlo.
7 y faltaba cuando se imprime el estado, impria un none porque no habia una varaible que regreasara reprobado, se añadio un else para regresra reprobado.
