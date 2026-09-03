## Daftar Isi

- [Operator Bitwise](#operator-bitwise)
- [Operator sizeof](#operator-sizeof)
- [Operator Address-of](#operator-address-of-)
- [Operator Dereference](#operator-dereference-)
- [Operator Kondisional](#operator-kondisional--)
- [Operator Koma](#operator-koma-)
- [Operator Subscript](#operator-subscript-)
- [Tips Debugging](#Tips-Debugging-(Mengenal-Error-dan-Verdict-pada-DOMjudge))

# Operator Bitwise

**Operator Bitwise**, seperti namanya digunakan untuk melakukan operasi pada dua operan dalam skala biner (bilangan basis 2). Sebelum mempelajari lebih lanjut cara kerja operasi bitwise, sebaiknya kamu harus paham terlebih dahulu mengenai bilangan dalam basis biner.

Terdapat 6 jenis operator bitwise, yakni **AND**, **OR**, **XOR**, **COMPELEMENT**, **SHIFT LEFT**, dan **SHIFT RIGHT**. Untuk lebih memahami perbedaan cara kerja operator bitwise, perhatikan tabel berikut.

| Operator                | Simbol | Keterangan                                                                                                                             |
| ----------------------- | :----: | -------------------------------------------------------------------------------------------------------------------------------------- |
| Bitwise AND             | &      | Mengevaluasi bit dari dua operan. Menghasilkan 1 apabila keduanya 1, jika tidak menghasilkan nilai 0.                                  |
| Bitwise OR              | \|     | Mengevaluasi bit dari dua operan. Menghasilkan 1 apabila salah satu nilainya 1, jika keduanya 0, maka menghasilkan nilai 0.            |
| Bitwise XOR             | ^      | Mengevaluasi bit dari dua operan. Menghasilkan 1 apabila bit pada kedua operan nilainya berbeda. Jika sama, maka menghasilkan nilai 0. |
| Bitwise COMPLEMENT      | ~      | Membalik semua nilai bit, dari 1 menjadi 0 dan 0 menjadi 1 (dalam panjang bit).                                                        |
| Bitwise SHIFT LEFT      | <<     | Menggeser bit ke kiri sebanyak n (operan kedua).                                                                                       |
| Bitwise SHIFT RIGHT     | >>     | Menggeser bit ke kanan sebanyak n (operan kedua).                                                                                      |

**Contoh penggunaan operator bitwise:**

Misal 12 dan 5. Representasi 12 dan 5 dalam basis biner adalah 12 = (1100) dan 5 = (0101). Maka, operasi bitwise adalah sebagai berikut.

+ **Bitwise AND**

    ```
    12 = (1100)
     5 = (0101)
    ------------ &
     4 = (0100)
    ```

+ **Bitwise OR**

    ```
    12 = (1100)
     5 = (0101)
    ------------ | 
    13 = (1101)
    ```

+ **Bitwise XOR**

    ```
    12 = (1100)
     5 = (0101)
    ------------ ^
     9 = (1001)
    ```

+ **Bitwise COMPLEMENT**

    ```
     12 = (1100)
    ~12 = (0011)
    ```

+ **Bitwise SHIFT LEFT**

    Misal kita hendak menggeser bit bilangan 13 ke kiri sebanyak 2, maka 13 << 2.

    ```
         13 = (001101)
    13 << 2 = (110100) 
    ```

    Bisa diperhatikan, bit paling kanan setelah digeser akan diisi oleh 0. Maka hasil dari 13 << 2 = 52.

+ **Bitwise SHIFT RIGHT**

    Misal kita hendak menggeser bit bilangan 13 ke kanan sebanyak 2, maka 13 >> 2.

    ```
         13 = (001101)
    13 >> 2 = (000011)
    ```

    Bisa diperhatikan, bit paling kiri setelah digeser akan diisi oleh 0. Maka hasil dari 13 >> 2 = 3.

# Operator `sizeof()`

Walaupun mempunyai bentuk seperti sebuah fungsi, namun dalam standardisasi bahasa C menganggap operator `sizeof()` sebagai operator. Kegunaan dari operator ini adalah untuk mengetahui besarnya alokasi memori sebuah operan (berupa variabel atau tipe data) dalam satuan byte.

Contoh:

```c
sizeof(int);
```

# Operator Address-of (`&`)

Operator ini mengembalikan alamat memori dari sebuah operan berupa variabel.

Contoh:

```c
int var;
printf("%d\n", &var);
```

# Operator Dereference (`*`)

Berbeda dari operator address-of (`&`), operator deference (`*`) mengembalikan nilai dari variabel pointer (akan dijelaskan pada modul pointer).

> Meskipun menggunakan simbol yang sama seperti operator perkalian, operator deference mempunyai fungsi yang benar-benar berbeda dari operator perkalian.

# Operator Kondisional (` ? : `)

Operator kondisial merupakan satu-satunya operator ternary (bekerja pada tiga operan) dalam bahasa C. Fungsi dari operator kondisional layaknya percabangan menggunakan `if - else` (akan dijelaskan pada modul percabangan).

# Operator Koma (`,`)

Tanda koma (`,`) sebagai operator dalam bahasa C merupakan binary operator yang akan mengevaluasi operan pertama, kemudian akan membuang hasilnya. Lalu mengevaluasi operan kedua dan akan mengembalikan nilainya.

```c
int number = (5, 23);   // number bernilai 23, bukan 5
```

Selain berfungsi sebagai operator, tanda koma (`,`) juga berfungsi sebagai separator (pemisah) antar statement. Misalkan saat deklarasi lebih dari satu variabel.

```c
int var1, var2, var3;   
// Menggunakan tanda koma untuk memisahkan deklarasi tiap variabel
```

> Tidak semua statement dapat dipisahkan oleh tanda koma.

# Operator Subscript (`[]`)

Penggunaan paling umum operator ini adalah untuk melakukan pengaksesan terhadap elemen suatu array (akan dibahas pada modul array).

# Tips Debugging (Mengenal Error dan Verdict pada DOMjudge)

Saat mengerjakan soal menggunakan DOMjudge, submission tidak selalu mendapatkan hasil `Correct`. DOMjudge dapat memberikan beberapa jenis verdict yang menunjukkan masalah pada program.

Beberapa verdict yang paling sering ditemukan adalah:

| Verdict | Arti | Penyebab Utama |
|---|---|---|
| `CORRECT` | Accepted | Program berhasil dan jawaban benar |
| `COMPILER-ERROR` | Compile Error | Program gagal dikompilasi |
| `RUN-ERROR` | Runtime Error | Program mengalami error saat dijalankan |
| `TIMELIMIT` | Time Limit Exceeded | Program berjalan terlalu lama |
| `WRONG-ANSWER` | Wrong Answer | Program berjalan tetapi jawabannya salah |
| `MEMORY-LIMIT` | Memory Limit Exceeded | Program menggunakan terlalu banyak memori |

---

## 1. Compiler Error (CE)

Compiler Error terjadi ketika source code tidak berhasil dikompilasi menjadi program yang dapat dijalankan.

Penyebab yang umum:

- Salah syntax.
- Kurang `;`.
- Salah menulis nama variabel.
- Variabel belum dideklarasikan.
- Salah menggunakan fungsi.
- Library yang dibutuhkan tidak di-include.

### Contoh

```c
#include <stdio.h>

int main() {
    int angka = 10
    printf("%d\n", angka);

    return 0;
}
```

Pada kode tersebut terdapat `;` yang hilang setelah:

```c
int angka = 10
```

### Perbaikan

```c
#include <stdio.h>

int main() {
    int angka = 10;
    printf("%d\n", angka);

    return 0;
}
```

Sebelum melakukan submission, compile program terlebih dahulu.

```bash
gcc main.c -o main
```

Lebih disarankan menggunakan warning:

```bash
gcc -Wall -Wextra main.c -o main
```

Jika compiler masih menampilkan error, perbaiki terlebih dahulu sebelum melakukan submission.

---

## 2. Runtime Error (RTE)

Runtime Error terjadi ketika program berhasil dikompilasi, tetapi mengalami error ketika sedang dijalankan.

Alurnya:

```text
Source Code
    ↓
Berhasil Compile
    ↓
Program Dijalankan
    ↓
Program Crash
    ↓
RUN-ERROR
```

Beberapa penyebab Runtime Error:

- Division by zero.
- Array out of bounds.
- Segmentation fault.
- Stack overflow.

### Division by Zero

Contoh:

```c
#include <stdio.h>

int main() {
    int a = 10;
    int b = 0;

    printf("%d\n", a / b);

    return 0;
}
```

Program mencoba melakukan:

```text
10 / 0
```

Pembagian dengan nol tidak diperbolehkan.

### Cara Menangani

Pastikan nilai pembagi tidak bernilai `0`.

```c
#include <stdio.h>

int main() {
    int a = 10;
    int b = 0;

    if (b != 0) {
        printf("%d\n", a / b);
    }

    return 0;
}
```

Penanganannya tetap harus mengikuti ketentuan yang diberikan oleh soal.

---

## 3. Array Out of Bounds

Array out of bounds terjadi ketika program mengakses index array yang tidak tersedia.

Contoh:

```c
#include <stdio.h>

int main() {
    int arr[5];

    arr[100] = 10;

    printf("%d\n", arr[100]);

    return 0;
}
```

Array berikut:

```c
int arr[5];
```

hanya mempunyai index:

```text
arr[0]
arr[1]
arr[2]
arr[3]
arr[4]
```

Tetapi program mencoba mengakses:

```c
arr[100]
```

Hal ini dapat menyebabkan segmentation fault atau `RUN-ERROR`.

### Kesalahan yang Sering Terjadi

```c
int arr[100];

for (int i = 0; i <= 100; i++) {
    scanf("%d", &arr[i]);
}
```

Ketika:

```text
i = 100
```

program mencoba mengakses:

```c
arr[100]
```

Padahal index terakhir adalah:

```c
arr[99]
```

### Perbaikan

```c
for (int i = 0; i < 100; i++) {
    scanf("%d", &arr[i]);
}
```

Kesalahan seperti ini sering disebut **off-by-one error**.

---

## 4. Stack Overflow

Stack overflow dapat terjadi apabila recursion berjalan terlalu dalam atau tidak pernah berhenti.

Contoh:

```c
#include <stdio.h>

void hitung(int n) {
    printf("%d\n", n);

    hitung(n + 1);
}

int main() {
    hitung(1);

    return 0;
}
```

Function akan terus dipanggil:

```text
hitung(1)
hitung(2)
hitung(3)
hitung(4)
...
```

Setiap function call membutuhkan stack memory.

Jika terus dilakukan:

```text
Stack penuh
    ↓
Stack Overflow
    ↓
Program Crash
    ↓
RUN-ERROR
```

### Cara Menangani

Recursion harus mempunyai **base case**.

```c
#include <stdio.h>

void hitung(int n) {
    if (n > 100) {
        return;
    }

    printf("%d\n", n);

    hitung(n + 1);
}

int main() {
    hitung(1);

    return 0;
}
```

---

## 5. Time Limit Exceeded (TLE)

Time Limit Exceeded terjadi ketika program membutuhkan waktu lebih lama daripada batas waktu yang diberikan oleh soal.

Penyebab utama:

- Infinite loop.
- Algoritma terlalu lambat.
- Perulangan terlalu banyak.
- Recursion tidak efisien.

### Infinite Loop

Contoh:

```c
#include <stdio.h>

int main() {
    while (1) {
    }

    return 0;
}
```

Kondisi:

```c
while (1)
```

akan selalu bernilai benar sehingga program tidak pernah berhenti.

DOMjudge akan menghentikan program setelah melewati batas waktu yang diberikan.

Hasilnya:

```text
TIMELIMIT
```

### Kesalahan pada Kondisi Loop

Contoh:

```c
#include <stdio.h>

int main() {
    int i = 0;

    while (i < 10) {
        printf("%d\n", i);
    }

    return 0;
}
```

Variabel `i` tidak pernah bertambah sehingga kondisi:

```c
i < 10
```

akan selalu benar.

### Perbaikan

```c
#include <stdio.h>

int main() {
    int i = 0;

    while (i < 10) {
        printf("%d\n", i);
        i++;
    }

    return 0;
}
```

---

## 6. TLE karena Algoritma Tidak Efisien

Program juga bisa terkena TLE meskipun tidak mempunyai infinite loop.

Misalnya diberikan:

```text
N <= 100000
```

Kemudian program menggunakan nested loop:

```c
for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        if (arr[i] == arr[j]) {
            printf("YES\n");
            return 0;
        }
    }
}
```

Kompleksitas algoritmanya adalah:

```text
O(N²)
```

Jika:

```text
N = 100000
```

jumlah operasi dapat mencapai orde miliaran.

Program mungkin mempunyai logika yang benar, tetapi membutuhkan waktu terlalu lama.

```text
Algoritma Benar
      ↓
Terlalu Lambat
      ↓
TIMELIMIT
```

### Cara Menangani

Cari algoritma yang lebih efisien.

Misalnya:

```text
O(N log N)
```

atau:

```text
O(N)
```

tergantung permasalahan.

Hal yang perlu diperhatikan ketika mendapatkan TLE:

- Apakah terdapat infinite loop?
- Berapa batas `N`?
- Berapa kompleksitas algoritma?
- Apakah terdapat nested loop?
- Apakah terdapat perhitungan yang dilakukan berulang kali?

---

## 7. Wrong Answer (WA)

Wrong Answer terjadi ketika program berhasil compile, selesai tepat waktu, menghasilkan output, tetapi jawaban yang diberikan salah.
```

Contoh soal:

> Diberikan dua bilangan `a` dan `b`. Cetak hasil `a + b`.

Input:

```text
3 5
```

Output yang seharusnya:

```text
8
```

Tetapi program:

```c
#include <stdio.h>

int main() {
    int a, b;

    scanf("%d %d", &a, &b);

    printf("%d\n", a - b);

    return 0;
}
```

Program menghasilkan:

```text
-2
```

Karena output tidak sesuai dengan jawaban yang diharapkan, hasilnya:

```text
WRONG-ANSWER
```

### Wrong Answer karena Format Output

Format output harus mengikuti soal dengan tepat.

Misalnya soal meminta:

```text
8
```

Tetapi program mencetak:

```c
printf("Jawabannya adalah: %d\n", hasil);
```

Output:

```text
Jawabannya adalah: 8
```

Walaupun angka jawabannya benar, format output berbeda.

Hasilnya dapat menjadi:

```text
WRONG-ANSWER
```

Dalam competitive programming, hindari output tambahan seperti:

```c
printf("Masukkan angka: ");
```

atau:

```c
printf("Hasilnya adalah: ");
```

kecuali memang diminta oleh soal.

Gunakan:

```c
scanf("%d", &n);
printf("%d\n", hasil);
```

### Wrong Answer karena Edge Case

Program bisa berhasil pada sample testcase tetapi gagal pada hidden testcase.

Contoh pengecekan bilangan ganjil:

```c
if (n % 2 == 1) {
    printf("GANJIL\n");
}
```

Cara yang lebih aman:

```c
if (n % 2 != 0) {
    printf("GANJIL\n");
}
```

Ketika membuat solusi, jangan hanya melakukan pengujian terhadap sample testcase.

Perhatikan juga:

- Nilai terkecil.
- Nilai terbesar.
- Nilai `0`.
- Bilangan negatif.
- Data duplicate.
- Array dengan satu elemen.
- Kondisi batas lainnya.

---

## 8. Integer Overflow

Integer overflow terjadi ketika nilai yang disimpan lebih besar daripada kemampuan tipe data.

Contoh:

```c
#include <stdio.h>

int main() {
    int a = 1000000000;
    int b = 1000000000;

    int hasil = a * b;

    printf("%d\n", hasil);

    return 0;
}
```

Secara matematika:

```text
1.000.000.000 × 1.000.000.000
= 1.000.000.000.000.000.000
```

Nilai tersebut tidak dapat disimpan menggunakan `int` 32-bit.

Akibatnya program dapat menghasilkan angka yang salah dan mendapatkan:

```text
WRONG-ANSWER
```

### Perbaikan

Gunakan tipe data yang lebih besar.

```c
#include <stdio.h>

int main() {
    long long a = 1000000000LL;
    long long b = 1000000000LL;

    long long hasil = a * b;

    printf("%lld\n", hasil);

    return 0;
}
```

Perhatikan constraint soal untuk menentukan tipe data yang sesuai.

---

## 9. Memory Limit Exceeded (MLE)

Memory Limit Exceeded terjadi ketika program menggunakan memory lebih besar daripada batas yang diperbolehkan.

Contoh:

```c
#include <stdio.h>

int main() {
    int arr[1000000000];

    arr[0] = 10;

    printf("%d\n", arr[0]);

    return 0;
}
```

Jika satu `int` membutuhkan sekitar:

```text
4 byte
```

maka:

```text
1.000.000.000 × 4 byte
≈ 4 GB
```

Jika soal hanya mempunyai memory limit:

```text
256 MB
```

program tidak dapat menggunakan array sebesar tersebut.

### Cara Menangani

Perhatikan:

- Ukuran array.
- Jumlah data yang disimpan.
- Dynamic allocation.
- Data structure yang digunakan.
- Apakah semua data memang perlu disimpan.

---

## 10. Stack Memory dan Heap Memory

Array lokal berukuran sangat besar dapat menyebabkan stack overflow.

Contoh:

```c
int main() {
    int arr[100000000];

    return 0;
}
```

Array tersebut dibuat di stack.

Untuk data besar dapat menggunakan dynamic allocation:

```c
#include <stdlib.h>

int main() {
    int n = 100000;

    int *arr = malloc(n * sizeof(int));

    if (arr == NULL) {
        return 1;
    }

    free(arr);

    return 0;
}
```

Tetapi penggunaan `malloc()` tetap dibatasi oleh memory limit.

Jangan lupa:

```c
free(arr);
```

setelah memory tidak digunakan lagi.

---

## 11. Kesalahan Membaca Input

Program harus membaca input sesuai format yang diberikan oleh soal.

Misalnya input:

```text
5
1 2 3 4 5
```

Artinya:

```text
N
A1 A2 A3 ... AN
```

Cara membacanya:

```c
#include <stdio.h>

int main() {
    int n;
    scanf("%d", &n);

    int arr[n];

    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    return 0;
}
```

Jangan membaca jumlah data secara sembarangan.

Contoh yang salah:

```c
for (int i = 0; i < 10; i++) {
    scanf("%d", &arr[i]);
}
```

Padahal jumlah data sebenarnya ditentukan oleh:

```text
N
```

Selalu baca **Input Format** pada soal.

---

## 12. Ringkasan Alur Verdict

Secara sederhana, proses submission dapat dipahami seperti berikut:

```text
                    SUBMISSION
                        │
                        ▼
                 Bisa di-compile?
                   /         \
                 Tidak        Ya
                   │          │
                   ▼          ▼
                  CE      Bisa berjalan?
                            /       \
                          Tidak      Ya
                            │        │
                            ▼        ▼
                           RTE    Selesai tepat
                                    waktu?
                                  /       \
                                Tidak      Ya
                                  │        │
                                  ▼        ▼
                                 TLE    Output benar?
                                        /       \
                                      Tidak      Ya
                                        │        │
                                        ▼        ▼
                                        WA     CORRECT
```

Verdict lain seperti `MEMORY-LIMIT` dapat muncul tergantung kondisi program.

---

## 13. Cara Debugging Berdasarkan Verdict

Gunakan verdict sebagai petunjuk awal ketika melakukan debugging.

| Verdict | Hal yang Dicek |
|---|---|
| `COMPILER-ERROR` | Syntax, typo, deklarasi, header |
| `RUN-ERROR` | Array, pembagian nol, recursion |
| `TIMELIMIT` | Infinite loop, complexity algoritma |
| `WRONG-ANSWER` | Logika, edge case, tipe data, output |
| `MEMORY-LIMIT` | Ukuran array dan data structure |

Cara mudah mengingat:

```text
CE
"Program bisa di-compile?"

RTE
"Program crash ketika dijalankan?"

TLE
"Program selesai cukup cepat?"

WA
"Jawabannya benar?"

MLE
"Program menggunakan terlalu banyak memory?"
```

---

## 14. Hal Penting yang Perlu Diingat

Satu jenis bug tidak selalu menghasilkan verdict yang sama.

Contohnya, array out of bounds:

```c
int arr[5];

arr[100] = 10;
```

merupakan **undefined behavior** dalam bahasa C.

Program dapat:

```text
Crash
↓
RUN-ERROR
```

tetapi dalam kondisi lain program mungkin tetap berjalan namun menghasilkan data yang salah:

```text
Program Berjalan
↓
Output Salah
↓
WRONG-ANSWER
```

Karena itu, verdict DOMjudge digunakan sebagai **petunjuk awal untuk mencari masalah**, bukan sebagai diagnosis pasti terhadap bug pada source code.

---

[https://usaco.guide/general/debugging-checklist](https://usaco.guide/general/debugging-checklist)

[< Kembali ke Daftar Isi](#daftar-isi)
