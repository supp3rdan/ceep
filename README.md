# Ceep: bloco de notas em React

Bloco de notas para criar e apagar notas com título e texto. Feito no curso de React da Alura, com componentes de classe.

![Demonstração do bloco de notas](src/assets/img/blocoNotas.gif)

## Funcionalidades

- Criar nota com título e texto
- Exibir as notas em cartões
- Apagar uma nota pelo ícone de lixeira

As notas ficam só no estado do React e somem ao recarregar a página.

## Tecnologias

- React 17 (componentes de classe, `state` e `props`)
- Create React App
- CSS por componente
- SVG importado como componente (ícone de apagar)

## Como rodar

Pré-requisitos: Node.js e Yarn.

```bash
git clone https://github.com/supp3rdan/ceep.git
cd ceep
yarn
yarn start
```

A aplicação abre em `http://localhost:3000`.

## Estrutura

```
src/
├── App.js                     # estado com a lista de notas
├── components/
│   ├── FormularioCadastro/    # formulário de nova nota
│   ├── ListaDeNotas/          # lista de cartões
│   └── CardNota/              # cartão com botão de apagar
└── assets/                    # CSS, imagens e GIF de demonstração
```

## O que eu aprendi

- Componentes de classe, `state` e `setState`
- Passar dados e funções entre componentes por `props`
- Tratar eventos de formulário no React
