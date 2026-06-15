# Fluxos principais

## Fluxo 1 — Inscrição em evento

1. Visitante acessa a página de eventos.
2. Escolhe um evento publicado.
3. Preenche nome, e-mail, telefone e observações.
4. Sistema valida os dados.
5. Sistema salva a inscrição no banco.
6. Visitante recebe mensagem de confirmação na tela.
7. Administrador visualiza a inscrição no painel.

## Fluxo 2 — Administração de inscrições

1. Administrador acessa a área administrativa.
2. Visualiza a lista de inscrições.
3. Filtra por evento ou status.
4. Atualiza status da inscrição, se implementado.

## Fluxo 3 — Publicação de boletim

1. Administrador cadastra título, ano, número e data.
2. Informa ou faz upload do PDF.
3. Define status como publicado.
4. Boletim aparece na página pública.
5. Visitante visualiza ou baixa o PDF.

## Fluxo 4 — Boletim em Markdown, se implementado

1. Administrador ou equipe cria um arquivo `.md` baseado no template.
2. Sistema salva ou lê o conteúdo estruturado.
3. O conteúdo pode ser exibido no site.
4. Opcionalmente, o Markdown é convertido para PDF.
