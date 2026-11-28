# Free Fire Termux CLI (OB55)

Single-file Node.js ESM CLI untuk Free Fire (OB55 / 1.132.1) tanpa dependency npm:
- **Create Akun Guest** (`guest`)
- **Register Akun Guest + Login** (`register`) — otomatis menghasilkan & menyimpan `session` (JWT, `accountId`, `serverUrl`, `key`, `iv`) ke `ff-session.json`
- **Login Ulang** (`login <uid> <password>`)
- **Search Player** (`search <keyword>`)
- **Stalk Player** (`stalk <accountId>`)
- **Dukungan Proxy Residensial** (`FF_PROXY` / `--proxy`)

## Cara Pakai di Termux (1x Salin)

```bash
pkg install nodejs -y && curl -sL https://raw.githubusercontent.com/Vamzz-spectre/freefire-termux/main/freefire-termux.mjs -o ff.mjs && node ff.mjs register
```

Atau download saja:
```bash
curl -sL https://raw.githubusercontent.com/Vamzz-spectre/freefire-termux/main/freefire-termux.mjs -o ff.mjs
```

## Perintah

```bash
node ff.mjs guest
node ff.mjs register [nickname] [region]
node ff.mjs login <uid> <password>
node ff.mjs search <keyword>
node ff.mjs stalk <accountId>
```

Pakai proxy residensial (opsional):
```bash
FF_PROXY="http://user:pass@host:port" node ff.mjs register
# atau
node ff.mjs register Vamx1234 ID --proxy "http://user:pass@host:port"
```

Author: Vamz Spectre / VamxAPI
