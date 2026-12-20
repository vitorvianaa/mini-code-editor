# Mini Code Editor ✏️

> Editor de código minimalista para desktop, feito com **Electron** e **Node.js** para estudar a arquitetura de apps desktop com tecnologias web.

![Electron](https://img.shields.io/badge/Electron%2034-47848F?style=flat&logo=electron&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat)

## Funcionalidades

- Tema escuro com a fonte **Source Code Pro**
- Desfazer, refazer, recortar, copiar e colar
- Zoom do texto
- Troca da cor do texto pelo menu (amarelo, azul, laranja, rosa, roxo, verde)
- Janela "Sobre" modal

## Arquitetura

```text
main.js (processo principal) ──IPC──► preload.js (ponte segura) ──► render.js (interface)
  janelas e menus                       contextBridge                  editor
```

O processo principal cria as janelas e o menu. A interface só recebe o que o `preload.js` expõe, sem acesso direto ao Node.js, como recomenda a documentação de segurança do Electron.

## Como rodar

```bash
npm install
npm start
```

## Próximos passos

- Abrir e salvar arquivos (os itens já estão no menu, com atalhos)
- Realce de sintaxe
