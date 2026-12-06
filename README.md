# Verificação — Demonstração educativa

Página-interstício de "verificação de acesso" construída como **exercício de front-end**.
Serve para estudar HTML/CSS/JavaScript: estado de um controlo, animação com `setInterval`,
barra de progresso e redirecionamento com `window.location`.

## O que faz

1. Mostra uma caixa "Continuar para o site".
2. Ao marcar (rato ou teclado: Espaço/Enter), apresenta uma animação de verificação com barra de progresso.
3. No fim, encaminha para o site público do **Jornal de Angola** (`https://www.jornaldeangola.ao/`),
   com um link manual de recurso caso o redirecionamento automático não ocorra.

## Natureza do projeto (importante)

- É uma **demonstração didática**, identificada como tal na própria página.
- **Não** imita a Cloudflare, o Google reCAPTCHA nem qualquer fornecedor real — o desenho é original.
- **Não** recolhe dados, não tem campos de palavra-passe e não faz qualquer verificação real.
- **Não** se faz passar pelo Jornal de Angola; apenas encaminha para o site oficial.

Não utilizes este padrão para disfarçar redirecionamentos ou enganar utilizadores.

## Como usar

Abre `index.html` num navegador. Não tem dependências.

## Estrutura

```
.
├── index.html
└── README.md
```
