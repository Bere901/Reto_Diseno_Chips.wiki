el Código reto_principal.py es el código encargado de recibir los datos que manda el Arduino con freeRtos y de importar el código generado en Qt designer y así mismo con los valores obtenidos crear una interfaz para reproducir canciones mp3 , creamos 6 botones cada uno para una tarea en especifico. reiniciar la canción , reproducir la siguiente canción , reproducir la camion anterior ,poner pausa , quitar la pausa y poner una canción aleatoriamente. Ahora pasaremos a explicar cada funciones y clases del Código

**class Canción**

Es la función  encargada de almacenar dos valores de las canciones , su ruta para cargarla y su numero de canción , Tambien tiene una función para cada una que me regresa el valor solicitado

**def imprimir(a,b,c,d):**

En esta función  se imprimen la canción con su nombre , artista , album y numero en la pantalla oled

**def update_state():**

es la función que se encarga de actualizar el valor de la horizontalSlider que compara el tiempo actual de la canción en reproducción y el tiempo que dura total la canción para que se mueva conforme avanza la canción 

**def serial():**

Es la función encargada de leer los valores que manda el teclado matricial en Arduino

**def imprimir3(self):**

En esta función  se imprimen las 100 canciones con su nombre , artista , album y numero en la primera ventana de nuestro reproductor de canciones 

**def act(self):**

en esta función que se manda a llamar cada 300 mili segundos mandamos a llamar a la función update_state() para actualizar el valor e imprimirlo en la etiqueta , después sacamos el valor en minutos y segundos de la duración total de la canción e imprimirlo  en la segunda etiqueta , posteriormente llamamos a la función serial() para leer el valor recibido de Arduino y le damos a cada botón del teclado matricial una función en especifica y por ultimo le indicamos que al finalizar la primera canción si el botón de aleatorio esta oprimido se reproduzca la siguiente canción aleatoriamente si no se reproduce la siguiente canción


**def __init__(self, *args, **kwargs):**

esta es la función que inicializa los botones y elementos que usamos del Qt desinger y creamos un timer que cada 300 mili segundo llama a la función act()

**def actualizar(self):**

esta es la función que cuando escribes la canción que buscas ese valor lo guarda a nuestra variable global y lo modifica como sea necesario para mandar a llamar la canción de esa posición 

**def imprimir2(a,b,c,d):**

En esta función  se imprimen la canción con su nombre , artista , album y numero en la segunda ventana de nuestro reproductor de canciones 

**def iniciar():**

esta es la función encargada de cargar una canción y reproducirla  para posteriormente mandar a llamar las funciones encargadas de imprimir los datos de las canciones 

**def pausa(self):**

función encargada de pausar la canción

**def siguiente(self):**

función encargada de reproducir la siguiente canción

**def anterior(self):**

función encargada de reproducir la canción anterior 

**def reiniciar(self):**

función encargada de reiniciar la canción

**def aleatorio(self):**

función encargada de que la siguiente canción sea aleatoria 

**def unpausa(self):**

función encargada de quitar la pausar la canción



video de los resultados:
https://youtu.be/S7x6rl7wfoc
