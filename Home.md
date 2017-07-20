# **Trabalho final da Matéria Computação Grafica - UFSCar Campus Sorocaba.**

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

## Descrição do desenvolvimento do projeto
Para o desenvolvimento desse projeto usamos o Three.js, tivemos dificuldade no uso dele no começo do projeto, mas com o tempo se tornou um pouco mais rápido e fácil o uso, a divisão de tarefas foi feita com cada um fazendo uma parte de cada fase e commitando essas parte pelo github, outra dificuldade foi otimizar o trabalho, ele demora para carregar algumas texturas e fica lento após um tempo executando.

## Manual de como executar/jogar
**Executando o codigo**<br/>
Instalar "Web Service For Chrome" no link:<br/>
https://chrome.google.com/webstore/detail/web-server-for-chrome/ofhbbkphhbklhfoeikjpcbhemlocgigb

Abra o app e clique em "Choose Directory".<br />
[[http://imgur.com/XD5CW5P]]<br/>

Após clicar, escolha o diretório onde está o arquivo index.html.<br />
[[http://imgur.com/IylK2GN]]<br/>

O app vai gerar um http, clique nele.<br />
[[http://imgur.com/PQVytjL]]<br/>

Em seguida clique em 'index.html'.<br/>
[[http://imgur.com/tIfViDu]]<br />

**CONTROLES**<br/>
O jogador pode ajeitar a posição da bola movimentando ela com as teclas A(esquerda), D(Direita), W(para frente), S(para trás), é possível também ajeitar um pouco a câmera para melhor visualizar a cesta com o movimento da bola com as teclas Q(Esquerda) e E(direita), quando o jogador estiver numa posição que ele ache boa ele pode arremessar a bola utilizando a tecla X(arremesso), para resetar a bola para tentar um novo arremesso o jogador deve apertar Space(reseta), ele pode retornar a bola ao ponto inicial apertando a tecla 0(retorna ao ponto inicial), Ele pode alternar o uso da câmera apertando os botões 1(câmera 1) e 2(câmera 2)
Ao realizar um arremesso a câmera1 muda para a câmera2 nessa câmera2 é possível movimenta-la apertando o botão esquerdo do mouse e girando ela, e com o scroll do mouse dar zoomin e zoomout.

## Descrição e indicação dos requisitos atendidos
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
**Extras:**
Sistema de pontos, cada cesta acertada conta 1 ponto.

**Continuações futuras:**
Colocar mais obstáculos como outra bola para atrapalhar a arremessada, Tempo para fazer o máximo de pontos possíveis, outros modos de jogo.