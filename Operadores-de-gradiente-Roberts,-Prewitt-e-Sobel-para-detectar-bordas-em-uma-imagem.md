Os operadores de gradiente Roberts, Prewitt e Sobel podem ser aplicados em imagens para detecção de bordas usando a linguagem Python e a biblioteca NumPy. É possível criar as máscaras dos operadores manualmente e aplicá-las na imagem usando a função de convolução do NumPy.

Operador de gradiente Roberts

O operador de gradiente Roberts é um operador de detecção de bordas que utiliza duas máscaras, uma para detectar bordas na direção diagonal esquerda-superior para direita-inferior e outra para detectar bordas na direção diagonal esquerda-inferior para direita-superior.

![image](https://user-images.githubusercontent.com/64154662/234340287-b357ccb7-f36b-462b-a17a-84b970621e2a.png)
![image](https://user-images.githubusercontent.com/64154662/234340409-51de9bed-e27c-4a78-bb06-99c31d7ac3a2.png)
