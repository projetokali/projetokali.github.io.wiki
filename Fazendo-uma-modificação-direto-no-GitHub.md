Para realizar uma modificação no site é necessário primeiramente fazer login no GitHub, preferencialmente usando uma conta pessoal.

Após o login, basta navegar pelo repositório até o arquivo que se deseja modificar, como por exemplo, o arquivo [`_config.yml`](https://github.com/projetokali/projetokali.github.io/blob/master/_config.yml).

Abrindo este arquivo podemos ver o seguinte:

![Arquivo _config.yml como visto no github, circulada em vermelho está o botão de edição do arquivo](https://github.com/projetokali/projetokali.github.io/blob/master/img/wiki/config-page.png)

Note que em vermelho circulei o botão que permite realizar a edição deste arquivo, ao clicar nele somos direcionados à página de edição do arquivo escolhido:

![Arquivo _config.yml como visto na página de edição do github](https://github.com/projetokali/projetokali.github.io/blob/master/img/wiki/edit-config.png)

Nesta página, somos livres para modificar qualquer coisa do arquivo desejado, inclusive o nome do arquivo.
Digamos então que fazemos algumas redefinições neste arquivo:

![Arquivo _config.yml modificado na página de edição do github](https://github.com/projetokali/projetokali.github.io/blob/master/img/wiki/kelly.png)


Após finalizarmos as modificações, temos que submeter as mudanças desejadas, isso pode ser feito logo abaixo da caixa de edição.
Devemos dar um título explicando modificações feitas, que deve ser curto e geralmente começa com um verbo no imperativo. Além do título, pode-se também escrever uma mensagem mais longa, explicando o intuito da modificação melhor.

Finalmente, deve-se optar por uma das duas opções ressaltadas na imagem:
- Fazer as modificações diretamente no arquivo do site ("Commit directly to the `master` branch")
- Fazer as modificações em uma cópia do site e pedir permissão para adicionar as mudanças no site original ("Create a new branch for this commit and start a pull request")

Geralmente é mais seguro irmos com a segunda opção: criar um "pull request", ou requisição de modificações, mas nada impede que se use o primeiro método para realizar uma modificação simples.

No caso em que escolhemos realizar um "pull request" temos que dar um título à nossa "branch", ou seja à cópia do site criada com as modificações feitas.
Ao clicar em "Propose changes" seremos redirecionados à seguinte página:

![Página de submissão de pull request do github com as modificações feitas anteriormente](https://github.com/projetokali/projetokali.github.io/blob/master/img/wiki/criando-pr.png)

Nesta página vemos uma compilação das mudanças realizadas.
Clicando em "Create pull request", somos redirecionados à página onde podemos ver atualizações em relação às modificações sugeridas.

Agora, basta esperar que alguém revise as modificações e aceite a inclusão do código no site :tada:.


