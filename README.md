# tool-plugin

Koleksi plugin UI/UX dengan fail sebenar dan dokumentasi teknikal.

**[Buka katalog penuh](KATALOG.md)** untuk perbandingan, kegunaan dan technical specification setiap plugin.

## Plugin tersedia

| Plugin | Guna dalam | Bahagian teknikal / specification | Fail | Lesen |
| --- | --- | --- | --- | --- |
| Design (Anthropic) | Claude Code | Handoff spec, audit design system, semakan accessibility | [plugins/design](plugins/design/) | [Apache 2.0](plugins/design/LICENSE) |
| UI/UX Pro Max | Claude Code | Design system, token JSON/CSS, checklist UX, panduan ikut framework | [plugins/ui-ux-pro-max](plugins/ui-ux-pro-max/) | [MIT](plugins/ui-ux-pro-max/LICENSE) |
| Design Systems | Claude Code | Component spec, design token, penamaan, tema | [plugins/design-systems](plugins/design-systems/) | [MIT](plugins/design-systems/LICENSE) |
| UI Design | Claude Code | Grid, spacing, typography, warna, responsive | [plugins/ui-design](plugins/ui-design/) | [MIT](plugins/ui-design/LICENSE) |
| Interaction Design | Claude Code | State, micro-interaction, borang, loading, error | [plugins/interaction-design](plugins/interaction-design/) | [MIT](plugins/interaction-design/LICENSE) |
| Design Ops | Claude Code | Handoff spec, QA checklist, design review | [plugins/design-ops](plugins/design-ops/) | [MIT](plugins/design-ops/LICENSE) |
| Prototyping & Testing | Claude Code | Wireframe spec, user flow, pelan ujian | [plugins/prototyping-testing](plugins/prototyping-testing/) | [MIT](plugins/prototyping-testing/LICENSE) |
| Frontend Design (Anthropic) | Claude Code | Arah visual untuk UI web | [plugins/frontend-design](plugins/frontend-design/) | [Apache 2.0](plugins/frontend-design/LICENSE) |
| Web Design Guidelines (Vercel) | Claude Code | Semakan kod UI ikut fail dan baris | [plugins/web-design-guidelines](plugins/web-design-guidelines/) | [MIT](plugins/web-design-guidelines/UPSTREAM.md) |
| Figma (rasmi) | Claude Code | Baca design context, variables dan komponen dari Figma | Dipasang terus dari [repo Figma](https://github.com/figma/mcp-server-guide) | [Figma Developer Terms](https://www.figma.com/legal/developer-terms/) |
| Figma Superpowers (prototype) | Figma desktop | Export data design ke SQLite untuk analisis spec | [plugins/figma-superpowers](plugins/figma-superpowers/) | [MIT](plugins/figma-superpowers/LICENSE) |

Fail plugin rasmi Figma tidak disalin ke sini kerana repo asalnya tiada fail lesen.

## Install dalam Claude Code

Daftarkan repo ini sekali sahaja:

```
/plugin marketplace add haziq1121/tool-plugin
```

Kemudian pasang plugin yang diperlukan:

```
/plugin install design@tool-plugin
/plugin install ui-ux-pro-max@tool-plugin
/plugin install design-systems@tool-plugin
/plugin install ui-design@tool-plugin
/plugin install interaction-design@tool-plugin
/plugin install design-ops@tool-plugin
/plugin install prototyping-testing@tool-plugin
/plugin install frontend-design@tool-plugin
/plugin install web-design-guidelines@tool-plugin
/plugin install figma@tool-plugin
```

- **Design** turut menyenaraikan sambungan ke Slack, Figma, Linear, Asana, Atlassian, Notion dan Intercom. Semuanya pilihan dan perlukan log masuk sendiri. Sambungan Gmail dan Google Calendar tiada alamat dalam fail upstream, jadi ia tidak berfungsi.
- **UI/UX Pro Max** perlukan Python 3.
- **Figma** perlukan akaun Figma.

## Technical specification setiap plugin

### Design

| Skill | Hasil |
| --- | --- |
| [design-handoff](plugins/design/skills/design-handoff/SKILL.md) | Layout, breakpoint, design token, props dan state komponen, animasi, edge case, accessibility |
| [design-system](plugins/design/skills/design-system/SKILL.md) | Audit penamaan, token dan kelengkapan komponen; dokumentasi komponen |
| [accessibility-review](plugins/design/skills/accessibility-review/SKILL.md) | Laporan semakan WCAG 2.1 AA |

Contoh: “Sediakan handoff spec untuk halaman ini, termasuk token, state dan breakpoint.”

### UI/UX Pro Max

| Skill | Hasil |
| --- | --- |
| [ui-ux-pro-max](plugins/ui-ux-pro-max/.claude/skills/ui-ux-pro-max/SKILL.md) | Cadangan gaya, warna, font, carta dan panduan UX |
| [design-system](plugins/ui-ux-pro-max/.claude/skills/design-system/SKILL.md) | Struktur token tiga lapisan dan spesifikasi komponen |
| [ui-styling](plugins/ui-ux-pro-max/.claude/skills/ui-styling/SKILL.md) | Panduan shadcn/ui dan Tailwind CSS |

Contoh: “Jana design system untuk website korporat data center dan export token CSS.”

### Plugin lain

Spesifikasi dan contoh penggunaan untuk semua plugin lain ada dalam [katalog](KATALOG.md).

### Figma Superpowers

Rujuk [design dan behaviour specs](plugins/figma-superpowers/docs/superpowers/specs/) dan [README asal](plugins/figma-superpowers/README.md).

## Install Figma Superpowers dalam Figma

1. Download repo ini: **Code → Download ZIP**, kemudian extract.
2. Buka Figma desktop dan buka satu design file.
3. Pilih **Plugins → Development → Import plugin from manifest**.
4. Pilih `plugins/figma-superpowers/manifest.json`.
5. Jalankan **Figma Superpowers** melalui menu Development.

Cara guna:

- **Copy Selection Context:** dapatkan konteks elemen terpilih.
- **Export Complete File to SQLite:** export pages, layers, geometry, component links, variables dan styles. Berikan ZIP yang terhasil kepada AI dan minta specification berdasarkan data itu.

Plugin ini mengekstrak data design; ia tidak menjamin dokumen spec lengkap secara automatik. Tooling Clipboard Bridge boleh menjalankan JavaScript yang ditampal dengan akses Figma, jadi semak kod sebelum menjalankannya.

## Status semakan (17 Disember 2026)

- Fail plugin yang disalin pada hari ini sepadan dengan commit upstream (blob SHA disahkan).
- Marketplace dan semua manifest plugin Claude Code dalam repo ini lulus `claude plugin validate`.
- Skrip design system UI/UX Pro Max berjaya dijalankan dengan Python 3.14.
- Belum diuji: pemasangan melalui `/plugin install`, sambungan Figma, dan Figma Superpowers dalam Figma.

## Sumber

| Plugin | Upstream | Commit |
| --- | --- | --- |
| Design | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/tree/main/design) | `f25a35d` |
| UI/UX Pro Max | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `b8120d2` |
| Design Systems, UI Design, Interaction Design, Design Ops, Prototyping & Testing | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) | `42241ae` |
| Frontend Design | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) | `03ee161` |
| Web Design Guidelines | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) | `18e8440` |
| Figma (rasmi) | [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) | `e148867` |
| Figma Superpowers | [hmSchuller/figma-superpowers](https://github.com/hmSchuller/figma-superpowers) | `26a295b` |

Lesen dan attribution asal dikekalkan. Butiran ada dalam `UPSTREAM.md` setiap folder.
