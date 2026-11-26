# Panduan Duplicate Aplikasi Dapur Kita

Panduan ini menerangkan cara membuat salinan aplikasi **Dapur Kita** untuk kawasan lain (contoh: *Dapur Kita Ipoh*, *Dapur Kita Kuala Kangsar*). Salinan baharu akan ada database, pautan dan jenama sendiri, dan tidak bercampur dengan aplikasi asal.

> **Anggaran masa:** 30–60 minit
> **Kos:** Percuma (Firebase pelan Spark + Vercel pelan Hobby)

---

## Isi Kandungan

1. [Apa yang diperlukan](#1-apa-yang-diperlukan)
2. [Struktur aplikasi](#2-struktur-aplikasi)
3. [Langkah 1: Salin kod](#3-langkah-1-salin-kod)
4. [Langkah 2: Cipta projek Firebase](#4-langkah-2-cipta-projek-firebase)
5. [Langkah 3: Sambung Firebase ke aplikasi](#5-langkah-3-sambung-firebase-ke-aplikasi)
6. [Langkah 4: Tukar jenama](#6-langkah-4-tukar-jenama)
7. [Langkah 5: Tukar kawasan & zon](#7-langkah-5-tukar-kawasan--zon)
8. [Langkah 6: Tukar warna & kategori (pilihan)](#8-langkah-6-tukar-warna--kategori-pilihan)
9. [Langkah 7: Deploy ke Vercel](#9-langkah-7-deploy-ke-vercel)
10. [Langkah 8: Ujian akhir](#10-langkah-8-ujian-akhir)
11. [Rujukan: struktur data Firebase](#11-rujukan-struktur-data-firebase)
12. [Masalah biasa & penyelesaian](#12-masalah-biasa--penyelesaian)

---

## 1. Apa yang diperlukan

| Perkara | Kegunaan | Pautan |
|---|---|---|
| Akaun GitHub | Simpan kod | https://github.com |
| Akaun Google | Firebase (database & login tanpa nama) | https://console.firebase.google.com |
| Akaun Vercel | Hosting laman web | https://vercel.com |
| Editor teks | Edit `index.html` (VS Code disyorkan, atau edit terus di GitHub) | https://code.visualstudio.com |

Tiada `npm install` atau proses build diperlukan. Seluruh aplikasi ialah **satu fail `index.html`**.

---

## 2. Struktur aplikasi

```
taiping-local-explorer/
├── index.html              ← SELURUH aplikasi (HTML + CSS + JavaScript)
├── README.md
└── PANDUAN-DUPLICATE.md    ← fail ini
```

Teknologi yang digunakan (semua dimuatkan melalui CDN, tiada pemasangan):

| Teknologi | Fungsi |
|---|---|
| Tailwind CSS (CDN) | Gaya & susun atur |
| Font Awesome 6.4 | Ikon |
| Google Fonts (Instrument Serif + Plus Jakarta Sans) | Tulisan |
| Firebase Realtime Database | Simpan menu & hantaran komuniti (realtime) |
| Firebase Anonymous Auth | Kenal pasti pemilik menu/hantaran tanpa perlu daftar akaun |
| WhatsApp (`wa.me`) | Hantar tempahan terus kepada penjual |
| PWA (manifest + service worker dijana dalam kod) | Boleh dipasang ke skrin utama telefon |

---

## 3. Langkah 1: Salin kod

Pilih **satu** cara:

**Cara A: Repo baharu di GitHub (disyorkan)**
1. Buka https://github.com/new
2. Nama repo, contoh: `dapurkita-ipoh`. Pilih **Public** atau **Private**.
3. Klik **Create repository**.
4. Klik **uploading an existing file**, kemudian muat naik `index.html` dari repo asal.
5. Klik **Commit changes**.

**Cara B: Guna Git di komputer**
```bash
git clone https://github.com/abdulnafi99/taiping-local-explorer.git dapurkita-ipoh
cd dapurkita-ipoh
rm -rf .git
git init
git add .
git commit -m "Initial commit: duplicate Dapur Kita"
git branch -M main
git remote add origin https://github.com/NAMA_ANDA/dapurkita-ipoh.git
git push -u origin main
```

> ⚠️ **Jangan guna Firebase yang sama** dengan aplikasi asal. Kalau guna yang sama, menu dan hantaran kedua-dua aplikasi akan bercampur.

---

## 4. Langkah 2: Cipta projek Firebase

### 4.1 Cipta projek
1. Buka https://console.firebase.google.com
2. Klik **Add project** (Tambah projek).
3. Nama projek, contoh: `dapurkita-ipoh`.
4. Google Analytics: boleh **matikan** (pilihan sahaja).
5. Klik **Create project**.

### 4.2 Aktifkan Realtime Database
1. Menu kiri: **Build → Realtime Database → Create Database**.
2. Lokasi: pilih **Singapore (asia-southeast1)**, paling dekat dengan Malaysia.
3. Pilih **Start in locked mode**, kemudian klik **Enable**.
4. Salin URL database yang dipaparkan, contohnya:
   `https://dapurkita-ipoh-default-rtdb.asia-southeast1.firebasedatabase.app`

### 4.3 Tetapkan Rules (peraturan keselamatan)
Pergi ke tab **Rules**, padam semua, dan tampal peraturan ini:

```json
{
  "rules": {
    "vendors": {
      ".read": true,
      "$id": {
        ".write": "auth != null && ((!data.exists() && newData.child('ownerUid').val() === auth.uid) || (data.exists() && data.child('ownerUid').val() === auth.uid))"
      }
    },
    "community_posts": {
      ".read": true,
      "$id": {
        ".write": "auth != null && ((!data.exists() && newData.child('ownerUid').val() === auth.uid) || (data.exists() && data.child('ownerUid').val() === auth.uid))",
        "likes": {
          ".write": "auth != null && newData.isNumber()"
        },
        "comments": {
          "$cid": {
            ".write": "auth != null && ((!data.exists() && newData.child('ownerUid').val() === auth.uid) || (data.exists() && data.child('ownerUid').val() === auth.uid))"
          }
        }
      }
    }
  }
}
```

Klik **Publish**.

Maksud peraturan ini:
- Sesiapa sahaja boleh **membaca** menu dan hantaran.
- Hanya pengguna yang sudah login (tanpa nama) boleh **menulis**.
- Hanya **pemilik** boleh edit atau padam menu, hantaran dan balasan sendiri.
- Sesiapa yang login boleh tekan ❤️ (kemas kini kiraan *likes*).

### 4.4 Aktifkan Anonymous Authentication
1. Menu kiri: **Build → Authentication → Get started**.
2. Tab **Sign-in method**, pilih **Anonymous**, hidupkan **Enable**, kemudian **Save**.
3. Tab **Settings → Authorized domains**. Domain Vercel anda (contoh `dapurkita-ipoh.vercel.app`) akan ditambah di sini selepas Langkah 7.

### 4.5 Daftar Web App & dapatkan config
1. Klik ⚙️ **Project settings** (di sebelah *Project Overview*).
2. Bahagian **Your apps**, klik ikon **`</>`** (Web).
3. Nama app: `dapurkita-ipoh-web`. **Tidak perlu** tanda Firebase Hosting.
4. Klik **Register app**.
5. Salin objek `firebaseConfig` yang dipaparkan. Ia kelihatan begini:

```js
const firebaseConfig = {
  apiKey: "AIza....",
  authDomain: "dapurkita-ipoh.firebaseapp.com",
  databaseURL: "https://dapurkita-ipoh-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "dapurkita-ipoh",
  storageBucket: "dapurkita-ipoh.firebasestorage.app",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123",
  measurementId: "G-XXXXXXX"
};
```

> 💡 Kalau `databaseURL` tiada dalam config, tambah sendiri menggunakan URL dari langkah 4.2.
> 💡 `apiKey` Firebase **bukan rahsia**. Ia memang selamat diletakkan dalam kod laman web. Keselamatan data dikawal oleh *Rules* di langkah 4.3.

---

## 5. Langkah 3: Sambung Firebase ke aplikasi

Buka `index.html` dan cari (Ctrl+F):

```
const firebaseConfig = {
```

Gantikan **seluruh objek** itu dengan config anda dari langkah 4.5. Simpan fail.

---

## 6. Langkah 4: Tukar jenama

Gunakan **Ctrl+F** (atau *Find & Replace*, Ctrl+H) dalam `index.html`.

### 6.1 Nama aplikasi & teks utama

| Cari | Tukar kepada (contoh) | Lokasi |
|---|---|---|
| `<title>Dapur Kita \| Direktori Makanan Home-based Taiping, Kamunting & Batu Kurau</title>` | `<title>Dapur Kita Ipoh \| Direktori Makanan Home-based Ipoh</title>` | Tajuk tab pelayar |
| `content="DapurKita"` (2 tempat) | `content="DapurIpoh"` | Nama app bila dipasang di telefon |
| `content="Direktori Makanan Home-based & Papan Komuniti Warga Taiping, Kamunting & Batu Kurau"` | Penerangan kawasan anda | Penerangan SEO |
| `Dapur <span class="italic">Kita</span>` | `Dapur <span class="italic">Ipoh</span>` | Logo di splash, header & modal Bantuan |
| `Masakan rumah Taiping, Kamunting & Batu Kurau` | `Masakan rumah Ipoh & sekitar` | Splash screen |
| `Lapar? <span class="italic text-ink-soft">Kita ada.</span>` | Slogan anda | Tajuk besar halaman utama |
| `Papan warga · Taiping, Kamunting & Batu Kurau` | `Papan warga · Ipoh` | Kad komuniti |
| `*TEMPAHAN BAHARU DAPUR KITA* 🍳` | `*TEMPAHAN BAHARU DAPUR IPOH* 🍳` | Mesej WhatsApp kepada penjual |
| `melalui portal *Dapur Kita*` | `melalui portal *Dapur Ipoh*` | Mesej WhatsApp kepada penjual |
| `name: "Dapur Kita Taiping, Kamunting & Batu Kurau"` | `name: "Dapur Kita Ipoh"` | Manifest PWA |
| `short_name: "DapurKita"` | `short_name: "DapurIpoh"` | Manifest PWA |

> 💡 Cara paling mudah: guna **Find & Replace** untuk `Taiping, Kamunting & Batu Kurau` dan gantikan dengan nama kawasan anda. Semak setiap tempat sebelum tekan *Replace All*.

### 6.2 Kunci storan pelayar (disyorkan)

Aplikasi menyimpan tetapan pengguna (tema, simpanan ♡, nama pembeli) dalam `localStorage` dengan awalan `dapur_kita_`. Kalau kedua-dua aplikasi dibuka pada domain yang **sama**, tetapan akan bercampur. Kalau domain berbeza, ini tidak wajib, tetapi sebaiknya ditukar juga:

**Find & Replace:** `dapur_kita_` → `dapur_ipoh_`

### 6.3 Ikon aplikasi

Ikon dijana dalam kod sebagai SVG. Cari:
```
const iconSvg =
```
Warna boleh ditukar: `fill="#111111"` (latar) dan `fill="#d6f36a"` (aksen sudu).

### 6.4 Teks tour panduan

Cari `const tourPoints = [` dan ubah teks `title` dan `desc` untuk setiap langkah jika perlu. Untuk memaksa tour dipaparkan semula kepada semua pengguna, tukar `dapur_kita_tour_seen_v4` kepada versi baharu (contoh `_v5`).

---

## 7. Langkah 5: Tukar kawasan & zon

Ini bahagian **paling penting**. Aplikasi asal ada dua kawasan:
- **Kawasan A:** Taiping & Kamunting (lalai)
- **Kawasan B:** Batu Kurau
- *(Selama: "Akan datang", butang sahaja)*

Senarai zon (taman/kampung) perlu sama di **5 tempat**. Kalau tidak sama, menu tidak akan muncul bila ditapis.

### 7.1 Butang penapis zon (halaman katalog)
Cari `id="zonePanel"`. Di dalamnya ada 3 kumpulan:

| ID kumpulan | Isi asal |
|---|---|
| `filterBatuKurauGroup` | Zon Kawasan B |
| `filterKamuntingGroup` | Zon Kawasan A (bahagian 1) |
| `filterTaipingGroup` | Zon Kawasan A (bahagian 2) |

Setiap butang zon kelihatan begini:
```html
<button onclick="setZoneFilter('Taman Kaya', this)" class="zone-btn chip chip-sm">Taman Kaya</button>
```
- Teks dalam `setZoneFilter('...')` ialah **nilai sebenar** yang mesti sama dengan pilihan dalam borang.
- Teks di antara `>` dan `</button>` hanyalah label yang dipaparkan (boleh dipendekkan).

### 7.2 Pilihan zon dalam borang **Topik Komuniti**
Cari `id="postZone"`. Ada 3 `<optgroup>`: `postOptBatuKurau`, `postOptKamunting`, `postOptTaiping`.
```html
<option value="Taman Kaya">Taman Kaya</option>
```

### 7.3 Pilihan zon dalam borang **Daftar Dapur**
Cari `id="regZone"`. Ada 3 `<optgroup>`: `regOptBatuKurau`, `regOptKamunting`, `regOptTaiping`. Formatnya sama seperti 7.2.

### 7.4 Senarai zon Kawasan B dalam JavaScript
Cari:
```js
const batuKurauZones = [
```
Senarai ini menentukan zon mana yang tergolong dalam **Kawasan B**. Semua zon lain dianggap **Kawasan A**. Masukkan **semua** zon Kawasan B anda di sini, dieja **tepat sama** seperti dalam `value="..."`.

### 7.5 Nama kawasan (modal "Anda di mana?")
Cari `id="regionModal"`, kemudian tukar:
- `selectRegion('Taiping & Kamunting')` dan teks `Taiping & Kamunting` → nama Kawasan A
- `selectRegion('Batu Kurau')` dan teks `Batu Kurau` → nama Kawasan B
- `selectComingSoonRegion('Selama')` → kawasan "akan datang" (atau padam butang ini)

Kemudian **Find & Replace** dalam bahagian JavaScript:

| Cari | Tukar kepada |
|---|---|
| `'Taiping & Kamunting'` | `'Nama Kawasan A'` (contoh `'Ipoh Utara'`) |
| `'Batu Kurau'` | `'Nama Kawasan B'` (contoh `'Ipoh Selatan'`) |
| `'Pekan Batu Kurau'` | Zon lalai Kawasan B (zon pertama dalam senarai 7.4) |
| `'Taman Jana / Bukit Jana'` | Zon lalai Kawasan A |

Juga tukar teks header lalai: cari `id="currentHeaderRegionText"` dan ubah teks `Taiping & Kamunting`.

> 💡 **Hanya satu kawasan?** Kosongkan senarai `batuKurauZones` (jadikan `[]`), padam butang `regionBtnBatuKurau` dalam `regionModal`, dan padam kumpulan `filterBatuKurauGroup`, `postOptBatuKurau` serta `regOptBatuKurau`.

### Senarai semak zon ✅
- [ ] Butang penapis (`zonePanel`)
- [ ] Borang komuniti (`postZone`)
- [ ] Borang daftar (`regZone`)
- [ ] Senarai `batuKurauZones` (zon Kawasan B sahaja)
- [ ] Nama kawasan & zon lalai dalam JavaScript

---

## 8. Langkah 6: Tukar warna & kategori (pilihan)

### 8.1 Warna
Cari `:root {` dalam bahagian `<style>`. Warna utama:

| Pemboleh ubah | Asal | Fungsi |
|---|---|---|
| `--c-ink` | `17 17 17` (hitam) | Teks & butang utama |
| `--c-paper` | `243 243 241` (kelabu lembut) | Latar halaman |
| `--c-card` | `255 255 255` (putih) | Latar kad |
| `--lime` | `#d6f36a` (hijau limau) | Aksen (butang +, WhatsApp) |

> ⚠️ Nilai `--c-*` ditulis dalam format **RGB tanpa koma** (contoh `17 17 17`), bukan `#111111`.

Warna **mod gelap** pula ada di bawah `html.dark {`.

Jika menukar `--lime`, tukar juga dalam `tailwind.config` (cari `lime: { DEFAULT: '#d6f36a'`).

### 8.2 Kategori makanan
Kategori perlu sama di 2 tempat:

1. **Butang penapis.** Cari `class="cat-btn chip"`:
   ```html
   <button onclick="setCategoryFilter('Lauk-Pauk', this)" class="cat-btn chip">🍛 Lauk & Nasi</button>
   ```
2. **Borang daftar.** Cari `id="regCategory"`:
   ```html
   <option value="Lauk-Pauk">Lauk-Pauk & Nasi</option>
   ```

> ⚠️ Jangan tukar butang `Ready Stock`, `Pre-Order` dan `Seminggu Awal`. Ini ialah **status**, bukan kategori, dan digunakan dalam logik kod.

### 8.3 Topik komuniti
Sama seperti kategori: butang `class="post-filter-btn chip"` dan pilihan `id="postCategory"` mesti sepadan.

---

## 9. Langkah 7: Deploy ke Vercel

1. Pastikan semua perubahan sudah di-**commit & push** ke branch `main` di GitHub.
2. Buka https://vercel.com/new
3. **Import Git Repository**, pilih repo anda (contoh `dapurkita-ipoh`).
4. Tetapan:
   - **Framework Preset:** `Other`
   - **Root Directory:** `./`
   - **Build Command:** *(kosongkan)*
   - **Output Directory:** *(kosongkan)*
5. Klik **Deploy**.
6. Selepas siap, anda akan dapat pautan seperti `https://dapurkita-ipoh.vercel.app`.

### Selepas deploy
- **Firebase:** pergi ke **Authentication → Settings → Authorized domains → Add domain** dan masukkan domain Vercel anda (tanpa `https://`).
- **Akses umum:** jika pelawat diminta login Vercel, buka projek di Vercel → **Settings → Deployment Protection** dan pastikan domain production tidak dilindungi.
- **Kemas kini automatik:** setiap kali anda push ke `main`, Vercel akan deploy versi baharu secara automatik.

> 💡 **Domain sendiri** (contoh `dapuripoh.my`): Vercel → projek → **Settings → Domains → Add**. Ikut arahan DNS yang diberi, kemudian tambah domain itu juga dalam *Authorized domains* Firebase.

---

## 10. Langkah 8: Ujian akhir

Buka laman baharu di **telefon** dan semak:

- [ ] Splash screen dipaparkan dengan nama baharu
- [ ] Tiada banner merah "Sambungan Firebase bermasalah"
- [ ] Butang lokasi menunjukkan nama kawasan baharu
- [ ] **Daftar menu:** tekan ➕ → *Iklan menu dapur rumah*, isi borang, terbitkan
- [ ] Menu baharu muncul di katalog
- [ ] Tapis ikut zon: menu muncul bila zon dipilih
- [ ] Tukar kawasan: menu Kawasan A tidak muncul di Kawasan B
- [ ] Buka menu, tekan **Tempah melalui WhatsApp**, isi borang. WhatsApp dibuka dengan mesej berjenama baharu
- [ ] Edit & padam menu sendiri berfungsi
- [ ] **Komuniti:** tulis hantaran, balas, tekan ❤️
- [ ] Simpan menu (♡) dan buka tab *Disimpan*
- [ ] Mod gelap: tekan 🌙 di header
- [ ] Pasang ke skrin utama (Android: menu ⋮ → *Install app*; iPhone Safari: *Share → Add to Home Screen*)
- [ ] Kongsi pautan menu: pautan membuka terus butiran menu

Untuk diagnostik, buka Console pelayar (F12) dan taip `debugFirebase()`.

---

## 11. Rujukan: struktur data Firebase

Data disimpan dalam Realtime Database dengan struktur ini. Anda boleh lihat dan edit data di **Firebase Console → Realtime Database → Data**.

```
(root)
├── vendors/
│   └── {idAuto}/
│       ├── kitchenName   : "Dapur Kak Siti"
│       ├── menuTitle     : "Nasi Lemak Sambal Sotong"
│       ├── category      : "Lauk-Pauk" | "Kuih & Dessert" | "Sambal/Pes" | "Minuman"
│       ├── status        : "Ready Stock" | "Pre-Order" | "Seminggu Awal"
│       ├── zone          : "Taman Kaya"        ← mesti sepadan dengan senarai zon
│       ├── neighborhood  : "Taman Kaya"
│       ├── price         : 8.5
│       ├── delivery      : "Self-Pickup / COD RM3"
│       ├── phone         : "60123456789"       ← format antarabangsa tanpa +
│       ├── desc          : "Resepi warisan..."
│       ├── image         : "data:image/jpeg;base64,..." atau URL gambar
│       ├── createdAt     : 1764000000000
│       └── ownerUid      : "uid-firebase-pemilik"
│
└── community_posts/
    └── {idAuto}/
        ├── author        : "Puan Zai"
        ├── authorZone    : "Taman Kaya"
        ├── category      : "Open Order Hari Ini"
        ├── title         : "Ada open order pulut kuning?"
        ├── content       : "..."
        ├── phone         : "60123456789"       ← pilihan
        ├── timestamp     : 1764000000000
        ├── likes         : 4
        ├── ownerUid      : "uid-firebase-pemilik"
        └── comments/
            └── {idAuto}/
                ├── author    : "Amir"
                ├── zone      : "Taiping / Kamunting / Batu Kurau"
                ├── text      : "Kak Siti ada buat!"
                ├── timestamp : 1764000000000
                └── ownerUid  : "uid-firebase-pemilik"
```

**Nota penting:**
- Gambar dimampatkan (maksimum 600px, JPEG 75%) dan disimpan terus dalam database sebagai base64. Pelan percuma Firebase (Spark) memberi 1 GB storan dan 10 GB muat turun sebulan, cukup untuk ratusan menu.
- Pemilik dikenal pasti melalui login tanpa nama. Jika pengguna **padam data pelayar** atau tukar telefon, mereka **tidak boleh** edit menu lama lagi. Admin boleh padam atau edit terus di Firebase Console.
- Untuk **pindah data** dari aplikasi asal: Firebase Console asal → Realtime Database → ⋮ → **Export JSON**, kemudian Firebase baharu → ⋮ → **Import JSON**. Hanya lakukan ini jika memang mahu data yang sama.

---

## 12. Masalah biasa & penyelesaian

| Masalah | Punca | Penyelesaian |
|---|---|---|
| Banner merah "🔒 Firebase Rules menyekat bacaan data" | Rules belum di-publish | Ulang langkah 4.3 |
| Banner "🌐 databaseURL tidak sah" | `databaseURL` salah atau tiada | Salin URL dari Realtime Database (langkah 4.2) |
| "⏳ Sedang mengesahkan identiti..." berterusan | Anonymous Auth belum diaktifkan | Ulang langkah 4.4 |
| Gagal terbitkan menu ("Ralat rangkaian") | Rules menolak penulisan | Semak Rules (4.3) dan Auth (4.4) |
| Menu didaftar tetapi tidak muncul | Zon tidak tergolong dalam kawasan semasa | Semak senarai `batuKurauZones` (7.4) dan tukar kawasan |
| Tapis zon tidak menunjukkan menu | Ejaan `setZoneFilter('...')` ≠ `value="..."` | Selaraskan ejaan (langkah 7) |
| Laman masih versi lama | Cache pelayar | Tarik skrin ke bawah untuk muat semula, atau buka dalam tab Incognito |
| Pautan Vercel minta login | Deployment Protection | Vercel → Settings → Deployment Protection |
| Butang WhatsApp tidak buka chat | Nombor penjual salah format | Pastikan nombor bermula dengan `60` (contoh `60123456789`) |

---

*Dijana untuk projek Dapur Kita: direktori makanan home-based komuniti.*
