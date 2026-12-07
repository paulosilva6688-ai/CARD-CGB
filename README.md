# Gerador de Card CGB — Combate ao DEC

Gerador de cards em HTML para registrar ações preventivas e inspeções.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `CARD-CGB`).
2. Envie para a raiz do repositório os arquivos `index.html`, `README.md` e `.nojekyll`.
3. No repositório, acesse **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/(root)`, depois clique em **Save**.
6. Aguarde a publicação. O GitHub exibirá o endereço do site na seção **Pages**.

## Como usar

- Abra o endereço publicado pelo GitHub Pages.
- Edite os campos e os textos diretamente no card.
- Clique nos espaços de foto para adicionar imagens.
- Use **Baixar card PNG** para exportar uma imagem (requer internet para carregar a biblioteca de captura).
- Use **Imprimir / salvar PDF** para gerar um PDF pelo navegador.
- **Exportar dados** salva um arquivo JSON com os dados do card; **Importar dados** recupera esses dados.

## Observações

- O logotipo oficial fornecido foi incorporado ao `index.html`; não é necessário enviar o PNG do logo separadamente.
- Para atualizar o gerador, substitua o `index.html` no repositório e faça um novo commit.
- As fotos escolhidas pelo usuário são carregadas localmente no navegador. Para manter as fotos em outro dispositivo, exporte/guarde os dados e importe-os novamente.
