# Bahan 2 (Konsep): KUNCI ROYALE — Arena Siber

> Status: **MENUNGGU KELULUSAN** — pilih Pendekatan A/B/C di bawah sebelum bina.
> Idea asal (user): game ala PUBG — misi solo/berkumpulan, bergerak dari tempat ke tempat mencari clue & flag, pasukan terpantas menang, XP → kedai tools → upgrade, pilih watak.

---

## 1. Konsep Teras

**KUNCI ROYALE** = *battle-arena CTF edutainment* dalam BM. 20-30 pemain/kumpulan "drop" ke satu peta (contoh: kompleks sekolah siber), bergerak antara zon untuk:
1. Cari **clue** (serpihan petunjuk tersembunyi di zon)
2. Bina flag daripada clue (jawab cabaran keselamatan siber)
3. Elak **zon bahaya** (phishing trap, scammer NPC yang "menembak" soalan tipu)
4. Kumpul **XP + Koin Siber** → kedai tools → upgrade

**Mekanik teras (ikut visi awak):**
- **Mod Solo & Berkumpulan** (pasukan 2–5, skor gabungan)
- **Pemenang = terpantas + flag terbanyak** (leaderboard siaran langsung dalam game)
- **Kedai Tools:** Pengenali Phishing (tunjuk petunjuk), Perisai Data (kebal 1 perangkap), Scanner Clue (radius petunjuk), Boots Laju, dll.
- **Upgrade tools** dengan XP terkumpul (Tahap 1 → 2 → 3)
- **Pilih watak** awal: Detektif Aina (bonus speed), Amir Hacker Baik (bonus clue), Farah Media Pro (bonus koin), Uncle Zul Analyst (bonus perisai)
- Data CyberSecurity Malaysia kekal sebagai "Fakta Detektif" dalam loot crates

---

## 2. Tiga Pendekatan Teknikal (pilih satu)

### ⭐ Pendekatan A: "Arena Solo vs Bot" (prototype bijak)
- **Apa:** HTML5 canvas, satu fail, tiada server. Peta 2D top-down, joystick/WASD, **bot pasukan lawan bergerak sendiri** supaya terasa kompetitif. Kedai, watak, XP, leaderboard tempatan (peranti).
- **Kelebihan:** Siap 3–5 hari · modal RM0 · boleh demo ke guru/PIBG serta-merta · tiada isu privasi
- **Kelemahan:** Lawan ialah bot, bukan manusia sebenar (masih terasa race kerana bot ada kelajuan & kecerdasan berbeza)

### Pendekatan B: Multiplayer Live Internet (Firebase/Node + WebSocket)
- **Apa:** Semua pemain dalam peta yang sama secara real-time melalui internet.
- **Kelebihan:** Pengalaman PUBG sebenar penuh
- **Kelemahan:** 3–8 minggu kerja · kos hosting · **isu PDPA/privasi kanak-kanak** (data pemain atas internet) · perlu moderasi — risiko tinggi untuk produk sekolah
- **Verdict:** JANGAN dulu. Ini arah Fasa akhir selepas produk terbukti.

### Pendekatan C: LAN Kelas (guru hos, murid join via WiFi sekolah)
- **Apa:** Laptop guru jadi pelayan kecil (Node.js); murid buka pelayar → join via WiFi sekolah. Peta yang sama, kompetisi manusia sebenar, **tanpa internet & tanpa data keluar**.
- **Kelebihan:** Kompetisi sebenar (bukan bot) · selamat dari segi privasi · sesuai dengan realiti sekolah Malaysia (WiFi sekolah, BYOD terhad)
- **Kelemahan:** Perlu laptop guru + setup ringkas; murid perlu peranti (boleh 1 peranti per kumpulan)

---

## 3. Laluan Disyorkan: A → C → (B bila sudah besar)

1. **Bina A sekarang** (Arena Solo vs Bot) — bukti konsep + demo jualan. Reuse 6 misi & fakta CSM dari Bahan 1 sebagai kandungan zon.
2. Kalau guru suka → tambah **C (LAN Kelas)** sebagai mod kedua dalam produk sama. Harga naik: lesen kelas RM299–499.
3. B (internet live) hanya jika ada permintaan besar + rakan kongsi (contoh program CyberSAFE).

**Kandungan dipinjam dari Bahan 1:** 6 zon = 6 misi asal (phishing, kata laluan, data peribadi, penipuan, media sosial, pelaporan) + kad fakta CSM sebagai loot.

---

## 4. Skrin & Aliran (Pendekatan A)

1. **Lobi:** pilih watak (4 watak, bonus berbeza) → pilih mod (Solo / Bot Team)
2. **Drop:** peta kompleks sekolah siber, 8 zon berlabel, timer 5 minit
3. **Gameplay:** bergerak → masuk zon → cabaran pop-up (pilihan A/B/C macam Bahan 1) → betul = flag + XP + Koin; salah = -masa & NPC scammer mengejar
4. **Kedai:** boleh dibuka antara zon (pause ringan) — beli/upgrade tools dengan Koin
5. **Penamat:** leaderboard (awak vs 3 bot pasukan), sijil jika menang, statistik XP/tools
6. **Profil:** XP kekal dalam peranti (localStorage) → level & tools kekal untuk sesi seterusnya

---

## 5. Anggaran Usaha (Pendekatan A)

| Komponen | Masa |
|---|---|
| Peta + pergerakan + kawalan mobile | 1 hari |
| Sistem zon/cabaran (reuse soalan Bahan 1) | 1 hari |
| Bot pasukan + leaderboard | 0.5 hari |
| Kedai + XP + watak + simpanan | 1 hari |
| Polish visual + audio ringan + test | 0.5–1 hari |
| **Jumlah** | **4–5 hari kerja** |
