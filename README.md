# Titan Group — Central de Downloads

Página estática da central oficial de downloads da Titan Group.

## Estrutura
- `index.html`: página completa, responsiva e sem dependências externas.
- Catálogo inicial com filtros por Aplicativos, Engines, Ferramentas e Recursos.
- Itens aparecem como indisponíveis até que os arquivos oficiais e seus links sejam cadastrados.

## Publicação com GitHub Pages
1. Abra **Settings → Pages** neste repositório.
2. Em **Build and deployment**, selecione **GitHub Actions**.
3. O workflow em `.github/workflows/deploy-pages.yml` publica automaticamente a cada atualização da branch `main`.
4. Acompanhe o resultado na aba **Actions**.

## Integrar ao site oficial
Adicione um item **Downloads** à navegação do site oficial da Titan Group apontando para o endereço publicado pelo GitHub Pages. Se futuramente o site principal usar domínio próprio, a central pode receber um subdomínio ou ser incorporada como rota.

## Publicar um download
Antes de liberar um item:
1. Faça upload do instalador/arquivo para um serviço de distribuição confiável.
2. Verifique integridade, origem, permissões e compatibilidade do arquivo.
3. Atualize o card correspondente em `index.html` com nome, descrição, versão e link real.
4. Não publique links fictícios nem arquivos sem validação.

## Identidade visual
Interface em preto, grafite e prata, com layout responsivo, filtros e animações discretas de entrada. Sem bibliotecas ou dependências externas.