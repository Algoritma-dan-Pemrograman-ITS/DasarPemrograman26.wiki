> Penjelasan algoritma lengkap: [Modul 4.2: Algoritma Sorting dan Searching (reguler)](https://github.com/Algoritma-dan-Pemrograman-ITS/DasarPemrograman26/wiki/Modul-4.2:-Algoritma-Sorting-dan-Searching)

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
1. Menelusuri *bubble sort*, *insertion sort*, dan *binary search* putaran demi putaran dengan tangan.
2. Mengurutkan ***array* of *struct*** berdasarkan lebih dari satu kriteria (misalnya nilai, lalu nama).
3. Memilih antara *linear search* dan *binary search*, serta menulis *binary search* yang tidak terjebak dalam perulangan tanpa akhir.

Fokus modul RPL adalah pengurutan dan pencarian pada **data aplikasi** (daftar mahasiswa, produk, antrean, papan peringkat), bukan soal kompetisi.

# Ringkasan Singkat

| Algoritma | Ide | Syarat dan catatan |
|---|---|---|
| *Bubble sort* | Tukar pasangan bersebelahan yang urutannya salah. Setiap putaran, elemen terbesar "menggelembung" ke ujung | Putaran ke-`i` cukup sampai indeks `n - 1 - i` |
| *Insertion sort* | Ambil satu elemen, lalu sisipkan ke posisi yang tepat di bagian kiri yang sudah terurut | Efisien untuk data yang hampir terurut |
| *Linear search* | Periksa satu per satu dari depan | Data tidak perlu terurut |
| *Binary search* | Bandingkan dengan elemen tengah, lalu buang separuh data yang tidak mungkin berisi jawaban | Data **wajib** terurut |

# Hal yang Jarang Dibahas di Kelas

**1. Batas perulangan dalam pada *bubble sort*.** Perulangan dalam membandingkan `a[j]` dengan `a[j + 1]`, sehingga nilai `j` paling besar adalah `n - 2` pada putaran pertama. Jika `j` sampai `n - 1`, maka `a[j + 1]` adalah `a[n]`, yang berada di luar data.

**2. Menukar *struct* harus menukar seluruh isinya.** Jika yang ditukar hanya *field* `nilai`, pasangan nama dan nilai akan tertukar. Dalam C, *struct* bisa ditukar secara langsung: `Mahasiswa tmp = a[j]; a[j] = a[j+1]; a[j+1] = tmp;`.

**3. Pengurutan dengan beberapa kriteria.** Tuliskan aturan "siapa yang berada di atas" sebagai **satu fungsi** yang mengembalikan benar atau salah. Periksa kriteria utama terlebih dahulu. Kriteria kedua hanya dipakai jika kriteria utamanya sama.

**4. Arah perbandingan `strcmp`.** `strcmp(a, b) < 0` berarti `a` berada lebih dahulu menurut abjad. Untuk urutan A sampai Z, pasangan ditukar ketika `strcmp(kiri, kanan) > 0`.

**5. Tiga keputusan pada *binary search* harus saling cocok.** Kondisi perulangan (`lo <= hi`), pergeseran batas kiri (`lo = mid + 1`), dan pergeseran batas kanan (`hi = mid - 1`) adalah satu paket. Jika salah satunya diganti (misalnya `lo < hi` atau `lo = mid`), program bisa melewatkan elemen terakhir yang tersisa atau **berputar tanpa henti** (verdict TLE).

**6. *Binary search* pada data yang belum terurut** tidak menimbulkan *error*, tetapi jawabannya salah. Pastikan data sudah terurut **berdasarkan kunci yang sama** dengan kunci yang dicari.

**7. Kapan *binary search* tidak diperlukan.** Untuk puluhan data yang hanya dicari sekali, *linear search* lebih sederhana dan peluang *bug*-nya lebih kecil. *Binary search* bermanfaat jika datanya besar dan dicari berkali-kali.

# Predict dan Run

### Predict 1: Putaran Bubble Sort

```c
#include <stdio.h>

int main()
{
    int a[5] = {5, 1, 4, 2, 8};
    int n = 5;

    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - 1 - i; j++) {
            if (a[j] > a[j + 1]) {
                int tmp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = tmp;
            }
        }
        /* Tebak isi array setelah tiap putaran i */
        printf("Setelah putaran %d: ", i + 1);
        for (int k = 0; k < n; k++) printf("%d ", a[k]);
        printf("\n");
    }
    return 0;
}
```

1. Tulis isi *array* setelah **setiap** putaran sebelum menjalankan program.
2. Setelah putaran keberapa *array* sebenarnya sudah terurut? Bagaimana caranya agar program bisa mengetahui hal itu lebih awal lalu berhenti? Petunjuk: hitung jumlah pertukaran dalam satu putaran.

### Predict 2: Langkah Binary Search

```c
#include <stdio.h>

int main()
{
    int a[10] = {3, 8, 12, 17, 21, 25, 30, 34, 40, 47};
    int target = 34;
    int lo = 0, hi = 9, langkah = 0;

    while (lo <= hi) {
        int mid = (lo + hi) / 2;
        langkah++;
        printf("langkah %d: lo=%d hi=%d mid=%d a[mid]=%d\n", langkah, lo, hi, mid, a[mid]);
        if (a[mid] == target) {
            printf("Ditemukan di indeks %d\n", mid);
            break;
        } else if (a[mid] < target) {
            lo = mid + 1;
        } else {
            hi = mid - 1;
        }
    }
    return 0;
}
```

1. Tulis setiap baris `langkah` yang akan dicetak.
2. Ubah `target` menjadi `35`. Tulis lagi semua langkahnya. Apa yang tercetak di akhir?
3. Paling banyak berapa langkah yang dibutuhkan untuk *array* berisi 10 elemen? Bagaimana untuk 1000 elemen?

# Investigate

### Investigate 1: Peringkat Mahasiswa

```c
#include <stdio.h>
#include <string.h>

/*
 * Peringkat Mahasiswa
 * Spesifikasi:
 *  Input : N (1 <= N <= 100), lalu N baris "nama nilai" (nama tanpa spasi)
 *  Output: daftar diurutkan berdasarkan nilai TERTINGGI dulu.
 *          Jika nilai sama, urutkan nama secara alfabetis (A-Z).
 */
typedef struct {
    char nama[30];
    int nilai;
} Mahasiswa;

int main()
{
    int n;
    Mahasiswa m[100];

    scanf("%d", &n);
    for (int i = 0; i < n; i++) {
        scanf("%s %d", m[i].nama, &m[i].nilai);
    }

    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i; j++) {
            int tukar = 0;
            if (m[j].nilai < m[j + 1].nilai) {
                tukar = 1;
            } else if (m[j].nilai == m[j + 1].nilai && strcmp(m[j].nama, m[j + 1].nama) < 0) {
                tukar = 1;
            }
            if (tukar) {
                int tmp = m[j].nilai;
                m[j].nilai = m[j + 1].nilai;
                m[j + 1].nilai = tmp;
            }
        }
    }

    for (int i = 0; i < n; i++) {
        printf("%d. %s %d\n", i + 1, m[i].nama, m[i].nilai);
    }
    return 0;
}
```

Contoh *input*:
```
5
Dimas 80
Andi 95
Citra 80
Budi 70
Eka 95
```

**Tugas:**
1. Tulis keluaran yang benar menurut spesifikasi.
2. Jalankan program. Tulis semua kejanggalan yang kamu lihat (jumlahnya lebih dari satu).
3. Temukan **tiga** *bug*. Untuk *bug* yang berkaitan dengan batas perulangan, tunjukkan nilai `j` dan `j + 1` terbesar yang diakses.
4. Perbaiki semuanya. Pindahkan logika perbandingan ke sebuah fungsi `int lebihAtas(Mahasiswa a, Mahasiswa b)` supaya perulangan pengurutannya lebih mudah dibaca.

### Investigate 2: Cari Nomor Antrean

```c
#include <stdio.h>

/*
 * Cari Nomor Antrean
 * Spesifikasi:
 *  Input : N (1 <= N <= 1000), lalu N nomor antrean yang SUDAH TERURUT naik,
 *          lalu Q nomor yang dicari.
 *  Output: untuk tiap nomor, cetak posisinya (indeks mulai 0),
 *          atau -1 jika tidak ada.
 */
int cari(int a[], int n, int target)
{
    int lo = 0, hi = n - 1;
    while (lo < hi) {
        int mid = (lo + hi) / 2;
        if (a[mid] == target) {
            return mid;
        } else if (a[mid] < target) {
            lo = mid;
        } else {
            hi = mid - 1;
        }
    }
    return -1;
}

int main()
{
    int n, q, a[1000];
    scanf("%d", &n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }
    scanf("%d", &q);
    while (q--) {
        int x;
        scanf("%d", &x);
        printf("%d\n", cari(a, n, x));
    }
    return 0;
}
```

**Tugas:**
1. Uji dengan data `10 20 30 40 50`, lalu cari masing-masing angka berikut: `10`, `20`, `30`, `40`, `50`, `60`, dan `5`. Beri batas waktu: jika program belum selesai dalam 2 detik, hentikan dengan Ctrl+C dan catat sebagai "tidak berhenti".
2. Uji juga dengan `N = 1`, datanya `7`, dan yang dicari `7`.
3. Untuk setiap kasus yang salah, buat tabel penelusuran dengan kolom `lo`, `hi`, `mid`, dan `a[mid]`.
4. Temukan **dua** *bug*, tulis laporannya, lalu perbaiki. Uji ulang semua kasus.

# Modify

Program berikut **sudah benar**.

```c
#include <stdio.h>

/* Kode ini SUDAH BENAR. Tugasmu memodifikasinya. */
typedef struct {
    char nama[30];
    int harga;
} Produk;

void insertionSort(Produk p[], int n)
{
    for (int i = 1; i < n; i++) {
        Produk kunci = p[i];
        int j = i - 1;
        while (j >= 0 && p[j].harga > kunci.harga) {
            p[j + 1] = p[j];
            j--;
        }
        p[j + 1] = kunci;
    }
}

int main()
{
    Produk daftar[5] = {
        {"Kopi", 18000}, {"Teh", 8000}, {"Roti", 12000},
        {"Susu", 15000}, {"Air", 5000}
    };
    int n = 5;

    insertionSort(daftar, n);
    for (int i = 0; i < n; i++) {
        printf("%s %d\n", daftar[i].nama, daftar[i].harga);
    }
    return 0;
}
```

1. **(Kecil)** Ubah program supaya produk diurutkan mulai dari harga **termahal**.
2. **(Sedang)** Tambahkan penghitung perbandingan, yaitu berapa kali kondisi `p[j].harga > kunci.harga` diperiksa. Bandingkan jumlahnya untuk data yang sudah terurut, data yang terurut terbalik, dan data acak.
3. **(Besar)** Urutkan produk berdasarkan **nama** menurut abjad, lalu tambahkan fungsi *binary search* `int cariProduk(Produk p[], int n, const char *nama)` yang mengembalikan indeks produk atau `-1`.

# Make

**Rencana Solusi wajib dikumpulkan** ([templat](RPL-Modul-0:-Cara-Belajar,-Debugging,-dan-Problem-Solving#templat-rencana-solusi)). Tuliskan aturan pengurutannya sebagai langkah-langkah dalam bahasa Indonesia sebelum menuliskannya dalam C.

### Make 1: Papan Peringkat Lomba

Panitia lomba membutuhkan papan peringkat. Setiap peserta memiliki `username`, `skor`, dan `waktu` pengerjaan (dalam menit). Aturan peringkatnya:
1. Skor yang lebih tinggi berada di atas.
2. Jika skornya sama, waktu yang lebih **sedikit** berada di atas.
3. Jika skor dan waktunya sama, *username* diurutkan menurut abjad (A sampai Z).

Setelah menampilkan papan peringkat, program menjawab Q pertanyaan: diberikan sebuah *username*, cetak peringkatnya.

*Input*: `N` (antara 1 sampai 100), lalu N baris berisi `username skor waktu` (*username* tanpa spasi dengan panjang paling banyak 20 huruf, skor antara 0 sampai 1000, waktu antara 1 sampai 300), lalu `Q` (antara 1 sampai 100), lalu Q baris *username*.

Keluaran: N baris `<peringkat>. <username> <skor> <waktu>`, lalu Q baris `<username> peringkat <p>` atau `<username> tidak terdaftar`.

Contoh *input*:
```
5
dimas 300 45
riyan 300 40
yere 250 20
mahda 300 40
lili 100 10
3
mahda
yere
taqi
```
Contoh keluaran:
```
1. riyan 300 40
2. mahda 300 40
3. dimas 300 45
4. yere 250 20
5. lili 100 10
mahda peringkat 2
yere peringkat 4
taqi tidak terdaftar
```

Kamu boleh memakai *bubble sort* atau *insertion sort*. Di Rencana Solusi, jelaskan cara pencarian yang kamu pilih untuk menjawab Q pertanyaan (*linear* atau *binary*) beserta alasannya.
