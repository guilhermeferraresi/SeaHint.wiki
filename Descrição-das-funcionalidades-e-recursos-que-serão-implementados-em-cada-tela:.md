# Projeto SeaHint

A tela inicial funcionará como um login do usuário. Após o usuário inserir os dados de cadastro, um botão ira direciona-lo para a tela principal.

A tela principal vai mostrar os três tipos de ranking que escolhemos, de surfe, de banho, e praias de acesso por meio de trilhas.

Ao clicarem uma das praias, o usuário será direcionado para uma página específica para cada praia, onde será mostrada uma foto, informações sobre ela, e um mapa que mostra a localização dessa praia.

## Protótipo de alta definição e mapa de navegação:

## Tela de login:
### Protótipo:
![imglogin](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/e79e6179-b6fa-469f-931d-3765d0b0155b)

### Widgets:
![loginwidgets](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/18755d4f-1f50-4627-9a7c-88e7ea5a0ed0)

**Column:** Primeiramente esse widget vai ser usado para deixar os elementos da pagina dispostos em uma coluna, um em cima do outro, e depois ele vai ser usado dentro do container com a mesma função. Nós iremos passar o parâmetro "MainAxisAlignment.center" para deixar os elementos alinhados no centro.
**Text:** Seria usado uma primeira vez para por o titulo da pagina, e depois para por "copyright" passando um parametro
"TextStyle" com o tamanho da fonte(fontSize) e a cor(color).
**Stack:** Ele seria utilizado para por o container onde vai estar o formulário em cima da imagem. Dentro dele vai ser passado os dois widgets, sendo que o widget do container vai estar dentro de um "Positioned", que vai posicionar ele acima do widget da imagem.
**Image:** Vai ser o widget responsável por colocar a imagem na tela, sendo que será passado a sua altura e largura(height e width respectivamente).
**Container:** Formara um retângulo na tela onde será feito o formulário. Dentro do container vai ser passado a sua altura e largura, a sua cor e também um "Center", que vai deixar o seu conteúdo alinhado no centro dele.
**TextFild:** Criara os campos de textos onde o usuário vai digitar o seu login. Vai ser passado um "InputDecoration" com o
"border" para mudar a borda e um "labelText" para deixar um texto já dentro da caixa.

## Tela principal:
### Protótipo:
![telaprincipal](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/0ab35bda-d780-4e8c-8f7c-00591180cf58)

### Widgets:

![principalwidgets](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/9a136525-6b44-4b80-a597-779ad5a7791e)

## Tela de cada praia:

### Protótipo:
![telapraia](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/45c31240-a1be-4aeb-904c-eb8294e12b96)

### Widgets:
![praiawidgets](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/b436274a-ae3c-49d7-8caa-e8cc10de3601)


## Mapa de navegação:
![mapanavegacao](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/02eecbf5-22d8-48c8-9fd8-3cf62751ae17)

