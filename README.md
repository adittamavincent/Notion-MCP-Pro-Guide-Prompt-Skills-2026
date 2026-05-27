# Notion Agent Skills — README

Dua file ini bekerja sebagai **pasangan skill** untuk agent/LLM yang berinteraksi dengan Notion via MCP atau Notion API. Masing-masing punya peran yang berbeda dan saling melengkapi.

---

## File 1 — `notion-mcp-pro` (sumber asli / upstream)

> File: `notion-mcp-agent-pro-guide.md`

### Fungsi
Skill lapisan **plumbing** — mengajarkan agent *cara bicara ke Notion*: auth, API versioning, dan workflow yang benar agar request tidak gagal diam-diam.

### Yang dicakup
- **Pre-flight checklist** — verifikasi token, akses halaman, ekstraksi ID dari URL
- **API version 2026-03-11** — breaking changes dari versi lama, header wajib
- **Data model** — perbedaan `database` vs `data_source` (sumber kegagalan #1 di semua agent)
- **Workflow wajib** — Database → Data Source → Query (tidak bisa dilewati)
- **Task templates** — Python script siap pakai untuk fetch, create row, filter, sort
- **Filter & sort reference** — semua property type beserta filter key-nya
- **Block operations** — syntax `position` (pengganti `after` yang sudah dihapus), trash page
- **MCP tool reference** — semua official tools beserta tujuannya
- **Common mistakes & fixes** — tabel ❌ salah vs ✅ benar

### Kapan digunakan
Aktifkan skill ini setiap kali agent perlu:
- Query database / data source
- Membuat atau mengupdate row
- Search workspace
- Troubleshoot error 404 / 401
- Navigasi antara MCP dan direct API fallback

---

## File 2 — `Notion Block Architect`

> File: `notion-block-architect.md`

### Mengapa namanya `Notion Block Architect`?
Nama asli yang diusulkan (`Notion Creator/Editor`) terlalu generik — "creator" dan "editor" bisa berarti apa saja. **Block Architect** secara eksplisit menyatakan keahlian yang dibutuhkan: memahami sistem *block* Notion secara mendalam dan mampu merancang struktur konten yang tepat, bukan sekadar menulis teks.

### Fungsi
Skill lapisan **konten** — mengajarkan agent *apa yang harus dibangun* di Notion: semua jenis block yang tersedia, kapan menggunakannya, dan bagaimana menyusunnya menjadi halaman yang terstruktur dengan baik.

### Yang dicakup
- **Rich text object** — atom terkecil dari semua konten: annotations, link, inline equation, mention (user/page/date), semua nilai warna valid
- **Katalog 27 block type** — setiap block dilengkapi JSON shape lengkap, penjelasan kapan digunakan, dan tips khusus:
  - Teks: `paragraph`, `heading_1/2/3`, `bulleted_list_item`, `numbered_list_item`, `to_do`, `toggle`, `quote`, `callout`, `code`, `equation`
  - Layout: `divider`, `table_of_contents`, `breadcrumb`, `column_list`+`column`
  - Tabel: `table`+`table_row`
  - Media: `image`, `video`, `audio`, `file`, `pdf`
  - Link & embed: `bookmark`, `embed`, `link_preview`, `link_to_page`
  - Struktural: `child_page`, `child_database`, `synced_block`
- **Tabel dukungan children** — block mana yang bisa punya nested children, mana yang tidak
- **Block selection guide** — dari intent → block yang tepat, satu referensi cepat
- **Composition patterns** — template siap pakai untuk documentation page, meeting notes, project spec
- **Anti-patterns** — apa yang TIDAK boleh dilakukan (misal: jangan tulis list pakai `paragraph`)
- **Batching** — cara kirim hingga 100 block dalam satu API call

### Kapan digunakan
Aktifkan skill ini setiap kali agent perlu:
- Membuat halaman baru dengan konten yang kaya
- Menambahkan konten ke halaman yang sudah ada
- Memilih block type yang tepat untuk sebuah konten
- Merancang struktur halaman (dokumentasi, catatan, spec, dsb.)
- Menghindari masalah umum seperti semua konten jadi paragraf polos

---

## Cara menggunakan bersama

Kedua skill ini dirancang untuk dipakai **bersamaan**:

```
notion-mcp-pro          →  Autentikasi, workflow query & create, API versioning
notion-block-architect  →  Block types, rich text, struktur konten, komposisi halaman
```

Contoh skenario:

| Task | Skill yang aktif |
|------|-----------------|
| "Fetch semua row dari database X" | `notion-mcp-pro` |
| "Tambah row baru ke tracker" | `notion-mcp-pro` |
| "Buat halaman dokumentasi API" | `notion-block-architect` + `notion-mcp-pro` |
| "Tulis meeting notes dengan agenda dan action items" | `notion-block-architect` + `notion-mcp-pro` |
| "Kenapa dapat error 404?" | `notion-mcp-pro` |
| "Bagaimana cara buat tabel di Notion?" | `notion-block-architect` |

---

## Stack lengkap yang direkomendasikan

```bash
# Skill ini (API plumbing + block knowledge)
notion-mcp-pro              # file: notion-mcp-agent-pro-guide.md
notion-block-architect      # file: notion-block-architect.md

# Official workflow skills (opsional, content layer tambahan)
npx skills add makenotion/claude-code-notion-plugin --skill notion-knowledge-capture
npx skills add makenotion/claude-code-notion-plugin --skill notion-meeting-intelligence
npx skills add makenotion/claude-code-notion-plugin --skill notion-research-documentation

# Operational skills (opsional)
npx skills add makenotion/cursor-notion-plugin --skill database-query
npx skills add makenotion/cursor-notion-plugin --skill create-database-row
npx skills add makenotion/cursor-notion-plugin --skill create-page
```

**Formula:** `notion-mcp-pro` (cara bicara ke Notion) + `notion-block-architect` (apa yang dibangun) = agent Notion yang lengkap.