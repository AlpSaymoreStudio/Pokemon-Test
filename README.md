# Pokemon Red & Blue — Compiled ROM

ROM Pokemon Red dan Blue yang dikompilasi dari source code asli [pokered](https://github.com/pret/pokered).

## File ROM

| File | Versi |
|------|-------|
| `pokered.gbc` | Pokemon Red |
| `pokeblue.gbc` | Pokemon Blue |

## Cara Main di Android

### 1. Download ROM
Download file `pokered.gbc` atau `pokeblue.gbc` dari repository ini.

### 2. Install Emulator
Install salah satu emulator Game Boy berikut dari Play Store:

- **[My OldBoy!](https://play.google.com/store/apps/details?id=com.fastemulator.gbc)** — Paling populer, gratis & berbayar
- **[RetroArch](https://play.google.com/store/apps/details?id=com.retroarch)** — Open source, gratis
- **[Lemuroid](https://play.google.com/store/apps/details?id=com.swordfish.lemuroid)** — Tampilan modern, gratis

### 3. Buka ROM
1. Buka emulator yang sudah diinstall
2. Pilih "Load Game" atau "Browse files"
3. Arahkan ke file `.gbc` yang sudah didownload
4. Mulai bermain!

## Kompilasi Sendiri

ROM ini dikompilasi menggunakan [RGBDS v1.0.1](https://github.com/gbdev/rgbds) dari source code asli:

```bash
git clone https://github.com/pret/pokered
cd pokered
make
```

## Credits

- Source code: [pret/pokered](https://github.com/pret/pokered)
- Compiler: [RGBDS](https://rgbds.gbdev.io/)
