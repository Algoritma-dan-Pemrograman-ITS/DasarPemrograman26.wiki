> Penjelasan sintaks lengkap: [Modul 1: Percabangan (reguler)](https://github.com/Algoritma-dan-Pemrograman-ITS/DasarPemrograman26/wiki/Modul-1:-Percabangan)

## Daftar Isi
- [Target Modul](#target-modul)
- [Ringkasan Singkat](#ringkasan-singkat)
- [Hal yang Jarang Dibahas di Kelas](#hal-yang-jarang-dibahas-di-kelas)
- [Predict dan Run](#predict-dan-run)
- [Investigate](#investigate)
- [Modify](#modify)
- [Make](#make)
- [Daftar Periksa Akhir Modul](#daftar-periksa-akhir-modul)

# Target Modul

Setelah menyelesaikan modul ini, kamu diharapkan bisa:
1. Menebak dengan benar cabang mana yang dijalankan oleh rangkaian `if`, `else if`, `else`, dan `switch`.
2. Mengenali jebakan percabangan yang paling sering menyebabkan *Wrong Answer*.
3. Menemukan *bug* pada percabangan dengan kasus uji batas dan tabel penelusuran, lalu menuliskannya dengan [Format Laporan Bug](RPL-Modul-0:-Cara-Belajar,-Debugging,-dan-Problem-Solving#format-laporan-bug).

# Ringkasan Singkat

| Bentuk | Kapan dipakai |
|---|---|
| `if (kondisi) { ... }` | Hanya ada satu kemungkinan: dijalankan atau tidak |
| `if ... else ...` | Tepat ada dua kemungkinan |
| `if ... else if ... else ...` | Ada banyak kemungkinan. Kondisi **diperiksa berurutan dari atas dan berhenti pada kondisi benar yang pertama** |
| `switch (x) { case ...: ... break; }` | Ada banyak kemungkinan berdasarkan **nilai yang tepat** dari sebuah `int` atau `char` |
| `kondisi ? a : b` | Memilih satu dari dua nilai dalam satu ekspresi |

Operator perbandingan: `==`, `!=`, `<`, `<=`, `>`, `>=`. Operator logika: `&&` (dan), `||` (atau), `!` (bukan).
Dalam bahasa C, kondisi yang bernilai **0 dianggap salah**, sedangkan **nilai selain 0 dianggap benar**.

# Hal yang Jarang Dibahas di Kelas

**1. `=` tidak sama dengan `==`.** `if (x = 5)` tidak membandingkan, tetapi *mengisi* `x` dengan 5. Hasil pengisian itu (5) dianggap benar. Program tetap berjalan, sehingga *bug* ini sulit ketahuan tanpa *warning* dari *compiler*.

**2. Urutan `else if` itu penting.** Karena pemeriksaan berhenti pada kondisi benar yang pertama, kondisi yang lebih "luas" di atas akan menutupi kondisi yang lebih "sempit" di bawahnya. Untuk rentang nilai, urutkan dari batas tertinggi ke batas terendah (atau sebaliknya, asalkan konsisten).

**3. `x == 1 || 2` tidak berarti "x sama dengan 1 atau 2".** C membacanya sebagai `(x == 1) || (2)`, dan `2` selalu dianggap benar. Tulis dengan lengkap: `x == 1 || x == 2`.

**4. `0 < x < 10` tidak berarti "x berada di antara 0 dan 10".** C menghitung `(0 < x)` terlebih dahulu (hasilnya 0 atau 1), lalu membandingkan hasil itu dengan `10`. Karena 0 dan 1 sama-sama kurang dari 10, kondisinya **selalu benar**. Tulis: `0 < x && x < 10`.

**5. `else` selalu menempel pada `if` terdekat yang belum memiliki `else`**, bukan pada `if` yang indentasinya sejajar. Bagi *compiler*, indentasi tidak berpengaruh apa pun. Solusinya sederhana: **selalu gunakan kurung kurawal**, meskipun isinya hanya satu baris.

**6. `switch` tanpa `break` akan "jatuh"** (*fall through*) ke `case` di bawahnya. Kadang hal ini memang disengaja, tetapi lebih sering karena lupa.

**7. Selalu uji tepat di batas.** Jika soal menyebut "nilai 70 sampai 79 mendapat B", kasus uji wajibmu adalah 69, 70, 79, dan 80. Sebagian besar *Wrong Answer* pada soal percabangan terjadi tepat di angka batas.

# Predict dan Run

Untuk setiap kode di bawah ini, **tulis tebakan keluaran beserta alasannya di kertas**, baru jalankan programnya. Jika hasilnya berbeda, tulis baris mana yang membuat tebakanmu keliru.

### Predict 1: Sistem Grade

```c
#include <stdio.h>

int main()
{
    int nilai = 85;

    if (nilai >= 60) {
        printf("Grade C\n");
    } else if (nilai >= 70) {
        printf("Grade B\n");
    } else if (nilai >= 80) {
        printf("Grade A\n");
    } else {
        printf("Tidak lulus\n");
    }
    return 0;
}
```

1. Apa keluaran program di atas?
2. Ubah `nilai` menjadi `75`, lalu `55`. Apa keluarannya? Tebak dulu, baru jalankan.
3. Adakah nilai `nilai` yang membuat program mencetak `Grade A`? Jelaskan.

### Predict 2: Menu Aplikasi

```c
#include <stdio.h>

int main()
{
    int menu = 2;

    switch (menu) {
        case 1:
            printf("Tambah data\n");
        case 2:
            printf("Lihat data\n");
        case 3:
            printf("Hapus data\n");
        default:
            printf("Menu tidak valid\n");
    }
    return 0;
}
```

1. Apa keluaran program di atas?
2. Bagaimana jika `menu = 1`? Bagaimana jika `menu = 4`?
3. Pengembang ingin setiap pilihan menu hanya mencetak **satu** baris. Apa yang kurang?

### Predict 3: Cek Login

```c
#include <stdio.h>

int main()
{
    int status = 0;   /* 0 = belum login, 1 = sudah login */

    if (status = 1) {
        printf("Selamat datang!\n");
    } else {
        printf("Silakan login dulu\n");
    }
    printf("status = %d\n", status);
    return 0;
}
```

1. Apa keluaran program di atas? Perhatikan baik-baik baris terakhirnya.
2. *Compile* dengan `-Wall`. *Warning* apa yang muncul dan di baris berapa?
3. Kenapa program ini tidak *error* padahal hasilnya salah?

# Investigate

### Investigate 1: Harga Tiket Bioskop

Program berikut dibuat untuk memenuhi spesifikasi yang tertulis di komentarnya, tetapi **ada beberapa *bug***.

```c
#include <stdio.h>

/*
 * Program Harga Tiket Bioskop
 * Spesifikasi:
 *  - umur 0-4   : gratis (Rp0)
 *  - umur 5-12  : anak    Rp25000
 *  - umur 13-59 : dewasa  Rp40000
 *  - umur >= 60 : lansia  Rp20000
 *  - hari 1-5 (Senin-Jumat): cetak "Harga hari biasa"
 *  - hari 6-7 (Sabtu-Minggu): tambah Rp10000, KECUALI tiket gratis
 * Input : umur hari
 * Output: (keterangan hari biasa jika perlu) lalu harga tiket
 */
int main()
{
    int umur, hari, harga;
    scanf("%d %d", &umur, &hari);

    if (umur < 5) {
        harga = 0;
    } else if (umur < 12) {
        harga = 25000;
    } else if (umur < 60) {
        harga = 40000;
    } else {
        harga = 20000;
    }

    if (hari == 6 || 7)
        if (harga > 0)
            harga += 10000;
    else
        printf("Harga hari biasa\n");

    printf("Harga tiket: Rp%d\n", harga);
    return 0;
}
```

**Tugas:**
1. Sebelum menjalankan program, lengkapi tabel kasus uji berikut dengan **jawaban yang benar menurut spesifikasi** (bukan menurut program).

   | *Input* (umur hari) | Keluaran yang benar |
   |---|---|
   | `3 2` | |
   | `12 3` | |
   | `30 1` | |
   | `30 6` | |
   | `70 7` | |
   | `4 6` | |

2. Jalankan program dengan keenam *input* tersebut. Tandai mana yang salah.
3. Untuk setiap *input* yang salah, buat tabel penelusuran: kondisi mana yang diperiksa, apakah bernilai benar atau salah, dan cabang mana yang dijalankan.
4. Tulis setiap *bug* dengan [Format Laporan Bug](RPL-Modul-0:-Cara-Belajar,-Debugging,-dan-Problem-Solving#format-laporan-bug). Petunjuk: ada **tiga** *bug*, dan salah satunya sudah "diberitahukan" oleh *compiler* melalui *warning*.
5. Perbaiki semua *bug*, lalu uji ulang dengan keenam *input*.

# Modify

Program ATM di bawah ini **sudah benar**. Ubahlah secara bertahap. Setiap selesai satu tugas, *compile* dan uji programmu sebelum lanjut ke tugas berikutnya.

```c
#include <stdio.h>

/* Program ATM sederhana - kode ini SUDAH BENAR, tugasmu memodifikasinya */
int main()
{
    int saldo = 500000;
    int pilihan, nominal;

    printf("1. Cek saldo\n2. Tarik tunai\n3. Setor tunai\n");
    printf("Pilih menu: ");
    scanf("%d", &pilihan);

    switch (pilihan) {
        case 1:
            printf("Saldo Anda: Rp%d\n", saldo);
            break;
        case 2:
            printf("Nominal: ");
            scanf("%d", &nominal);
            if (nominal > saldo) {
                printf("Saldo tidak cukup\n");
            } else {
                saldo -= nominal;
                printf("Berhasil. Sisa saldo: Rp%d\n", saldo);
            }
            break;
        case 3:
            printf("Nominal: ");
            scanf("%d", &nominal);
            saldo += nominal;
            printf("Berhasil. Saldo sekarang: Rp%d\n", saldo);
            break;
        default:
            printf("Menu tidak dikenal\n");
    }
    return 0;
}
```

1. **(Kecil)** Penarikan tunai hanya boleh kelipatan Rp50.000. Jika tidak, cetak `Nominal harus kelipatan 50000` dan saldo tidak berubah.
2. **(Sedang)** Setoran tunai harus lebih dari 0. Jika nominalnya 0 atau negatif, cetak `Nominal tidak valid`.
3. **(Sedang)** Tambahkan menu `4. Transfer`: baca nominal, lalu kenakan biaya admin Rp6.500. Transfer hanya berhasil jika saldo cukup untuk nominal **ditambah** biaya admin.
4. **(Besar)** Ubah seluruh `switch` menjadi `if`, `else if`, dan `else` tanpa mengubah perilaku program. Tulis dua atau tiga kalimat: menurutmu, mana yang lebih mudah dibaca untuk kasus ini, dan kenapa?

Untuk setiap tugas, tulis minimal tiga kasus uji (termasuk kasus batas) dan pastikan semuanya lolos.

# Make

Tulis [Rencana Solusi](RPL-Modul-0:-Cara-Belajar,-Debugging,-dan-Problem-Solving#templat-rencana-solusi) sebelum menulis kode. Pada modul ini Rencana Solusi belum dinilai, tetapi biasakan dari sekarang.

### Make 1: Validasi Tanggal pada Formulir

Sebuah aplikasi pendaftaran harus menolak tanggal yang tidak ada di kalender. Buatlah program yang menerima tanggal, bulan, dan tahun, lalu mencetak `VALID` jika tanggal tersebut ada, atau `TIDAK VALID` jika tidak ada.

Aturan:
- Bulan bernilai 1 sampai 12. Tahun paling kecil 1.
- Januari, Maret, Mei, Juli, Agustus, Oktober, dan Desember memiliki 31 hari. April, Juni, September, dan November memiliki 30 hari.
- Februari memiliki 29 hari pada tahun kabisat dan 28 hari pada tahun biasa.
- Tahun kabisat adalah tahun yang habis dibagi 4 **dan** tidak habis dibagi 100, **atau** tahun yang habis dibagi 400.

*Input*: tiga bilangan bulat `d m y`, masing-masing antara -10000 sampai 10000.
Keluaran: `VALID` atau `TIDAK VALID`.

| *Input* | Keluaran |
|---|---|
| `29 2 2024` | `VALID` |
| `29 2 1900` | `TIDAK VALID` |
| `31 4 2025` | `TIDAK VALID` |
| `15 13 2025` | `TIDAK VALID` |

Soal ini tidak membutuhkan perulangan. Sebelum *submit*, pastikan rencana pengujianmu mencakup tahun 2000, tanggal 0, dan tanggal 31 pada bulan yang hanya memiliki 30 hari.

