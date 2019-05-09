# Perceptual Hash UTPL
### Implantación del algoritmo hash para agrupa y encontrar imágenes similares
### ¿Qué es el algoritmo de perceptual hash?

El Perceptual Hash es una huella digital de un archivo multimedia derivado de diversas características de su contenido.  A diferencia de las funciones criptográficas de hash que se basan en el efecto de avalancha de pequeños cambios en la entrada que conducen a cambios drásticos en la salida, los perceptual hashes están "close" entre sí si las características son similares.

En este caso el algoritmo será usado para imaganes; su nombre es “Hash de Imagen Perceptual” o en inglés Perceptual Image hash (PIH), el cual es una **_cadena hexadecimal corta_**. Basado en la apariencia de una imagen. La idea de estos no es ser criptográficamente seguros. Ya que son invariablemente suaves a pequeños cambios en la imagen en cuestiones de rotación, recorte, ruidos, adición de borde y más.

Un hash de percepción es distinto a un hash de encriptación normal, ya que los de percepción se modifican ligeramente ante cambios pequeños, en cambio un hash como el md5 al generarse y tener una mínima alteración, se cambia por completo al original.
