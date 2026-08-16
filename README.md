# Mario Bros - Serviços de Encanamento

Landing page inspirada no universo de Mario e Luigi, desenvolvida para apresentar serviços de encanamento e facilitar o contato de clientes por formulário ou WhatsApp.

O projeto foi criado com HTML, CSS e JavaScript, apresentando vídeo de fundo, formulário interativo, máscara de sobreposição e layout responsivo.

## Demonstração

A página possui:

- Apresentação dos serviços de encanamento.
- Vídeo reproduzido automaticamente no fundo.
- Formulário para solicitação de orçamento.
- Máscara de fundo ao abrir o formulário.
- Botão flutuante de contato pelo WhatsApp.
- Layout adaptado para computadores, tablets e celulares.
- Envio dos dados do formulário através do Formcarry.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- Formcarry
- WhatsApp API

## Funcionalidades

### Formulário de contato

Ao clicar no botão **Entre em Contato**, o formulário aparece sobre o conteúdo da página.

O formulário permite informar:

- Nome
- E-mail
- Descrição do problema

Os dados são enviados utilizando o serviço Formcarry.

### Máscara de fundo

Quando o formulário é aberto, uma máscara escura é exibida sobre a página para destacar o formulário.

Ao clicar na máscara, o formulário é fechado.

### Contato pelo WhatsApp

O botão flutuante do WhatsApp abre uma nova aba com uma mensagem de atendimento previamente configurada.

### Layout responsivo

O projeto utiliza media queries para adaptar os elementos a diferentes tamanhos de tela, proporcionando uma melhor experiência em:

- Computadores
- Tablets
- Smartphones

## Estrutura do projeto

```text
Projeto Mario/
├── assets/
│   ├── backgroud.jpeg
│   ├── logo-header.png
│   ├── logo.png
│   ├── luigi.png
│   ├── mario.png
│   ├── video.mp4
│   └── whatsapp.png
├── index.html
├── scripts.js
├── style.css
└── README.md
```

## Como executar o projeto

1. Clone este repositório:

```bash
git clone URL-DO-SEU-REPOSITORIO
```

2. Entre na pasta do projeto:

```bash
cd Projeto-Mario
```

3. Abra o arquivo `index.html` no navegador.

Você também pode executar o projeto utilizando a extensão **Live Server** no Visual Studio Code:

1. Instale a extensão Live Server.
2. Clique com o botão direito sobre `index.html`.
3. Selecione **Open with Live Server**.

## Código JavaScript principal

O JavaScript controla a abertura e o fechamento do formulário:

```js
const formulario = document.querySelector(".formulary");
const mascara = document.querySelector(".mascara-formulario");

function mostrarForm() {
    formulario.style.left = "50%";
    formulario.style.transform = "translateX(-50%)";
    mascara.style.visibility = "visible";
}

function esconderForm() {
    formulario.style.left = "-340px";
    formulario.style.transform = "translateX(0)";
    mascara.style.visibility = "hidden";
}
```

## Melhorias futuras

- Validar os campos antes do envio.
- Exibir uma mensagem de confirmação após o envio.
- Criar navegação funcional no cabeçalho.
- Adicionar animações ao abrir e fechar o formulário.
- Melhorar a acessibilidade dos elementos.
- Publicar o projeto utilizando GitHub Pages.

## Autor

Desenvolvido por **José Guilherme Alves**.

- [GitHub](https://github.com/Guilherme00212)
- [LinkedIn](https://www.linkedin.com/in/josé-guilherme-alves0012)

## Aviso

Este é um projeto educacional inspirado no universo de Mario Bros. As marcas, personagens e imagens relacionadas pertencem aos seus respectivos proprietários e são utilizadas apenas para fins de estudo e demonstração.

## Licença

Este projeto pode ser utilizado para fins educacionais e de aprendizado.
