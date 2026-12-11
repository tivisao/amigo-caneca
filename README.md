# Amigo Caneca

Página do amigo secreto da empresa. Cada pessoa clica no próprio nome, cria uma senha na primeira vez e vê quem tirou. As senhas ficam numa planilha do Google Sheets, por meio de um Apps Script.

## Como funciona

- `index.html` é a página (GitHub Pages). O resultado do sorteio está nela **cifrado**: sem o código de cada pessoa, ninguém abre.
- O Apps Script (fora deste repositório) grava as senhas na planilha e, quando a senha confere, devolve o código que abre o resultado daquela pessoa.

## Configuração

1. Abra a planilha **Amigo Caneca – Senhas** no Google Sheets.
2. Vá em **Extensões > Apps Script**, apague o conteúdo e cole o arquivo `Code.gs` (enviado à parte, não vai para o GitHub).
3. **Implantar > Nova implantação**, tipo **App da Web**: executar como **Eu**, acesso **Qualquer pessoa**.
4. Autorize e copie a **URL do app da web** (termina em `/exec`).
5. Em `index.html`, a constante `API_URL` aponta para essa URL (troque se reimplantar com uma nova).
6. Em **Settings > Pages**, publique a branch `main` (pasta raiz).

## Esqueceu a senha?

A pessoa clica em **Esqueci minha senha** e o pedido aparece na coluna **Esqueceu a senha** da planilha. Para liberar, apague a senha dela na coluna **Senha**; na próxima vez ela cria outra.
