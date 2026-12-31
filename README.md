# Academia Interação

[![Página inicial do site Academia Interação, com menu laranja e banner de spinning](https://s0.wp.com/mshots/v1/https%3A%2F%2Fsilviocalixto.github.io%2FAcademia%2F?w=1280)](https://silviocalixto.github.io/Academia/)

Fiz este site como um estudo de front-end, imaginando a página institucional de uma academia. Queria sair um pouco dos exercícios de uma tela só e montar algo com cara de site completo: várias páginas ligadas pelo menu, uma galeria de modalidades e um formulário de contato funcionando com PHP.

Na página inicial coloquei um banner e um artigo sobre hábitos saudáveis. Depois vêm a página sobre a academia, a galeria — com crossfit, muay thai, funcional, zumba, boxe, spinning, natação, pilates, yoga e musculação, usando lightbox para ampliar as fotos — e a página de contato. É nela que entra o único pedaço de back-end do projeto: ao enviar o formulário, o `envia.php` monta a mensagem, tenta dispará-la com a função `mail()` do PHP e leva a pessoa para a página de agradecimento.

Trabalhei com HTML e CSS puros (`css/style.css`), a biblioteca Lightbox com jQuery para a galeria e PHP só nesse envio do formulário. Foi um bom exercício para juntar, num projeto só, a parte visual com um primeiro contato com o lado do servidor.

## Como abrir

As páginas abrem direto no navegador a partir do `index.html`. Para testar o formulário de contato, sirva a pasta com um servidor PHP:

```bash
php -S localhost:8000
```

O envio em si depende da configuração de e-mail do servidor, então em ambiente local ele pode não completar — o caminho do formulário, da página de contato até a de agradecimento, dá para acompanhar mesmo assim.

---

Silvio Calixto da Silva — [LinkedIn](https://www.linkedin.com/in/silviocalixto/)
