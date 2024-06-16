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

**FlatButton:** Esse widget vai criar o botão  que vai direcionar para outra página. Vai ser passada a ação, que vai ficar dentro do "onPressed", o texto do botão, sua cor, e a cor do texto.

## Tela principal:
### Protótipo:
![telaprincipal](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/0ab35bda-d780-4e8c-8f7c-00591180cf58)

### Widgets:
![principalwidgets](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/9a136525-6b44-4b80-a597-779ad5a7791e)

**Column:** Esse widget vai ser usado para deixar o conteudo da pagina disposto em uma coluna. Nos iremos passar o parâmetro "MainAxisAlignment.center" para deixar os elementos alinhados no centro.

**Text:** Vai ser responsável por por o texto na página, sendo passado o seu tamanho e cor.

**SingleChildScrollView:** Vai fazer com que o "Row" com os cards consiga ir pro lado, ou seja, se o tamanho que os cards estão ocupando for maior do que o tamanho do dispositivo, vai ser possivel o usuário rolar a eles. Dentro desse widget vai ser passado "Axis.horizontal" que vai fazer com que a rolagem seja na horizontal, e ai vai ser passado o widget "Row".

**Row:** Vai ser responsável por colocar os cards com a imagem e o nome da praia um do lado do outro, dispostos em uma linha. Dentro dele vão ser passados os widget dos cards.

**Card:** O card vai ser o widget onde vai estar a foto e o nome da praia. Nele vai ser passado o seu tamanho, e outros widgets.

**Stack:** Vai posicionar o widget do texto a cima da imagem. Nele vai ser passado o "Positioned" que vai colocar a posição do widget de cima.

**Container:** Nesse caso o container vai ser usado com um column só pra colocar os dois textos, e eles ficarem um em cada linha. Vai ser passado o tamanho, e a cor, que no caso será transparente pra ver a imagem que vai estar no fundo. No final dessa pagina ele também será usado pro rodapé, onde vai ser passado o seu tamanho a sua cor e um texto, com um "MainAxisAlignment.center" para deixar o texto no centro.

## Tela de cada praia:

### Protótipo:
![telapraia](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/45c31240-a1be-4aeb-904c-eb8294e12b96)

### Widgets:
![praiawidgets](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/b436274a-ae3c-49d7-8caa-e8cc10de3601)

**Column:** Primeiramente esse widget vai ser usado para deixar os elementos da pagina dispostos em uma coluna, um em cima do outro, e depois ele vai ser usado dentro dos  dois últimos containers com a mesma função. Nós iremos passar o parâmetro "MainAxisAlignment.center" para deixar os elementos alinhados no centro.

**Container:** Vão ter três containers nessa página, sendo que o primeiro deles vai ter uma disposição diferente, já que os elementos vão ficar um na frente do outro, os outros dois vão ter seus conteúdos dispostos em uma coluna. Nele vai ser passado o seu tamanho, e a sua cor.

**Stack:** Ele vai ser usado para por o conteúdo do primeiro container um na frente do outro, sendo que vai ter uma imagem, por cima terá uma texto e também um botão. Dentro dele vai ser passado os três widgets, sendo que o widget do botâo e do texto vai estar dentro de um "Positioned", que vai posicionar ele acima do widget da imagem.

**Image:** Vai ser responsável para por as imagens na tela, sendo que será passada sua altura e largura.

**Text:** Vai ser responsável por por o texto na página, sendo passado o seu tamanho e cor.

**IconButton:** Vai ser o widget responsável por colocar o botão com ícone na página, e será passado o tipo do ícone, o tamanho, a cor e o alinhamento.

**Row:** Vai ser usado para colocar os dois últimos containers um do lado do outro, com um "MainAxisAlignment.spaceBetween" para deixar eles dispostos com um espaço entre eles, sem espaço antes do primeiro e depois do segundo widget.


## Mapa de navegação:
![mapanavegacao](https://github.com/guilhermeferraresi/SeaHint/assets/93219987/02eecbf5-22d8-48c8-9fd8-3cf62751ae17)

A primeira tela, é a de login, onde o usuário ira colocar seus dados e clicar no botão "Entrar". Ao clicar nesse botão, ele será direcionado para a página principal, onde vai ficar o ranking com todas as praias. Quando ele clicar em uma dessas praias, ele vai ser direcionado para uma pagina específica de cada praia, onde será mostrada uma foto, informações e um mapa da localização da praia.
