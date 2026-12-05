# workflow-ird

**English summary.** workflow-ird is a shareable workflow for people who do their AI work in T3 Code with one or more agent harnesses (Claude Code, Codex, Antigravity, Pi). It has three layers: a fixed **constitution** (roles, routing, review, files, threads, the project setup skill), **choices** you make at install time (orchestrator model, which model does which role, skill pack, reply language, radar, Context7, the "no code comments" rule), and a per-machine **profile** the installer writes. Clone it, open a T3 thread in the clone, and say "run SETUP.md"; at the end it offers to draft an optional, scrubbed install report, sent upstream as a public issue under your own account only after you approve its text. Everything except this README is in English. MIT licensed.

**Status:** the installer has been read and dry-run reviewed, but not yet run end to end on a real machine. Try it first on a machine or harness you can afford to reset. Every change is shown to you as a proposal before it is made.

---

> **Status:** installer ini sudah dibaca dan ditinjau lewat *dry run*, tetapi belum pernah dijalankan dari awal sampai akhir di mesin sungguhan. Coba dulu di mesin atau harness yang aman untuk di-*reset*. Setiap perubahan ditunjukkan sebagai usulan sebelum dilakukan.

## Apa ini

Cara kerja dengan banyak agen AI yang sudah dipakai sehari-hari, dibuat supaya bisa dipakai orang lain di komputer, langganan, dan model yang berbeda.

Intinya:
- **Satu orkestrator, banyak pekerja.** Satu thread memakai model terkuat Anda yang punya alat delegasi. Thread itu hanya berbicara dengan Anda, menyaring ukuran pekerjaan, dan membagi tugas ke model lain. Pekerjaan kecil atau sedang ditolak dengan sopan: ia menyebut model dan *effort* yang tepat, lalu Anda mengganti model thread itu sendiri dan mengirim "continue".
- **Aturan yang dimuat di setiap thread** tanpa satu pun *tool call*: usulan perubahan sebelum bertindak, berhenti setelah dua kali gagal dengan cara yang sama, ke mana file disimpan, serah terima antar-thread, "tidak ada selesai tanpa bukti", review oleh keluarga model lain.
- **Skill `setup-project`** untuk proyek perangkat lunak: struktur folder, kontrak agen, daftar tugas, alur git (satu branch dan satu PR per tugas), *Definition of Done*.
- **Radar bulanan** (opsional) yang membaca thread sebulan terakhir dan benchmark terbaru, lalu mengusulkan paling banyak tiga perubahan pada file lokal Anda.

## Tiga lapis

| Lapis | Isi | Siapa yang mengubah |
|---|---|---|
| **Konstitusi** (tetap) | `constitution/`, `skills/setup-project/` | hanya lewat `git pull` dari upstream; installer dan radar tidak pernah mengeditnya |
| **Pilihan** | dijawab saat instalasi, pilihan ganda dengan rekomendasi di urutan pertama | Anda, lewat `SETUP.md` (mode *reconfigure*) |
| **Profil** | `~/.workflow-ird/local/profile.md`: semua pilihan plus fakta mesin ini | ditulis installer; diubah orkestrator atas usulan radar atau permintaan Anda |

## Prasyarat

- **T3 Code** terpasang, dengan minimal satu harness yang sudah login (Claude Code, Codex, Antigravity, atau Pi). Satu harness dan satu model pun cukup; setiap aturan punya bentuk untuk penyiapan terkecil.
- **Git**. Di Windows, Git for Windows (installer memakai Git Bash miliknya; `bash` biasa di Windows bisa jadi peluncur WSL).
- **Windows**: tidak wajib apa-apa. Folder `~/.workflow-ird` dibuat sebagai *junction* (tanpa Developer Mode) dan file aturan disalin. Bila Developer Mode menyala (Settings → System → For developers), file aturan bisa berupa *link* sehingga pembaruan langsung terbawa.
- Opsional: `gh` (GitHub CLI) untuk proyek, `node`/`npx` untuk sebagian skill pack, akses web di salah satu harness agar skor benchmark bisa dibaca.

## Mulai dalam lima menit

1. Clone repo ini:
   ```
   git clone https://github.com/izhardputra/workflow-ird
   ```
2. Di T3, buat proyek pada folder clone itu.
3. Buka **thread biasa** di proyek itu: harness yang bisa membaca dan menulis file lokal, dengan model yang boleh mengerjakan sendiri. Bila mesin Anda sudah memakai workflow lain yang punya orkestrator, **jangan** pakai model orkestrator itu, karena aturannya akan membuatnya menolak atau mendelegasikan.
4. Ketik: **run SETUP.md**
5. Agen mendata mesin Anda (hanya membaca, tanpa membuka thread lain). Lalu ia bertanya apakah boleh menjalankan *probe* (thread kecil per harness, memakai kuota); boleh dilewati.
6. Agen bertanya satu per satu. Jawaban yang direkomendasikan ada di urutan pertama beserta alasannya; cukup jawab "ya" bila setuju.
7. Agen menulis satu usulan perubahan: setiap file, setiap perintah, dan cara membatalkannya. Tidak ada yang berubah sebelum Anda setuju. Setiap path dicatat di `local/install-manifest.md` sebelum disentuh.
8. Setelah dipasang, setiap harness diuji dengan thread baru. Tanpa alat delegasi, Anda sendiri membuka thread baru di tiap harness dan menempelkan satu pertanyaan cek yang diberikan agen.
9. Mulai bekerja: dengan orkestrator, buka thread baru dengan model orkestrator Anda. Tanpa orkestrator (`none`), cukup buka thread biasa dan bekerja.

### Contoh: instalasi terkecil
Laptop Windows, hanya Pi, tanpa alat delegasi T3, radar mati, skill pack `none`.
- Orkestrator: `none`; tidak ada pertanyaan tentang cadangan orkestrator.
- Kemampuan harness: web `unknown`, browser `unavailable`; peran operator ditandai `blocked`.
- Probe dilewati; skor benchmark tidak dibaca, dan agen mengatakannya terus terang.
- Adapter skill pack yang ada: Addy `read, not yet run`, dua lainnya `untested`; dengan `none`, setiap tahap memakai prompt sederhana dari `packs/README.md`.
- Verifikasi: Anda menempelkan pertanyaan cek di satu thread Pi baru → `pass`. Radar dan cek lain → `skipped`. Selesai.

## File aturan yang sudah ada

Banyak mesin sudah punya file aturan global, sering berupa *link* yang menunjuk ke satu file bersama milik workflow lain. Agen menunjukkannya seperti ini:

```
~/.claude/CLAUDE.md     → ~/.other-workflow/rules.md   (3,1 KB, sha256 9f2c…)
~/.codex/AGENTS.md      → ~/.other-workflow/rules.md   (target yang sama)
~/.pi/agent/AGENTS.md   (file biasa, 0,4 KB, sha256 41ab…)
~/.gemini/AGENTS.md     (tidak ada)
```

Rekomendasinya selalu: **biarkan yang sudah ada, jangan pasang apa pun di atasnya.** Lalu Anda boleh memindahkan satu harness pada satu waktu, setelah melihat perbedaan antara aturan lama harness itu dan aturan baru.

Saat memindahkan, tidak ada yang disalin atau dihapus. Entri lama (file, *link*, atau *link* yang targetnya sudah hilang) hanya **diganti namanya di tempat** menjadi `<nama>.before-workflow-ird`, misalnya `~/.claude/CLAUDE.md.before-workflow-ird`, lalu entri workflow ini dibuat di path aslinya. *Link* tetap *link* dengan target yang sama, dan file bersama yang ditunjuknya tidak disentuh, jadi harness lain tetap memakai aturan lamanya. Bila nama `.before-workflow-ird` itu sudah terpakai, agen berhenti untuk harness itu.

Agen tidak pernah memindahkan aturan lama ke `local/own-rules.md` atas inisiatifnya sendiri. Bila Anda memintanya, ia boleh menyalin teks dari file yang sudah dipindahkan, setelah mengingatkan bahwa aturan itu akan sampai ke **semua** harness, termasuk yang tidak dimaksud.

Kembali ke keadaan semula: pilih *uninstall*. Untuk setiap path, agen melihat keadaannya sekarang: entri workflow ini yang tidak berubah dihapus dan entri `.before-workflow-ird` dikembalikan namanya; entri yang sudah Anda ubah dibiarkan, dilaporkan, dan ditanyakan terpisah.

## File yang disentuh di komputer Anda

Hanya ini, hanya setelah Anda menyetujui usulannya, dan hanya untuk harness yang Anda pilih:

| Path | Isi |
|---|---|
| `~/.workflow-ird` | *link* atau *junction* ke clone Anda, atau clone itu sendiri bila Anda meng-clone langsung ke sana |
| `~/.workflow-ird/local/` | `install-manifest.md`, `profile.md`, `rules.generated.md`, `inbox.md`, `model-scores.md`, `own-rules.md` (hanya bila Anda memintanya); tidak masuk git |
| file aturan global harness (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` atau `AGENTS.override.md`, `~/.pi/agent/AGENTS.md`, `~/.gemini/AGENTS.md` dan `GEMINI.md`, atau path pengganti yang ditemukan agen) | *link* atau salinan `rules.generated.md`, hanya untuk harness yang Anda pindahkan |
| `<file aturan>.before-workflow-ird`, di folder yang sama | entri lama Anda, hanya diganti namanya; dikembalikan saat *uninstall* |
| tujuan skill: Claude Code `~/.claude/skills/setup-project`, Codex `~/.agents/skills/setup-project`; Antigravity dan Pi di folder skill pengguna yang disebut dokumentasinya, tercantum di usulan | *link* ke skill `setup-project`, hanya bila belum ada apa pun di sana |
| T3 | satu *scheduled task* berjudul `workflow-ird radar` dan, bila perlu, satu proyek T3, bila radar dinyalakan; id keduanya dicatat di manifest |

Pengaturan T3 (`settings.json`) hanya dibaca. Skill pack dipasang per proyek oleh `setup-project`, bukan saat instalasi ini.

## Cara membatalkan

Buka thread di clone dan ketik **run SETUP.md**, lalu pilih *uninstall*. Agen hanya menyentuh path yang tercatat di manifest, dan untuk setiap path ia melihat keadaannya sekarang (tabel di bawah). Ia menghapus hanya *scheduled task* yang id-nya tercatat di manifest, dan terakhir *link* `~/.workflow-ird`. Clone Anda dan `local/` tidak pernah dihapus kecuali Anda memintanya secara terpisah. Cara yang sama dipakai untuk melanjutkan atau membatalkan instalasi yang terputus; aman diulang.

Secara manual, dengan urutan yang aman:
1. Buka `~/.workflow-ird/local/install-manifest.md`. Tabel "Paths" mencatat, per path, entri milik workflow ini (*link* dan targetnya, atau salinan dan SHA-256-nya) dan nama `.before-workflow-ird` bila ada.
2. Untuk setiap file aturan dan *link* skill di tabel itu, lihat keadaannya sekarang:

   | Keadaan path sekarang | Tindakan |
   |---|---|
   | milik workflow ini dan tidak berubah (target atau SHA-256 sama dengan manifest) | hapus (hanya *link*-nya), lalu kembalikan nama entri `.before-workflow-ird` bila ada |
   | milik workflow ini tetapi sudah berubah | biarkan; putuskan sendiri |
   | kosong, dan ada entri `.before-workflow-ird` | kembalikan namanya |
   | berisi sesuatu yang bukan milik workflow ini | biarkan |

3. Di T3, hapus hanya *scheduled task* yang id-nya ada di tabel "Radar" manifest, bukan semua tugas dengan judul itu.
4. Terakhir, hapus *link* `~/.workflow-ird` (hanya *link*-nya; di Windows jangan pakai `Remove-Item -Recurse` pada *junction*, karena isi clone bisa ikut terhapus). Bila `~/.workflow-ird` adalah clone Anda sendiri, biarkan.

## Mengirim laporan instalasi (opsional)

Riwayat instalasi hanya ada di mesin Anda. Penulis butuh laporan dari instalasi sungguhan, jadi di akhir (juga setelah instalasi gagal, dibatalkan, atau di-*uninstall*) agen menawarkan sekali untuk menyusun laporan singkat. Jawab "tidak" dan tawaran itu tidak diulang.

- **Isinya**: hasil dan mode yang dijalankan, OS, *shell*, versi T3 Code, harness yang ada (terdaftar / aktif / teruji), cara folder di-*link* dan file aturan dikirim, apakah path aturan sudah terisi dan pilihan Anda (hanya jenis entrinya), skill pack, radar, versi konstitusi dan commit repo, hasil setiap cek, langkah yang gagal atau membingungkan beserta pesan galatnya, dan kata-kata Anda sendiri. Nama model dan pilihan orkestrator hanya bila Anda setuju.
- **Tidak pernah ada di dalamnya**: nama pengguna, nama mesin, alamat email, token, isi file aturan atau `own-rules.md`, nama proyek, dan tautan thread. Setiap path ditulis relatif terhadap folder home sebagai `~`, termasuk di pesan galat.
- Anda melihat seluruh teksnya dan boleh mengubahnya; tidak ada yang dikirim sebelum Anda menyetujui teks itu.
- Laporan menjadi *issue* **publik** di repo upstream, dikirim dengan akun GitHub Anda sendiri lewat `gh` bila sudah login. Bila tidak, agen memberi teks siap tempel dan tautan *issue* baru. Agen tidak pernah meminta token atau login baru.
- Bisa juga manual: buka *issue* baru di repo upstream dan pilih template **Install report**.

## Fork dan tetap menarik pembaruan upstream

1. Fork di GitHub, lalu clone fork Anda.
2. Tambahkan upstream sekali saja:
   ```
   git remote add upstream https://github.com/izhardputra/workflow-ird
   ```
3. Untuk memperbarui:
   ```
   git fetch upstream
   git merge upstream/main
   ```
   Lalu di thread T3 ketik **run SETUP.md** dan pilih *update*: file aturan dibuat ulang, pilihan Anda tidak berubah.
4. Supaya merge tidak pernah bentrok, simpan hal pribadi di `local/` (profil, `own-rules.md`), bukan di `constitution/`. Bila Anda memang mengubah konstitusi di fork, beri versinya akhiran sendiri (misalnya `1.0.0+nama`) dan catat di `CHANGELOG.md` fork Anda.
5. Ide untuk konstitusi bersama: buka *issue* atau *pull request* ke upstream. Radar menuliskan ide semacam itu sebagai usulan *issue* untuk Anda kirim sendiri; ia tidak mengubah konstitusi dan tidak mengirim apa pun.

## Yang tetap dan yang pilihan

**Tetap (konstitusi):**
- Peran orkestrator dan pekerja; orkestrator hanya mengorkestrasi dan menyaring, pekerja tidak memanggil pekerja lain.
- Penyaringan: besar / kecil-atau-sedang / percakapan; pekerjaan kecil atau sedang ditolak dengan menyebut model dan *effort* yang harus dipakai.
- Format *brief*, tangga *effort*, pengumuman delegasi satu baris.
- Usulan perubahan sebelum perubahan yang tidak diminta; dua kali gagal lalu berhenti; aturan lokasi file; satu thread per pekerjaan dengan serah terima lima butir; tidak ada "selesai" tanpa bukti; penutup *Decisions & assumptions*; review oleh keluarga model lain.
- Tahap pengembangan generik (clarify, spec, plan, build, review, ship); Anda yang memulai setiap tahap.
- Alur `setup-project`: struktur folder, alur git (tidak pernah commit langsung ke `main` setelah commit kerangka pertama, satu branch dan satu PR per tugas atau, tanpa *remote*, merge lokal yang tercatat, judul PR diawali id tugas, *merge commit*, hapus branch setelah merge, tag rilis), "tidak ada PR tanpa baris tugas", dan aturan lokasi file test.

**Pilihan (ditanyakan saat instalasi):**
- Model orkestrator (atau `none`) dan cadangannya saat kuota habis.
- Model, harness, dan *effort* untuk setiap peran (perencana, *coder* berat, *coder* rutin, analis, peneliti web, operator browser, pekerjaan mekanis, pekerjaan massal, *reviewer*), plus baris Anda sendiri.
- Skill pack untuk proyek perangkat lunak: Addy Osmani, Superpowers, Matt Pocock, atau tidak ada.
- Bahasa balasan.
- Radar bulanan: nyala atau mati, dan jamnya.
- Context7 di setiap proyek baru.
- Aturan proyek "tanpa komentar kode": nyala secara default, boleh dimatikan sesuai selera.

Skor model diambil langsung dari situs benchmark publik (default https://benchlm.ai) saat instalasi dan dibaca ulang oleh radar. Sumbernya satu baris di profil yang bisa diganti. Skor hanya satu masukan, di samping kuota dan pengalaman nyata. File `reference/model-scores.example.md` hanyalah contoh bertanggal.

## Bagian yang merupakan opini penulis

Semua ini pilihan desain, bukan kebenaran umum. Silakan tidak setuju:
- **Orkestrator murni** yang tidak mengerjakan apa pun sendiri, dan **menolak pekerjaan kecil**. Alasannya: mengorkestrasi pekerjaan kecil lebih mahal daripada hasilnya, dan model terkuat lebih berguna untuk menilai daripada mengetik.
- **Review oleh keluarga model lain**: asumsi bahwa sebuah model cenderung melewatkan kesalahan keluarganya sendiri.
- **Satu lapis pekerja saja**, walau beberapa skill pack ingin memanggil subagen.
- **Tanpa komentar kode** (bisa dimatikan).
- **Satu PR per tugas** dan daftar tugas di `docs/TASKS.md`, bukan di *issue tracker*.
- **Radar bulanan yang default-nya "tidak ada perubahan"** dan wajib memangkas sebelum menambah aturan.
- **Batas panjang**: `constitution/rules.md` di bawah 800 kata, `constitution/routing.md` di bawah 1.200 kata, kontrak proyek di bawah 400 kata.
- Rekomendasi skill pack di `SETUP.md` dan penilaian di setiap adapter.

## Isi repo

```
README.md  LICENSE  CHANGELOG.md  SETUP.md  .gitignore
.github/ISSUE_TEMPLATE/   install-report.md (template laporan instalasi)
constitution/   rules.md  routing.md  radar.md
skills/setup-project/   SKILL.md  templates/{CLAUDE.md, AGENTS.md, TASKS.md, DEFINITION-OF-DONE.md}
packs/   README.md (kontrak adapter)  addy-osmani.md  superpowers.md  matt-pocock.md
reference/   t3-capabilities.md  model-scores.example.md
templates/   profile.md  inbox.md  install-manifest.md
tools/   generate-rules.sh (membangun local/rules.generated.md dan memeriksanya)
local/   (tidak masuk git; dibuat oleh installer)
```

Status adapter skill pack: Addy Osmani *read, not yet run*; Superpowers dan Matt Pocock *untested*. Setiap adapter mencantumkan URL, rilis, dan commit yang dibaca.

## Lisensi

MIT. Lihat `LICENSE`.
