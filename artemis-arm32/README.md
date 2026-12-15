# Artemis Android — build ARM32 para Android TV

Este diretório contém o pipeline para compilar **o mesmo código-fonte do Artemis Android** em ARM de 32 bits (`armeabi-v7a`), destinado a TVs/TV boxes cujo Android userspace é 32-bit.

## Fonte usada

- Repositório original: https://github.com/ClassicOldSong/moonlight-android
- Branch original: `moonlight-noir`
- Commit fixado: `cac4b55ad8b118bdfa95fade6df1af7b9fa174fa`
- Variante: `nonRoot_game`
- ABI: `armeabi-v7a`
- NDK: `27.0.12077973`

O workflow clona o código original e seus submódulos diretamente. Não copia nem modifica a interface ou as funcionalidades do aplicativo. A compilação usa o variant de desenvolvimento para gerar um APK automaticamente assinado e instalável no teste; por isso o identificador do pacote fica `com.limelight.noirdebug`, evitando substituir uma instalação existente do Artemis.

## Gerar

Abra a aba **Actions** deste repositório e execute **Build Artemis ARM32 (Android TV)**. Também há execução automática quando um commit é enviado para a branch `artemis-arm32-build`.

O APK é publicado como artifact: `Artemis-20.2.6-nonRoot-game-ARM32`.

O workflow valida o ZIP do APK, confere que as bibliotecas nativas incluídas são ARM de 32 bits e exige a presença de `libmoonlight-core.so`.

> Nota: a assinatura de teste permite instalar o APK. Como o GitHub Actions usa uma máquina temporária, uma compilação posterior pode receber outra chave de debug; para atualizar sem desinstalar será necessário configurar uma chave de assinatura persistente em Secrets.
