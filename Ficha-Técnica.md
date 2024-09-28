![Slide 16_9 - 1 (1)](https://github.com/anabtzz/AppFlutter_IE/assets/128055760/6f22a35d-b4b5-4790-832b-db4a6d214f9e)


### <h3 align=center> Tela Inicio</h3>

> Para o desenvolvimento dessa tela foi utilizadas:
* **Scaffold:** Proporciona a estrutura visual da tela, aqui com um fundo lilás `(Color(0xFFB2A5D4)).`
* **Center:** Centraliza o conteúdo na tela.
* **Column:** Organiza os widgets verticalmente.
* **mainAxisAlignment:** Centraliza os widgets no eixo vertical.
* **Image.asset:** Exibe uma imagem da pasta assets, aqui a logo do aplicativo.
* **width e height:** Ajustam o tamanho da logo
* **SizedBox:** Define o tamanho do botão `(largura: 300, altura: 50).`
* **ElevatedButton.icon:** Um botão elevado com ícone e texto.
``
***
### <h3 align=center> Tela de Cadastro e Login </h3>
> Para o desenvolvimento destas telas foi utilizadas:

* **nome, email, senha:** Variáveis para armazenar os valores dos campos de entrada.
* **Scaffold:** Estrutura base de layout que fornece a estrutura visual da tela.
* **backgroundColor:** Define a cor de fundo da tela.
* **Center:** Centraliza o conteúdo child.
* **SingleChildScrollView:** Permite que o conteúdo role se for maior que a tela.
* **Column:** Organiza os widgets em uma coluna.
* **Icon:** Exibe um ícone de usuário.
* **SizedBox:** Cria espaços verticais entre os widgets.
* **Text:** Exibe o texto "SEJA BEM VINDO(A)".
* **Card:** Um cartão com sombras e bordas arredondadas.
* **Padding:** Adiciona preenchimento ao redor do formulário.
* **Form:** Contém e gerencia os campos de entrada.
* **TextFormField:** Campos de entrada de texto.
* **validator:** Função para validar a entrada.
* **onSaved:** Função chamada ao salvar o formulário.
* **GestureDetector:** Detecta toques para navegar para a página de login.
* **ElevatedButton:** Botão que valida e salva o formulário, e navega para a página inicial se os dados forem válidos.

***

### <h3 align=center> Tela Home </h3>
> Para o desenvolvimento dessa tela foi utilizadas:

* **Home:** Um widget que possui estado, ou seja, pode ser reconstruído quando o estado muda.
* **createState:** Método que cria a instância do estado associada ao widget.
* **_selectedIndex:** Armazena o índice da aba selecionada no BottomNavigationBar.
* selecionada: Lista de eventos selecionados pelo usuário.
* **_onItemTapped:** Atualiza o índice selecionado e navega para as páginas de favoritos ou login conforme o índice.
* **AppBar:** Barra superior com título centralizado.
* **backgroundColor:** Define a cor de fundo da barra de navegação.
* **title:** Título da aplicação com estilo personalizado.
* **ListView.separated:** Lista de eventos com separadores entre os itens.
* **ListTile:** Widget que exibe os eventos.
* **leading:** Exibe o ícone do evento ou um CircleAvatar com ícone de verificação se o evento estiver selecionado.
* **onLongPress:** Adiciona ou remove o evento da lista de selecionados ao pressionar e segurar.
* **onTap:** Navega para a página de detalhes do evento ao tocar no evento.
* **BottomNavigationBar:** Barra de navegação inferior com três itens (Home, Favorita, LogOut).
* **currentIndex:** Índice do item atualmente selecionado.
* **onTap:** Chama o método _onItemTapped ao tocar em um item da barra.

***

### <h3 align=center> Tela Detalhes </h3>
> Para o desenvolvimento dessa tela foi utilizadas:

* **SingleChildScrollView:** Permite rolagem do conteúdo caso ele exceda a altura da tela.
* **Column:** Organiza os widgets verticalmente.
* **Image.asset:** Exibe a imagem do evento.
* **Text:** Exibe o nome, data, descrição (descri) e observações (obs) do evento com diferentes estilos.
* **Padding:** Adiciona espaçamento ao redor do texto.
* **ElevatedButton:** Botão estilizado para realizar a ação de abrir o site do evento selecionado
* **launchURL:** Permite que leve da aplicação para um link externo.