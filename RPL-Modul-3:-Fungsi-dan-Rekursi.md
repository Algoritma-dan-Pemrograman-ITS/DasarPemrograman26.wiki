> Penjelasan sintaks lengkap: [Modul 3: Fungsi dan Rekursi (reguler)](https://github.com/Algoritma-dan-Pemrograman-ITS/DasarPemrograman26/wiki/Modul-3:-Fungsi-dan-Rekursi)

## Daftar Isi
- [Target Modul](#target-modul)
- [Ringkasan Singkat](#ringkasan-singkat)
- [Hal yang Jarang Dibahas di Kelas](#hal-yang-jarang-dibahas-di-kelas)
- [Predict dan Run](#predict-dan-run)
- [Investigate](#investigate)
- [Modify](#modify)
- [Make](#make)

# Target Modul

Setelah menyelesaikan modul ini, kamu diharapkan bisa:
1. Menjelaskan apa yang terjadi pada variabel saat dikirim ke fungsi (*pass by value*) dan kenapa fungsi tidak bisa mengubah variabel milik pemanggilnya.
2. Menelusuri rekursi dengan **pohon pemanggilan** dan **penelusuran berindentasi**.
3. Memecah program menjadi beberapa fungsi kecil yang masing-masing memiliki satu tugas. Ini adalah kebiasaan dasar dalam rekayasa perangkat lunak.

# Ringkasan Singkat

| Konsep | Inti |
|---|---|
| Deklarasi atau prototipe | `int hitung(int a, int b);` memberi tahu *compiler* bentuk fungsi sebelum fungsi itu dipakai |
| Parameter | Salinan nilai dari pemanggil (*pass by value*) |
| `return` | Mengembalikan nilai **sekaligus** langsung mengakhiri fungsi |
| `void` | Fungsi yang tidak mengembalikan nilai |
| Cakupan (*scope*) | Variabel hanya dikenal di dalam blok `{ }` tempat variabel itu dideklarasikan |
| Rekursi | Fungsi yang memanggil dirinya sendiri. Wajib memiliki ***base case*** yang pasti tercapai |

# Hal yang Jarang Dibahas di Kelas

**1. Parameter adalah salinan.** Mengubah parameter di dalam fungsi tidak mengubah variabel asli milik pemanggil. Cara mengubah variabel milik pemanggil (dengan *pointer*) dibahas di Modul 4.1.

**2. Nama sama belum tentu variabel yang sama.** Variabel lokal bernama `x` di dalam fungsi akan **menutupi** variabel global yang juga bernama `x`. Keduanya adalah dua tempat memori yang berbeda.

**3. Lupa menulis `return` tidak melanggar sintaks, tetapi hasilnya tidak dapat dipercaya.** Jika fungsi bertipe `int` selesai tanpa `return`, nilai yang diterima pemanggil tidak dapat ditentukan. Nilainya bisa terlihat benar di komputermu, tetapi salah di *judge*. *Compiler* memberikan *warning* `control reaches end of non-void function`.

**4. Menghitung sesuatu belum tentu memakai hasilnya.** Baris `f(n - 1) + n;` menghitung nilai, lalu **membuangnya**. Yang benar adalah `return f(n - 1) + n;`.

**5. *Base case* harus mencakup semua *input* yang sah.** Jika spesifikasi mengizinkan `n = 0` tetapi *base case* hanya `n == 1`, maka `f(0)` akan memanggil `f(-1)`, `f(-2)`, dan seterusnya tanpa henti sampai memori *stack* habis dan program berhenti mendadak (*stack overflow*, biasanya terlihat sebagai *Runtime Error* atau *Segmentation fault*).

**6. Batas tipe data.** Tipe `int` umumnya hanya mampu menampung nilai sampai sekitar 2,1 miliar. Faktorial 13 sudah melebihi angka itu. Jika hasilnya bisa sangat besar, gunakan `long long` dan cetak dengan `%lld`.

**7. Rekursi bisa sangat boros.** Fungsi Fibonacci rekursif yang biasa memanggil dirinya berkali-kali untuk nilai yang sama. Kamu akan mengukurnya sendiri pada bagian *Modify*.

**Teknik menelusuri rekursi: penelusuran berindentasi.** Tambahkan parameter `depth` khusus untuk keperluan *debugging*, lalu cetak spasi sebanyak kedalaman pemanggilannya.

```c
#include <stdio.h>

/* Teknik tracing rekursi: cetak dengan indentasi sesuai kedalaman */
int faktorial(int n, int depth)
{
    for (int i = 0; i < depth; i++) printf("  ");
    printf("faktorial(%d) dipanggil\n", n);

    if (n <= 1) {
        for (int i = 0; i < depth; i++) printf("  ");
        printf("-> base case, return 1\n");
        return 1;
    }

    int hasil = n * faktorial(n - 1, depth + 1);

    for (int i = 0; i < depth; i++) printf("  ");
    printf("-> faktorial(%d) return %d\n", n, hasil);
    return hasil;
}

int main()
{
    faktorial(4, 0);
    return 0;
}
```

Keluaran:
```
faktorial(4) dipanggil
  faktorial(3) dipanggil
    faktorial(2) dipanggil
      faktorial(1) dipanggil
      -> base case, return 1
    -> faktorial(2) return 2
  -> faktorial(3) return 6
-> faktorial(4) return 24
```

Pola "turun sampai *base case*, lalu naik kembali sambil mengembalikan nilai" adalah cara kerja **setiap** rekursi.

# Predict dan Run

### Predict 1: Kenaikan Gaji

```c
#include <stdio.h>

void naikkanGaji(int gaji)
{
    gaji = gaji + 500000;
    printf("Di dalam fungsi: %d\n", gaji);
}

int main()
{
    int gaji = 5000000;
    naikkanGaji(gaji);
    printf("Di main: %d\n", gaji);
    return 0;
}
```

1. Tebak kedua baris keluarannya.
2. Tanpa memakai *pointer*, ubah fungsi dan cara pemanggilannya supaya gaji di `main` benar-benar naik. Petunjuk: manfaatkan `return`.

### Predict 2: Urutan Cetak pada Rekursi

```c
#include <stdio.h>

void cetak(int n)
{
    if (n == 0) {
        return;
    }
    printf("%d ", n);
    cetak(n - 1);
    printf("%d ", n);
}

int main()
{
    cetak(3);
    printf("\n");
    return 0;
}
```

1. Tebak keluarannya. Gambar pohon pemanggilannya terlebih dahulu.
2. Bagaimana keluaran `cetak(3)` jika baris `printf` yang **kedua** dihapus? Bagaimana jika yang dihapus adalah baris `printf` yang **pertama**?

### Predict 3: Variabel Global dan Lokal

```c
#include <stdio.h>

int x = 10;

void ubah()
{
    int x = 20;
    x++;
    printf("x di ubah(): %d\n", x);
}

int main()
{
    ubah();
    printf("x di main: %d\n", x);
    x++;
    ubah();
    printf("x di main: %d\n", x);
    return 0;
}
```

1. Tebak keempat baris keluarannya.
2. Apa yang berubah jika baris `int x = 20;` di dalam `ubah()` diganti menjadi `x = 20;`? Tebak dulu sebelum menjalankan.

# Investigate

### Investigate 1: Faktorial

```c
#include <stdio.h>

/*
 * Faktorial
 * Spesifikasi: Input N (0 <= N <= 20), output N!
 * Contoh: 5 -> 120, 0 -> 1, 20 -> 2432902008176640000
 */
int faktorial(int n)
{
    if (n == 1) {
        return 1;
    }
    return n * faktorial(n - 1);
}

int main()
{
    int n;
    scanf("%d", &n);
    printf("%d\n", faktorial(n));
    return 0;
}
```

**Tugas:**
1. Uji dengan *input* `5`, `1`, `0`, `13`, dan `20`. Tulis jawaban yang benar (boleh memakai kalkulator) dan keluaran programnya.
2. Gunakan teknik penelusuran berindentasi untuk *input* `0`. Apa yang terlihat?
3. Ada **dua** *bug* dengan penyebab yang berbeda. Tulis laporan *bug* untuk masing-masing.
4. Perbaiki programnya, lalu pastikan *input* `20` menghasilkan `2432902008176640000`.

### Investigate 2: Deret 1, 5, 14, 30, ...

```c
#include <stdio.h>

/*
 * Deret 1, 5, 14, 30, 55, ...
 * Suku ke-n = suku ke-(n-1) + n*n, dengan suku ke-1 = 1
 * Input N (1 <= N <= 1000), output suku ke-N
 */
int suku(int n)
{
    if (n == 1) {
        return 1;
    }
    suku(n - 1) + n * n;
}

int main()
{
    int n;
    scanf("%d", &n);
    printf("%d\n", suku(n));
    return 0;
}
```

**Tugas:**
1. Hitung dengan tangan suku ke-1 sampai suku ke-5.
2. Jalankan program untuk N = 1 sampai 5. Apa yang terjadi?
3. *Compile* dengan `-Wall`. Baca kedua *warning*-nya dan jelaskan hubungannya dengan keluaran yang salah.
4. Perbaiki programnya. Kenapa *bug* seperti ini berbahaya walaupun kadang "kebetulan" memberikan jawaban yang benar di komputer tertentu?

# Modify

Program berikut **sudah benar**.

```c
#include <stdio.h>

/* Kode ini SUDAH BENAR. Tugasmu memodifikasinya. */

int jumlahDigit(int n)          /* versi iteratif */
{
    int total = 0;
    while (n > 0) {
        total += n % 10;
        n /= 10;
    }
    return total;
}

int fibonacci(int n)            /* versi rekursif */
{
    if (n <= 1) {
        return n;
    }
    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main()
{
    printf("%d\n", jumlahDigit(2024));
    printf("%d\n", fibonacci(10));
    return 0;
}
```

1. **(Kecil)** Tulis ulang `jumlahDigit` menjadi fungsi **rekursif**. Tentukan dulu *base case*-nya di kertas.
2. **(Sedang)** Tambahkan variabel global `panggilan` yang bertambah 1 setiap kali `fibonacci` dipanggil. Cetak jumlah pemanggilan untuk `fibonacci(10)`, `fibonacci(20)`, dan `fibonacci(30)`, lalu masukkan hasilnya ke dalam tabel. Apa kesimpulanmu?
3. **(Besar)** Tulis ulang `fibonacci` secara **iteratif** (dengan perulangan). Bandingkan jumlah langkahnya dengan versi rekursif untuk `n = 30`.

# Make

**Rencana Solusi wajib dikumpulkan** ([templat](RPL-Modul-0:-Cara-Belajar,-Debugging,-dan-Problem-Solving#templat-rencana-solusi)) dan dinilai dengan [rubrik ini](RPL-Modul-0:-Cara-Belajar,-Debugging,-dan-Problem-Solving#rubrik-nilai-rencana-solusi). Kumpulkan Rencana Solusi **sebelum** mulai menulis kode.

### Make 1: Kasir Modular

Sebuah toko menginginkan program kasir yang mudah dirawat. Karena itu, program **wajib** dipecah menjadi fungsi-fungsi berikut. Nama dan parameter fungsi boleh disesuaikan, tetapi pembagian tugasnya harus sama.

| Fungsi | Tugas |
|---|---|
| `hitungSubtotal(harga, qty)` | Mengembalikan harga dikali qty |
| `hitungDiskon(total)` | Jika total minimal Rp100.000, diskon 10%. Jika total minimal Rp50.000, diskon 5%. Selain itu, tidak ada diskon. Hasilnya dibulatkan ke bawah |
| `hitungPajak(setelahDiskon)` | PPN 11% dari total setelah diskon, dibulatkan ke bawah |
| `cetakStruk(total, diskon, pajak)` | Mencetak struk sesuai format |

Fungsi `main` hanya boleh berisi perintah membaca *input* dan memanggil fungsi-fungsi di atas. Tidak boleh ada perhitungan lain di dalam `main`.

*Input*: `N` (antara 1 sampai 100), yaitu jumlah jenis barang, lalu N baris berisi `harga qty` (harga antara 1 sampai 10.000.000, qty antara 1 sampai 1000).
Keluaran:
```
Total belanja : Rp<total>
Diskon        : Rp<diskon>
PPN 11%       : Rp<pajak>
Bayar         : Rp<total - diskon + pajak>
```

Contoh *input*:
```
3
15000 2
40000 1
5000 4
```
Contoh keluaran:
```
Total belanja : Rp90000
Diskon        : Rp4500
PPN 11%       : Rp9405
Bayar         : Rp94905
```

Perhatikan batasan *input*: berapa total belanja terbesar yang mungkin terjadi? Apakah nilai itu masih muat di `int`? Tuliskan jawabanmu pada bagian "Data yang dibutuhkan" di Rencana Solusi.
