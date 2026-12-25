# Firmware

[← Retour au README](../README.md)

## Pourquoi il est corrigé

Au démarrage, le firmware d'origine active le convertisseur DC/DC interne du nRF52832. Celui-ci a besoin de deux bobines externes entre les broches DCC et DEC4, et leurs emplacements sont vides sur cette carte. La puce plante (LOCKUP) et n'envoie plus rien : Wireshark ne la voit pas.

Une sonde J-Link qui maintient le mode debug masque le défaut, ce qui rend la panne trompeuse.

| DC/DC | Mode debug | Résultat |
|---|---|---|
| Actif | Coupé | Muet |
| Coupé | Coupé | Fonctionne |
| Actif | Maintenu | Fonctionne |

La correction remplace l'instruction qui écrit `DCDCEN` par deux `NOP` :

| Adresse | Avant | Après |
|---|---|---|
| `0x5EF4` | `C1 F8 78 35` | `00 BF 00 BF` |

La puce utilise alors son régulateur LDO et consomme un peu plus. **Tout autre firmware destiné à cette carte doit aussi laisser le DC/DC désactivé.**

## Flasher un dongle

Câblage de la sonde : voir [Matériel](materiel.md#câblage-j-link-connecteur-20-broches).

> **Attention :** si la puce est verrouillée en lecture, la déverrouiller efface **définitivement** son firmware. En cas de doute, refuser toute proposition « unlock », « unsecure », « recover » ou « erase ».

Remplacer `JLink_Vxxx` par le dossier J-Link installé et lancer les commandes depuis le dossier `firmware` :

```powershell
Set-Location firmware
```

**1. Vérifier la puce.** Ce script n'écrit rien en flash.

```powershell
& "C:\Program Files\SEGGER\JLink_Vxxx\JLink.exe" -NoGui 1 -CommandFile verifier_puce.jlink
```

Regarder la dernière ligne `Read DP register 3` :

- `0x00052832` : puce accessible, on peut continuer.
- `0x23000000` : puce verrouillée. **Ne pas lancer l'étape 2.**
- Autre valeur ou erreur : vérifier le câblage.

**2. Flasher**, seulement si la puce est accessible.

```powershell
& "C:\Program Files\SEGGER\JLink_Vxxx\JLink.exe" -NoGui 1 -CommandFile flasher.jlink
```

**3. Débrancher l'USB et le J-Link**, puis rebrancher seulement l'USB et tester dans Wireshark.

## Empreintes SHA-256

```text
c7eec6b52fe764eb5fdf35464a3cc69dded68a1e101ba32b9c7db3de4741b744  sniffer_nrf52832_4.1.1_sans_dcdc.hex
8d37a261d218fcb37b6e478ad5fee173177bcaa0cc9a7d6ff711bfefe15e5a7f  sniffer_nrf52832_4.1.1_original.hex
```

Le firmware d'origine est identique au fichier `hex/sniffer_nrf52dk_nrf52832_4.1.1.hex` de l'archive officielle `nrf_sniffer_for_bluetooth_le_4.1.1.zip`.

## Versions plus récentes

La version 5.0.0, fournie avec `nrfutil ble-sniffer` 0.22.0, n'est pas recommandée ici :

- elle active aussi le DC/DC, et sa licence interdit de la modifier : il faudrait souder les bobines ;
- le plugin Wireshark de cet outil ne détecte pas ce dongle (testé avec le firmware 4.1.1), même si la capture fonctionne avec `nrfutil ble-sniffer sniff --port COMx`.

Éviter donc `nrfutil ble-sniffer bootstrap`, qui ajouterait ce second plugin à Wireshark.
