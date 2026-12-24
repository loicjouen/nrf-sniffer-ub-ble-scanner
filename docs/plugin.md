# Plugin Wireshark

[← Retour au README](../README.md)

Le plugin corrigé est dans [`wireshark/extcap`](../wireshark/extcap), l'original de Nordic dans [`wireshark/extcap_original`](../wireshark/extcap_original). Pour voir toutes les différences :

```powershell
git diff --no-index wireshark/extcap_original wireshark/extcap
```

## Compatibilité et réception

| Fichier | Correction | Raison |
|---|---|---|
| `nrf_sniffer_ble.py` | Deux expressions régulières écrites en chaînes brutes (`r"..."`) | Supprime les `SyntaxWarning` des Python récents |
| `nrf_sniffer_ble.py` | Pause de 0,1 s dans la boucle d'attente | La boucle bloquait la réception avec `tshark` |
| `SnifferAPI/UART.py` | `setDaemon(True)` remplacé par `daemon = True` | Appel obsolète en Python |

La détection du dongle n'a pas changé. Effet de la pause, plugin lancé sans l'interface de Wireshark (comme avec `tshark`) :

| Mesure | Original | Corrigé |
|---|---|---|
| Paquets en 9 s, deux essais alternés | 212 et 201 | 1 286 et 1 569 |
| Processeur | 100 % d'un cœur | 29 % d'un cœur |

La fenêtre Wireshark n'utilise pas cette boucle : elle n'était pas touchée par cette perte.

## Vitesse et bogues

| Fichier | Correction |
|---|---|
| `SnifferAPI/Packet.py`, `UART.py` | Données série lues par blocs au lieu d'octet par octet ; une trame coupée ne fait plus perdre la suivante |
| `SnifferAPI/CaptureFiles.py`, `SnifferCollector.py` | Copie de secours gardée ouverte au lieu d'être rouverte à chaque paquet ; rotation en une seule étape |
| `SnifferAPI/Packet.py` | Noms accentués lus en UTF-8 ; type d'adresse (public ou aléatoire) du destinataire correctement lu |
| `nrf_sniffer_ble.py`, `Logger.py` | Longueur des messages et journal adaptés aux noms accentués |

Même flux réel rejoué dans les deux versions, sans l'envoi vers Wireshark : de 604 à environ 8 500 paquets/s, avec des paquets identiques. En capture réelle de 9 s, le temps processeur passe d'environ 3,8 s à 1,3 s.

## Fiabilité

| Défaut d'origine | Correction | Fichiers |
|---|---|---|
| Paquets parfois datés 71 minutes trop tard | Un paquet un peu plus ancien que l'heure de référence garde sa vraie date | `SnifferCollector.py` |
| Débranchement jamais signalé | Message d'erreur et arrêt de la capture | `UART.py`, `SnifferCollector.py`, `Sniffer.py`, `nrf_sniffer_ble.py` |
| Port occupé ou absent : erreur interne | Message clair avec le nom du port | `Packet.py`, `nrf_sniffer_ble.py` |
| Adresse avec des tirets ou clé non hexadécimale : arrêt du plugin | Tirets acceptés, clé invalide refusée | `nrf_sniffer_ble.py` |
| Jusqu'à 100 000 paquets gardés en mémoire (234 Mo) | 1 000 paquets au maximum | `SnifferCollector.py` |

Si le port est déjà occupé quand Wireshark cherche les interfaces, le dongle n'apparaît pas dans la liste. Fermer l'autre programme, puis appuyer sur **F5**.

Le débranchement a été testé par simulation, puis en retirant réellement le dongle pendant une capture.

## Clés de chiffrement dans le journal

Les clés saisies dans la barre d'outils sont écrites en clair dans le journal, comme dans le plugin d'origine. Ne pas publier le fichier `log.txt` sans l'avoir relu.

## Revenir au plugin d'origine

Depuis la racine du dépôt :

```powershell
Copy-Item wireshark\extcap_original\* "$env:APPDATA\Wireshark\extcap" -Recurse -Force
```
