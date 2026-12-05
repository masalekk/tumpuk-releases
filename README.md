# Tumpuk

Tumpuk itu aplikasi buat ngelola banyak akun AI dalam satu tempat. Jadi kamu nggak perlu buka-tutup tab browser atau gonta-ganti akun tiap kuota satu akun habis. Semua akun Muse, ChatGPT, dan layanan AI lain yang didukung bisa dibuka dari satu jendela, sesi loginnya terpisah-pisah, dan kamu bisa pindah akun dalam sekali klik.

Aplikasi ini awalnya berangkat dari proyek open source multi-agent-account-manager, lalu dikembangkan lagi dengan tampilan baru, bahasa Indonesia, dan fitur-fitur tambahan. Nama "Tumpuk" diambil dari cara kerjanya: akun-akun ditumpuk rapi dalam satu aplikasi, tinggal pilih mau pakai yang mana.

![Tampilan utama Tumpuk](screenshots/utama.png)

## Fitur utama

- **Banyak akun, satu aplikasi.** Tambahkan akun AI sebanyak yang kamu punya. Setiap akun punya sesi login sendiri, jadi tidak saling tabrakan.
- **Chat grup antar akun.** Beberapa akun bisa dimasukkan ke satu grup lalu diajak ngobrol bareng. Ketik `@semua` untuk mengirim pesan ke semua anggota grup sekaligus.
- **Bahasa Indonesia.** Seluruh tampilan bisa diganti ke Bahasa Indonesia yang santai, bukan bahasa baku yang kaku. Istilah teknis seperti Developer Mode atau Proxy tetap dibiarkan apa adanya supaya tidak membingungkan.
- **Foto profil bebas.** Akun AI, grup, dan profil kamu sendiri bisa diganti fotonya. Klik foto untuk mengganti, klik kanan untuk menghapus. Ada alat crop-nya juga, jadi foto bisa digeser dan di-zoom sebelum dipasang.
- **Pindah akun cepat.** Tekan Ctrl+K, ketik nama akun atau grup, Enter. Selesai.
- **Warna aksen.** Tampilan neo-brutalist pastel-nya bisa diganti warna aksennya: lavender, mint, sky, pink, atau kuning.
- **Notifikasi kuota pulih.** Kalau kuota sebuah akun yang tadinya hampir habis tiba-tiba pulih, kamu dikasih tahu.

![Pengaturan dan profil](screenshots/pengaturan.png)

## Fitur VIP

Versi gratisnya sudah cukup buat pemakaian harian: maksimal 5 akun, 2 grup, dan 3 anggota per grup. VIP membuka batas itu sekaligus menambah fitur yang memang tidak ada di versi gratis:

- **Compare Mode.** Satu prompt dikirim ke beberapa akun, jawabannya ditampilkan berdampingan. Enak buat membandingkan kualitas jawaban antar model.
- **Auto Failover.** Kalau akun yang sedang dipakai kena limit atau error, aplikasi pindah sendiri ke akun lain dan percakapan lanjut tanpa kamu sentuh.
- **Smart Auto-Rotate.** Pengiriman pesan bergiliran ke akun yang kuotanya masih longgar, jadi beban terbagi rata.
- **Batch Queue.** Tempel daftar prompt, atau impor dari file JSON/TXT, lalu aplikasi mengirimnya satu per satu dengan jeda yang kamu atur.
- **Studio Generator.** Generate chat, gambar, video, atau audio ke banyak akun secara paralel dari satu kolom prompt.
- **Media Vault.** Semua gambar dan video hasil generate terkumpul di satu galeri. Video bisa digabung jadi satu file pakai FFmpeg.
- **Jadwal Prompt.** Prompt bisa dijadwalkan terkirim otomatis pada jam tertentu, misalnya ringkasan harian tiap jam 9 pagi.
- **Analitik Kuota.** Grafik pemakaian 14 hari terakhir per akun, lengkap dengan perkiraan kapan kuotanya habis.
- **Backup Otomatis.** Data aplikasi dicadangkan berkala ke WebDAV, plus ekspor chat grup ke PDF.
- **Spaces.** Akun dan grup bisa dikelompokkan per proyek atau per klien, jadi daftar chat tidak campur aduk.
- **Bridge API.** Aplikasi lain di komputermu bisa mengirim prompt lewat API lokal di `127.0.0.1:8765` dengan token pengaman.
- **DeepSleep dan Leak Guard.** Akun yang lama tidak dipakai ditidurkan supaya hemat memori, dan pengiriman diblokir kalau proxy akun sedang bermasalah supaya IP asli tidak bocor.
- **A2A Relay Room.** Grup khusus tempat jawaban satu akun diteruskan berantai ke akun berikutnya, sampai 4 lompatan.

![Compare Mode](screenshots/compare.png)

![Studio Generator](screenshots/studio.png)

Harga VIP: 7 hari Rp15.000, 30 hari Rp50.000, 1 tahun Rp500.000, atau lifetime lewat WhatsApp. Lisensi bisa diikat ke satu perangkat lewat HWID, dan ada masa tenggang 7 hari setelah lisensi habis supaya kamu tidak langsung terkunci di tengah kerjaan.

![Halaman VIP](screenshots/vip.png)

## Unduh

Ambil file terbaru dari halaman [Releases](https://github.com/masalekk/tumpuk-releases/releases):

- **Android:** pakai `tumpuk-android-arm64-release.apk` untuk hampir semua HP sekarang. Ada juga versi arm32 untuk HP lama dan versi universal kalau ragu.
- **Windows:** `tumpuk-windows-x64-setup.exe`
- **macOS:** `tumpuk-macos-universal.dmg`
- **iOS:** `tumpuk-ios-unsigned.ipa` (perlu di-sign sendiri, misalnya pakai AltStore atau Sideloadly)

Di Android, versi lama harus dihapus dulu kalau kamu sebelumnya memasang build uji coba bertanda tangan debug. Setelah itu, update berikutnya bisa langsung ditimpa.

## Kelebihan dan kekurangan

Biar adil, ini sisi enak dan tidak enaknya memakai Tumpuk:

**Kelebihan**

- Satu aplikasi untuk banyak akun dan banyak layanan AI, tidak perlu lagi juggling tab browser.
- Sesi tiap akun benar-benar terpisah, termasuk proxy per akun kalau kamu pakai.
- Jalan di Windows, macOS, Android, dan iOS dengan tampilan dan data yang konsisten.
- Bahasa Indonesia penuh, jadi tidak perlu menebak-nebak arti menu.
- Fitur VIP-nya bukan sekadar membuka kunci fitur lama, tapi fitur baru yang memang terasa bedanya, terutama Compare Mode dan Auto Failover.
- Lisensi VIP bisa dipakai offline dan ada masa tenggang 7 hari.

**Kekurangan**

- Aplikasi ini membungkus webview layanan AI, jadi kalau situs layanannya berubah tampilan atau sedang gangguan, Tumpuk ikut terdampak.
- Versi iOS belum ditandatangani resmi, jadi pemasangannya butuh langkah ekstra dan masa aktifnya mengikuti cara sign yang kamu pakai.
- Penggabungan video di Media Vault butuh FFmpeg terpasang di komputer; di HP fitur ini tidak jalan.
- Versi gratis dibatasi 5 akun dan 2 grup. Buat yang akunnya banyak, batas itu akan cepat terasa.
- Karena login dilakukan lewat webview, sebagian layanan mungkin meminta verifikasi tambahan seperti captcha atau kode OTP lebih sering daripada di browser biasa.

## Catatan

Tumpuk adalah pengembangan dari proyek open source [multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager) berlisensi Apache 2.0. Tumpuk tidak berafiliasi dengan penyedia layanan AI mana pun. Gunakan akun dan kuotamu sesuai ketentuan masing-masing layanan.

Kalau menemukan bug atau punya usulan fitur, buka issue di repo ini.
