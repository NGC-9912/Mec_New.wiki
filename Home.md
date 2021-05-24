**Mecánica Newtoniana **

Nataly Gómez Carrillo
1. Crear Repositorio donde guardaras la información
2. Seleccionar los sprites a utilizar, acomodamos los nodos en este caso los de cuerpos cinemáticos con sus colisiones 
3. El primer código que hice fue el de la rampa o superficie este es el código padre del cual los demás scripts heredaran información, en este código creamos las variables de los coeficientes de fricción a utilizar  y sus respectivos valores.
4. Para el código del objeto que en mi caso es un rectángulo, hacemos las variables para calcular la velocidad y la aceleración, creamos las funciones de cada una, en donde colocaremos las formulas de cada una, para la aceleración se utilizo la siguiente formula  g*(sin(ángulo) - Coeficiente_de_fricción*cos(ángulo)) esta para la aceleración en x y para la aceleración en y es 0, ahora para la velocidad en x "-5 + aceleracion_en_x * get_process_delta_time()" el signo negativo en la velocidad inicial se debe a que queremos que el rectángulo caiga en dirección "negativa" de derecha a izquierda y para la velocidad en y usamos "5 + g * get_process_delta_time()" esta vez sin el signo negativo ya que si lo ponemos el rectángulo caería hacia el otro lado de izquierda a derecha.

