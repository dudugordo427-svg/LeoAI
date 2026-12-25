# Gerar o APK

## Pelo GitHub Actions
1. Crie um repositório GitHub e envie todo o conteúdo desta pasta para a branch `main`.
2. Abra a aba **Actions**.
3. Selecione **Build Léo AI APK** e clique em **Run workflow** (ou aguarde o build após o push).
4. Quando terminar, abra a execução e baixe o artefato **LeoAI-debug-apk**.
5. Dentro do ZIP do artefato estará `app-debug.apk`.

O APK de debug é adequado para testes. Para distribuir publicamente, configure assinatura de release e revise permissões, privacidade e segurança.
