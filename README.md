# Croqui – Planta Baixa (Android)

App leve para desenhar croquis de planta baixa no tablet, com visual e facilitadores inspirados no AutoCAD:
paredes de 15 cm, modo ortogonal/diagonal, arcos, entrada de distância e ângulo, OSNAP, OTRACK,
grips para editar e exportação em PDF vetorial A4 com escala automática. Medidas em metros (2 casas).

O app é uma página HTML (`app/src/main/assets/index.html`) dentro de um WebView nativo; funciona 100% offline.

## Gerar o APK pelo GitHub (sem instalar nada no PC)

1. Crie um repositório no GitHub e envie **todo o conteúdo desta pasta** (inclusive a pasta oculta `.github`).
2. Abra a aba **Actions** do repositório. A execução **"Gerar APK"** começa sozinha a cada envio para `main`
   (ou clique em *Run workflow*).
3. Ao terminar (~3–5 min), abra a execução e baixe o artefato **croqui-planta-baixa-apk** (vem num .zip com o .apk dentro).
4. Para criar uma página de download com o APK anexado, crie uma *tag*, por exemplo `v1.0.0`:
   ```
   git tag v1.0.0
   git push origin v1.0.0
   ```
   O APK aparece em **Releases**.

## Instalar no tablet

Copie o `.apk` para o tablet, toque nele e permita **"Instalar apps desconhecidos"** para o app que você usou para abri-lo
(Arquivos, Chrome, Drive…). Requer Android 8.0 ou mais novo.

## Assinatura

- Sem configurar nada, o APK é assinado com a chave de desenvolvimento incluída (`app/croqui-dev.jks`).
  Todas as versões geradas têm a mesma assinatura, então as atualizações instalam por cima sem perder o desenho salvo.
- **Repositório público?** Qualquer pessoa poderia assinar um APK com essa chave. Para uso pessoal tudo bem; para
  distribuir, crie a sua chave e cadastre em *Settings → Secrets and variables → Actions*:

  | Secret | Conteúdo |
  |---|---|
  | `KEYSTORE_BASE64` | arquivo .jks em base64 (`base64 -w0 minha.jks`) |
  | `KEYSTORE_PASSWORD` | senha do keystore |
  | `KEY_ALIAS` | alias da chave |
  | `KEY_PASSWORD` | senha da chave |

  Para criar a chave (precisa do Java): `keytool -genkeypair -keystore minha.jks -alias croqui -keyalg RSA -keysize 2048 -validity 10000`
  > Ao trocar de chave, o Android exige desinstalar a versão anterior (exporte seus desenhos em .json antes).

## Compilar localmente (opcional)

Abra a pasta no **Android Studio** e use *Build → Build APK(s)*, ou, com Gradle 8.7+ e Android SDK instalados:
```
gradle assembleRelease
```
O APK fica em `app/build/outputs/apk/release/`.

## Uso no app

- **Salvar arquivo / PDF**: abre o seletor do Android para escolher onde gravar (Downloads, Drive…). Depois de salvar o PDF,
  ele oferece abrir num leitor.
- **Abrir arquivo**: carrega um croqui salvo em `.json`.
- **Voltar**: fecha painéis e encerra o comando atual antes de sair do app.
- O desenho atual fica salvo automaticamente no aparelho.

## Estrutura

```
.github/workflows/build-apk.yml   ← compila e publica o APK
app/build.gradle                  ← versão, assinatura, SDK (min 26 / alvo 34)
app/croqui-dev.jks                ← chave de desenvolvimento
app/src/main/AndroidManifest.xml
app/src/main/assets/index.html    ← o app (editar aqui)
app/src/main/java/.../MainActivity.java  ← WebView + salvar/abrir arquivos
app/src/main/res/                 ← ícone, cores, nome
```
