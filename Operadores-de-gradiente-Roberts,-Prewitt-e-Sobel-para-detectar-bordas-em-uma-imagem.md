Os operadores de gradiente Roberts, Prewitt e Sobel podem ser aplicados em imagens para detecção de bordas usando a linguagem Python e a biblioteca NumPy. É possível criar as máscaras dos operadores manualmente e aplicá-las na imagem usando a função de convolução do NumPy.

Operador de gradiente Roberts

O operador de gradiente Roberts é um operador de detecção de bordas que utiliza duas máscaras, uma para detectar bordas na direção diagonal esquerda-superior para direita-inferior e outra para detectar bordas na direção diagonal esquerda-inferior para direita-superior.

![image](https://user-images.githubusercontent.com/64154662/234340287-b357ccb7-f36b-462b-a17a-84b970621e2a.png)
![image](https://user-images.githubusercontent.com/64154662/234340409-51de9bed-e27c-4a78-bb06-99c31d7ac3a2.png)

Referência: https://www.geeksforgeeks.org/python-opencv-roberts-edge-detection/



Operador de gradiente Prewitt

O operador de gradiente Prewitt é um operador de detecção de bordas que utiliza duas máscaras, uma para detectar bordas na direção vertical e outra para detectar bordas na direção horizontal.

![image](https://user-images.githubusercontent.com/64154662/234341712-db3d798a-31cf-41e2-a1ca-f26a315441e5.png)
![image](https://user-images.githubusercontent.com/64154662/234341793-c2937649-eff5-4a6c-af4b-7f06337873e7.png)

Referência: https://www.geeksforgeeks.org/edge-detection-using-prewitt-scharr-and-sobel-operator/



Operador de gradiente Sobel

O operador de gradiente Sobel utiliza duas máscaras separadas para calcular as derivadas da imagem em cada direção (horizontal e vertical), que são então combinadas para obter a magnitude do gradiente e a direção da borda.

![image](https://user-images.githubusercontent.com/64154662/234343462-03325931-841e-4bbf-ba12-6893d76099ab.png)
![image](https://user-images.githubusercontent.com/64154662/234343548-a731a19d-b3c2-44a9-b8e3-f69010e12792.png)

Referência: https://www.geeksforgeeks.org/edge-detection-using-prewitt-scharr-and-sobel-operator/
