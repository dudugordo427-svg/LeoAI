# Léo AI — protótipo Android

Projeto inicial em Kotlin + Jetpack Compose.

## O que já está implementado
- Interface inicial futurista.
- Solicitação de permissão de microfone.
- Reconhecimento de fala em português brasileiro quando o usuário toca no botão.
- Resposta falada com Text-to-Speech do Android.
- Resposta provisória local para validar o fluxo de áudio.

## O que ainda não está implementado
- Integração com GPT.
- Login OpenAI / OAuth.
- Ativação contínua por palavra-chave com tela bloqueada.
- Serviço de primeiro plano para áudio e mecanismo local de wake-word.
- Histórico persistente e sincronização de conta.

## Abrir o projeto
Abra a pasta `LeoAI_Android` em um ambiente compatível com Android Gradle Plugin 8.7.3, Kotlin 2.0.21 e JDK 17. Sincronize o Gradle e execute no aparelho/emulador.

## Segurança e autenticação
Não coloque uma chave OpenAI dentro do APK. Aplicativos móveis podem ser inspecionados e uma chave embutida pode ser extraída. A integração de produção deve passar por um backend seguro.

O recurso “Sign in with ChatGPT” não é um OAuth público genérico disponível para qualquer aplicativo. A disponibilidade atual é limitada a parceiros e integrações participantes. Portanto, este protótipo não pede senha do ChatGPT e não simula login.

## Próxima etapa
Definir um fluxo de autenticação suportado e um backend por usuário antes de conectar a API.
