# 📚 Comunidade WebHub — Landing Page

Uma landing page simples criada com HTML e CSS com foco em aprendizado e treinamento. Este projeto é um exemplo prático para treinar responsividade, layout em Flexbox e organização de estilos. Ideal para estudantes e desenvolvedores iniciantes que querem entender como montar uma página única (single landing) com boa apresentação.

## 🎯 Objetivo

- Servir como material didático para estudos de front-end.
- Demonstrar técnicas básicas de layout, responsividade e uso de ícones animados (lord-icon).
- Ser uma base rápida para exercícios e pequenas customizações.

## ⚙️ Principais características

- Estrutura HTML simples (`index.html`).
- Estilos centralizados em `styles/style.css` e fontes em `styles/fonts.css`.
- Uso de Flexbox para layout principal (`.containerFlex`).
- Media queries para ajustar o layout em telas menores (ponto de corte: 1140px).
- Ícones animados via CDN do `lord-icon`.

## 🧭 Como visualizar localmente

Você pode abrir a página diretamente no navegador clicando duas vezes em `index.html`, ou servir via um servidor local (recomendado para testar iframes e recursos externos):

- Usando o Live Server do VS Code (recomendado): instale a extensão "Live Server" e clique em "Go Live".

- Usando Python (PowerShell / Terminal):

```powershell
# no diretório do projeto
python -m http.server 8000
# depois abra http://localhost:8000 no navegador
```

- Ou (Windows) abrir o arquivo localmente:

```powershell
# abre index.html no navegador padrão
Start-Process .\index.html
```

## 📦 Estrutura do projeto

```index.html
styles/
  ├─ style.css       # principais estilos
  └─ fonts.css       # import de fontes locais/externas
fonts/
img/
  ├─ logo-com-fundo.jfif
  └─ logo.jfif
README.md
```

## 📱 Notas sobre responsividade e problemas conhecidos

- Existe uma media query para `max-width: 1140px` que adapta o layout para tablets e celulares.
- Se notar overflow horizontal (barra de rolagem para a direita) em tablets, verifique regras que definem larguras fixas, por exemplo:
  - `.containerFlex { width: 1600px; }` pode causar overflow em telas menores. Recomenda-se sobrescrever essa largura dentro do media query com `width: 100%` ou usar `max-width` fixo e `margin: 0 auto` para centralizar.
- Em ajustes recentes foi aplicado `box-sizing: border-box` e `width: 100%` em alguns containers dentro do media query para evitar que o padding provoque overflow.

## 💡 Sugestões de melhorias (próximos passos)

- Substituir larguras fixas por `max-width` + `width: 100%` para melhor fluidez.
- Testar e ajustar `padding-top` no `#bannerInicial` para diferentes quebras de tela (ex.: 120px → 80px).
- Otimizar imagens (`img/`) para reduzir peso e melhorar tempo de carregamento.
- Adicionar meta tags de Open Graph para pré-visualização em redes sociais.
- Criar variantes de card com `grid` para facilitar layouts responsivos com várias colunas.

## 🤝 Contribuição

Este repositório é um material de aprendizado. Para sugestões ou correções:

1. Faça um fork.
2. Abra um pull request com as mudanças propostas.

## 🔒 Licença

Projetos de aprendizado — sinta-se livre para usar, modificar e estudar. Recomendo usar a licença MIT para projetos públicos. Coloque um `LICENSE` se desejar licenciar explicitamente.

---
