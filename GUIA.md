# Guia: apps para a Mi Band 10

Como criar apps Vela (`.rpk`) para a Mi Band 10 que conversam com o celular pelo nosso Gadgetbridge.
Tudo aqui foi testado na pulseira; os erros que custaram tempo estão em **Armadilhas**.

## Como funciona

```
Pulseira (app .rpk, JS)  ⇄  Bluetooth  ⇄  Gadgetbridge Wearable Apps (repo gadgetbridge-wearable-apps)  ⇄  Android
```

- O Mi Fitness global **bloqueia** apps de terceiros na Band 10 (`Feature.THIRD_PARTY_APP` desligada).
  Por isso o Gadgetbridge faz o papel dele.
- O app na pulseira usa a API oficial `@system.interconnect`. Do outro lado, o Gadgetbridge
  responde pelo protocolo Xiaomi, comando **tipo 20**:

| Subtipo | Direção | O que é |
|---|---|---|
| 4 | celular → pulseira | abrir um app (`RpkLaunch`: pacote + página) |
| 6 / 7 | pulseira → celular / resposta | "o app do celular está aí?" → Gadgetbridge responde "conectado" |
| 8 | celular → pulseira | mensagem para o app (`RpkMessage`) |
| 9 | pulseira → celular | mensagem do app |

Código: `XiaomiRpkService.java` (ponte), `XiaomiMedsBridge.java` (Remédios),
`XiaomiTreinoBridge.java` (Treino), `XiaomiDietaBridge.java` (Dieta), proto em `wear_thirdparty_app.proto`.

## Criar um app novo

1. **Copie um app existente** (o `remedios/` é o mais simples) para uma pasta nova.
2. Troque no `src/manifest.json`:
   - `package` → `com.nsalgado.<nome>`
   - `name`, `versionName`, `versionCode` (sempre suba o `versionCode` ao reinstalar)
   - `designWidth` **212** (largura real da Band 10)
   - em `features`, declare **toda** API importada (`system.interconnect`, `system.vibrator`,
     `system.router`, `system.storage`, `system.device`...). Faltou uma → build falha com "missing feature".
3. Ícone: `src/common/logo.png`, 128×128. Os SVGs ficam em `icons/`; gere com
   `rsvg-convert -w 128 -h 128 icone.svg -o src/common/logo.png`.
4. Assinatura: a pasta `sign/` (com `debug/` e `release/`, cada uma com `private.pem` e `certificate.pem`)
   **não está no repositório**: é a chave privada de quem publica. Para compilar, gere a sua e use
   **a mesma em todos os apps** (o Gadgetbridge usa a impressão digital dela para abrir o app — ver
   `ZAPREPLY_FINGERPRINT` em `XiaomiRpkService.java`, que precisa ser trocada pela da sua chave):
   `openssl req -x509 -newkey rsa:2048 -nodes -keyout private.pem -out certificate.pem -days 36500 -subj "/CN=seu-nome"`.
5. Build: `npx aiot build` dentro da pasta (o `node_modules` é um link para o do `zapreply/`).
   Sai em `dist/com.nsalgado.<nome>.debug.<versão>.rpk`.

## Lado do celular (Gadgetbridge)

1. Crie `XiaomiXxxBridge.java` com `initialize()`, `dispose()` e `handleMessage(String)`.
2. Em `XiaomiRpkService.java`: instancie a ponte, chame `initialize/dispose`, roteie o pacote em
   `handleAppMessage` e inclua o pacote na lista que usa a impressão digital fixa (em `launchApp`).
3. Mensagens são **JSON em texto**. Padrão usado: o app manda `{type: 'sync'}` ao abrir e o celular
   responde com o estado completo (`{type: 'state', ...}`). Ações viram `{type: 'done'}`, `{type: 'goto'}` etc.
4. Estado que precisa sobreviver → arquivo JSON em `getFilesDir()` (ver `treino_state.json`).
5. Configurações do usuário → tela XML no hub **Meus apps** (`getMyAppsSettings` no `XiaomiCoordinator`).
   Listas que crescem (treinos, exercícios) usam slots fixos escondidos + uma pref com os ativos
   (`treino_slots`), controlados no `DeviceSpecificSettingsFragment`.
6. Para o celular mudar algo na pulseira na hora: escute a pref com `OnSharedPreferenceChangeListener`
   e mande o estado de novo.
7. Build: `./gradlew assembleWearableappsDebug` (precisa de JDK 21 e do SDK 37; se o Gradle não achar o JDK,
   passe `-Porg.gradle.java.installations.paths=<pasta do JDK 21>`).
   Instalar: `adb install -r app/build/outputs/apk/wearableapps/debug/app-wearableapps-debug.apk`.
   Reinstalar não apaga dados. Depois de instalar, refaça
   `adb shell dumpsys deviceidle whitelist +nodomain.freeyourgadget.gadgetbridge.wearableapps`.

## Instalar o app na pulseira

Sem computador: abra o `.rpk` no celular com o Gadgetbridge Wearable Apps ("Abrir com" ou "Compartilhar")
e toque em Instalar. Pelo `adb`, durante o desenvolvimento (o celular precisa estar **desbloqueado**):

```sh
D=/sdcard/Android/data/nodomain.freeyourgadget.gadgetbridge.wearableapps/files
adb shell svc power stayon usb                 # só durante a instalação
adb push dist/<app>.rpk $D/app.rpk
adb shell am start -S -n nodomain.freeyourgadget.gadgetbridge.wearableapps/nodomain.freeyourgadget.gadgetbridge.activities.install.FileInstallerActivity \
  -a android.intent.action.VIEW -d file://$D/app.rpk
# tocar em "Instalar" (ou: adb shell input tap 600 927)
adb shell svc power stayon false               # IMPORTANTE: tela acesa bloqueia as notificações do GB
```

Confirmação no log: `Got rpk install complete notification`. Use `-S` no `am start`, senão o
instalador reaproveita a tela anterior e reinstala o app errado.

## Design para a tela da Band 10

Tela 212×520, formato pílula, OLED. Não é web em miniatura.

- **Fundo `#000000`**, superfícies `#2c2c2e`, texto `#ffffff`, secundário `#8e8e93`.
  Destaques: verde `#30d158`, âmbar `#ffb020`, azul `#0a84ff`, vermelho `#ff453a`.
- Página: `width: 212px`, `padding: 30px 4px 0 4px`. Conteúdo com **204px** de largura.
- **Uma ação principal por tela**, botão grande de largura total (altura ~88–92px, `border-radius` metade da altura).
- **Fontes grandes:** títulos 28–36, texto 22–26, apoio 18–20. Abaixo de 16 não se lê no pulso.
- Listas repetidas: `<list bounces="true">` + `<list-item type="...">` com **altura fixa**,
  e a página com `height: 520px` para a lista ocupar o resto (`flex: 1`).
- Termine toda lista/tela com um item vazio de ~60px (`tail`) para o último item sair da curva de baixo.
- Voltar = **deslizar para a direita**: `@swipe="onRootSwipe"` na raiz, `e.direction === 'right'`.
  Trate também `onBackPress()` e engula o segundo evento (ver `leftWorkoutAt` no Treino), senão
  o app fecha junto. Nada de botão "Voltar".
- Anéis de progresso: `<progress type="arc">` com `start-angle: 0deg; total-angle: 360deg`,
  sobreposto por um `div` absoluto com o texto.
- Vibração forte = várias seguidas: `buzz(4)` (4× `mode: 'long'` a cada 900ms).
- Ícones de status: PNG pequenos em `src/common/` (ver `remedios/src/common`). **Nunca emoji.**

## Armadilhas (já custaram tempo)

- **Emoji fora do BMP (😂 👍) reinicia a pulseira.** O Gadgetbridge filtra (`stripUnsupportedChars`);
  nunca coloque emoji em texto do app.
- **`<scroll>` não funciona:** os fundos aparecem e os textos somem. Use `<list>` ou deixe a página rolar.
- **Largura automática quebra palavra por palavra** dentro de containers: dê `width` fixa aos textos e balões.
- **App pausa com a tela apagada.** Contadores não podem decrementar a cada segundo: guarde o horário
  de término e calcule (`restEndsAt`). Avisos com hora certa ficam no celular (`AlarmManager` / `Handler`),
  que abre o app (subtipo 4).
- **Teclado na tela** (componente NEORUAA) travou a pulseira; a ideia foi abandonada.
- **Widgets e "Exibir itens"** não aceitam apps de terceiros na Band 10.
- **O Gadgetbridge não tira print** da Band 10. Para ver a tela: foto com o celular.
- **Tela do celular acesa** = Gadgetbridge não manda notificações. Sempre volte o `stayon` para `false`.
- `aiot build` pede `hap-toolkit` se houver widget (`router.widgets`); sem widget, não precisa.

## Apps feitos

| App | Pasta | O que faz |
|---|---|---|
| ZapReply | `zapreply/` | responde WhatsApp pessoal com respostas prontas, histórico, sugestões, localização |
| Remédios | `remedios/` | lembretes em horário fixo, Tomei/Adiar/Pular, histórico do dia |
| Treino | `treino/` | treinos com séries, carga sincronizada, descanso no celular, resumo, CSV |
| Dieta | `dieta/` | meta de kcal, refeições com horário e kcal, Comi/Pular, calorias livres, CSV |
