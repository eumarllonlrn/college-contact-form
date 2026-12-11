# Fale conosco — Faculdade Horizonte

Página de contato para uma faculdade fictícia, desenvolvida com **HTML, CSS e JavaScript puros** (sem frameworks). O projeto começou como um exercício de front-end em que pratiquei marcação semântica, estilos responsivos e interatividade básica.

🔗 **Demonstração online:** https://eumarllonlrn.github.io/college-contact-form/

## Funcionalidades

- Formulário dividido em duas seções, **Sobre você** e **Sua mensagem**
- Validação nativa do navegador (campos obrigatórios, formato de e-mail e comprimento mínimo)
- Mensagens de erro exibidas apenas depois que o usuário interage com o campo e associadas a ele via `aria-describedby` para leitores de tela
- Seletor de perfil com opções em formato de chips (Futuro aluno, Aluno atual etc.)
- Contador de caracteres em tempo real no campo da mensagem
- Máscara automática de telefone no formato brasileiro `(00) 00000-0000`
- O texto do botão muda para “Enviando…” para evitar envios duplicados
- Página de agradecimento que cumprimenta o usuário pelo nome
- Layout responsivo (funciona bem em dispositivos móveis)
- Modo escuro automático que segue o tema do sistema
- Respeito à preferência de acessibilidade para reduzir movimentos

## Tecnologias

| Tecnologia | Finalidade |
| --- | --- |
| HTML5 | Estrutura semântica e validação do formulário |
| CSS3 | Propriedades personalizadas, Grid, Flexbox, `clamp()`, media queries e pseudoclasses |
| JavaScript | Tratamento de eventos, manipulação do DOM e `sessionStorage` |
| Google Fonts | Fraunces (títulos) e Inter (corpo do texto) |

## Estrutura do projeto

```
.
├── index.html          # Contact form page
├── thank-you.html      # Page shown after submission
├── css/
│   └── styles.css      # All styles
└── js/
    └── main.js         # Character counter, phone mask, and form submission
```

## Como começar

Não é necessário instalar nada.

1. Baixe ou clone o repositório
   ```bash
   git clone https://github.com/eumarllonlrn/college-contact-form.git
   ```
2. Abra `index.html` no navegador

> No VS Code, a extensão **Live Server** recarrega a página automaticamente a cada alteração.

## O que aprendi

### HTML

- Estruturei o formulário com tags **semânticas** como `<main>`, `<form>`, `<fieldset>` e `<legend>` para agrupar campos relacionados.
- Associei cada `<label>` ao campo correspondente com `for` e `id`. Isso melhora a acessibilidade e permite que o usuário clique no rótulo para dar foco ao campo.
- Organizei as opções de perfil em um `<fieldset>` próprio com `<legend>`, o recurso nativo para identificar um grupo de botões de opção.
- Associei cada mensagem de erro ao respectivo campo com `aria-describedby` para que leitores de tela anunciem a mensagem.
- Usei os tipos de campo adequados (`email`, `tel`, `radio` e `checkbox`) e atributos como `required`, `minlength`, `maxlength` e `autocomplete`. Assim, o próprio navegador valida os dados e ajuda o usuário no preenchimento.
- Aprendi a diferença entre usar `<br>` para criar espaçamento e controlar o espaçamento com CSS.

### CSS

- Organizei cores e tamanhos em **propriedades personalizadas** (`:root`), o que permite alterar o tema editando poucos valores.
- Implementei o **modo escuro** com `prefers-color-scheme` redefinindo apenas essas variáveis e desativei as transições com `prefers-reduced-motion`.
- Usei `:is()` para aplicar uma regra a vários seletores e `clamp()` para ajustar o tamanho do título à largura da tela.
- Usei **Grid** para posicionar os campos lado a lado e **Flexbox** para alinhar rótulos, chips e a caixa de seleção.
- Criei um layout **responsivo** com `@media`. Em dispositivos móveis, os campos ficam em uma coluna e o botão ocupa toda a largura.
- Estilizei os estados de interação `:hover`, `:focus-visible`, `:checked` e `:user-invalid`.
- Transformei os botões de opção em chips ocultando visualmente o campo e estilizando o `<span>` adjacente com o combinador `+`.
- **Aprendi bastante com um erro.** Esqueci um `;` e uma `}` em uma regra e todo o CSS abaixo dela parou de funcionar. Aprendi a conferir o fechamento das chaves e a prestar atenção aos avisos do editor.

### JavaScript

- Dividi o script em funções pequenas, com nomes claros (`formatPhone`, `saveName`, `retrieveName`, `setUpForm` e `setUpThankYouPage`), cada uma com uma única responsabilidade.
- Selecionei elementos com `getElementById` e `form.elements` e tratei as ações do usuário com `addEventListener`.
- Criei um **contador de caracteres** atualizado no evento `input`.
- Criei uma **máscara de telefone** com uma expressão regular (`/\D/g`) para manter apenas os dígitos antes de formatá-los.
- No envio, chamei `event.preventDefault()`, desativei o botão, salvei o nome em `sessionStorage` e redirecionei o usuário para a página definida no `action` do formulário.
- Usei `try/catch` para manter a página funcionando mesmo se o navegador bloquear o armazenamento.
- Aprendi a usar **um único arquivo JS em duas páginas**, verificando se cada elemento existe antes de usá-lo.

## Próximos passos

- [ ] Enviar os dados para um backend real ou um serviço de formulários (como Formspree)
- [x] Adicionar modo escuro com `prefers-color-scheme`
- [x] Associar as mensagens de erro aos campos com `aria-describedby`
- [x] Organizar o grupo de chips em um `<fieldset>` próprio
- [ ] Adicionar um botão para alternar manualmente entre os temas claro e escuro

## Autor

Desenvolvido por **Marllon Lorran** — [LinkedIn](https://www.linkedin.com/in/eumarllonlrn/) · [GitHub](https://github.com/eumarllonlrn)
