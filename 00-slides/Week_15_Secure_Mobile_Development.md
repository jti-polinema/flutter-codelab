---
marp: true
theme: default
paginate: true
size: 16:9
---

<style>
section {
  font-size: 19px;
  padding: 66px 70px 82px 70px;
  color: #1b1b1b;
  background:
    linear-gradient(90deg, #f7941d 0%, #fdb913 100%) 0 0 / 100% 10px no-repeat,
    linear-gradient(155deg, #ffffff 55%, #eef0f2 100%);
  background-repeat: no-repeat;
}
section h1 { font-size: 32px; color: #111; margin: 0.3em 0; border-bottom: none; }
section h2 { font-size: 25px; color: #333; margin: 0.3em 0; }
section h3 { font-size: 20px; color: #1b2a4a; margin: 0.25em 0; }
section p, section ul, section ol { margin: 0.25em 0; }
section ul, section ol { padding-left: 1.25em; }
section li { margin: 0.16em 0; }
section table { font-size: 16px; }
section pre, section code { font-size: 14px; }
section pre { margin: 0.25em 0; line-height: 1.2; }
section blockquote { font-size: 17px; }
section::before {
  content: "POLITEKNIK NEGERI MALANG\AJURUSAN TEKNOLOGI INFORMASI";
  position: absolute;
  top: 26px;
  right: 36px;
  width: 360px;
  text-align: right;
  padding-right: 92px;
  white-space: pre;
  font-size: 12px;
  font-weight: 600;
  line-height: 1.45;
  color: #1b2a4a;
  background: url('jti-polinema-logo.png') no-repeat right center / 96px 48px;
  z-index: 10;
}
section::after {
  content: "D4 Teknik Informatika  ·  " counter(page);
  position: absolute;
  left: 0; right: 0; bottom: 0;
  height: 30px;
  padding-left: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ffffff;
  font-size: 13px;
  background:
    url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="200" height="30"><text x="100" y="20" text-anchor="middle" font-family="Arial" font-size="13" font-weight="bold" fill="%231b2a4a">jti.polinema.ac.id</text></svg>') no-repeat left top / 200px 30px,
    linear-gradient(to right, #f7941d 0 200px, #1b2a4a 200px 100%);
}
section.lead { justify-content: center; text-align: left; padding-left: 80px; }
section.lead h1 { font-size: 44px; font-weight: 800; color: #111; }
section.lead h2 { font-size: 30px; font-weight: 600; color: #666; margin-top: 0; }
section.lead h3 { font-size: 18px; font-weight: 500; color: #222; margin-top: 16px; }
section.lead p { color: #333; }
section.fit { display: flex; flex-direction: column; justify-content: center; }
section.fit h1 { font-size: 28px; margin: 0.2em 0; }
section.fit h2 { font-size: 23px; margin: 0.2em 0; }
section.fit h3 { font-size: 19px; margin: 0.2em 0; }
section.fit p, section.fit ul, section.fit ol { margin: 0.2em 0; }
section.fit li { margin: 0.12em 0; }
section.fit pre { margin: 0.2em 0; line-height: 1.15; }
section.fit pre, section.fit code { font-size: 12px; }
section.fit blockquote { font-size: 16px; margin: 0.2em 0; }
section.fit table { font-size: 15px; }
</style>

<!-- _class: lead -->

# Minggu 15
## Secure Mobile Development

**Pemrograman Mobile**

OWASP Mobile Top 10 | Secure Storage | Privacy & Hardening

> Keamanan bukan fitur tambahan, melainkan properti sistem yang harus dirancang, diuji, dan dipertanggungjawabkan.

---

<!-- _class: fit -->

# Tujuan Pembelajaran

Setelah sesi ini, mahasiswa mampu:

1. Menjelaskan OWASP Mobile Top 10 dan memetakan risiko pada aplikasi Flutter.
2. Menyimpan kredensial dan data sensitif menggunakan secure storage.
3. Mengelola secrets dan konfigurasi tanpa menanamkannya di kode sumber.
4. Menerapkan keamanan komunikasi API, certificate pinning, dan hardening build.
5. Melakukan privacy review, data minimization, serta menyusun risk register.
6. Menggunakan AI sebagai asisten review dengan verifikasi manual yang terdokumentasi.

---

<!-- _class: fit -->

# Posisi Minggu 15 dalam Alur Semester

```text
M1–M7  fondasi Flutter, API, storage, auth, arsitektur
   ↓
M8     review proyek dan kualitas kolaborasi
   ↓
M9–M12 AI-assisted development, performa, testing
   ↓
M13–M14 CI/CD, deployment, monitoring
   ↓
M15    security review & hardening   ← sesi ini
   ↓
M16    final project expo & pertanggungjawaban teknis
```

- Minggu sebelumnya menjawab: apakah aplikasi berjalan dan terpantau?
- Minggu ini menjawab: apakah aplikasi aman, minimal data, dan tahan penyalahgunaan?
- Hasil minggu ini menjadi bagian dari penilaian akhir proyek.

---

<!-- _class: fit -->

# Mengapa Keamanan Mobile Berbeda?

- Perangkat berada di tangan pengguna dan dapat hilang atau di-root/jailbreak.
- Aplikasi klien tidak dapat dipercaya: kode dapat di-reverse engineer.
- Jaringan publik membuka peluang penyadapan dan man-in-the-middle.
- Data pribadi sering tersimpan di cache, log, clipboard, dan screenshot.
- Backend tetap menjadi otoritas keputusan; validasi klien saja tidak cukup.

> Asumsi dasar: **semua yang dikirim ke perangkat dapat dibaca**. Rahasia sejati tidak boleh berada di klien.

---

<!-- _class: fit -->

# Threat Modeling Sederhana

| Aset | Ancaman contoh | Kontrol utama |
|---|---|---|
| Token akses | Pencurian dari storage/log | Secure storage, redaksi log, token pendek |
| Data pengguna | Akses tidak sah, backup bocor | Enkripsi, `allowBackup=false`, minimisasi |
| API | IDOR, injeksi, replay | Otorisasi server, validasi, rate limit |
| Build aplikasi | Repackaging, modifikasi | Obfuscation, integritas, pinning |

- Risiko dipahami sebagai kombinasi **kemungkinan** dan **dampak**.
- Prioritaskan aset dengan dampak tinggi: kredensial, data pribadi, dan aksi bernilai.

---

<!-- _class: fit -->

# OWASP Mobile Top 10 (2024)

| Kode | Risiko | Fokus pada aplikasi Flutter |
|---|---|---|
| M1 | Improper Credential Usage | Token/API key tertanam atau tersimpan lemah |
| M2 | Inadequate Supply Chain Security | Dependensi usang/tidak terverifikasi |
| M3 | Insecure Authentication/Authorization | Pengecekan hanya di klien, IDOR |
| M4 | Insufficient Input/Output Validation | Input tidak divalidasi, data tak tepercaya |
| M5 | Insecure Communication | HTTP, pinning dimatikan, TLS lemah |
| M6 | Inadequate Privacy Controls | Data berlebih, log dan analytics sensitif |
| M7 | Insufficient Binary Protections | Release tanpa obfuscation, mudah dimodifikasi |
| M8 | Security Misconfiguration | Debug aktif, permission berlebih, backup terbuka |
| M9 | Insecure Data Storage | Token di SharedPreferences/plain file |
| M10 | Insufficient Cryptography | Kriptografi buatan sendiri, kunci hardcoded |

---

<!-- _class: fit -->

# M1 & M9: Kredensial dan Penyimpanan Data

- Kredensial mencakup token akses, refresh token, API key, dan session cookie.
- `SharedPreferences` menyimpan data sebagai plain text dan dapat dibaca pada perangkat yang di-root.
- Secure storage memanfaatkan **Keystore/Keychain** yang dikelola sistem operasi.
- Token tetap harus berumur pendek, dapat dicabut, dan tidak ditulis ke log.
- Data sensitif di memori juga perlu diminimalkan dan dibersihkan saat logout.

> Mengenkripsi file tanpa strategi kunci yang benar hanya memberi rasa aman semu.

---

<!-- _class: fit -->

# Secure Storage di Flutter

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class TokenStore {
  TokenStore(this._storage);

  final FlutterSecureStorage _storage;

  static const _accessKey = 'access_token';
  static const _refreshKey = 'refresh_token';

  Future<void> save(String access, String refresh) async {
    await _storage.write(key: _accessKey, value: access);
    await _storage.write(key: _refreshKey, value: refresh);
  }

  Future<String?> readAccess() => _storage.read(key: _accessKey);

  Future<void> clear() async {
    await _storage.delete(key: _accessKey);
    await _storage.delete(key: _refreshKey);
  }
}
```

- Gunakan opsi platform yang sesuai (Keystore pada Android, Keychain pada iOS).
- Bungkus dalam abstraksi agar mudah diuji dan diganti.

---

<!-- _class: fit -->

# Siklus Hidup Token

```text
Login → access token (pendek) + refresh token (terlindungi)
     → API call dengan access token
     → 401 → refresh → token baru
     → logout / ganti perangkat → revoke & hapus lokal
```

- Access token pendek mengurangi jendela penyalahgunaan.
- Refresh token wajib disimpan di secure storage dan dirotasi oleh server.
- Sinkronkan pencabutan token di backend saat logout atau ganti password.
- Jangan menaruh token pada URL, query string, atau pesan log.

> Uji skenario 401, token kedaluwarsa, dan refresh gagal — bukan hanya alur sukses.

---

<!-- _class: fit -->

# Manajemen Secrets

| Lokasi | Penilaian | Catatan |
|---|---|---|
| Hardcoded di Dart | Tidak aman | Mudah diekstrak dari binary |
| `.env` yang di-commit | Tidak aman | Riwayat Git tetap menyimpan nilai |
| `--dart-define` | Konfigurasi | Terkompilasi, bukan tempat rahasia |
| CI/CD secret | Baik untuk build | Jangan cetak ke log pipeline |
| Secret manager backend | Paling aman | Kunci tidak pernah ke klien |

- Pisahkan konfigurasi per environment (dev/staging/production).
- API key sensitif sebaiknya dipakai melalui backend perantara dengan scope terbatas.
- Rotasi kunci dan audit akses adalah bagian dari operasi, bukan tugas sekali jadi.

---

<!-- _class: fit -->

# Keamanan Komunikasi

- Wajib HTTPS/TLS; tolak cleartext traffic pada konfigurasi platform.
- Gunakan network security config untuk membatasi domain dan CA.
- Validasi sertifikat tetap aktif; jangan mematikan pengecekan untuk "mempercepat development".
- Pertimbangkan certificate/public-key pinning untuk data berisiko tinggi.
- Terapkan timeout, retry terkendali, dan penanganan error yang tidak membocorkan detail internal.

> Pinning adalah pertahanan berlapis, bukan pengganti TLS yang benar dan otorisasi server.

---

<!-- _class: fit -->

# Certificate Pinning dengan Dio

```dart
import 'dart:io';
import 'package:dio/dio.dart';
import 'package:dio/io.dart';

Dio buildPinnedDio(List<int> pinnedCaBytes) {
  final context = SecurityContext(withTrustedRoots: false)
    ..setTrustedCertificatesBytes(pinnedCaBytes);

  return Dio()
    ..httpClientAdapter = IOHttpClientAdapter(
      createHttpClient: () {
        final client = HttpClient(context: context);
        client.badCertificateCallback = (_, __, ___) => false;
        return client;
      },
    );
}
```

- Sertifikat/CA yang dipin disimpan sebagai aset dan diperbarui terkontrol.
- `badCertificateCallback` yang selalu `true` membatalkan manfaat TLS.
- Uji jalur sukses dan jalur gagal (sertifikat tidak dikenal harus ditolak).

---

<!-- _class: fit -->

# Rotasi Sertifikat dan Jebakan Umum

- Siapkan **backup pin** sebelum sertifikat utama kedaluwarsa.
- Dokumentasikan masa berlaku, pemilik, dan prosedur rotasi.
- Pinning pada sertifikat leaf lebih rapuh daripada pin pada public key/CA.
- Hindari mem-pin domain pihak ketiga yang tidak Anda kendalikan.
- Pastikan mekanisme pembaruan aplikasi tidak ikut terkunci saat rotasi.

> Pinning tanpa rencana rotasi dapat menyebabkan seluruh pengguna kehilangan akses.

---

<!-- _class: fit -->

# Keamanan API

- Otorisasi diperiksa di server untuk setiap objek dan aksi (cegah IDOR).
- Validasi input di server; validasi klien hanya untuk UX.
- Gunakan autentikasi kuat, token berumur pendek, dan rate limiting.
- Terapkan prinsip hak akses minimum dan audit akses.
- Jangan mengandalkan keunikan ID, menyembunyikan tombol, atau obfuscation sebagai kontrol keamanan.

> Kerentanan paling umum bukan "retas kriptografi", melainkan otorisasi yang hilang.

---

<!-- _class: fit -->

# Hardening Build

```bash
flutter build appbundle --release \
  --obfuscate \
  --split-debug-info=build/symbols

flutter build apk --release --obfuscate \
  --split-debug-info=build/symbols
```

- Obfuscation menyulitkan pembacaan simbol; bukan enkripsi dan bukan pengganti kontrol lain.
- Simpan file simbol untuk membaca stack trace produksi.
- Pastikan `debuggable` tidak aktif dan `allowBackup` dikonfigurasi dengan aman.
- Tinjau permission, komponen `exported`, dan konfigurasi jaringan sebelum rilis.
- Uji kembali build release setelah obfuscation.

---

<!-- _class: fit -->

# Supply Chain dan Dependensi

```bash
flutter pub outdated
flutter pub deps --style=compact
```

- Kunci versi dependensi dan tinjau perubahan pada pembaruan.
- Periksa lisensi, popularitas, pemeliharaan, dan sumber paket.
- Hindari paket yang tidak lagi dipelihara untuk fungsi keamanan.
- Automasi audit dependensi di CI (Minggu 13) agar berkelanjutan.
- Perlakukan kode dan dependensi sebagai bagian dari permukaan serangan.

---

<!-- _class: fit -->

# Privacy dan Data Minimization

| Klasifikasi | Contoh | Penyimpanan |
|---|---|---|
| Publik | Konten katalog | Boleh cache biasa |
| Internal | Preferensi non-sensitif | Lokal terbatas |
| Konfidensial | Riwayat transaksi | Terenkripsi, akses ketat |
| Terbatas | Token, data kesehatan | Secure storage, retensi pendek |

- Kumpulkan hanya data yang diperlukan untuk fungsi yang dijelaskan kepada pengguna.
- Terapkan tujuan, persetujuan, retensi, dan hak penghapusan data.
- Selaraskan praktik dengan UU Pelindungan Data Pribadi dan kebijakan institusi.
- Hapus data uji dan data pribadi dari artefak, log, serta repositori.

---

<!-- _class: fit -->

# Logging, Screenshot, dan Clipboard

```dart
import 'dart:developer' as developer;
import 'package:flutter/foundation.dart';

void logEvent(String event) {
  if (kDebugMode) {
    developer.log(event, name: 'app.debug');
  }
}
```

- Jangan mencatat token, password, payload pribadi, atau URL bertanda tangan.
- Nonaktifkan logging verbose pada build release.
- Gunakan `FLAG_SECURE` (Android) atau kontrol setara untuk layar sensitif.
- Batasi clipboard dan hapus nilai sensitif setelah digunakan.
- Redaksi log sebelum dibagikan ke alat AI atau layanan pihak ketiga.

---

<!-- _class: fit -->

# Praktikum: Alur Security Review

```text
1 Inventaris aset & endpoint
2 Review statis (kode, manifest, dependensi)
3 Uji dinamis pada build sendiri
4 Catat temuan + bukti + tingkat risiko
5 Hardening & perbaikan
6 Uji ulang (regresi)
7 Perbarui risk register
```

- Gunakan checklist OWASP MASVS/MASTG sebagai kerangka, bukan daftar centang kosong.
- Setiap temuan harus dapat direproduksi atau dijelaskan buktinya.
- Bedakan temuan, dugaan, dan rekomendasi.
- Dokumentasikan keputusan menerima risiko beserta alasannya.

---

<!-- _class: fit -->

# Format Temuan dan Risk Register

| Field | Isi |
|---|---|
| ID | SEC-001 |
| Temuan | Token tersimpan di SharedPreferences |
| Bukti | Lokasi file/nilai tersamarkan, langkah reproduksi |
| Dampak | Pencurian sesi pada perangkat yang di-root |
| Kemungkinan | Sedang |
| Severity | Tinggi |
| Mitigasi | Pindah ke secure storage, rotasi token |
| Status | Terbuka / diperbaiki / diterima |

> Risk register adalah dokumen hidup; perbarui setelah perbaikan dan pengujian ulang.

---

<!-- _class: fit -->

# AI-Assisted Security Review

AI dapat membantu: memetakan temuan ke OWASP, menyusun hipotesis, dan menyarankan kontrol.

Sebelum mengirim konteks:

1. Hapus token, kredensial, data pribadi, dan URL privat.
2. Kirim potongan kode minimum yang relevan.
3. Minta temuan disertai alasan, dampak, dan cara verifikasi.
4. Verifikasi setiap temuan pada kode dan build nyata.
5. Dokumentasikan temuan yang diterima, ditolak, dan alasannya.

> AI tidak bertanggung jawab atas keputusan keamanan; mahasiswa yang menandatangani hasil review.

---

<!-- _class: fit -->

# Verifikasi Temuan AI

- Apakah temuan merujuk kode yang benar-benar ada?
- Apakah ada false positive karena konteks tidak lengkap?
- Apakah ada false negative yang terlewat?
- Apakah rekomendasi masih berlaku untuk versi paket saat ini?
- Apakah perbaikan menimbulkan risiko baru?
- Apakah tersedia test atau bukti reproduksi?

> Output AI adalah *input* untuk review, bukan bukti keamanan.

---

<!-- _class: fit -->

# Testing Keamanan

- Unit test untuk abstraksi penyimpanan dan logika token.
- Widget test untuk status login, sesi kedaluwarsa, dan penolakan akses.
- Integration test untuk alur refresh, logout, dan kegagalan pinning.
- Uji negatif: input tidak valid, akses objek milik pengguna lain, token dicabut.
- Pastikan test tidak bergantung pada kredensial produksi.

```dart
test('logout menghapus token', () async {
  final store = FakeTokenStore();
  await store.save('access', 'refresh');
  await store.clear();
  expect(await store.readAccess(), isNull);
});
```

---

<!-- _class: fit -->

# Studi Kasus: Token di Log

Seorang pengguna melaporkan sesinya diambil alih setelah mengirim laporan bug.

```text
Dio interceptor mencetak header Authorization pada semua request,
termasuk saat build release; laporan bug menyertakan tangkapan log.
```

Diskusikan:

- Apa akar masalah dan kontrol mana yang gagal?
- Bagaimana membatasi dampak: rotasi, pencabutan, dan audit?
- Perubahan kode dan test apa yang mencegah pengulangan?
- Bagaimana melaporkan insiden tanpa memperluas kebocoran?

---

<!-- _class: fit -->

# Tugas Minggu 15

Pada repository portofolio, buat folder `15-week-15-secure-mobile-development/`:

1. `README.md` berisi tujuan, ruang lingkup, dan ringkasan hasil.
2. `docs/threat-model.md` memuat aset, ancaman, dan kontrol.
3. `docs/security-review.md` memuat temuan, bukti, dan mitigasi.
4. `docs/risk-register.md` memuat risiko sisa dan keputusan.
5. Hardening nyata pada kode: secure storage, secrets, log, build.
6. Test atau bukti verifikasi untuk setiap perbaikan prioritas tinggi.
7. `screenshots/` berisi bukti yang sudah disamarkan.

---

<!-- _class: fit -->

# Bukti dan Rubrik

| Komponen | Indikator | Bobot |
|---|---|---:|
| Analisis risiko | Threat model relevan dan lengkap | 25% |
| Kualitas temuan | Bukti, dampak, dan reproduksi jelas | 25% |
| Hardening | Perbaikan benar, aman, dan teruji | 25% |
| Testing & verifikasi | Uji negatif dan regresi memadai | 15% |
| Dokumentasi & refleksi | Keputusan teknis dijelaskan | 10% |

- Nilai bukan dari banyaknya temuan, melainkan kualitas penalaran dan verifikasi.
- Sertakan bagian AI: prompt, konteks tersamarkan, temuan AI, dan keputusan akhir.

---

<!-- _class: fit -->

# Prinsip Utama

## Minimalkan
> Simpan dan kirim data sesedikit mungkin.

## Lindungi
> Secure storage, TLS, dan otorisasi server untuk aset berharga.

## Verifikasi
> Setiap temuan dan perbaikan harus diuji, bukan diasumsikan.

## Pertanggungjawaban
> AI membantu review; mahasiswa memutuskan dan mendokumentasikan.

---

<!-- _class: fit -->

# Referensi

- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
- [OWASP MASVS](https://mas.owasp.org/MASVS/)
- [OWASP MASTG](https://mas.owasp.org/MASTG/)
- [Flutter: Security](https://docs.flutter.dev/security)
- [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage)
- [Android network security config](https://developer.android.com/privacy-and-security/security-config)
- [UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022)
- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF)

---

<!-- _class: lead -->

# Secure by Design

## Keamanan dibuktikan, bukan diklaim.

Tinjau risiko, perbaiki yang berdampak, uji ulang, lalu dokumentasikan keputusan.
