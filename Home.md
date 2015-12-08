**Projeto Morcego**

**_Resumo_**

O projeto morcego é uma ferramenta que foi desenvolvida na disciplina de Oficina de Integração I, do curso de Engenharia da Computação na Universidade Tecnológica Federal do Parana, no ano de 2015/2.

O trabalho foi desenvolvido pelos alunos Ricardo Corassa, Murilo Almeida e Pablo Souza.

A ideia principal proposta em sala, foi de um maneira de criar uma planta baixa automatizada, que além de identificar as paredes, faça o reconhecimento de todos obstáculos do ambiente.

O projeto utiliza um sensor ultrassônico para identificar as distancias entre o robô e os obstáculos. O mesmo faz o reconhecimento em 180°. Sendo que as distancias foram lidas a cada 10°, totalizando 18 distancias.

**Desenho do Ambiente**

Para desenhar o ambiente foi utilizada a biblioteca JAVA 2D. Na classe _Painel_ foram definidos os parâmetros para desenhar. A imagem é gerada através da captação das distancias e traçado da um polígono ligando todos os pontos.

Os pontos foram definidos em uma classe chamada _Pontos_, que transforma as leitora dos ângulos e distâncias em coordenadas _x_ e _y_.

**Leitura de Dados**

Na classe _Serial_ foram definidas leituras da porta serial, que transforma as entradas em _Pontos_ (ângulo e distância). Os códigos utilizados pelo _Arduino_ estão localizados na pasta _prj.morcego.arduino.liga_ler_.

As portas seriais foram definidas na classe _serial_. Nesta classe esta declarada uma porta referente a cada sistema operacional, mas a mesma deve ser analisada antes de executar o código.

