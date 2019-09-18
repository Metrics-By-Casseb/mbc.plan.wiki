# AMDC - Arduino Magnético para Detecção de Cores

## Descrição básica

A ideia proposta neste item de arquitetura envolve a configuração e programação de um arduino que será fizado em uma lousa magnética (por isso a necessidade de um imã fixado na superfície do dispositivo) com um módulo de sensor de cor para captar a cor que está sendo exposta no ambiente.

## Desenho do projeto

Abaixo um desenho explicando, de forma simples, os dispositivos e os itens aos redor dele que compõem o escopo.

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/Arquitetura-AMDC-01.png)

## Simulação visual da captação da cor

Abaixo segue 4 fotos tiradas diretamente do ponto de vista do arduino representando, de forma básica, o que o arduino em si irá captar com seu sensor.

### Lâmpada Verde

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/AMDC-Exemplo-Verde.jpg)

### Lâmpada Amarela

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/AMDC-Exemplo-Amarelo.jpg)

### Lâmpada Vermelha

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/AMDC-Exemplo-Vermelho.jpg)

### Lâmpada Azul

![](https://raw.githubusercontent.com/Metrics-By-Casseb/mbc.plan/master/png/AMDC-Exemplo-Azul.jpg)

## Software

O arduino deve deixar disponível na internet uma rota rest que responda todas as informações captadas por ele. De acordo com pesquisas feitas, seu retorno é por código RGB, caso ele detecte mais informações alêm destes 3 atributos, eles devem ser salvos, pois o MBC Input irá salvar todos os dados para que o MBC Service trate de forma customizada estes dados, ou seja, será o MBC Service que irá analisar e salvar em banco qual medição é efetivamente o verde, vermelho, amarelo, azul ou lâmpada apagada.

### Exemplo de possível retorno do AMDC

~~~json
{
 "r":3,
 "g":4,
 "b":3
}
~~~