Faça uma pesquisa sobre como é possível:
1- Realizar a limiarização de uma imagem usando Python e scikit-image.
   
   A limiarização é uma técnica de processamento de imagem que consiste em converter uma imagem em escala de cinza em uma imagem binária (preto e 
   branco) 
   com base em um valor limite (threshold). Em Python, pode ser usada a biblioteca Scikit-image para realizar a limiarização de uma imagem. Código 
   exemplo:
       
   ![Captura de tela 2023-03-27 103806](https://user-images.githubusercontent.com/64154662/227954922-786ff557-9b99-4ed2-ae80-304948d3b0cb.png)

      
2- Plotar o histograma de uma imagem tons de cinza usando Python, scikit-image e matplotlib.

   Para plotar o histograma de uma imagem em tons de cinza usando Python, scikit-image e matplotlib, pode ser usada a função hist() da biblioteca 
   matplotlib. Código de exemplo:
   
   ![Captura de tela 2023-03-27 104359](https://user-images.githubusercontent.com/64154662/227956611-75d91049-c58a-4d43-b4fe-a5acb373516a.png)
   
   Neste exemplo, a imagem em tons de cinza é carregada usando a função io.imread() da biblioteca Scikit-image com o parâmetro as_gray=True. Em 
   seguida, a função hist() da biblioteca matplotlib é usada para traçar o histograma da imagem, o parâmetro bins especifica o número de caixas do 
   histograma e o parâmetro range especifica o intervalo dos valores do histograma. Por fim, a função plt.show() é usada para mostrar o histograma 
   plotado na tela. As funções plt.xlabel() e plt.ylabel() são usadas para definir os rótulos dos eixos x e y do gráfico.

3- Plotar o histograma de uma imagem colorida (um histograma por canal de cor) usando Python, scikit-image e matplotlib.
   
   Para plotar o histograma de uma imagem colorida usando Python, scikit-image e matplotlib, é preciso plotar um histograma para cada canal de cor 
   (vermelho, verde e azul). Código exemplo:
   
   ![Captura de tela 2023-03-27 105636](https://user-images.githubusercontent.com/64154662/227960623-8cdc63bc-90fb-4e52-bcfa-d225629b6204.png)

   A imagem é carregada usando a função io.imread() da biblioteca Scikit-image, a função plt.hist() da biblioteca matplotlib é usada para traçar o 
   histograma de cada canal de cor, a função plt.subplot() é usada para criar um layout de subgráficos de 1x3 para exibir o histograma de cada canal de 
   cor, a função plt.show() é usada para mostrar os histogramas plotados na tela e as funções plt.xlabel(), plt.ylabel() e plt.title() são usadas para 
   definir os rótulos dos eixos x e y e o título de cada subgráfico.

4- Equalizar o histograma de uma imagem usando Python e scikit-image.
   
   Para equalizar o histograma de uma imagem usando Python e scikit-image, é usada a função exposure.equalize_hist() da biblioteca scikit-image.
   Código exemplo:
   
  ![Captura de tela 2023-03-27 110439](https://user-images.githubusercontent.com/64154662/227963040-fb3b9c63-9656-4d59-ac48-66109f0ddea4.png)

  A imagem em tons de cinza é carregada usando a função io.imread() da biblioteca Scikit-image com o parâmetro as_gray=True. Em seguida, a função 
  exposure.equalize_hist() da biblioteca scikit-image é usada para equalizar o histograma da imagem. A imagem original e a imagem equalizada são plotadas 
  usando a biblioteca matplotlib. As funções plt.subplots(), ax.ravel(), ax.imshow(), ax.set_title() e plt.tight_layout() são usadas para criar uma 
  figura com duas subplots, exibir as imagens e definir os títulos de cada subplot.
  Referência: [https://stackoverflow.com/questions/47117179/histogram-equalization-skimage](https://stackoverflow.com/questions/47117179/histogram- 
  equalization-skimage)
5- Detectar (concluir) que uma foto está subexposta ou que está superexposta, analisando o histograma.
6- Detectar (concluir) se uma imagem está com baixo contraste ou alto contraste, analisando o histograma.