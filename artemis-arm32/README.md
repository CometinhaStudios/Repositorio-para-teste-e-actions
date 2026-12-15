# Artemis Android — build ARM32 para Android TV

Este pipeline compila **o mesmo código-fonte do Artemis Android** em ARM de 32 bits (`armeabi-v7a`), para TVs/TV boxes cujo Android userspace é 32-bit.

## Fonte original

- Repositório: https://github.com/ClassicOldSong/moonlight-android
- Branch: `moonlight-noir`
- Commit fixado: `cac4b55ad8b118bdfa95fade6df1af7b9fa174fa`
- Variante: `nonRoot_gameRelease`
- ABI: `armeabi-v7a`
- Versão: `20.2.6` (versionCode 57)
- Nome no launcher: `Artemis (Game)`
- Application ID: `com.limelight.noir`

**Importante:** o build type `debug` dessa fonte usa a marca Diana. Este pipeline compila `release`, que usa Artemis. Para permitir instalação do build local, a variante release é temporariamente assinada com a chave debug gerada no runner; ela não usa a chave privada de assinatura do mantenedor original.

## Gerar

Abra **Actions** e execute **Build Artemis ARM32 (Android TV)**. O workflow também inicia automaticamente quando há commit na branch `artemis-arm32-build`.

Artifact: `Artemis-20.2.6-nonRoot-game-ARM32`.

A validação confere nome/pacote Artemis, integridade do APK, bibliotecas nativas exclusivamente ARMv7 e a presença de `libmoonlight-core.so`.
