# **Trabalho final da Materia Computação Grafica - UFscar Campus Sorocaba.**

Esse trabalho foi orientado pelo Professor Mario Lizier e tem como objetivo desenvolver um jogo de basquete, Foi desenvolvido pelos Alunos:<br/>
Vinicius Yamamoto<br/>
Caio Bonafé Cacuro<br/>
Thales Chagas<br/>

Ele foi feito em 5 fases incrementais contendo:
* Dois objetos carregados de arquivos
* Uma forma simples
* Cinco objetos no total
* Dois movimentos distintos
* Uma curva de bézier
* Textura em algum modelo obj
* Textura em algum objeto simples
* Shader próprio com cálculo de iluminação próprio (em shader próprio)
* Duas posições distintas de câmeras
* Alguma iteração do usuário (teclado ou mouse)
* Um objeto articulado (uso movimento relativo)

**Extras Adicionados:**
* Mais objetos simples e carregados de arquivos, todos com textura carregada.
* Sistema simples de pontos.

## Apresentação
Nosso trabalho foi o desenvolvimento de um jogo simples de basquete, cujo objetivo é acertar a cesta, a cada cesta certa o jogador ganha 1 ponto, o jogador pode movimentar a bola livremente e arremessar de onde ele quiser da quadra, ele pode ou não acertar dependendo de onde arremessar.

### Manual de como executar/jogar
Para executar o código:
Instalar "Web Service For Chrome" no link:<br/>
https://chrome.google.com/webstore/detail/web-server-for-chrome/ofhbbkphhbklhfoeikjpcbhemlocgigb

Abra o app e clique em "Choose Directory".<br />
![Alt text](/readme_images/folder.jpg?raw=true)<br/>

Após clicar, escolha o diretório onde está o arquivo index.html.<br />
![Alt text](/readme_images/folder2.jpg?raw=true)<br/>

O app vai gerar um http, clique nele.<br />
![Alt text](/readme_images/folder3.jpg?raw=true)<br/>

Em seguida clique em 'index.html'.<br/>
![Alt text](/readme_images/folder4.jpg?raw=true)<br />

O jogador pode ajeitar a posição da bola movimentando ela com as teclas A(esquerda), D(Direita), W(para frente), S(para trás), é possível também ajeitar um pouco a câmera para melhor visualizar a cesta com o movimento da bola com as teclas Q(Esquerda) e E(direita), quando o jogador estiver numa posição que ele ache boa ele pode arremessar a bola utilizando a tecla X(arremesso), para resetar a bola para tentar um novo arremesso o jogador deve apertar Space(reseta), Se ele quiser retornar ao ponto inicial do jogo apertando a tecla 2(retorna ao ponto inicial).
Ao realizar um arremesso a câmera1 muda para a câmera2 nessa câmera é possível movimenta-la apertando o botão esquerdo do mouse e girando ela, e com o scroll do mouse dar zoomin e zoomout.

### Descrição e indicação dos requisitos atendidos
* **Dois objetos carregados de arquivos:** Temos a bola, a cesta e o banco carregados de arquivos.
* **Uma forma simples:** A quadra em si é uma forma simples com textura, temos também uma placa com o nome dos integrantes do grupo e 
* **Cinco objetos no total:** A bola, A cesta, A quadra, Um banco, Placa com nome dos integrantes.
* **Dois movimentos distintos:** A bola gira quando arremessada enquanto se movimenta pra cesta, também temos o movimento dela para posicionamento pelo jogador antes do arremesso.
* **Uma curva de bézier:** aplicamos a curva na bola de basquete.
* **Textura em algum modelo obj:** Todos os objetos tem textura.
* **Textura em algum objeto simples:** Todas as formas simples tem textura.
* **Shader próprio com cálculo de iluminação próprio (em shader próprio):** Nosso banco tem shader próprio.
* **Duas posições distintas de câmeras:** Temos duas câmeras, uma olhando para a bola que se movimenta de acordo com a bola, e outra para quando realizamos o arremesso para termos uma visão mais panorâmica da bola em movimento.
* **Alguma iteração do usuário (teclado ou mouse):** temos o movimento da bola, alternar câmeras , arremesso da bola.
* **Um objeto articulado (uso movimento relativo):** A câmera se movimenta de acordo com a bola.

## Descrição das funcionalidades extras implementadas e possíveis continuações futuras
### Extras:
Sistema de pontos, cada cesta acertada conta 1 ponto.

### Continuações futuras:
Colocar mais obstáculos como outra bola para atrapalhar a arremessada, Tempo para fazer o máximo de pontos possíveis, outros modos de jogo.



