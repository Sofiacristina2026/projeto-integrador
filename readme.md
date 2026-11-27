# Meu Portfólio Profissional — Sofia Cristina
## Sobre o projeto

Este projeto foi desenvolvido com o objetivo de apresentar um pouco sobre mim, meus interesses, minhas habilidades e alguns dos conhecimentos que venho adquirindo durante meus estudos na área de Tecnologia da Informação (TI).

A ideia de criar este portfólio surgiu da vontade de ter um espaço próprio para apresentar minha personalidade, meus hobbies e meus projetos. Como sou uma pessoa que possui muitos hobbies e interesses diferentes, achei interessante reunir um pouco de tudo isso em um único lugar.

Tenho vontade de seguir futuramente na área da moda, por isso passo boa parte do meu tempo costurando, explorando novas ideias e assistindo a aulas online para aprender coisas novas. Porém, também gosto de outras atividades, como leitura, crochê, bordado, culinária e esportes.

Pensando nisso, decidi criar uma página de wishlist dentro do meu portfólio, especialmente para organizar os livros que já li e aqueles que ainda quero ler. Assim, consigo acompanhar minhas leituras e organizar melhor meus interesses e meu tempo.

## Identidade visual

Escolhi o rosa como cor principal porque gosto da sensação de leveza que ele transmite e acredito que combina bastante com minha personalidade.

Minha intenção foi criar um ambiente delicado, agradável e organizado, utilizando principalmente tons de rosa pastel.

Inicialmente, pensei em utilizar letras pretas para criar um contraste maior, mas achei que isso poderia quebrar um pouco a harmonia da paleta de cores. Por esse motivo, optei por utilizar o branco em alguns elementos, trazendo mais leveza e mantendo a identidade visual do projeto.

Cada escolha de cor e organização foi pensada para que o site tivesse uma aparência que realmente representasse um pouco de mim.

## Minha Wishlist

Dentro do portfólio, desenvolvi uma página dedicada à organização das minhas leituras.

Nela, posso:

- Adicionar novos livros.
- Informar o nome do livro e do autor.
- Classificar os livros entre já lidos e livros que quero ler.
- Adicionar avaliações de uma a cinco estrelas.
- Escrever observações sobre cada leitura.
- Editar as informações cadastradas.
- Excluir livros que não desejo mais manter na lista.

Para armazenar as informações, utilizei o `LocalStorage`, que permite manter os livros salvos no próprio navegador, mesmo depois de fechar e abrir a página novamente.

## Tecnologias utilizadas

Durante o desenvolvimento, utilizei as seguintes tecnologias:

- `HTML5`: responsável pela estrutura e organização das páginas.
- `CSS3`: utilizado para a estilização, cores, posicionamento dos elementos e responsividade.
- `JavaScript`: responsável pelas funcionalidades da wishlist, como adicionar, editar, excluir e organizar os livros.
- `LocalStorage`: utilizado para armazenar os livros diretamente no navegador.

## Melhorias e segurança do projeto
Realizei algumas melhorias no meu portfólio com o objetivo de torná-lo mais organizado, acessível e seguro.

Adicionei uma política de segurança de conteúdo (`Content Security Policy`), que ajuda a controlar o carregamento de recursos da página e restringe conteúdos externos não autorizados.

Também utilizei os atributos `rel="noopener noreferrer"` no link do GitHub, evitando que a página aberta em outra aba tenha controle sobre a página original.

Adicionei descrições alternativas nas imagens utilizando `alt`, melhorando a acessibilidade.

Além disso, fiz ajustes no CSS para evitar que textos grandes ultrapassem os limites da página, melhorei a navegação pelo teclado e adicionei a rolagem suave entre as seções.

### Melhorias de segurança da Wishlist
Realizei melhorias na segurança e na validação dos dados da minha página de wishlist. Adicionei limites de caracteres nos campos de cadastro para evitar o preenchimento de informações excessivamente grandes.

Também implementei validações para conferir se os dados inseridos e armazenados são válidos. Utilizei `try/catch` para tratar possíveis erros no armazenamento local e `Array.isArray()` para verificar se os dados carregados estão no formato correto.

Outra melhoria importante foi a utilização de `textContent` na exibição das informações dos livros, evitando que textos digitados sejam interpretados como códigos HTML.

Também adicionei verificações nos índices utilizados para editar e excluir livros, evitando operações em registros inexistentes.

Por fim, implementei uma política básica de segurança de conteúdo (`CSP`) e melhorias de acessibilidade, mantendo o funcionamento das opções de adicionar, editar e excluir livros.

## Estrutura do projeto
![alt text](image.png)

