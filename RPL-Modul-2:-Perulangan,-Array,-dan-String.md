> Penjelasan sintaks lengkap: [Modul 2: Perulangan, Array, dan String (reguler)](https://github.com/Algoritma-dan-Pemrograman-ITS/DasarPemrograman26/wiki/Modul-2:-Perulangan,-Array,-dan-String)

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
1. Menelusuri perulangan (termasuk perulangan bersarang, `break`, dan `continue`) dengan tabel penelusuran.
2. Mengenali *bug* klasik pada *array* dan *string*: kelebihan atau kekurangan satu putaran (*off-by-one*), akses di luar batas, variabel yang lupa diberi nilai awal, dan lupa `'\0'`.
3. Mengubah program pengolah *array* atau *string* yang sudah ada tanpa merusak bagian yang sudah benar.

# Ringkasan Singkat

| Bentuk | Kapan dipakai |
|---|---|
| `for (awal; kondisi; perubahan)` | Jumlah pengulangan sudah diketahui (misalnya N data) |
| `while (kondisi)` | Mengulang selama kondisi benar, jumlah pengulangannya belum tentu diketahui |
| `do { } while (kondisi);` | Sama seperti `while`, tetapi isi perulangan **pasti dijalankan minimal sekali** |
| `break` / `continue` | Keluar dari perulangan terdalam / langsung lanjut ke putaran berikutnya |
| `int a[N];` | *Array* dengan `N` elemen, indeksnya **0 sampai N-1** |
| `char s[N];` | *String* dengan panjang paling banyak **N-1 huruf**, karena satu tempat dipakai untuk `'\0'` |
| `strlen`, `strcpy`, `strcat`, `strcmp` | Menghitung panjang, menyalin, menyambung, dan membandingkan *string* (`#include <string.h>`) |

# Hal yang Jarang Dibahas di Kelas

**1. Kelebihan satu putaran (*off-by-one*).** *Array* berisi N elemen memiliki indeks `0` sampai `N-1`. Perulangan `for (i = 0; i <= n; i++)` berjalan **N+1 kali** dan menyentuh `a[n]`, yang bukan bagian dari datamu. C **tidak** memberikan *error* saat hal ini terjadi. Program bisa diam-diam memakai nilai sembarang atau berhenti mendadak.

**2. Variabel penampung wajib diberi nilai awal.** `int total;` yang ditulis di dalam fungsi berisi nilai sembarang (sisa memori), bukan 0. Perintah `total += x` pada variabel yang belum diberi nilai awal akan menghasilkan angka acak.

**3. Pembagian bilangan bulat.** `int / int` menghasilkan `int` (bagian desimalnya dibuang). Menyimpan hasilnya ke variabel `float` **tidak** mengembalikan angka desimal yang sudah hilang: `float r = 7 / 2;` tetap bernilai `3.0`. Gunakan `(float)total / n`.

**4. Titik koma setelah `for` atau `while`.** `for (...);` berarti isi perulangannya kosong. Blok `{ }` di bawahnya hanya dijalankan satu kali setelah perulangan selesai.

**5. *String* dibandingkan dengan `strcmp`, bukan `==`.** `a == b` pada dua *array* membandingkan **alamat memori**, bukan isinya.

**6. `sizeof` berbeda dengan `strlen`.** `sizeof(s)` adalah ukuran *array* (termasuk `'\0'` dan sisa tempat yang kosong). `strlen(s)` adalah jumlah huruf sebelum `'\0'`. Untuk perulangan per huruf, gunakan `s[i] != '\0'` atau `i < strlen(s)`, bukan `i <= strlen(s)`.

**7. `scanf("%s", ...)` berhenti di spasi** dan tidak tahu ukuran *array* tujuannya. Pastikan *array*-mu cukup besar sesuai batasan soal, ditambah satu tempat untuk `'\0'`.

**8. Kondisi "di antara" untuk karakter.** Huruf kecil diperiksa dengan `c >= 'a' && c <= 'z'`. Jika `&&` tertukar dengan `||`, kondisinya selalu benar, karena setiap karakter pasti `>= 'a'` **atau** `<= 'z'`.

# Predict dan Run

### Predict 1: Perulangan Bersarang dengan break dan continue

```c
#include <stdio.h>

int main()
{
    int count = 0;
    for (int i = 1; i <= 4; i++) {
        for (int j = 1; j <= 4; j++) {
            if (j == 3) {
                break;
            }
            if ((i + j) % 2 == 0) {
                continue;
            }
            count++;
        }
    }
    printf("%d\n", count);
    return 0;
}
```

1. Berapa nilai `count` yang dicetak? Buat tabel penelusuran dengan kolom `i`, `j`, `i+j`, dan aksi (`break`, `continue`, atau `count++`).
2. Berapa kali `count++` dijalankan jika `break` dihapus?

### Predict 2: Titik Koma yang Salah Tempat

```c
#include <stdio.h>

int main()
{
    int i, total = 0;
    for (i = 0; i < 5; i++);
    {
        total += i;
    }
    printf("%d %d\n", i, total);
    return 0;
}
```

1. Apa keluaran program di atas?
2. Berapa kali baris `total += i;` dijalankan?
3. *Compile* dengan `-Wall`. Apa pesan dari *compiler*?

### Predict 3: Membandingkan String

```c
#include <stdio.h>
#include <string.h>

int main()
{
    char a[] = "RPL";
    char b[] = "RPL";

    if (a == b) {
        printf("Sama\n");
    } else {
        printf("Beda\n");
    }

    printf("%d\n", strcmp(a, b) == 0);
    printf("%d %d\n", (int)sizeof(a), (int)strlen(a));
    return 0;
}
```

1. Tebak ketiga baris keluarannya.
2. Kenapa `a == b` memberikan hasil yang berbeda dengan `strcmp(a, b) == 0`?
3. Kenapa `sizeof(a)` dan `strlen(a)` berbeda?

# Investigate

### Investigate 1: Rekap Nilai Kelas

```c
#include <stdio.h>

/*
 * Rekap Nilai Kelas
 * Spesifikasi:
 *  Input : N (1 <= N <= 100), lalu N nilai bulat (0-100)
 *  Output: - rata-rata nilai (2 angka di belakang koma)
 *          - nilai tertinggi
 *          - jumlah mahasiswa lulus (nilai >= 75)
 */
int main()
{
    int n, nilai[100];
    int total, tertinggi = 0, lulus = 0;
    float rata;

    scanf("%d", &n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &nilai[i]);
    }

    for (int i = 0; i <= n; i++) {
        total += nilai[i];
        if (nilai[i] > tertinggi) {
            tertinggi = nilai[i];
        }
        if (nilai[i] > 75) {
            lulus++;
        }
    }

    rata = total / n;
    printf("Rata-rata : %.2f\n", rata);
    printf("Tertinggi : %d\n", tertinggi);
    printf("Lulus     : %d\n", lulus);
    return 0;
}
```

**Tugas:**
1. Hitung dengan tangan jawaban yang benar untuk *input* berikut.
   ```
   5
   80 70 75 90 60
   ```
2. Jalankan program. Apakah keluarannya masuk akal? Bandingkan dengan keluaran di komputer temanmu, atau *compile* ulang dengan pilihan `-O2`. Apakah angkanya sama persis? Apa artinya jika hasil sebuah program bergantung pada komputer atau *compiler* yang dipakai?
3. Sisipkan `printf` untuk *debugging* di dalam perulangan kedua untuk mencetak `i`, `nilai[i]`, dan `total`. Apa yang janggal?
4. Temukan dan laporkan **empat** *bug* dengan format laporan *bug*. Petunjuk: satu *bug* ada pada deklarasi variabel, satu pada kondisi perulangan, satu pada kondisi lulus, dan satu pada perhitungan rata-rata.
5. Perbaiki semuanya, lalu uji juga dengan `N = 1` dan dengan semua nilai 100.

### Investigate 2: Validasi Username

```c
#include <stdio.h>
#include <string.h>

/*
 * Validasi Username
 * Username VALID jika:
 *  1. panjang 5 sampai 12 karakter
 *  2. hanya berisi huruf kecil (a-z), angka (0-9), atau underscore (_)
 *  3. tidak diawali angka
 * Input : satu kata (tanpa spasi, maksimal 50 karakter)
 * Output: VALID / TIDAK VALID
 */
int main()
{
    char username[51];
    int valid = 1;

    scanf("%s", username);
    int len = strlen(username);

    if (len < 5 || len > 12) {
        valid = 0;
    }

    for (int i = 0; i <= len; i++) {
        char c = username[i];
        if (!((c >= 'a' || c <= 'z') || (c >= '0' && c <= '9') || c == '_')) {
            valid = 0;
        }
    }

    if (username[0] > '0' && username[0] <= '9') {
        valid = 0;
    }

    if (valid) {
        printf("VALID\n");
    } else {
        printf("TIDAK VALID\n");
    }
    return 0;
}
```

**Tugas:**
1. Tentukan jawaban yang benar menurut spesifikasi untuk *username* berikut: `dimas_24`, `abc`, `1dimas`, `Dimas24`, `dimas.24`, `0dimas`, dan `budi_santoso_ok`.
2. Jalankan program untuk ketujuh *username* tersebut. Tandai yang salah.
3. Temukan *bug* pada kondisi pemeriksaan karakter. Perbaiki **hanya** *bug* itu, lalu **uji ulang ketujuh *username***. Apa yang terjadi pada `dimas_24`? Kenapa?
4. Lanjutkan sampai semua *bug* ditemukan (ada **tiga**). Tulis laporan *bug* untuk masing-masing.
5. Diskusikan: kenapa *bug* yang "muncul" pada langkah 3 sama sekali tidak terlihat sebelum *bug* kondisi karakter diperbaiki?

# Modify

Program berikut **sudah benar** untuk *input* berhuruf kecil dengan satu *underscore* di antara kata.

```c
#include <stdio.h>

/* Konversi snake_case -> camelCase. Kode ini SUDAH BENAR untuk input sederhana. */
int main()
{
    char s[101], hasil[101];
    int j = 0;
    int kapitalBerikutnya = 0;

    scanf("%s", s);

    for (int i = 0; s[i] != '\0'; i++) {
        if (s[i] == '_') {
            kapitalBerikutnya = 1;
        } else if (kapitalBerikutnya) {
            hasil[j] = s[i] - 'a' + 'A';
            j++;
            kapitalBerikutnya = 0;
        } else {
            hasil[j] = s[i];
            j++;
        }
    }
    hasil[j] = '\0';

    printf("%s\n", hasil);
    return 0;
}
```

1. **(Kecil)** Jalankan dengan `skor_pemain` dan `nilai_akhir_siswa`. Setelah itu, coba `VariabEl_Satu`. Apa yang salah? Ubah program supaya semua huruf diubah menjadi huruf kecil terlebih dahulu, kecuali huruf setelah `_` yang dijadikan huruf kapital. Target: `VariabEl_Satu` menjadi `variabelSatu`.
2. **(Sedang)** Tangani *underscore* yang berurutan serta *underscore* di awal dan di akhir: `__total__nilai_` menjadi `totalNilai`.
3. **(Besar)** Buat versi kebalikannya, yaitu dari `camelCase` menjadi `snake_case`. Contoh: `nilaiAkhirSiswa` menjadi `nilai_akhir_siswa`. Tulis sebagai program terpisah, tetapi gunakan pola yang sama (satu indeks untuk membaca dan satu indeks untuk menulis).

# Make

Tulis [Rencana Solusi](RPL-Modul-0:-Cara-Belajar,-Debugging,-dan-Problem-Solving#templat-rencana-solusi) sebelum menulis kode.

### Make 1: Rekap Presensi

Sistem akademik menyimpan presensi mahasiswa sebagai satu *string*, satu huruf untuk setiap pertemuan: `H` (hadir), `I` (izin), `S` (sakit), dan `A` (alpa). Mahasiswa **memenuhi syarat** mengikuti ujian jika persentase kehadirannya minimal 80% **dan** alpanya tidak lebih dari 3 kali.

*Input*: baris pertama berisi `N` (antara 1 sampai 30), baris kedua berisi *string* presensi sepanjang N huruf.
Keluaran:
```
Hadir: <h>
Izin: <i>
Sakit: <s>
Alpa: <a>
Persentase hadir: <persen dengan 2 angka di belakang koma>%
MEMENUHI  atau  TIDAK MEMENUHI
```

Contoh 1

*Input*:
```
10
HHHHHHHHIS
```
Keluaran:
```
Hadir: 8
Izin: 1
Sakit: 1
Alpa: 0
Persentase hadir: 80.00%
MEMENUHI
```

Contoh 2

*Input*:
```
14
HHHHHHHHHHAAAA
```
Keluaran:
```
Hadir: 10
Izin: 0
Sakit: 0
Alpa: 4
Persentase hadir: 71.43%
TIDAK MEMENUHI
```

Perhatikan: untuk mencetak tanda `%` dengan `printf`, kamu perlu menulis `%%`. Pastikan rencana pengujianmu memuat kasus yang tepat 80%.


