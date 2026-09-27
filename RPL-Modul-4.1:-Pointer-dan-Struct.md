> Penjelasan sintaks lengkap: [Modul 4.1: Pointer dan Struct (reguler)](https://github.com/Algoritma-dan-Pemrograman-ITS/DasarPemrograman26/wiki/Modul-4.1:-Pointer-dan-Struct)

## Daftar Isi
- [Target Modul](#target-modul)
- [Ringkasan Singkat](#ringkasan-singkat)
- [Menggambar Memori: Kotak dan Panah](#menggambar-memori-kotak-dan-panah)
- [Hal yang Jarang Dibahas di Kelas](#hal-yang-jarang-dibahas-di-kelas)
- [Predict dan Run](#predict-dan-run)
- [Investigate](#investigate)
- [Modify](#modify)
- [Make](#make)
- [Daftar Periksa Akhir Modul](#daftar-periksa-akhir-modul)

# Target Modul

Setelah menyelesaikan modul ini, kamu diharapkan bisa:
1. Menggambar diagram memori (kotak dan panah) untuk kode yang memakai *pointer* dan *struct*.
2. Membedakan kapan fungsi menerima **salinan** dan kapan fungsi menerima **alamat**, beserta akibatnya pada data.
3. Merancang *struct* untuk mewakili data nyata (mahasiswa, barang, transaksi) dan mengolahnya melalui fungsi, dengan Rencana Solusi yang rapi.

# Ringkasan Singkat

| Sintaks | Arti |
|---|---|
| `int *p;` | `p` adalah variabel yang menyimpan **alamat** sebuah `int` |
| `p = &x;` | Isi `p` dengan alamat `x` |
| `*p` | Isi dari alamat yang disimpan di `p` (*dereference*) |
| `p[i]` sama dengan `*(p + i)` | Elemen ke-i dimulai dari alamat `p` |
| `typedef struct { ... } Nama;` | Membuat tipe data baru yang berisi beberapa *field* |
| `s.field` | Mengakses *field* dari variabel *struct* |
| `p->field` sama dengan `(*p).field` | Mengakses *field* melalui ***pointer*** ke *struct* |
| `malloc(n * sizeof(Tipe))` / `free(p)` | Meminta / mengembalikan memori dinamis (`#include <stdlib.h>`) |

# Menggambar Memori: Kotak dan Panah

Hampir semua kebingungan tentang *pointer* hilang jika kamu **menggambarnya**. Aturannya:
- Setiap variabel digambar sebagai **kotak** dengan nama di sampingnya dan nilai di dalamnya.
- *Pointer* adalah kotak yang isinya berupa **panah** yang menunjuk ke kotak lain.
- Setiap pemanggilan fungsi membuat **kotak-kotak baru** untuk parameternya (digambar terpisah dari kotak milik `main`), dan kotak-kotak itu **hilang** ketika fungsi selesai.

Contoh untuk `int x = 5; int *p = &x; *p = 9;`:

```
sebelum *p = 9          sesudah *p = 9

  x  [ 5 ]                x  [ 9 ]
       ^                       ^
  p  [ | ]                p  [ | ]
```

Pada tahap *Predict* dan *Investigate* di modul ini, kamu **wajib** menggambar diagram seperti ini sebelum menjawab.

# Hal yang Jarang Dibahas di Kelas

Modul reguler sudah memiliki bagian [Common Pitfalls](Modul-4.1:-Pointer-dan-Struct#common-pitfalls) yang membahas kebocoran memori, *dangling pointer*, *double free*, dan *buffer overflow*. Baca bagian itu terlebih dahulu. Berikut jebakan tambahan yang paling sering muncul di praktikum.

**1. Mengembalikan alamat variabel lokal.** Variabel lokal hilang ketika fungsinya selesai. *Pointer* yang menunjuk ke variabel itu akan menunjuk ke memori yang sudah bukan milikmu (*dangling pointer*). *Compiler* memberikan *warning* `function returns address of local variable`.

**2. *Pointer* yang belum diisi.** `int *p; *p = 5;` menulis ke alamat sembarang. Selalu isi *pointer* dengan alamat yang sah atau dengan `NULL` sebelum dipakai.

**3. `sizeof` yang salah pada `malloc`.** `malloc(n * sizeof(Barang *))` meminta memori untuk N ***pointer*** (biasanya masing-masing 8 *byte*), bukan untuk N ***struct***. Program sering tetap berjalan untuk data kecil, lalu rusak saat datanya besar. Cara yang aman: `malloc(n * sizeof(*daftar))` atau `malloc(n * sizeof(Barang))`.

**4. *Struct* juga dikirim sebagai salinan.** `void ubah(Barang b)` menerima salinan dari seluruh *struct*. Mengubah `b.stok` tidak mengubah barang aslinya. Kirimkan alamatnya: `void ubah(Barang *b)`, lalu gunakan `b->stok += ...`.

**5. Menukar *pointer* tidak sama dengan menukar isinya.** Di dalam fungsi, `a = b;` hanya mengubah salinan *pointer* milik fungsi itu. Untuk menukar isinya, gunakan `*a` dan `*b`.

**6. Fungsi pencarian harus punya jawaban untuk kasus "tidak ditemukan".** Jika fungsi mengembalikan *pointer*, kembalikan `NULL` saat data tidak ada, dan pemanggilnya **wajib** memeriksa `NULL` sebelum memakai hasilnya.

**7. `scanf` untuk *field* *struct*.** Untuk `int`, perlu `&`: `scanf("%d", &m.nilai)`. Untuk *string* (*array* `char`), tidak perlu `&`: `scanf("%s", m.nama)`. Melalui *pointer*: `scanf("%d", &p->nilai)`.

# Predict dan Run

Gambar diagram kotak dan panah sebelum menebak.

### Predict 1: Tukar yang Tidak Menukar

```c
#include <stdio.h>

void tukar(int *a, int *b)
{
    int *tmp = a;
    a = b;
    b = tmp;
}

int main()
{
    int x = 1, y = 2;
    tukar(&x, &y);
    printf("%d %d\n", x, y);
    return 0;
}
```

1. Tebak keluarannya. Gambar kotak `x` dan `y` milik `main`, lalu kotak `a`, `b`, dan `tmp` milik `tukar`.
2. Ubah isi fungsi `tukar` (parameternya tetap `int *a, int *b`) supaya benar-benar menukar `x` dan `y`.

### Predict 2: Salinan Struct

```c
#include <stdio.h>

typedef struct {
    char nama[20];
    int stok;
} Barang;

void kurangiStok(Barang b)
{
    b.stok -= 5;
}

int main()
{
    Barang a = {"Pensil", 10};
    Barang c = a;

    c.stok = 3;
    kurangiStok(a);

    printf("%d %d\n", a.stok, c.stok);
    return 0;
}
```

1. Tebak keluarannya.
2. Ubah `kurangiStok` supaya stok `a` benar-benar berkurang. Apa yang harus diubah pada pemanggilannya?

### Predict 3: Aritmetika Pointer

```c
#include <stdio.h>

int main()
{
    int arr[5] = {10, 20, 30, 40, 50};
    int *p = arr;

    p += 2;
    printf("%d %d %d\n", *p, *(p + 1), p[-1]);

    *p = 99;
    printf("%d\n", arr[2]);
    return 0;
}
```

1. Tebak kedua baris keluarannya.
2. Apa arti `p[-1]`? Apakah aman dipakai di sini? Kapan tidak aman?

# Investigate

### Investigate 1: Inventaris Toko

```c
#include <stdio.h>
#include <stdlib.h>

/*
 * Inventaris Toko
 * Spesifikasi:
 *  Input : N barang (id, nama tanpa spasi, stok), lalu Q perintah "id jumlah"
 *          yang berarti stok barang ber-id tersebut DITAMBAH sebanyak jumlah.
 *          Jika id tidak ada, cetak "Barang <id> tidak ditemukan".
 *  Output: daftar barang dengan stok terbaru.
 */
typedef struct {
    int id;
    char nama[30];
    int stok;
} Barang;

Barang *cari(Barang daftar[], int n, int id)
{
    for (int i = 0; i < n; i++) {
        if (daftar[i].id == id) {
            Barang hasil = daftar[i];
            return &hasil;
        }
    }
}

void tambahStok(Barang b, int jumlah)
{
    b.stok += jumlah;
}

int main()
{
    int n, q;
    scanf("%d", &n);

    Barang *daftar = malloc(n * sizeof(Barang *));
    for (int i = 0; i < n; i++) {
        scanf("%d %s %d", &daftar[i].id, daftar[i].nama, &daftar[i].stok);
    }

    scanf("%d", &q);
    for (int k = 0; k < q; k++) {
        int id, jumlah;
        scanf("%d %d", &id, &jumlah);
        Barang *p = cari(daftar, n, id);
        if (p == NULL) {
            printf("Barang %d tidak ditemukan\n", id);
        } else {
            tambahStok(*p, jumlah);
        }
    }

    for (int i = 0; i < n; i++) {
        printf("%d %s %d\n", daftar[i].id, daftar[i].nama, daftar[i].stok);
    }
    return 0;
}
```

Contoh *input*:
```
3
101 Pensil 10
102 Buku 5
103 Penghapus 7
3
101 5
999 1
103 3
```
Keluaran yang benar:
```
Barang 999 tidak ditemukan
101 Pensil 15
102 Buku 5
103 Penghapus 10
```

**Tugas:**
1. *Compile* dengan `-Wall`. Catat semua *warning* beserta nomor barisnya.
2. Jalankan program dengan contoh *input*. Apa yang terjadi?
3. Temukan **empat** *bug*. Untuk setiap *bug*, gambar diagram memori yang menunjukkan kenapa hal itu salah, lalu tulis laporan *bug*-nya.
4. Jika kamu memakai `gcc` di Linux, Mac, atau WSL, *compile* ulang versi yang masih ber-*bug* dengan `-g -fsanitize=address` lalu jalankan. Baris mana yang ditunjuk oleh AddressSanitizer? *Bug* yang mana itu?
5. Perbaiki semuanya dan tambahkan `free` di tempat yang tepat.

# Modify

Program berikut **sudah benar**.

```c
#include <stdio.h>

/* Kode ini SUDAH BENAR. Tugasmu memodifikasinya. */
typedef struct {
    char nrp[11];
    char nama[50];
    int sks;
} Mahasiswa;

void tampilkan(Mahasiswa m)
{
    printf("%s - %s (%d SKS)\n", m.nrp, m.nama, m.sks);
}

int main()
{
    Mahasiswa kelas[3] = {
        {"2600000001", "Andi", 20},
        {"2600000002", "Budi", 18},
        {"2600000003", "Citra", 24}
    };

    for (int i = 0; i < 3; i++) {
        tampilkan(kelas[i]);
    }
    return 0;
}
```

1. **(Kecil)** Tambahkan *field* `ipk` (`float`) pada *struct* dan tampilkan dengan dua angka di belakang koma.
2. **(Sedang)** Buat fungsi `void tambahSKS(Mahasiswa *m, int jumlah)` yang menambah SKS seorang mahasiswa. SKS paling banyak 24. Jika melebihi batas itu, SKS tidak berubah dan program mencetak `SKS melebihi batas`. Panggil fungsi ini untuk mahasiswa kedua.
3. **(Besar)** Ubah *array* statis `kelas[3]` menjadi *array* dinamis dengan `malloc`. Jumlah mahasiswa dan datanya dibaca dari *input*. Jangan lupa `free`.

# Make

**Rencana Solusi wajib dikumpulkan** ([templat](RPL-Modul-0:-Cara-Belajar,-Debugging,-dan-Problem-Solving#templat-rencana-solusi)). Pada bagian "Data yang dibutuhkan", sertakan **definisi *struct*** serta daftar fungsi beserta parameternya.

### Make 1: Sistem Nilai Mahasiswa

Buatlah program pengelola nilai. Data mahasiswa disimpan dalam *array* *struct* yang dialokasikan dengan `malloc`. Program menerima perintah berikut.
- `CARI <nrp>`: cetak `<nrp> <nama> <nilai>`, atau `NRP <nrp> tidak ditemukan`.
- `UBAH <nrp> <nilaiBaru>`: ubah nilai, lalu cetak `Nilai <nama> diubah menjadi <nilaiBaru>`, atau `NRP <nrp> tidak ditemukan`.

Program **wajib** memiliki:
- fungsi `Mahasiswa *cariNRP(Mahasiswa *data, int n, const char *nrp)` yang mengembalikan `NULL` jika data tidak ditemukan,
- fungsi `void ubahNilai(Mahasiswa *m, int nilaiBaru)`.

*Input*: `N` (antara 1 sampai 1000), lalu N baris berisi `nrp nama nilai` (NRP terdiri atas 10 digit, nama tanpa spasi dengan panjang paling banyak 49 huruf), lalu `Q` (antara 1 sampai 1000), lalu Q baris perintah.

Contoh *input*:
```
3
2600000001 Andi 80
2600000002 Budi 65
2600000003 Citra 90
4
CARI 2600000002
UBAH 2600000002 78
CARI 2600000002
CARI 2600009999
```
Contoh keluaran:
```
2600000002 Budi 65
Nilai Budi diubah menjadi 78
2600000002 Budi 78
NRP 2600009999 tidak ditemukan
```

NRP disimpan sebagai *string*, bukan angka. Jelaskan di Rencana Solusi kenapa pilihan itu lebih aman.
