# Matériel

[← Retour au README](../README.md)

- nRF52832 QFAA (512 Ko de flash, 64 Ko de RAM), quartz 32 MHz et 32,768 kHz
- Convertisseur USB-série FTDI FT232RQ
- Connecteur d'antenne externe

## Liaison série

Même brochage que le kit nRF52 DK (PCA10040), à 1 000 000 bauds avec contrôle de flux matériel.

| GPIO | Signal côté nRF |
|---|---|
| P0.05 | RTS |
| P0.06 | TX |
| P0.07 | CTS |
| P0.08 | RX |

## Pastilles

Dans l'ordre relevé sur la carte, avec une encoche entre GND et RXD :

`5V` · `3.3V` · `GND` · `RXD` · `TXD` · `SWDCLK` · `SWDIO`

## Câblage J-Link (connecteur 20 broches)

| J-Link | Dongle |
|---|---|
| 1, VTref | 3.3V |
| 4, GND | GND |
| 7, SWDIO | SWDIO |
| 9, SWCLK | SWDCLK |

Le dongle est alimenté par l'USB ; VTref sert seulement à mesurer sa tension. Ne pas relier la broche 19 du J-Link, qui peut fournir du 5 V.
