### Pregunta 3

Después de varias ejecuciones del código, se observó que en la mayoria el aprendizaje no se logra: Se llega a una pérdida relativamente grande (en los casos observados, entre 0.1 y 0.25), y tras varias epochs más prácticamente no mejora; por eso, en una red con estas características, ReLU no es una activación adecuada.

Es por el conocido "Dying ReLU". Por definición ReLU es cero para valores de entrada negativos; esto se traduce a que con determinadas inicializaciones de pesos y velocidades de aprendizaje, las neuronas quedan inactivas y no aprenden, y en esta arquitectura es especialmente problemático porque tenemos pocas neuronas disponibles para entrenar.

En algunas pocas ejecuciones sí logra aprenderlo, gracias a una velocidad de aprendizaje e inicializacion de pesos que no provocan el Dying ReLU en el entrenamiento. 

En las celdas de código se dejó un ejemplo para cada caso.

---

### Pregunta 6

A diferencia de ReLU, tanh no da cero para los valores negativos, por lo que las pocas neuronas que tenemos en la red permanecen activas y logran aprender XOR sin mayores dificultades.