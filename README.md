# West Coast Motors

Uma concessionária fictícia em formato de site, com navegação inspirada nos menus de jogos dos anos 2000, especialmente *GTA: San Andreas*. O projeto reúne um catálogo de carros, consulta de detalhes e uma simulação de financiamento.

> **Projeto demonstrativo:** veículos, quilometragens e preços são fictícios. Não há vendas ou financiamentos reais.

## O que dá para fazer

- **Explorar o estoque:** visualizar veículos com categoria, ano, quilometragem e preço.
- **Buscar e filtrar:** pesquisar pelo nome e selecionar Esportivo, SUV ou Sedan.
- **Ver detalhes:** abrir as informações de um veículo e levar seu valor ao simulador.
- **Simular financiamento:** informar o preço, a entrada e o prazo de 24, 36, 48 ou 60 parcelas.
- **Navegar pelo menu:** usar mouse ou teclado e ativar/desativar os efeitos sonoros da interface.
- **Acessar pelo celular:** layout adaptado para telas menores.

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| HTML5 | Estrutura das páginas |
| CSS3 | Layout, responsividade e animações |
| JavaScript | Navegação, filtros e cálculos |
| Web Audio API | Efeitos sonoros gerados no navegador |

A aplicação funciona no navegador, sem backend, banco de dados ou instalação de dependências.

## Como executar

1. Baixe o repositório ou clone com `git clone https://github.com/brunorobertocataneo/loja-de-carros.git`.
2. Entre na pasta do projeto.
3. Abra o arquivo `index.html` em um navegador moderno.

Como o site carrega imagens, fontes e estilos externos, é recomendável ter conexão com a internet.

## Como usar

1. Passe pela abertura ou use **Pular abertura**.
2. No menu principal, selecione **Estoque**.
3. Experimente a pesquisa ou o filtro por categoria.
4. Clique em **Ver detalhes** e depois em **Simular financiamento**, se quiser usar o preço daquele carro.
5. Ajuste a entrada e o número de parcelas e clique em **Simular**.

**Atalhos:** as setas para cima/baixo, Enter e Esc participam da navegação; alguns atalhos dependem de onde está o foco na página.

### Sobre o simulador

O cálculo utiliza uma **taxa fixa ilustrativa de 1,5% ao mês**, sem taxas adicionais. A parcela exibida é uma estimativa matemática, **não** uma proposta de crédito. O resultado não considera CET, seguros, tributos ou condições de uma instituição financeira.

## Publicação pelo GitHub Pages

Em **Settings → Pages**, selecione **Deploy from a branch** e configure a branch `main` com a pasta `/ (root)`. Salve a configuração e consulte a URL exibida pelo próprio GitHub após a publicação.

O projeto já tem o `index.html` na raiz, por isso não exige uma etapa de build.

## Estrutura atual

```text
loja-de-carros/
├── index.html   # Estrutura, estilos, dados demonstrativos e scripts
└── README.md    # Documentação
```

## Referências e créditos

- Interface inspirada na estética de menus clássicos de videogames.
- Referência do menu: [J33sus/GTA-SA-Menu](https://github.com/J33sus/GTA-SA-Menu).
- Imagens ilustrativas carregadas do [Unsplash](https://unsplash.com/).
- Algumas fontes e imagens de interface são carregadas externamente a partir do projeto de referência.

Este projeto é independente, não utiliza arquivos originais do jogo distribuídos neste repositório e **não possui vínculo com a Rockstar Games**.
