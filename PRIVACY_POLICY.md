# Kebijakan Privasi (Privacy Policy) - LTenOd

Terakhir diperbarui: 27 November 2026

Ekstensi **LTenOd - Universal Quiz Assistant** menghormati dan berkomitmen untuk melindungi privasi Anda. Dokumen ini menjelaskan bagaimana data dan informasi ditangani saat Anda menggunakan ekstensi browser ini.

---

## 1. Data yang Tidak Kami Kumpulkan (Zero Data Collection)
- Kami **tidak pernah mengumpulkan, menyimpan di server pihak ketiga, menjual, atau melacak** data pribadi Anda.
- Kami tidak mengumpulkan nama, email, nomor induk mahasiswa (NPM), password, token autentikasi kampus, maupun riwayat penelusuran pribadi Anda.
- Ekstensi ini berjalan sepenuhnya di sisi klien (client-side) di dalam peramban Google Chrome / Chromium Anda.

## 2. Penyimpanan Lokal (Local Storage)
LTenOd menggunakan izin `storage` (`chrome.storage.local`) semata-mata untuk menyimpan konfigurasi lokal pengguna di perangkat Anda sendiri:
- Kunci API (API Key) dan penyedia AI pilihan Anda (misalnya Google Gemini, OpenRouter, DeepSeek, Groq, OpenAI).
- Preferensi mode pengerjaan (Otomatis Penuh atau Highlight Saja) dan jeda waktu pengerjaan.
- Riwayat ringkasan pengerjaan soal (tersimpan hanya di browser lokal Anda dan dapat dibersihkan kapan saja melalui tombol "Bersihkan").

Data ini tidak pernah dikirimkan ke server kami atau pihak mana pun selain penyedia AI yang Anda tentukan sendiri.

## 3. Komunikasi Jaringan (Network Requests)
Ekstensi hanya melakukan panggilan keluar (outgoing requests) untuk tujuan berikut:
1. **Penyedia AI Resmi**: Mengirimkan teks soal kuis yang sedang aktif ke endpoint AI yang Anda pilih (Google Gemini API, OpenAI API, OpenRouter API, DeepSeek API, Groq API) untuk memperoleh saran jawaban.
2. **Pengecekan Pembaruan Versi**: Memeriksa URL berkas `manifest.json` publik pada repositori GitHub resmi (`raw.githubusercontent.com/fidhera/LTenOd/main/manifest.json`) untuk menampilkan lencana jika ada versi baru yang tersedia.

## 4. Izin Akses Halaman (Host Permissions)
Ekstensi hanya membaca struktur Document Object Model (DOM) pada domain praktikum dan e-learning resmi yang diizinkan:
- `https://praktikum.gunadarma.ac.id/*`
- `https://v-class.gunadarma.ac.id/*`
- `https://praktikum-iflab.gunadarma.ac.id/*`

Akses ini semata-mata digunakan untuk membaca teks pertanyaan dan mengklik atau memilih opsi jawaban sesuai perintah pengguna.

## 5. Hubungi Pengembang
Jika Anda memiliki pertanyaan seputar kebijakan privasi ini atau penggunaan ekstensi, Anda dapat membuat issue atau menghubungi pengembang melalui repositori resmi:
- Repositori: [https://github.com/fidhera/LTenOd](https://github.com/fidhera/LTenOd)
