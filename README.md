# Login com Firebase em SwiftUI

App iOS de estudo com autenticação por e-mail e senha usando Firebase Authentication e SwiftUI.

## O que o app faz

- Cria conta e entra com e-mail e senha.
- Mantém a sessão: se já existe usuário logado, abre direto nas configurações. Se não, mostra a tela de login em tela cheia.
- Na tela de configurações, sai da conta ou apaga a conta.
- Mostra um alerta com a mensagem de erro do Firebase quando o login ou o cadastro falha.

## Estrutura

| Arquivo | Papel |
|---|---|
| `SwiftUIFireBaseApp.swift` | Inicializa o Firebase pelo `AppDelegate` |
| `Authentication/AuthenticationManager.swift` | Singleton com as chamadas ao Firebase Auth (criar, entrar, sair, apagar, redefinir senha) usando `async/await` |
| `Authentication/RootView.swift` | Decide entre a tela de login e o app conforme o usuário logado |
| `Authentication/SignInEmailView.swift` | Formulário de e-mail e senha com `ViewModel` (`ObservableObject`) |
| `Authentication/SettingsView.swift` | Sair e apagar a conta |

O `AuthenticationManager` já tem redefinição de senha, mas ela ainda não tem botão na interface.

## Como rodar

Precisa de Xcode 15 ou mais novo e iOS 17.2.

1. Crie um projeto no [console do Firebase](https://console.firebase.google.com), adicione um app iOS e ative o provedor **E-mail/senha** em Authentication.
2. Baixe o `GoogleService-Info.plist` e coloque na pasta `SwiftUIFireBase/SwiftUIFireBase`. Ele não está no repositório.
3. Abra `SwiftUIFireBase/SwiftUIFireBase.xcodeproj`. O Xcode baixa o Firebase pelo Swift Package Manager.
4. Rode no simulador.

## Tecnologias

Swift · SwiftUI · Firebase Authentication · Swift Package Manager
