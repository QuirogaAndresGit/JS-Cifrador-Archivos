# Cifrador de archivos · Paso variable

## 1. Integrantes

Andrés Yesid Quiroga Carreño · ADSO · Ficha 3477122

## 2. Cómo usar el programa

1. Extraer el ZIP y abrir index.html en el navegador. Mantener cifrador.js en la misma carpeta.
2. Escribir 1 y aceptar el aviso. Usar el selector de la página para elegir original.txt, guardado en UTF-8.
3. Buscar original_cifrado.txt en Descargas. Elegir 2 en el menú y seleccionar ese archivo descargado.
4. Revisar original_cifrado_descifrado.txt. Escribir 3 para salir. F5 vuelve a iniciar el menú.

## 3. Nuestro sistema

Se aplican las piezas F y E. La primera letra avanza 7 lugares, la segunda 8, la tercera 9 y así sucesivamente. Si se alcanza el final del alfabeto se vuelve al inicio. La ñ va después de la n. Las vocales con tilde y la ü tienen su propio grupo de seis letras. Hay una versión de cada grupo en mayúsculas y otra en minúsculas.

Después se cambia cada mayúscula por su minúscula y viceversa. Los espacios, signos, saltos de línea, números y emojis conservan su valor y cuentan para la posición. El contador sigue entre líneas. Es un ejercicio didáctico y la clave se puede leer en el código.

## 4. Ejemplo a mano

Las columnas muestran el carácter de entrada, cuántas posiciones avanza, la letra resultante y el cambio de caja.

| Entrada | Avance | Pieza F | Pieza E |
|---|---:|---|---|
| H | 7 | Ñ | ñ |
| O | 8 | W | w |
| L | 9 | T | t |
| A | 10 | K | k |

HOLA → ÑWTK → ñwtk

| Entrada | Avance | Pieza F | Pieza E |
|---|---:|---|---|
| Ñ | 7 | U | u |
| a | 8 | i | I |
| n | 9 | v | V |
| d | 10 | n | N |
| ú | 11 | ó | Ó |

Ñandú → Uivnó → uIVNÓ. Para la última letra se calcula (4 + 11) % 6 = 3. En áéíóúü, la posición 3 corresponde a ó.

## 5. Funciones de la parte 1

- **moverCaracter** busca la letra en los cuatro grupos. Ajusta el índice con un doble residuo para poder retroceder desde el principio. Devuelve sin cambios lo que no pertenece a esos grupos.
- **cesar** aplica un avance fijo a cada letra. Sirve para repetir la práctica de César en la consola.
- **cesarProgresivo** suma la posición a la clave. Multiplica el avance por 1 al cifrar y por −1 al descifrar.
- **traducir** busca el índice en el alfabeto de origen y toma la letra del mismo índice en el destino.
- **cifrar** aplica el avance progresivo y luego intercambia mayúsculas y minúsculas.
- **descifrar** restaura las mayúsculas y minúsculas y después retrocede la distancia correspondiente a cada posición.

## 6. Menú y archivos

El ciclo while pide una opción con prompt. Con 1 o 2 se cierra el cuadro para poder usar el selector. pedirArchivo limpia la selección previa y devuelve una promesa. El evento change permite comprobar la extensión y leer el texto con await. Si se cancela, el archivo está vacío o su extensión es incorrecta, se obtiene null y el menú continúa.

Al cifrar se compara el texto recuperado con la entrada antes de descargar. nombreSalida quita la extensión y añade el sufijo correspondiente. descargar guarda el resultado en un Blob, crea una URL temporal, activa un enlace de descarga y libera la URL. La opción 3 o Cancelar en el menú termina el ciclo.

## 7. Verificación

Se generaron los dos archivos de salida con las funciones del proyecto. La comparación byte por byte del original y el descifrado dio igualdad. Las tres líneas conservan los signos, la ñ, el emoji, las tildes y la diéresis. También se probó texto tomado de la guía. Para repetir la comparación en VS Code, seleccionar el original para comparar y luego elegir «Comparar con el seleccionado» en el descifrado.

## 8. Por qué es reversible

Cada letra tiene una pareja única al cambiar de caja. Al volver a cambiarla se recupera la anterior. El desplazamiento tampoco elimina caracteres, por lo que en la vuelta se conoce la misma posición y se resta exactamente lo que se sumó. Por ejemplo, ñwtk → ÑWTK → HOLA.

## 9. Intercambio

Pendiente de realizar con otro grupo. Para el reto se debe cifrar un mensaje nuevo y compartir solo el TXT cifrado y la pista «La misma letra puede cambiar según su posición». Después del intercambio se registrarán el grupo, los intentos, el resultado y qué pista fue útil.

## 10. Práctica 1

1. **Tamaño y longitud.** archivo.size cuenta bytes y texto.length cuenta unidades UTF-16. La carta de la guía, con dos saltos LF, sin BOM y sin salto final, ocupa 96 bytes en UTF-8 y tiene longitud 87. Las letras acentuadas, la ñ y los signos de apertura ocupan más de un byte. El tipo habitual es text/plain. Al separar por saltos hay tres líneas, o cuatro elementos si se agrega un salto final.
2. **Selección.** El navegador limita el acceso a archivos locales para proteger los datos. En esta página el usuario decide qué archivo entregar al selector.
3. **Lectura.** Sin await se guarda una promesa. Al resolverse entrega el texto del archivo.

## Práctica 2 · Comprobaciones de César

- cesar("Ataca al amanecer", 7) devuelve «Hahjh hr hshtljly».
- Con la clave 3, ABC pasa a DEF y vuelve a ABC incluso con la fórmula incompleta. Ese ejemplo no produce índices negativos. En cambio, XYZ pasa a ABC y al retroceder con el residuo simple aparecen tres valores undefined. El doble residuo corrige los índices.
- Al probar los desplazamientos del 1 al 26 sobre «Uyc kbmqrfyc pekbnkw cñmbñdyc», la clave 10 da «Los archivos guardan secretos».