> Materi dasar bahasa C (variabel, tipe data, *input*/*output*, operator) tetap dapat dibaca di [Modul 0: Pengenalan Pemrograman (reguler)](https://github.com/Algoritma-dan-Pemrograman-ITS/DasarPemrograman26/wiki/Modul-0:-Pengenalan-Pemrograman).

## Daftar Isi
- [Tentang Modul Ini](#tentang-modul-ini)
- [Bagian A. Cara Belajar dengan PRIMM](#bagian-a-cara-belajar-dengan-primm)
 - [Lima Tahap PRIMM](#lima-tahap-primm)
 - [Contoh Satu Putaran PRIMM](#contoh-satu-putaran-primm)
- [Bagian B. Debugging Langkah demi Langkah](#bagian-b-debugging-langkah-demi-langkah)
 - [Enam Langkah Debugging](#enam-langkah-debugging)
 - [Membaca Verdict Judge](#membaca-verdict-judge)
 - [Format Laporan Bug](#format-laporan-bug)
 - [Memakai Debugger di IDE](#memakai-debugger-di-ide)
- [Bagian C. Problem Solving Langkah demi Langkah](#bagian-c-problem-solving-langkah-demi-langkah)
 - [Tujuh Langkah Problem Solving](#tujuh-langkah-problem-solving)
 - [Contoh Singkat: Tarif Parkir](#contoh-singkat-tarif-parkir)

# Tentang Modul Ini

Modul 0 bukan materi sintaks, melainkan **cara belajar** yang dipakai sepanjang semester. Setiap modul setelah ini akan merujuk ke bagian-bagian di halaman ini.

| Bagian | Isinya | Dipakai mulai |
|---|---|---|
| **A** | Cara membaca dan memahami kode sebelum menulis kode sendiri (PRIMM) | Modul 1 |
| **B** | Cara mencari dan memperbaiki *bug* secara runtut | Modul 1 |
| **C** | Cara memecahkan soal sebelum mulai mengetik kode | Modul 3 |

**Cara memakai halaman ini:** baca Bagian A dan B sekarang, sebelum Modul 1. Bagian C boleh dibaca belakangan, tetapi paling lambat sebelum Modul 3. 

# Bagian A. Cara Belajar dengan PRIMM

Kesulitan paling sering dialami mahasiswa baru bukan "tidak tahu sintaks", melainkan: tidak bisa membayangkan apa yang dikerjakan kode sendiri baris demi baris, tidak tahu mulai mencari kesalahan dari mana saat *Wrong Answer*, dan langsung mengetik kode sebelum memahami soal. Ketiganya adalah kemampuan **membaca kode**, yang bisa dilatih terpisah dari kemampuan menulis kode.

## Lima Tahap PRIMM

PRIMM (Sue Sentance dkk.) adalah lima tahap belajar: baca dan tebak dulu, baru menulis sendiri di tahap terakhir.

| Tahap | Yang kamu lakukan | Aturan singkat |
|---|---|---|
| **P**redict | Baca kode, **tebak keluarannya di kertas** sebelum dijalankan, sertakan alasan | Tebakan salah itu bagus - menunjukkan bagian yang belum dipahami |
| **R**un | Jalankan persis seperti diberikan, bandingkan dengan tebakan | Jangan diubah dulu |
| **I**nvestigate | Telusuri baris demi baris pakai teknik [Bagian B](#bagian-b-debugging-langkah-demi-langkah) | Setiap *bug* ditulis dengan [Format Laporan Bug](#format-laporan-bug) |
| **M**odify | Ubah kode yang sudah berjalan agar melakukan hal baru | Satu perubahan -> *compile* -> jalankan -> periksa. Jangan ubah lima hal sekaligus |
| **M**ake | Buat program sendiri dari awal | Wajib uji dulu dengan kasus uji buatan sendiri |

Tiga tahap awal **bukan tahap yang boleh dilewati karena dianggap mudah** - di situlah pemahaman terbentuk.

## Contoh Satu Putaran PRIMM

```c
#include <stdio.h>

int main()
{
 int a = 7, b = 2;
 printf("%d\n", a / b);
 printf("%.1f\n", a / 2.0);
 return 0;
}
```

1. **Predict.** Tulis tebakan di kertas, misalnya "keduanya `3.5`".
2. **Run.** Hasil: `3` lalu `3.5`. Tebakan baris pertama salah.
3. **Investigate.** `a` dan `b` sama-sama `int`, sehingga `a / b` adalah pembagian bilangan bulat (bagian desimal dibuang, bukan dibulatkan). `2.0` bertipe `double`, sehingga hasilnya pecahan.
4. **Modify.** Ubah baris pertama supaya mencetak `3.5` tanpa mengubah tipe `a` dan `b` (petunjuk: *casting*).
5. **Make.** Buat program yang menerima total nilai dan jumlah mahasiswa (`int`), lalu cetak rata-ratanya dengan dua angka di belakang koma.

Kamu baru saja menemukan *bug* paling sering muncul di praktikum Dasar Pemrograman - **sebelum** mendapat *Wrong Answer*.

# Bagian B. Debugging Langkah demi Langkah

*Bug* adalah **perbedaan antara hasil yang diharapkan dan hasil yang benar-benar terjadi**. Karena itu, *debugging* selalu dimulai dari spesifikasi soal, bukan dari kode, dan merupakan proses yang bisa diulang dengan langkah yang sama setiap kali - bukan coba-coba.

## Enam Langkah Debugging

**1. Baca pesan error dan warning compiler.** Selalu *compile* dengan `-Wall -Wextra` (`gcc -Wall -Wextra program.c -o program`; di Dev-C++/Code::Blocks, tambahkan lewat *Compiler Options*). *Error* = kode melanggar aturan C, tidak bisa dijalankan. *Warning* = kode sah tapi mencurigakan, sering **salah**. Perbaiki dari pesan **paling atas** dulu.

 | Potongan *warning* `gcc` | Biasanya berarti |
 |---|---|
 | `suggest parentheses around assignment used as truth value` | Menulis `=` padahal maksudnya `==` |
 | `suggest explicit braces to avoid ambiguous 'else'` | `else` menempel ke `if` yang salah |
 | `this 'for' clause does not guard...` | Titik koma salah tempat setelah `for (...)` |
 | `comparison between two arrays` | Membandingkan *string* dengan `==` |
 | `control reaches end of non-void function` | Ada jalur fungsi tanpa `return` |
 | `function returns address of local variable` | Mengembalikan alamat variabel lokal |

**2. Munculkan bug dengan kasus uji.** Cari *input* yang membuat keluaran program berbeda dari keluaran yang benar (hitung manual dulu, jangan menebak dari keluaran program sendiri). Contoh: *input* `4` seharusnya `10`, program mencetak `6`.

**3. Perkecil input.** Salah untuk 100 angka? Coba 10, lalu 3, lalu 1. *Input* terkecil yang masih salah paling mudah ditelusuri tangan.

**4. Temukan lokasinya.** Pakai **tabel penelusuran** (nilai variabel tiap putaran, ditulis tangan) atau **`printf` debugging** jika kode terlalu panjang.

 ```c
#include <stdio.h>

/* Seharusnya menjumlahkan 1 + 2 + ... + n */
int main()
{
    int n, total = 0;
    scanf("%d", &n);

    for (int i = 1; i < n; i++) {
        total += i;
        printf("[DEBUG] i=%d total=%d\n", i, total);   /* baris debug */
    }

    printf("%d\n", total);
    return 0;
}
```

 *Input* `4`: seharusnya `10`, program mencetak `6`. Tabel penelusuran:

 | Putaran | `i` | Cek `i < n` | `total` |
 |---|---|---|---|
 | 1 | 1 | benar | 1 |
 | 2 | 2 | benar | 3 |
 | 3 | 3 | benar | 6 |
 | - | 4 | **salah**, berhenti | 6 |

 `i = 4` tidak pernah ikut dijumlahkan - *bug* ada di kondisi perulangan. Aturan `printf` debugging: beri penanda `[DEBUG]` dan **hapus sebelum submit**; cetak nama variabel, bukan cuma nilai; mulai dari tengah kode lalu persempit ke atas/bawah.

**5. Buat dugaan, perbaiki satu hal.** Tulis dugaan satu kalimat, perbaiki satu hal saja, *compile*, jalankan. Jika tidak berubah, **batalkan** sebelum mencoba dugaan lain.

**6. Uji ulang semua kasus uji**, termasuk yang tadinya sudah benar - perbaikan bisa merusak kasus lain atau memunculkan *bug* yang tadinya tertutup.

## Membaca Verdict Judge

| Verdict | Artinya | Langkah pertama |
|---|---|---|
| **CE** | Tidak bisa *compile* | *Compile* lokal dengan `-Wall`, cek juga bahasa saat *submit* |
| **WA** | Keluaran salah | Cek format keluaran (spasi/huruf besar-kecil/`\n`), lalu uji kasus batas |
| **RTE** | Berhenti mendadak | Cek akses *array* di luar batas, bagi nol, *pointer* kosong, rekursi tanpa *base case* |
| **TLE** | Terlalu lama | Cek dulu perulangan tak berhenti sebelum menyalahkan algoritma |
| **MLE** | Memori terlalu besar | Cek ukuran *array*/`malloc` |

Kasus uji wajib dicoba: normal, batas bawah, batas atas, tepat di batas kondisi, semua data sama, data tidak ditemukan, N = 1. Hitung jawaban benar **dengan tangan** sebelum menjalankan program.

## Format Laporan Bug

```
BUG #1
Lokasi     : baris 9 (for (int i = 1; i < n; i++))
Gejala     : input "4" menghasilkan 6, seharusnya 10 (1+2+3+4)
Penyebab   : kondisi i < n membuat i = n tidak ikut dijumlahkan
Perbaikan  : ubah kondisi menjadi i <= n
Sudah diuji: "1"->1, "4"->10, "10"->55, semua sesuai spesifikasi
```

"Baris 9 salah, seharusnya `<=`" saja **tidak cukup** - tunjukkan *input* pembuktinya dan jelaskan penyebabnya.

## Memakai Debugger di IDE

Menelusuri dengan tangan (seperti Langkah 4 di atas) tetap wajib dilatih, tapi untuk program yang lebih panjang, *debugger* bawaan IDE mempercepat proses itu. Tiga konsep dasarnya sama di semua IDE:

- **Breakpoint** (titik henti): tanda di satu baris supaya program berhenti tepat **sebelum** baris itu dijalankan.
- **Step**: menjalankan program selangkah demi selangkah (satu baris setiap kali ditekan) setelah program berhenti.
- **Watch**: melihat isi variabel saat program sedang berhenti, tanpa perlu menambah/menghapus `printf`.

*Compile* dengan info *debug* (`-g`) dibutuhkan supaya debugger bisa membaca kode sumber - VS Code, Code::Blocks, dan Dev-C++ di bawah sudah mengaturnya otomatis untuk mode *Debug*, jadi biasanya tidak perlu diatur manual.

Kelas RPL dianjurkan memakai **VS Code** sebagai editor utama sepanjang semester (dan seterusnya di luar mata kuliah ini), sehingga langkahnya dijelaskan paling detail. Code::Blocks dan Dev-C++ memakai konsep yang sama persis, hanya beda nama tombol dan letak panel - lihat tabel padanan di bagian bawah.

### Contoh: Mencari Bug yang Sama Pakai Debugger

Pakai lagi kode dan *bug* dari Langkah 4 di atas (belum paham `for`? tidak masalah - cukup ikuti dulu bagaimana debugger berhenti dan menunjukkan nilai variabel, `for` dipelajari lengkap di modul tersendiri):

```c
#include <stdio.h>

int main()
{
    int n, total = 0;
    scanf("%d", &n);

    for (int i = 1; i < n; i++) {
        total += i;
    }

    printf("%d\n", total);
    return 0;
}
```

1. Klik di *gutter* (lajur kosong di kiri nomor baris) pada baris `for (int i = 1; i < n; i++) {` untuk memasang *breakpoint* - titik merah akan muncul.
2. Jalankan debugger (VS Code: tekan `F5`; Code::Blocks/Dev-C++: lihat langkah di bagian bawah).
3. Masukkan `4` saat program minta *input*. Program berhenti tepat **sebelum** baris ber-*breakpoint* dijalankan untuk pertama kali.
4. Buka panel variabel (VS Code: **Variables**; Code::Blocks/Dev-C++: **Watches**) - terlihat `n = 4`, `total = 0`, `i` belum terisi.
5. Tekan **Step Over** berulang kali (VS Code: `F10`), sambil memperhatikan `i` dan `total` berubah tiap putaran:

   | Step ke | `i` | `total` |
   |---|---|---|
   | 1 | 1 | 1 |
   | 2 | 2 | 3 |
   | 3 | 3 | 6 |

6. Begitu program lompat keluar dari *loop* ke baris `printf`, `i` sudah `4` tapi `total` masih `6` - padahal jawaban benar `10`. Debugger langsung menunjukkan: iterasi untuk `i = 4` tidak pernah terjadi - persis temuan tabel penelusuran manual di Langkah 4, tapi didapat tanpa menambah dan menghapus baris `printf`.

### Tombol dan Panel di VS Code

Ekstensi *C/C++* dari Microsoft wajib terpasang (ekstensi *Code Runner* saja **tidak cukup** untuk debug, karena cuma menjalankan program tanpa debugger). Kalau belum ada `launch.json` saat pertama kali menekan `F5`, pilih *C/C++ (GDB/LLDB)* -> *g++ build and debug active file*.

| Tombol | Shortcut | Fungsi |
|---|---|---|
| **Continue** | `F5` | Lanjutkan sampai *breakpoint* berikutnya, atau sampai program selesai kalau tidak ada lagi |
| **Step Over** | `F10` | Jalankan satu baris. Kalau baris itu memanggil fungsi, fungsi dijalankan **utuh** tanpa masuk ke dalamnya |
| **Step Into** | `F11` | Jalankan satu baris. Kalau baris itu memanggil fungsi, **masuk** ke baris pertama fungsi tersebut |
| **Step Out** | `Shift+F11` | Selesaikan sisa fungsi yang sedang dimasuki, lalu berhenti lagi tepat setelah baris yang memanggilnya |
| **Restart** | `Ctrl+Shift+F5` | Hentikan sesi lalu mulai ulang dari awal, tanpa menutup jendela debug |
| **Stop** | `Shift+F5` | Hentikan sesi debug sepenuhnya |

Aturan sederhana: pakai **Step Over** untuk fungsi yang **sudah kamu percaya benar** (misalnya `printf`, `scanf`), dan **Step Into** untuk fungsi buatan sendiri yang sedang dicurigai jadi sumber *bug*. Salah masuk (misalnya ke dalam `printf`)? Langsung tekan **Step Out**.

Panel di sisi kanan muncul otomatis saat debug aktif:

| Panel | Isinya |
|---|---|
| **Variables** | Variabel lokal yang aktif di fungsi tempat program berhenti, beserta nilainya saat ini - **otomatis**, tidak perlu ditambahkan manual |
| **Watch** | Ekspresi yang kamu tambahkan sendiri lewat *+ Add Expression* (nama variabel, atau ekspresi seperti `total + i`) - untuk nilai yang tidak langsung ditampilkan panel Variables |
| **Call Stack** | Fungsi yang sedang berjalan, dari yang paling dalam (teratas) sampai `main()` (biasanya paling bawah) - berguna kalau *bug* ada di fungsi yang dipanggil fungsi lain, atau untuk menelusuri rekursi |
| **Breakpoints** | Semua *breakpoint* yang sudah dipasang di file ini, masing-masing bisa dicentang/dihilangkan sementara tanpa dihapus |

### Code::Blocks & Dev-C++

Konsepnya identik dengan VS Code - hanya nama tombol dan letak panelnya beda:

| Konsep | VS Code | Code::Blocks | Dev-C++ |
|---|---|---|---|
| Mulai/lanjut sampai *breakpoint* berikutnya | Continue (`F5`) | Continue (`Ctrl+F7`) | Continue |
| Jalankan satu baris, lompati isi fungsi | Step Over (`F10`) | Next line (`F7`) | Next Step |
| Masuk ke dalam fungsi | Step Into (`F11`) | Step into (`Shift+F7`) | Step Into |
| Keluar dari fungsi yang sedang dimasuki | Step Out (`Shift+F11`) | tekan *Next line* berulang sampai keluar (tidak ada tombol khusus) | sama seperti Code::Blocks |
| Hentikan sesi debug | Stop (`Shift+F5`) | menu *Debug* -> *Stop debugger* | *Execute* -> *Stop Execution* |
| Pasang *breakpoint* | klik *gutter* | klik *gutter* | klik *gutter*, atau *Debug* -> *Toggle Breakpoint* |
| Lihat variabel lokal | panel **Variables** (otomatis) | jendela **Watches** (tambahkan manual: klik kanan variabel -> *Watch*) | panel **Watch** (klik kanan -> *Add Watch*) |
| Lihat fungsi pemanggil | panel **Call Stack** | jendela **Call Stack** | jarang dipakai, cukup andalkan Watches |

Debugger GUI dipakai hanya untuk *menemukan* baris penyebabnya lebih cepat.

# Bagian C. Problem Solving Langkah demi Langkah

Mengetik kode langsung setelah membaca soal berarti mengerjakan dua hal sekaligus: memikirkan solusi **dan** sintaks C. Pisahkan keduanya - pikirkan solusi dalam bahasa sehari-hari sampai yakin benar, baru terjemahkan ke C. Mulai Modul 3, **Rencana Solusi wajib dikumpulkan** untuk soal jenis *Make*.

## Tujuh Langkah Problem Solving

| No. | Langkah | Yang ditulis |
|---|---|---|
| 1 | Pahami soal | Ditulis ulang dengan kalimat sendiri, maks. dua kalimat |
| 2 | Kenali *input*/keluaran/batasan | Tabel |
| 3 | Kerjakan contoh dengan tangan | Contoh soal + minimal satu contoh buatan sendiri |
| 4 | Susun langkah solusi | Langkah bernomor berbahasa Indonesia (*pseudocode*) |
| 5 | Tentukan data yang dibutuhkan | Variabel/*array*/*struct* beserta tipe |
| 6 | Rencanakan pengujian | Tabel kasus uji + jawaban benar manual |
| 7 | Tulis kode per langkah, lalu uji | Satu langkah, *compile*, cek `printf`, lanjut |

Kesulitan di langkah 4 **bukan** masalah bahasa C - kembali ke langkah 3, kerjakan lebih banyak contoh dengan tangan.

## Contoh Singkat: Tarif Parkir

> Jam pertama Rp5.000, jam berikutnya Rp3.000/jam (sisa waktu dibulatkan ke atas), maksimal Rp25.000. *Input* lama parkir dalam menit (1-1440).

Pola dari contoh manual: `biaya = 5000 + (jam - 1) x 3000`, dibatasi maksimal 25000; `jam = (menit + 59) / 60` (pembulatan ke atas untuk `int`).

Rencana pengujian: 1->5000 (batas bawah), 60->5000 (tepat 1 jam), 61->8000, 150->11000, 420->23000, 421->25000 (pertama kena batas), 1440->25000 (batas atas).

```c
#include <stdio.h>

int main()
{
    int menit, jam, biaya;

    /* Langkah 1: baca input */
    scanf("%d", &menit);

    /* Langkah 2: hitung jam, dibulatkan ke atas */
    jam = (menit + 59) / 60;

    /* Langkah 3: jam pertama 5000, jam berikutnya 3000 per jam */
    biaya = 5000 + (jam - 1) * 3000;

    /* Langkah 4: batasi maksimal 25000 */
    if (biaya > 25000) {
        biaya = 25000;
    }

    /* Langkah 5: cetak */
    printf("%d\n", biaya);
    return 0;
}
```

