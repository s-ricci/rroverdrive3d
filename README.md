# Rogue Rush: Overdrive 3D — distribuzione

Canale di distribuzione dell'app: questo repository contiene **solo** il
manifesto `version.json` e gli APK pubblicati nelle release. I sorgenti del
gioco non sono pubblici.

- `version.json` — letto dall'app a ogni avvio per il controllo aggiornamenti.
- [Ultima release](https://github.com/s-ricci/rroverdrive3d/releases/latest) — APK installabile.

## Pubblicare un aggiornamento
1. Alza `VersionCode`/`VersionName` in `BuildInfo.cs` del progetto e compila l'APK.
2. Crea la release `vX.Y` allegando `RROverdrive3D.apk`.
3. Aggiorna `version.json` (stessi numeri, `apkUrl` della nuova release) e pusha su `main`.
