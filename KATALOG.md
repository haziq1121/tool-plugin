# Katalog Plugin UI/UX

Senarai plugin dalam repo ini, kegunaannya, dan technical specification yang boleh dihasilkan. Dikemas kini 17 Disember 2026.

**11 plugin:** 9 dengan fail penuh untuk Claude Code, 1 pautan rasmi Figma, dan 1 untuk Figma desktop.

Setiap plugin di bawah menyenaraikan semua skill dan command yang ada: **105 skill** dan **21 command**.

## Pilih ikut kerja

| Nak buat apa | Guna plugin |
| --- | --- |
| Tulis technical spec untuk developer | [Design](#1-design) |
| Tulis spec satu komponen (props, state, variant) | [Design Systems](#5-design-systems) |
| Tetapkan grid, spacing, typography dan responsive | [UI Design](#6-ui-design) |
| Tulis spec interaksi, borang, loading dan error | [Interaction Design](#7-interaction-design) |
| Semak hasil developer sama dengan design | [Design Ops](#8-design-ops) |
| Buat wireframe, user flow dan pelan ujian | [Prototyping & Testing](#9-prototyping--testing) |
| Bina halaman web yang nampak unik | [Frontend Design](#10-frontend-design) |
| Semak kod UI sedia ada | [Web Design Guidelines](#11-web-design-guidelines) |
| Semak UI, accessibility atau teks dalam skrin | [Design](#1-design) |
| Tentukan warna, font dan gaya website atau app | [UI/UX Pro Max](#2-uiux-pro-max) |
| Hasilkan design token (JSON atau CSS) | [UI/UX Pro Max](#2-uiux-pro-max) |
| Tukar design Figma kepada kod, atau kod kepada Figma | [Figma](#3-figma-rasmi) |
| Export seluruh fail Figma untuk dianalisis AI | [Figma Superpowers](#4-figma-superpowers) |

## Perbandingan

| | Design | UI/UX Pro Max | Figma (rasmi) | Figma Superpowers |
| --- | --- | --- | --- | --- |
| **Pembuat** | Anthropic | nextlevelbuilder | Figma | hmSchuller |
| **Versi** | 1.2.0 | 2.15.0 | 2.2.268 | Prototype |
| **Jalan dalam** | Claude Code | Claude Code | Claude Code | Figma desktop |
| **Keperluan** | Tiada | Python 3 | Akaun Figma | Figma desktop |
| **Perlu Figma?** | Pilihan | Tidak | Ya | Ya |
| **Lesen** | Apache 2.0 | MIT | Figma Developer Terms | MIT |
| **Fail dalam repo** | Ya | Ya | Tidak, pautan sahaja | Ya |

### Plugin tambahan

| | Pembuat | Versi | Jalan dalam | Keperluan | Lesen |
| --- | --- | --- | --- | --- | --- |
| **Design Systems** | MC Dean | 1.0.0 | Claude Code | Tiada | MIT |
| **UI Design** | MC Dean | 1.0.0 | Claude Code | Tiada | MIT |
| **Interaction Design** | MC Dean | 1.0.0 | Claude Code | Tiada | MIT |
| **Design Ops** | MC Dean | 1.0.0 | Claude Code | Tiada | MIT |
| **Prototyping & Testing** | MC Dean | 1.0.0 | Claude Code | Tiada | MIT |
| **Frontend Design** | Anthropic | 1.1.1 | Claude Code | Tiada | Apache 2.0 |
| **Web Design Guidelines** | Vercel | 1.1.0 | Claude Code | Tiada | MIT |

Semua plugin tambahan mengandungi arahan teks sahaja, tanpa hook atau skrip, dan failnya disertakan dalam repo.

---

## 1. Design

**Untuk:** menulis spec, menyemak design dan menyelaras design system.
**Fail:** [plugins/design](plugins/design/)

### Technical specification yang dihasilkan

| Bahagian | Kandungan |
| --- | --- |
| Layout | Grid, breakpoint desktop, tablet dan mobile |
| Ukuran | Padding, margin dan lebar |
| Design token | Nama token, nilai dan kegunaan |
| Komponen | Variant, props dan nota |
| State | Default, hover, active, disabled, loading, error, empty |
| Animasi | Trigger, tempoh (ms) dan easing |
| Edge case | Data kosong, teks panjang, sambungan perlahan |
| Accessibility | Susunan fokus, ARIA, keyboard, screen reader |

### Skill

| Skill | Kegunaan |
| --- | --- |
| [design-handoff](plugins/design/skills/design-handoff/SKILL.md) | Tulis spec untuk developer |
| [design-system](plugins/design/skills/design-system/SKILL.md) | Audit, dokumentasi atau tambah design system |
| [accessibility-review](plugins/design/skills/accessibility-review/SKILL.md) | Semakan WCAG 2.1 AA |
| [design-critique](plugins/design/skills/design-critique/SKILL.md) | Maklum balas usability, hierarchy dan konsistensi |
| [ux-copy](plugins/design/skills/ux-copy/SKILL.md) | Teks butang, mesej error dan empty state |
| [user-research](plugins/design/skills/user-research/SKILL.md) | Rancang kajian pengguna |
| [research-synthesis](plugins/design/skills/research-synthesis/SKILL.md) | Ringkaskan hasil kajian pengguna |

**Contoh:** “Buatkan handoff spec untuk halaman ini, termasuk token, state dan breakpoint.”

**Had:** ukuran tepat bergantung pada design yang diberi. Tanpa sambungan Figma, spec dibuat daripada screenshot atau penerangan.

---

## 2. UI/UX Pro Max

**Untuk:** menentukan rupa dan gaya UI berdasarkan data rujukan.
**Fail:** [plugins/ui-ux-pro-max](plugins/ui-ux-pro-max/)

### Technical specification yang dihasilkan

| Bahagian | Kandungan |
| --- | --- |
| Warna | Kod hex mengikut peranan: primary, secondary, accent, background, text |
| Typography | Pasangan font heading dan body |
| Design token | Export JSON (format W3C DTCG) atau CSS variables |
| Checklist | Kontras teks, fokus keyboard, reduced motion, saiz skrin |
| Panduan kod | 23 stack, termasuk React, Next.js, Vue, Tailwind, Flutter dan SwiftUI |

**Data rujukan:** 80 gaya, 194 palet warna, 74 pasangan font, 141 panduan UX dan 25 jenis carta.

### Skill

| Skill | Kegunaan |
| --- | --- |
| [ui-ux-pro-max](plugins/ui-ux-pro-max/.claude/skills/ui-ux-pro-max/SKILL.md) | Cadangan design system dan panduan UX |
| [design-system](plugins/ui-ux-pro-max/.claude/skills/design-system/SKILL.md) | Token tiga lapisan dan spesifikasi komponen |
| [ui-styling](plugins/ui-ux-pro-max/.claude/skills/ui-styling/SKILL.md) | shadcn/ui dan Tailwind CSS |
| [brand](plugins/ui-ux-pro-max/.claude/skills/brand/SKILL.md) | Identiti dan suara jenama |
| [design](plugins/ui-ux-pro-max/.claude/skills/design/SKILL.md) | Logo, ikon dan bahan korporat |
| [banner-design](plugins/ui-ux-pro-max/.claude/skills/banner-design/SKILL.md) | Banner website, iklan dan media sosial |
| [slides](plugins/ui-ux-pro-max/.claude/skills/slides/SKILL.md) | Slaid HTML |

**Contoh:** “Jana design system untuk website korporat data center dan export token CSS.”

**Had:** hasilnya cadangan umum dan perlu disesuaikan dengan jenama syarikat. Sesetengah fungsi jana imej, seperti logo, menggunakan servis AI luar.

---

## 3. Figma (rasmi)

**Untuk:** menghubungkan Claude Code dengan fail Figma.
**Sumber:** [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)

### Data teknikal yang boleh dibaca

| Bahagian | Kandungan |
| --- | --- |
| Design context | Susunan dan butiran elemen yang dipilih |
| Variables | Nilai warna, spacing dan token lain |
| Komponen | Library dan pemetaan komponen kepada kod (Code Connect) |
| Motion | Data animasi untuk ditukar kepada kod |

### Skill

| Skill | Fungsi |
| --- | --- |
| figma-design-to-code | Tukar design Figma kepada kod |
| figma-generate-design | Bina atau kemas kini halaman dalam Figma daripada kod |
| figma-generate-library | Bina design system, token dan komponen dalam Figma |
| figma-spec | Tulis, semak dan komen dokumen spec dalam Figma |
| figma-code-connect | Padankan komponen Figma dengan kod |
| figma-code-workflows | Import projek, HTML atau repo GitHub ke Figma |
| figma-add-prototyping | Tambah interaksi dan navigasi prototype |
| figma-implement-motion | Tukar animasi Figma kepada kod |
| figma-use-motion | Tambah atau ubah animasi dalam Figma |
| figma-generate-diagram | Jana flowchart, ERD, sequence diagram dan gantt |
| figma-use-figjam | Cipta dan ubah board FigJam |
| figma-use-slides | Cipta dan ubah Figma Slides |
| figma-create-new-file | Cipta fail Design, FigJam atau Slides |
| figma-use | Asas untuk membaca dan mengubah fail Figma |
| figma-swiftui | Tukar antara Figma dan SwiftUI |
| figma-3d-transforms | Kesan 3D, perspektif dan isometric |
| figma-shaders | Cipta kesan dan fill shader |
| figma-generative-plugins | Cipta plugin generatif dalam Figma |

**Contoh:** tampal link Figma, kemudian tulis “Tukar design ini kepada kod React.”

**Had:** perlu log masuk Figma, dan akses bergantung pada permission fail. Figma menyatakan skill ini masih Beta. Fail plugin tidak disalin ke sini kerana repo asalnya tiada fail lesen.

---

## 4. Figma Superpowers

**Untuk:** export data design terus dari Figma, tanpa server luar.
**Fail:** [plugins/figma-superpowers](plugins/figma-superpowers/)

### Data teknikal yang di-export

| Bahagian | Kandungan |
| --- | --- |
| Struktur | Semua page dan layer |
| Geometry | Kedudukan dan saiz elemen |
| Token | Variables, modes dan styles tempatan |
| Komponen | Pautan antara komponen |

Hasilnya fail ZIP yang mengandungi database SQLite dan prompt untuk AI.

### Fungsi

| Fungsi | Kegunaan |
| --- | --- |
| Evaluate & Scan File | Imbas fail Figma |
| Copy Selection Context | Salin konteks elemen yang dipilih |
| Export Complete File to SQLite | Export seluruh fail ke database |
| Copy System Prompt | Salin arahan untuk AI |
| Tooling Clipboard Bridge | Jalankan skrip daripada AI dalam Figma dan hasilkan laporan perubahan |

**Spec plugin:** [docs/superpowers/specs](plugins/figma-superpowers/docs/superpowers/specs/)

**Contoh:** tekan **Export Complete File to SQLite**, beri hasilnya kepada AI, kemudian minta “Sediakan spec layout, typography dan token.”

**Had:** masih prototype dan belum disahkan dalam Figma sebenar. Clipboard Bridge boleh menjalankan JavaScript yang ditampal, jadi semak kod dahulu.

---

## 5. Design Systems

**Untuk:** spesifikasi komponen dan design token.
**Fail:** [plugins/design-systems](plugins/design-systems/)

**11 skill**

| Skill | Fungsi |
| --- | --- |
| [accessibility-audit](plugins/design-systems/skills/accessibility-audit/SKILL.md) | Audit UI sedia ada ikut WCAG, dengan tahap keterukan dan cara baiki |
| [component-spec](plugins/design-systems/skills/component-spec/SKILL.md) | Spec satu komponen: props, state, variant, accessibility dan peraturan guna |
| [design-system-governance](plugins/design-systems/skills/design-system-governance/SKILL.md) | Cara design system diurus: sumbangan, versi dan penamatan komponen lama |
| [design-token](plugins/design-systems/skills/design-token/SKILL.md) | Token warna, spacing, typography dan elevation, dengan peraturan guna |
| [documentation-template](plugins/design-systems/skills/documentation-template/SKILL.md) | Templat dokumentasi untuk komponen dan pattern |
| [icon-system](plugins/design-systems/skills/icon-system/SKILL.md) | Spec ikon: grid, saiz, ketebalan garisan dan penamaan |
| [localization-design](plugins/design-systems/skills/localization-design/SKILL.md) | Sokongan banyak bahasa, teks kanan ke kiri dan format tempatan |
| [motion-system](plugins/design-systems/skills/motion-system/SKILL.md) | Token animasi: tempoh, easing dan reduced motion |
| [naming-convention](plugins/design-systems/skills/naming-convention/SKILL.md) | Peraturan penamaan komponen, token dan layer |
| [pattern-library](plugins/design-systems/skills/pattern-library/SKILL.md) | Dokumentasi pattern: masalah, penyelesaian dan contoh |
| [theming-system](plugins/design-systems/skills/theming-system/SKILL.md) | Tema jenama, dark mode dan high contrast melalui token |

**3 command**

| Command | Fungsi |
| --- | --- |
| [`/design-systems:audit-system`](plugins/design-systems/commands/audit-system.md) | Audit penuh design system |
| [`/design-systems:create-component`](plugins/design-systems/commands/create-component.md) | Bina spec komponen dari awal hingga akhir |
| [`/design-systems:tokenize`](plugins/design-systems/commands/tokenize.md) | Keluarkan token daripada design atau stylesheet sedia ada |

**Contoh:** “Tulis component spec untuk butang utama website ini.”

---

## 6. UI Design

**Untuk:** asas visual sesuatu skrin.
**Fail:** [plugins/ui-design](plugins/ui-design/)

**19 skill**

| Skill | Fungsi |
| --- | --- |
| [aesthetic-usability](plugins/ui-design/skills/aesthetic-usability/SKILL.md) | Kaitan kekemasan visual dengan tanggapan mudah guna |
| [color-system](plugins/ui-design/skills/color-system/SKILL.md) | Skala warna, peranan warna dan semakan kontras |
| [dark-mode-design](plugins/ui-design/skills/dark-mode-design/SKILL.md) | Tukar palet light kepada dark mode |
| [data-visualization](plugins/ui-design/skills/data-visualization/SKILL.md) | Pilih jenis carta dan cara papar data |
| [illustration-style](plugins/ui-design/skills/illustration-style/SKILL.md) | Panduan gaya ilustrasi |
| [law-of-closure](plugins/ui-design/skills/law-of-closure/SKILL.md) | Guna bentuk separa siap untuk kurangkan garisan |
| [law-of-common-region](plugins/ui-design/skills/law-of-common-region/SKILL.md) | Kumpulkan elemen dengan bekas atau latar yang sama |
| [law-of-continuity](plugins/ui-design/skills/law-of-continuity/SKILL.md) | Pandu mata pengguna melalui susunan sejajar |
| [law-of-figure-ground](plugins/ui-design/skills/law-of-figure-ground/SKILL.md) | Bezakan lapisan depan dan latar, contohnya modal |
| [law-of-proximity](plugins/ui-design/skills/law-of-proximity/SKILL.md) | Kumpulkan elemen melalui jarak |
| [law-of-similarity](plugins/ui-design/skills/law-of-similarity/SKILL.md) | Tunjuk kaitan melalui warna, bentuk atau saiz yang sama |
| [layout-grid](plugins/ui-design/skills/layout-grid/SKILL.md) | Column, gutter, margin dan breakpoint |
| [platform-conventions](plugins/ui-design/skills/platform-conventions/SKILL.md) | Peraturan reka bentuk iOS dan Android |
| [readable-measure](plugins/ui-design/skills/readable-measure/SKILL.md) | Panjang baris teks yang selesa dibaca |
| [responsive-design](plugins/ui-design/skills/responsive-design/SKILL.md) | Layout ikut saiz skrin dan cara input |
| [spacing-system](plugins/ui-design/skills/spacing-system/SKILL.md) | Skala spacing dan bila guna setiap saiz |
| [typography-scale](plugins/ui-design/skills/typography-scale/SKILL.md) | Skala saiz, berat dan line-height teks |
| [visual-hierarchy](plugins/ui-design/skills/visual-hierarchy/SKILL.md) | Susunan keutamaan visual dalam skrin |
| [von-restorff-effect](plugins/ui-design/skills/von-restorff-effect/SKILL.md) | Tonjolkan satu elemen paling penting |

**5 command**

| Command | Fungsi |
| --- | --- |
| [`/ui-design:color-palette`](plugins/ui-design/commands/color-palette.md) | Bina palet warna lengkap dan dokumentasinya |
| [`/ui-design:design-screen`](plugins/ui-design/commands/design-screen.md) | Reka satu skrin penuh daripada penerangan |
| [`/ui-design:platform-audit`](plugins/ui-design/commands/platform-audit.md) | Audit ikut peraturan iOS dan Android |
| [`/ui-design:responsive-audit`](plugins/ui-design/commands/responsive-audit.md) | Audit responsive pada setiap breakpoint |
| [`/ui-design:type-system`](plugins/ui-design/commands/type-system.md) | Bina sistem typography lengkap |

**Contoh:** “Tetapkan layout grid dan typography scale untuk website ini.”

---

## 7. Interaction Design

**Untuk:** kelakuan UI bila pengguna berinteraksi.
**Fail:** [plugins/interaction-design](plugins/interaction-design/)

**22 skill**

| Skill | Fungsi |
| --- | --- |
| [animation-principles](plugins/interaction-design/skills/animation-principles/SKILL.md) | Prinsip animasi untuk satu pergerakan UI |
| [conversational-ux](plugins/interaction-design/skills/conversational-ux/SKILL.md) | Reka bentuk antara muka suara dan perbualan |
| [doherty-threshold](plugins/interaction-design/skills/doherty-threshold/SKILL.md) | Sasaran respons sistem bawah 400 ms |
| [error-handling-ux](plugins/interaction-design/skills/error-handling-ux/SKILL.md) | Cegah, kesan dan pulih daripada error |
| [feedback-patterns](plugins/interaction-design/skills/feedback-patterns/SKILL.md) | Pengesahan, status dan notifikasi |
| [fitts-law](plugins/interaction-design/skills/fitts-law/SKILL.md) | Saiz dan kedudukan butang supaya mudah ditekan |
| [form-design](plugins/interaction-design/skills/form-design/SKILL.md) | Susunan medan, validation dan penghantaran borang |
| [gesture-patterns](plugins/interaction-design/skills/gesture-patterns/SKILL.md) | Swipe, drag dan long-press |
| [hicks-law](plugins/interaction-design/skills/hicks-law/SKILL.md) | Kurangkan pilihan supaya keputusan lebih cepat |
| [interfaces-that-feel](plugins/interaction-design/skills/interfaces-that-feel/SKILL.md) | Tambah emosi pada UI yang terasa kaku |
| [jakobs-law](plugins/interaction-design/skills/jakobs-law/SKILL.md) | Ikut kebiasaan pengguna daripada produk lain |
| [loading-states](plugins/interaction-design/skills/loading-states/SKILL.md) | Spinner, skeleton dan paparan berperingkat |
| [micro-interaction-spec](plugins/interaction-design/skills/micro-interaction-spec/SKILL.md) | Spec satu interaksi: trigger, peraturan, maklum balas dan ulangan |
| [millers-law](plugins/interaction-design/skills/millers-law/SKILL.md) | Pecahkan maklumat kepada kumpulan kecil |
| [navigation-patterns](plugins/interaction-design/skills/navigation-patterns/SKILL.md) | Pilih tab, drawer atau struktur navigasi lain |
| [onboarding-design](plugins/interaction-design/skills/onboarding-design/SKILL.md) | Pengalaman kali pertama pengguna |
| [peak-end-rule](plugins/interaction-design/skills/peak-end-rule/SKILL.md) | Reka saat kemuncak dan penutup sesuatu aliran |
| [search-ux](plugins/interaction-design/skills/search-ux/SKILL.md) | Carian, tapisan dan keadaan tiada hasil |
| [serial-position-effect](plugins/interaction-design/skills/serial-position-effect/SKILL.md) | Susun item penting di awal dan akhir senarai |
| [state-machine](plugins/interaction-design/skills/state-machine/SKILL.md) | State, event dan peralihan komponen |
| [teslers-law](plugins/interaction-design/skills/teslers-law/SKILL.md) | Tentukan kerumitan ditanggung sistem atau pengguna |
| [zeigarnik-effect](plugins/interaction-design/skills/zeigarnik-effect/SKILL.md) | Progress dan draf supaya pengguna sambung semula |

**5 command**

| Command | Fungsi |
| --- | --- |
| [`/interaction-design:design-form`](plugins/interaction-design/commands/design-form.md) | Reka borang dari awal hingga akhir |
| [`/interaction-design:design-interaction`](plugins/interaction-design/commands/design-interaction.md) | Reka aliran interaksi penuh |
| [`/interaction-design:design-onboarding`](plugins/interaction-design/commands/design-onboarding.md) | Reka onboarding penuh |
| [`/interaction-design:error-flow`](plugins/interaction-design/commands/error-flow.md) | Reka aliran error penuh |
| [`/interaction-design:map-states`](plugins/interaction-design/commands/map-states.md) | Petakan semua state dan peralihan komponen |

**Contoh:** “Tulis spec interaksi untuk borang hubungi kami, termasuk error dan loading.”

---

## 8. Design Ops

**Untuk:** handoff dan kawalan kualiti.
**Fail:** [plugins/design-ops](plugins/design-ops/)

**9 skill**

| Skill | Fungsi |
| --- | --- |
| [design-critique](plugins/design-ops/skills/design-critique/SKILL.md) | Kendalikan sesi kritik design bersama team |
| [design-debt-audit](plugins/design-ops/skills/design-debt-audit/SKILL.md) | Senarai dan keutamaan isu design yang terkumpul |
| [design-impact-reporting](plugins/design-ops/skills/design-impact-reporting/SKILL.md) | Laporkan kesan design kepada pihak pengurusan |
| [design-qa-checklist](plugins/design-ops/skills/design-qa-checklist/SKILL.md) | Checklist semak hasil siap berbanding design |
| [design-review-process](plugins/design-ops/skills/design-review-process/SKILL.md) | Kriteria, peringkat semakan dan kelulusan |
| [design-sprint-plan](plugins/design-ops/skills/design-sprint-plan/SKILL.md) | Rancang design sprint hingga ujian prototype |
| [handoff-spec](plugins/design-ops/skills/handoff-spec/SKILL.md) | Ukuran, kelakuan, aset, state dan edge case untuk developer |
| [team-workflow](plugins/design-ops/skills/team-workflow/SKILL.md) | Rutin kerja, tugasan dan tool team |
| [version-control-strategy](plugins/design-ops/skills/version-control-strategy/SKILL.md) | Versi, penamaan dan release fail design |

**3 command**

| Command | Fungsi |
| --- | --- |
| [`/design-ops:handoff`](plugins/design-ops/commands/handoff.md) | Pakej handoff penuh termasuk QA checklist |
| [`/design-ops:plan-sprint`](plugins/design-ops/commands/plan-sprint.md) | Rancang design sprint penuh |
| [`/design-ops:setup-workflow`](plugins/design-ops/commands/setup-workflow.md) | Sediakan cara kerja team |

**Contoh:** “Buat QA checklist untuk bandingkan website siap dengan design.”

---

## 9. Prototyping & Testing

**Untuk:** merancang dan menguji design.
**Fail:** [plugins/prototyping-testing](plugins/prototyping-testing/)

**10 skill**

| Skill | Fungsi |
| --- | --- |
| [a-b-test-design](plugins/prototyping-testing/skills/a-b-test-design/SKILL.md) | Hipotesis, variant, metrik dan saiz sampel A/B test |
| [accessibility-test-plan](plugins/prototyping-testing/skills/accessibility-test-plan/SKILL.md) | Pelan ujian dengan pengguna teknologi bantuan |
| [click-test-plan](plugins/prototyping-testing/skills/click-test-plan/SKILL.md) | Uji sama ada pengguna jumpa apa yang dicari |
| [concept-selection](plugins/prototyping-testing/skills/concept-selection/SKILL.md) | Pilih konsep terbaik ikut kriteria |
| [heuristic-evaluation](plugins/prototyping-testing/skills/heuristic-evaluation/SKILL.md) | Semakan pakar ikut heuristik Nielsen |
| [parallel-concepts](plugins/prototyping-testing/skills/parallel-concepts/SKILL.md) | Hasilkan beberapa penyelesaian berbeza serentak |
| [prototype-strategy](plugins/prototyping-testing/skills/prototype-strategy/SKILL.md) | Pilih jenis dan tahap perincian prototype |
| [test-scenario](plugins/prototyping-testing/skills/test-scenario/SKILL.md) | Senario tugasan dan kriteria kejayaan |
| [user-flow-diagram](plugins/prototyping-testing/skills/user-flow-diagram/SKILL.md) | Laluan skrin, keputusan dan cabang |
| [wireframe-spec](plugins/prototyping-testing/skills/wireframe-spec/SKILL.md) | Keutamaan kandungan, kedudukan komponen dan anotasi |

**5 command**

| Command | Fungsi |
| --- | --- |
| [`/prototyping-testing:evaluate`](plugins/prototyping-testing/commands/evaluate.md) | Penilaian heuristik penuh |
| [`/prototyping-testing:experiment`](plugins/prototyping-testing/commands/experiment.md) | Reka A/B test penuh |
| [`/prototyping-testing:explore-options`](plugins/prototyping-testing/commands/explore-options.md) | Teroka beberapa konsep dan pilih satu |
| [`/prototyping-testing:prototype-plan`](plugins/prototyping-testing/commands/prototype-plan.md) | Pelan prototype dan ujian |
| [`/prototyping-testing:test-plan`](plugins/prototyping-testing/commands/test-plan.md) | Pilih kaedah ujian dan bina pelannya |

**Contoh:** “Buat user flow untuk pelawat yang nak minta sebut harga.”

---

## 10. Frontend Design

**Untuk:** membina UI web yang tidak nampak seperti templat.
**Fail:** [plugins/frontend-design](plugins/frontend-design/)

| Skill utama | Technical specification / kegunaan |
| --- | --- |
| [frontend-design](plugins/frontend-design/skills/frontend-design/SKILL.md) | Arah visual, typography, warna dan layout |

**Contoh:** “Reka semula hero section website ini supaya lebih unik.”

---

## 11. Web Design Guidelines

**Untuk:** menyemak kod UI sedia ada.
**Fail:** [plugins/web-design-guidelines](plugins/web-design-guidelines/)

| Skill utama | Technical specification / kegunaan |
| --- | --- |
| [web-design-guidelines](plugins/web-design-guidelines/skills/web-design-guidelines/SKILL.md) | Laporan isu ikut fail dan nombor baris, termasuk accessibility |

**Contoh:** “Semak index.html ikut web design guidelines.”

---

## Cara pasang

Lihat [README](README.md#install-dalam-claude-code) untuk arahan pemasangan dan status ujian.
