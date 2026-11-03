# Treino Coluna - app Android

App que abre o site de treino (mobilidade em casa + academia) dentro do celular, sem internet.

## Gerar o APK no GitHub
1. Envie TODOS os arquivos desta pasta para um repositório novo no GitHub (incluindo a pasta `.github`).
2. Abra a aba **Actions** do repositório. O fluxo "Gerar APK" roda sozinho a cada envio.
3. Quando ficar verde, clique na execução e baixe **treino-coluna-apk** em "Artifacts".
4. Descompacte e instale o `app-debug.apk` no celular.

## Atualizar o treino
Troque o arquivo `app/src/main/assets/www/index.html` e envie de novo. O GitHub gera um APK novo.
