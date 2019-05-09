# Perceptual Hash UTPL
### Implantación del algoritmo hash para agrupa y encontrar imágenes similares
#### **¿Qué es el algoritmo de perceptual hash?**

El Perceptual Hash es una huella digital de un archivo multimedia derivado de diversas características de su contenido.  A diferencia de las funciones criptográficas de hash que se basan en el efecto de avalancha de pequeños cambios en la entrada que conducen a cambios drásticos en la salida, los perceptual hashes están "close" entre sí si las características son similares.

En este caso el algoritmo será usado para imaganes; su nombre es “Hash de Imagen Perceptual” o en inglés Perceptual Image hash (PIH), el cual es una **_cadena hexadecimal corta_**. Basado en la apariencia de una imagen. La idea de estos no es ser criptográficamente seguros. Ya que son invariablemente suaves a pequeños cambios en la imagen en cuestiones de rotación, recorte, ruidos, adición de borde y más.

Un hash de percepción es distinto a un hash de encriptación normal, ya que los de percepción se modifican ligeramente ante cambios pequeños, en cambio un hash como el md5 al generarse y tener una mínima alteración, se cambia por completo al original.

#### ¿Cómo funciona el algoritmo?

Los algoritmos de hash de percepción generan una huella digital distinta (no única) generada de las características de una imagen y esta es comparable a cualquier otra.
Los hashes perceptuales tienen un concepto diferente a los hashes criptográficos (MD5, SHA1, etc.). En los hashes criptográficos los valores son aleatorios, ya que los valores utilizados para generar un hash actúan como semilla aleatoria, por lo que mismos datos generan el mismo resultado y evidentemente distintos datos crearan resultados diferentes.

La comparación de dos valores hash criptográficos nos dan a entender que si los hashes son diferentes entonces los datos son diferentes y si los datos son iguales entonces los datos quizá sean los mismos, ¿por qué dije “quizá”?, bueno por que como algunos ya sabrán existe la posibilidad de una colisión hash la cual hace que tener los mismos valores no garantice los mismos datos.

En cambio con hash de percepción, la similitud de hashes da idea de conjuntos de datos parecidos.
Los algoritmos de percepción tienen las mismas propiedades básicas: las imágenes se pueden escalar, tienen diferentes relaciones de aspecto, diferencia de colores y quizá combinar imágenes similares.
