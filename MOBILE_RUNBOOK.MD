# MOBILE_RUNBOOK — GUIA PARA NOVA SESSÃO LLM (app mobile Moeda Local)

**Para quem:** agente LLM retomando o desenvolvimento do app mobile da Moeda Local (perfil social).
**Referência:** este arquivo é a fonte da verdade para o estado atual e os próximos passos do app mobile.
**Diretório de trabalho (todos os comandos):** `/home/lm/Documentos/Dev/www/moedalocal-perfil-social-mobile`

## O QUE É O PROJETO

O app mobile é um **wrapper Capacitor 9** que carrega a web app existente via WebView. **Não é uma reescrita nativa.** Toda a lógica da aplicação (login, wizard de perfil social, busca NC, relatórios) está no backend PHP/CodeIgniter 4; o app é apenas uma casca que aponta para `https://moedalocal.com.br`.

- `appId`: `com.moedalocal.perfilsocial`
- `appName`: `Moeda Local`
- URL do WebView: `https://moedalocal.com.br` (ver `server.url` em `capacitor.config.json`)

## REPOSITÓRIOS

| Repo | Caminho local | GitHub | Privacidade |
|------|---------------|--------|-------------|
| Web app (PHP/CI4) — oficial | `/home/lm/Documentos/Dev/www/moedalocal-perfil-social` | — (local, sem remote) | **Privado — contém segredos hardcoded** |
| App mobile (Capacitor) — este repo | `/home/lm/Documentos/Dev/www/moedalocal-perfil-social-mobile` | `MarcusRodriguesOS/moedalocal-perfil-social-mobile` | **Público** |

### Regra crítica: segredos

- O repositório mobile é **público**. NUNCA versionar segredos nele (chaves, .p12, keystore, tokens).
- O repositório web tem segredos de integração (Uber, reCAPTCHA, Telegram, Google Sheets) **hardcoded em `app/Config/Constants.php`** — nunca empurrar esse repo para GitHub público sem antes migrar para `.env` (plano em `CENTRALIZING_PLAN.MD`, fase 3.1).
- Segredos da assinatura iOS/Android vão **somente para GitHub Secrets** (neste repo), nunca em arquivo versionado.

## ESTADO ATUAL (atualizado em 01/12/2026)

| Item | Status |
|------|--------|
| Scaffold Capacitor 9 (android + ios) | DONE (commit `2f5e34b`) |
| CI Android — `assembleDebug`, artifact `android-apk` | DONE (funciona) |
| CI iOS — compila para simulador (iPad) | DONE (commit `46f9a09`) |
| Ícone do app (logo Moeda Local) | DONE (Android mipmaps + iOS appiconset; fonte: `~/Imagens/easyappicon-icons-1796166491730/`, gerado a partir de `molenew.svg` do site) |
| Viewport do webui (`public/index.html`) | DONE (`initial-scale=0.8` — elementos reduzidos) |
| APK debug baixado localmente | DONE (veja `apps/` abaixo) |
| Build de release Android (keystore) | **PENDENTE** |
| Signing iOS + build para store (.p12, provisioning profile) | **PENDENTE** |
| Publicação na Play Store / App Store | **PENDENTE** |
| Plugins nativos (ex.: push, biometria) | **FORA DO ESCOPO** (ver nota) |

### O que já funciona

- CI: push em `main` dispara o workflow `.github/workflows/mobile-build.yml` (Android + iOS em paralelo).
- Android: `assembleDebug` gera `android/app/build/outputs/apk/debug/*.apk`, upload como artifact `android-apk`.
- iOS: `xcodebuild ... -configuration Release` para `platform=iOS Simulator,device=iPad (10th generation)` valida a compilação do projeto Xcode.

### Artifacts locais (pasta `apps/`, não versionada)

- `apps/moeda_local.apk` — APK debug já baixado (testável em emulator/dispositivo).
- `apps/android-apk.zip` — zip do artifact do GitHub Actions.

## ARQUIVOS-CHAVE

| Arquivo | O que é |
|---------|---------|
| `capacitor.config.json` | Configuração do app: appId, appName, `webDir: ./public`, `server.url: https://moedalocal.com.br` |
| `.github/workflows/mobile-build.yml` | CI completa: jobs `android` e `ios`, incluído bloco comentado de assinatura iOS para store |
| `package.json` | Dependências Capacitor 9 (`@capacitor/cli`, `@capacitor/android`, `@capacitor/ios`) |
| `public/index.html` | `webDir` (conteúdo que o WebView carrega) |
| `android/` | Scaffold Android (gradle) — build via `./gradlew assembleDebug` em `android/` |
| `ios/App/App.xcodeproj` | Projeto Xcode (SPM, sem CocoaPods); scheme `App` |

## COMandos ÚTEIS

```bash
# Build local (necessário: Node >= 24 — Capacitor 9)
npm ci
npx cap sync android && (cd android && ./gradlew assembleDebug)
npx cap sync ios
cd ios/App && xcodebuild -project App.xcodeproj -scheme App -configuration Release \
  -destination "platform=iOS Simulator,device=iPad (10th generation)" build

# CI manual (dispara o workflow)
git push origin main   # ou via GitHub UI → Actions → workflow_dispatch
```

## PITFAS DO CI (já resolvidas — não refazer)

1. **Node 24**: Capacitor 9 requer `node-version: 24` no `setup-node` (antes era outro versão e falhava).
2. **`accept-android-sdk-licenses`**: deve ser booleano (`true`), não string.
3. **Runner iOS**: `macos-15` **só tem iPad no simulador** (sem iPhone). Destination fixo: `"platform=iOS Simulator,device=iPad (10th generation)"`.
4. **Destination**: sempre com chave=`valor` (`device=iPad (10th generation)`), não posição.
5. **Plan free**: GitHub Actions free = 2000 min/mês; o build iOS (macos) consome bastante — rode o CI apenas quando necessário.

## PRÓXIMOS PASSOS (ordem)

| # | Passo | Status |
|---|-------|--------|
| 1 | **Apple Developer Program** ($99/ano) — criar conta, gerar `.p12` e provisioning profile | PENDING |
| 2 | **GitHub Secrets iOS**: `APPLE_P12`, `APPLE_PROFILE` (base64), `CODE_SIGN_IDENTITY`, `CODE_SIGN_PASSWORD`, `PROVISIONING_PROFILE` | PENDING |
| 3 | **CI iOS com assinatura**: descomentar e ajustar o bloco comentado em `mobile-build.yml` (ver abaixo) → build `.ipa` | PENDING |
| 4 | **Android release**: criar keystore (local, **nunca versionar**), configurar `assembleRelease` em `android/app/build.gradle` com secret do keystore | PENDING |
| 5 | **Publicar na store** (App Store Connect / Play Store) | PENDING |

### Detalhes do passo 3 (assinatura iOS)

O bloco já está comentado em `.github/workflows/mobile-build.yml` (a partir da linha ~65). Para ativar:
1. Subir a conta Apple Developer (passo 1).
2. Gerar: certificado `.p12` + perfil de provisionamento.
3. Base64-encodear o `.p12` e o perfil; configurar os secrets listados no passo 2.
4. Descomentar o bloco, ajustar `PROVISIONING_PROFILE` e o estilo de assinatura (`development` → `adhoc` para produção), e rodar o CI.
5. Para distribuir via App Store: depois do `.ipa`, subir em App Store Connect (ou `appstore` CLI com `APPLE_APPSTORE_PASSWORD` como secret).

### Detalhes do passo 4 (keystore Android)

1. Gerar keystore local: `keytool -genkeypair -alias moedalocal -keyalg RSA -keysize 2048 -storetype PKCS12 ...` (o PKCS12 é o formato padrão atual).
2. **O keystore fica apenas local** (ou em GitHub Secrets como base64) — nunca versionar.
3. Configurar `android/app/build.gradle` (ou `build.gradle.kts`) com `signingConfig` + `buildTypes.release`, trocar `assembleDebug` por `assembleRelease` no CI.

## PROTOCOLO DE SESSÃO

1. **Uma sessão por objetivo.** Cada sessão executa exatamente 1 item da tabela "PRÓXIMOS PASSOS" (o primeiro `PENDING`).
2. **Commits descritivos**, em português, estilo: `ci: ...`, `chore: ...`, `feat: ...` (mesmo estilo dos commits atuais).
3. **1 commit por mudança lógico**; atualizar a tabela de status deste arquivo e commitar junto (`git add MOBILE_RUNBOOK.MD`).
4. **Falha:** não commitar; marcar o passo como `BLOCKED` na tabela e reportar ao usuário com o erro exato. A próxima sessão retoma esse passo.
5. **Nunca** `git reset --hard`, nunca force-push.
6. **Nunca** versionar segredos (`.p12`, keystore, tokens) — se algo aparecer como staged com segredo, `git rm --cached` e reavaliar.
7. Ao concluir todos os passos: atualizar a tabela de status (todos → `DONE`) e commitar.

### Prompt padrão para iniciar uma sessão

```
Continue o desenvolvimento do app mobile Moeda Local. Leia /home/lm/Documentos/Dev/www/moedalocal-perfil-social-mobile/MOBILE_RUNBOOK.MD. Execute apenas o primeiro passo com status PENDING da tabela "PRÓXIMOS PASSOS", seguindo o PROTOCOLO DE SESSÃO.
```
