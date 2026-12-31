# Academia Interação

Site institucional de uma academia fictícia, criado como estudo de front-end com um toque de PHP no formulário de contato.

As páginas são: início (`index.html`, com banner e artigo de hábitos saudáveis), sobre (`sobre.html`), galeria de modalidades (`galeria.html` — crossfit, muay thai, funcional, zumba, boxe, spinning, natação, pilates, yoga e musculação, com lightbox nas fotos) e contato (`contato.html`). Ao enviar o formulário, o `envia.php` monta a mensagem e tenta dispará-la com a função `mail()` do PHP, levando à página `obrigado.html`.

## Stack

- HTML e CSS (`css/style.css`)
- JavaScript apenas via biblioteca Lightbox (com jQuery), em `js/`
- PHP somente no envio do formulário de contato (`envia.php`)

## Como abrir

As páginas abrem direto no navegador a partir do `index.html`. Já o formulário de contato só funciona servindo a pasta em um servidor com PHP e envio de e-mail configurado:

```bash
php -S localhost:8000
```

Mesmo assim, o `mail()` depende da configuração do servidor — em ambiente local, o envio tende a falhar.

## Estado do projeto

Estudo de layout, sem manutenção ativa. Parte do texto ainda é placeholder (o artigo da página inicial é lorem ipsum), então trate o conteúdo como demonstração visual, não como site de uma academia real.

Autor: Silvio Calixto da Silva — [LinkedIn](https://www.linkedin.com/in/silviocalixto/)
