# ChipChop

Invia file anche molto pesanti da un PC all'altro, direttamente e senza essere sulla stessa rete.
L'app si aggiorna da sola.

## Windows
Scarica **ChipChop-win-Setup.exe** dall'[ultima release](https://github.com/Jek492/ChipChop-releases/releases/latest) e avvialo.

> Al primo avvio Windows SmartScreen potrebbe mostrare un avviso: "Ulteriori informazioni" → "Esegui comunque".

## Linux (x64)
```bash
mkdir -p ~/Applications && cd ~/Applications
wget -O ChipChop.AppImage https://github.com/Jek492/ChipChop-releases/releases/latest/download/ChipChop.AppImage
chmod +x ChipChop.AppImage
./ChipChop.AppImage
```
Se non parte per un errore su FUSE: `sudo apt install libfuse2` (Ubuntu 22.04+: `libfuse2t64` su 24.04).

Questo repository contiene solo gli installer e gli aggiornamenti.