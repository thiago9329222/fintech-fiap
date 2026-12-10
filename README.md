# Fintech - Visão geral financeira

Atividade FIAP: **Muito estilo sem sofrimento e rede social dos desenvolvedores**.

Uma tela do projeto de controle financeiro automatizado, baseada no protótipo da Fase 2. Reúne saldo consolidado, receitas, despesas, cartão de crédito, extrato, categorias e contas bancárias. Os nomes de estabelecimentos e valores são demonstrativos, retomando os exemplos do protótipo.

## Como abrir

1. Extraia o ZIP por completo.
2. Abra `index.html` em um navegador atualizado.

Não é necessário instalar programas, iniciar servidor, executar comandos ou ter conexão com a internet para visualizar a página. Todos os estilos e a imagem estão em arquivos locais com caminhos relativos.

## Estrutura

- `index.html`: única tela, com HTML semântico, navegação por âncoras e informações acessíveis.
- `css/tailwind.css`: CSS do Tailwind 3.4.19 já gerado e incluído na entrega.
- `css/style.css`: identidade visual, gráfico decorativo e ajustes próprios do projeto.
- `assets/favicon.svg`: símbolo do Fintech, desenhado em SVG.
- `src/input.css`: diretivas de entrada do Tailwind.
- `tailwind.config.cjs`: indica o HTML que deve ser analisado na geração das classes.
- `package.json`: dependência e comando opcionais para regenerar o Tailwind.
- `LICENSE-Tailwind.txt`: licença do framework.

## Tecnologias e responsividade

HTML5, CSS3 e Tailwind CSS. Sem JavaScript, backend ou integração bancária nesta etapa.

O layout usa classes do Tailwind, como `grid`, `flex`, `gap-4`, `sm:grid-cols-2`, `md:grid-cols-2`, `lg:grid` e `xl:grid-cols-4`. A abordagem começa pelo celular e adiciona colunas e menu lateral conforme a largura aumenta. O extrato tem rolagem horizontal interna se necessário.

Os links levam às seções da mesma tela. A área “Sobre a conexão de contas” abre com o elemento nativo `details`. Os dados não mudam ao navegar: esta atividade implementa uma interface estática.

Os valores conferem: R$ 5.542,00 de entradas - R$ 606,76 de saídas = R$ 4.935,24 de saldo, partindo de R$ 0,00. Os saldos das duas contas também somam R$ 4.935,24.

## Regenerar o CSS (opcional, só para desenvolvimento)

Com Node.js e npm instalados, na pasta do projeto:

```bash
npm install
npm run build:css
```

Isso atualiza `css/tailwind.css` a partir das classes encontradas em `index.html`. Não edite o CSS gerado manualmente; altere o HTML ou o CSS próprio. O professor pode abrir a entrega sem executar esses comandos.

Referência técnica: https://tailwindcss.com/docs/installation/tailwind-cli

## Publicação e entrega

Crie um repositório **público** no GitHub e envie todos os arquivos desta pasta, preservando as subpastas. A atividade pede o repositório público; GitHub Pages é opcional.

Na plataforma FIAP ON, envie um ZIP com o projeto e um PDF contendo o link real e acessível do repositório. A publicação e esse PDF precisam estar concluídos antes da submissão.
