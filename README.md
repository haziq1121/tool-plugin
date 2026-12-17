# tool-plugin

Repo plugin UI/UX dengan fail sebenar, source code dan dokumentasi teknikal.

## Plugin tersedia

| Plugin | Fail | Technical specs | Lesen |
| --- | --- | --- | --- |
| Figma Superpowers (FigmaPack prototype) | [Buka folder](plugins/figma-superpowers/) | [Design dan behaviour specs](plugins/figma-superpowers/docs/superpowers/specs/) | [MIT](plugins/figma-superpowers/LICENSE) |

## Install dalam Figma

1. Download repo ini: **Code → Download ZIP**, kemudian extract.
2. Buka Figma desktop dan buka satu design file.
3. Pilih **Plugins → Development → Import plugin from manifest**.
4. Pilih `plugins/figma-superpowers/manifest.json`.
5. Jalankan **Figma Superpowers** melalui menu Development.

Fail siap import `manifest.json`, `code.js` dan `ui.html` disertakan bersama source, tests dan lesen. Tidak perlu build untuk mencuba fail yang disertakan.

## Guna untuk UI/UX technical handoff

- **Copy Selection Context:** dapatkan konteks elemen terpilih.
- **Export Complete File to SQLite:** export pages, layers, geometry, component links, local variables/modes dan styles.
- Export menghasilkan ZIP database serta prompt pendamping. Berikan fail tersebut kepada AI yang menyokong analisis fail, kemudian minta specification berdasarkan data design.
- Contoh arahan: “Analisis design ini dan sediakan spec layout, typography, tokens, component properties dan navigation. Tandakan behaviour yang tidak terdapat dalam data sebagai belum disahkan.”

Plugin ini mengekstrak data design untuk membantu analisis; ia tidak menjamin dokumen spec lengkap secara automatik. Lihat [README asal](plugins/figma-superpowers/README.md) untuk penggunaan penuh.

## Status semakan

- 29 fail upstream disalin tanpa perubahan; setiap blob SHA disahkan sepadan.
- Manifest, runtime files dan kedua-dua license notices disertakan.
- Runtime dalam Figma belum diuji dalam sesi ini. Upstream menandakan projek sebagai prototype.
- Tooling Clipboard Bridge boleh menjalankan JavaScript yang ditampal dengan akses Figma; semak kod sebelum menjalankannya.

## Sumber

- Upstream: https://github.com/hmSchuller/figma-superpowers
- Commit: `26a295b66dc9d7d7fc09ac2e06339a1b4bb7c577`
- Diimport: 17 Disember 2026.
- Lesen dan attribution asal dikekalkan. Entri integrasi servis daripada katalog terdahulu telah diganti dengan plugin yang failnya disertakan dalam repo.
