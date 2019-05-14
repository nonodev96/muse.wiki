Nuestro ecualizador trabaja con 4 frecuencias (Highshelf, Lowshelf, Highpass, Lowpass) y sus ganancias Hz y G.

Lo he programado en JS puro, utilizando los nodos de memoria y referencias, creando y destruyendo estos nodos para no sobrecargar la memoria con el analizador de frecuencias.

Si pasamos de canción sin destruir su conexión con el Nodo no se destruye, la nueva canción no tendrá el efecto de la anterior, sino que se hace referencia por canción con un WeakMap<>()

![Ecualizador](https://imgur.com/XiogUaO.png)