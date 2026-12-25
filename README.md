# Sniffer Bluetooth LE sur dongle `ub_ble_scanner` (nRF52832)

Transforme un dongle USB `ub_ble_scanner` en sniffer Bluetooth Low Energy pour Wireshark, avec le firmware nRF Sniffer 4.1.1 de Nordic corrigé pour cette carte et une version fiabilisée de son plugin.

> **In English:** Nordic's nRF Sniffer 4.1.1 firmware locks up on `ub_ble_scanner` nRF52832 dongles because it enables the DC/DC converter, whose external inductors are not fitted. This repository provides a patched firmware that stays on the LDO, and a more reliable version of the Wireshark plugin. Documentation is in French.

## Le problème, la solution

| | D'origine | Ici |
|---|---|---|
| Firmware | Plante au démarrage : il active un convertisseur DC/DC dont les bobines ne sont pas montées | Reste sur le régulateur LDO ([détails](docs/firmware.md)) |
| Plugin Wireshark | Perd plus de 80 % des paquets avec `tshark`, ne signale pas un débranchement | Corrigé, avec suivi d'un appareil en ligne de commande ([détails](docs/plugin.md)) |

**Testé** sous Windows 11 avec Wireshark 4.6.10 et Python 3.15. Les autres systèmes n'ont pas été testés.

## Démarrage

1. Flasher le dongle avec une sonde J-Link : [docs/firmware.md](docs/firmware.md#flasher-un-dongle). **Lire l'avertissement avant de commencer.**
2. [Installer le plugin](#installer-le-plugin) dans Wireshark.
3. [Lancer une capture](#utilisation).

## Installer le plugin

Il faut Wireshark et Python 3. Lancer ces commandes depuis la racine du dépôt.

```powershell
py -3 -m pip install -r wireshark\extcap\requirements.txt
```

```powershell
New-Item -ItemType Directory -Force "$env:APPDATA\Wireshark\extcap" | Out-Null; Copy-Item wireshark\extcap\* "$env:APPDATA\Wireshark\extcap" -Recurse -Force
```

Vérification, dongle branché et Wireshark fermé :

```powershell
& "$env:ProgramFiles\Wireshark\tshark.exe" -D
```

La liste doit contenir `nRF Sniffer for Bluetooth LE COMx`.

Pour le profil : copier `wireshark\Profile_nRF_Sniffer_Bluetooth_LE` dans `%APPDATA%\Wireshark\profiles`, puis le choisir dans *Edit > Configuration Profiles*.

## Utilisation

1. Brancher le dongle en USB, puis ouvrir Wireshark.
2. Double-cliquer sur **nRF Sniffer for Bluetooth LE COMx**.
3. Pour suivre une connexion, choisir l'appareil dans la liste **Device** *avant* qu'il se connecte.

Si l'interface n'apparaît pas, appuyer sur **F5**. Si la liaison est chiffrée, il faut capturer l'appairage ou fournir la clé.

### Suivre un appareil sans ouvrir Wireshark

Remplacer `COMx` et `comx` par le port du dongle, `4.6` et `4_6` par la version de Wireshark, puis `MonAppareil` par le nom ou l'adresse de l'appareil :

```powershell
& "$env:ProgramFiles\Wireshark\tshark.exe" -i COMx-4.6 -o "extcap.comx_4_6.device:MonAppareil" -a duration:30 -w capture.pcapng
```

| Valeur | Effet |
|---|---|
| `MonAppareil` | Recherche par nom complet, sans tenir compte des majuscules |
| `AA:BB:CC:DD:EE:FF` | Recherche par adresse |
| `AA:BB:CC:DD:EE:FF public` (ou `random`) | Suivi immédiat, même si l'appareil n'est pas encore allumé |
| vide | Tous les appareils |

Sans type d'adresse, la recherche s'arrête avec un message après 30 s. Seuls les paquets de l'appareil choisi sont enregistrés.
Le même réglage existe dans Wireshark, dans les options de l'interface : **Device to follow**. Wireshark le garde en mémoire ; le vider pour revoir tous les appareils.

N'écouter que ses propres appareils, ou ceux pour lesquels on a une autorisation.

## Dépannage

| Symptôme | À faire |
|---|---|
| Sniffer absent de la liste | F5, puis débrancher et rebrancher l'USB |
| « Access denied » sur le port COM | Fermer l'autre programme qui l'utilise (souvent Wireshark) |
| Fonctionne seulement avec le J-Link | Firmware d'origine : [flasher la version `sans_dcdc`](docs/firmware.md#flasher-un-dongle) |

Journal du plugin : `%APPDATA%\Nordic Semiconductor\Sniffer\logs\log.txt`

Ce journal peut contenir des clés de chiffrement en clair : le relire avant de le partager.

## Contenu du dépôt

```text
firmware/                 Firmware corrigé, firmware d'origine et scripts J-Link
wireshark/
  extcap/                 Plugin corrigé, à installer
  extcap_original/        Plugin Nordic d'origine, pour comparer ou revenir en arrière
  Profile_nRF_.../        Profil d'affichage Wireshark (facultatif)
docs/
  materiel.md             Puce, brochage, pastilles, câblage J-Link
  firmware.md             Cause de la panne, correction, flashage
  plugin.md               Corrections du plugin et mesures
```

## Licence

| Contenu | Licence |
|---|---|
| Documentation, scripts J-Link et corrections apportées au plugin et au firmware | [MIT](LICENSE) |
| Firmware, plugin et profil Wireshark 4.1.1 de Nordic, y compris dans les versions modifiées | [Licence de l'archive Nordic](LICENSE-Nordic.txt), et celle en tête des fichiers Python qui en portent une |

Le plugin et le firmware peuvent tous deux être modifiés et redistribués, à ces conditions :

- **Fichiers Python :** garder l'en-tête Nordic de ceux qui en portent un. Il autorise la modification, mais réserve l'usage aux puces Nordic.
- **Firmware `.hex` :** garder `LICENSE-Nordic.txt`. Cette licence dit s'appliquer à tous les fichiers de l'archive 4.1.1, donc aussi au firmware.

L'en-tête des fichiers Python interdit par ailleurs de modifier les logiciels fournis sous forme binaire *sous cette même licence*. Cela ne vise pas les fichiers Python, qui sont du code source. Ce dépôt considère que cela ne vise pas non plus le firmware, couvert par la licence de l'archive ; Nordic ne l'a pas confirmé.

Les modifications sont décrites dans [docs/firmware.md](docs/firmware.md) et [docs/plugin.md](docs/plugin.md). Ce projet n'est ni affilié à Nordic ni approuvé par Nordic.
