Os pilares são pré-dimensionados para atuarem com uma **tensão de serviço** (![](https://latex.codecogs.com/gif.latex?%5Csigma)) [](https://latex.codecogs.com/gif.latex?%5Csigma%20%3D1%2C0) de **1,0** a **1,5** ![](https://latex.codecogs.com/gif.latex?%5Cinline%20kN/cm%5E%7B2%7D) submetidos a uma ação de **10** a **12** ![](https://latex.codecogs.com/gif.latex?%5Cinline%20kN/m%5E%7B2%7D) por pavimento (carga por pavimento).

***

Deve-se considerar os seguintes tópicos para a obtenção das medidas de seção dos pilares:
* Espessura dos blocos das paredes adjacentes (**19** ![](https://latex.codecogs.com/gif.latex?%5Cinline%20cm) para pilares externos e **14** ![](https://latex.codecogs.com/gif.latex?%5Cinline%20cm) para internos);
* Tensão de serviço;
* Carga por pavimento;
* Número de pavimentos.

***

A carga na base do pilar é o produto:

![](https://latex.codecogs.com/gif.latex?F_%7Bb%7Di%3DA_%7Binf%7Di%5Ctimes%20F_%7Bpav%7D%5Ctimes%20N_%7Bpav%7D)
> Onde ![](https://latex.codecogs.com/gif.latex?%5Cinline%20F_%7Bb%7Di) é a força na base do pilar ![](https://latex.codecogs.com/gif.latex?i) em [![](https://latex.codecogs.com/gif.latex?%5Cinline%20kN)], ![](https://latex.codecogs.com/gif.latex?%5Cinline%20A_%7Binf%7Di) é a área de influência das lajes no pilar ![](https://latex.codecogs.com/gif.latex?i) em [![](https://latex.codecogs.com/gif.latex?%5Cinline%20m%5E%7B2%7D)], ![](https://latex.codecogs.com/gif.latex?%5Cinline%20F_%7Bpav%7D) é a carga por pavimento em [![](https://latex.codecogs.com/gif.latex?%5Cinline%20kN/m%5E%7B2%7D)] e ![](https://latex.codecogs.com/gif.latex?%5Cinline%20N_%7Bpav%7D) é o número de pavimentos.

As dimensões da área de influência das lajes em um determinado pilar são montadas a partir da **metade da distância até os pilares adjacentes**, como na seguinte imagem:

![](https://github.com/ivansnpmaster/estruturas-de-concreto-I/blob/master/Imagens/%C3%81rea%20de%20influ%C3%AAncia%20das%20lajes%20nos%20pilares.jpg)

***

Obtida a carga na base do pilar, pode-se obter a área da seção pelo quociente, lembrando-se que ![](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Csigma%20%3D%5Clim_%7B%5CDelta%20A%20%5Cto%200%7D%5Cfrac%7B%5Cvec%7B%5CDelta%20F%7D%7D%7B%5CDelta%20A%7D), portanto:

![](https://latex.codecogs.com/gif.latex?A_%7Bi%7D%3D%5Cfrac%7BF_%7Bb%7Di%7D%7B%5Csigma%7D)
> Onde ![](https://latex.codecogs.com/gif.latex?%5Cinline%20A_%7Bi%7D) é a área da seção transversal do pilar ![](https://latex.codecogs.com/gif.latex?i) em [![](https://latex.codecogs.com/gif.latex?%5Cinline%20cm%5E%7B2%7D)], ![](https://latex.codecogs.com/gif.latex?%5Cinline%20F_%7Bb%7Di) é a força na base do pilar ![](https://latex.codecogs.com/gif.latex?i) em [![](https://latex.codecogs.com/gif.latex?%5Cinline%20kN)] e ![](https://latex.codecogs.com/gif.latex?%5Csigma) é a tensão de serviço em [![](https://latex.codecogs.com/gif.latex?%5Cinline%20kN/cm%5E%7B2%7D)].

***

A **área mínima** de seção transversal para pilares é de **360** ![](https://latex.codecogs.com/gif.latex?%5Cinline%20cm%5E%7B2%7D) e deve ser adotada caso a equação acima dê um valor inferior.

Obtida a área da seção, pode-se finalmente obter a estimativa das dimensões do pilar. Tem-se previamente uma das dimensões (**19** ![](https://latex.codecogs.com/gif.latex?%5Cinline%20cm) para pilares externos e **14** ![](https://latex.codecogs.com/gif.latex?%5Cinline%20cm) para internos) e pode-se encontrar a restante a partir da equação da área do retângulo (![](https://latex.codecogs.com/gif.latex?%5Cinline%20A%3Dbase%5Ctimes%20altura)).

A nomenclatura das dimensões dos pilares em projetos de estruturas (plantas) é **Pi (largura x altura)**, por exemplo, **P5 (19 x 35)**.