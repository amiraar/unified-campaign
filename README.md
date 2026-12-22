# Unified Campaign: Stormwreck Isle → Tyranny of Dragons

> **Pemain: jangan baca repo ini.** Hampir semua file di sini berisi rahasia cerita. Yang boleh kamu baca hanya file yang DM kirim langsung kepadamu dari folder [Player Handouts](Player%20Handouts/).

Bahan DM untuk satu kampanye D&D yang menyambung dua petualangan resmi: **Dragons of Stormwreck Isle** (level 1–3) lalu **Tyranny of Dragons** (level 3–15). Teks kampanye ditulis dalam bahasa Indonesia campur Inggris. Riset di DM Resources ditulis dalam bahasa Inggris.

- **Aturan:** D&D 2024 (PHB, DMG, Monster Manual 2024).
- **Party:** lima karakter — Dwarf Cleric, Elf Fighter, Elf Wizard, Halfling Rogue, Human Paladin.

## Isi repo

| Lokasi | Isi |
|---|---|
| [System Instructions.txt](System%20Instructions.txt) | Pegangan utama DM: gaya cerita, arc tiap karakter, aturan rumah, tabel level, NPC Voice Bible, dan checklist. 33 section. |
| [Versi 1/](Versi%201/) | Naskah kampanye, satu file per chapter (0–17). |
| [Player Handouts/](Player%20Handouts/) | Panduan pemain, rekap per chapter, dan README khusus DM tentang cara memakainya. |
| [DM Resources/](DM%20Resources/) | Lima catatan riset (bahasa Inggris): cara menjadi DM yang lebih baik, DMG 2014 vs 2024, narasi combat, mekanik combat 5e, dan sistem dialog Baldur's Gate 3. |
| [Dragons of Stormwreck Isle/](Dragons%20of%20Stormwreck%20Isle/), [Tyranny of Dragons/](Tyranny%20of%20Dragons/) | Teks buku sumber resmi, diekstrak dari PDF. Dipakai sebagai rujukan saat menulis dan mengecek chapter. |
| [extract_pdfs.py](extract_pdfs.py), [_manifest.txt](_manifest.txt) | Skrip pengekstrak teks PDF (butuh `pypdf`) dan daftar PDF yang diproses. Path di skrip masih path lokal lama (`d:/dungeon and dragons`), jadi ubah dulu kalau mau dipakai lagi. |

## Alur chapter

| Chapter | File | Level |
|---|---|---|
| Prolog | [0_Prolog.md](Versi%201/0_Prolog.md) | 1 |
| 1 | [1_Dragon's Rest.md](Versi%201/1_Dragon's%20Rest.md) | 1 |
| 2 | [2_Seagrow Caves.md](Versi%201/2_Seagrow%20Caves.md) | 1 → 2 |
| 3 | [3_Cursed Shipwreck.md](Versi%201/3_Cursed%20Shipwreck.md) | 2 |
| 4 | [4_Clifftop Observatory.md](Versi%201/4_Clifftop%20Observatory.md) | 2 → 3 |
| 5 | [5_Greenest in Flames.md](Versi%201/5_Greenest%20in%20Flames.md) | 3 → 4 |
| 6 | [6_Raiders' Camp.md](Versi%201/6_Raiders'%20Camp.md) | 4 → 5 (atau tetap 4) |
| 7 | [7_Dragon Hatchery.md](Versi%201/7_Dragon%20Hatchery.md) | 5, kalau belum naik di Ch.6 |
| 8 | [8_On the Road.md](Versi%201/8_On%20the%20Road.md) | 5 → 6 |
| 9 | [9_Castle Naerytar.md](Versi%201/9_Castle%20Naerytar.md) | 6 → 7 |
| 10 | [10_Castle in the Clouds.md](Versi%201/10_Castle%20in%20the%20Clouds.md) | 7 → 8 |
| 11 | [11_Council of Waterdeep.md](Versi%201/11_Council%20of%20Waterdeep.md) | 8 → 9 |
| 12 | [12_Sea of Moving Ice.md](Versi%201/12_Sea%20of%20Moving%20Ice.md) | 9 → 10 |
| 13 | [13_Death to the Wyrmspeakers.md](Versi%201/13_Death%20to%20the%20Wyrmspeakers.md) | 10 → 12 |
| 14 | [14_The Cult Strikes Back and Metallic Dragons Arise.md](Versi%201/14_The%20Cult%20Strikes%20Back%20and%20Metallic%20Dragons%20Arise.md) | 12 → 14 |
| 15 | [15_Xonthal's Tower.md](Versi%201/15_Xonthal's%20Tower.md) | 14 |
| 16 | [16_Mission to Thay.md](Versi%201/16_Mission%20to%20Thay.md) | 14 → 15 (opsional) |
| 17 | [17_Tiamat's Return.md](Versi%201/17_Tiamat's%20Return.md) | 14–15 |

Ch.0–4 adalah arc Stormwreck Isle. Ch.5–10 adalah babak Hoard of the Dragon Queen, dan Ch.11–17 babak Rise of Tiamat. Urutan chapter tidak selalu lurus: Ch.12 dan Ch.13 boleh ditukar, tiga serangan di Ch.14 disebar di antara chapter lain, dan sesi council 2–4 (Ch.11 Bagian V) dimainkan di sela chapter lain. Tabel level lengkap ada di System Instructions Section 12.

## Cara pakai

**Sekali di awal**
1. Baca System Instructions, minimal Section 1–5, 10–12, 23–25, dan 33.
2. Jalankan session zero (Section 24.4) dan bagikan [0_Panduan Pemain.md](Player%20Handouts/0_Panduan%20Pemain.md).

**Sebelum tiap sesi**
1. Baca **Ringkasan Satu Halaman** di bagian atas chapter yang akan dimainkan.
2. Baca "Catatan DM — Sebelum Mulai" dan bagian yang kira-kira akan dimainkan.

**Setelah tiap chapter**
1. Isi catatan di akhir chapter (Emotional Memory Log, Faction Fracture Seeds) dan catatan pilihan party.
2. Sesuaikan rekap chapter itu di Player Handouts, lalu kirim ke pemain (cara lengkapnya di [README khusus DM](Player%20Handouts/README%20%28khusus%20DM%29.md)).

## Aturan menulis

Berlaku kalau mengedit file di repo ini:

- **Spoiler Lock** (System Instructions Section 10): teks yang dibacakan atau dikirim ke pemain tidak pernah memakai nama asli pemimpin kultus dan dewi naga. Pakai "Sang Arsitek" dan "Sang Ratu".
- **Batas Narasi** (Section 4): teks untuk dibacakan tidak menentukan pikiran, perasaan, ucapan, atau tindakan karakter pemain.
- **Ringkasan Satu Halaman** harus cocok dengan isi chapter. Kalau beda, yang benar isi chapter.
- File disimpan dalam UTF-8 dengan akhir baris CRLF.

## Hak cipta

Dragons of Stormwreck Isle, Tyranny of Dragons, dan buku aturan D&D adalah milik Wizards of the Coast. Teks di dua folder buku sumber disimpan sebagai rujukan pribadi DM.
