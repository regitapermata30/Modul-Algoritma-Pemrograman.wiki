## Tujuan

Setelah menyelesaikan bab ini, peserta didik diharapkan dapat:

1. Memahami konsep variabel lokal dalam pemrograman Python.
2. Menguasai penggunaan pernyataan global untuk mengakses variabel di luar lingkup fungsi.
3. Memahami konsep parameter wajib dan parameter opsional dalam fungsi.
4. Menggunakan parameter tak berurut untuk memberikan nilai dengan urutan yang berbeda pada fungsi.
5. Menguasai konsep dan implementasi fungsi rekursif dalam pemrograman Python.
6. Menunjukkan pemahaman dalam membuat dan menggunakan fungsi dan metode melalui contoh program.
7. Memahami dasar-dasar OOP dan menerapkan tipe data terstruktur.
8. Mengerti perbedaan dan penggunaan list dan array.
9. Memahami tuple, dictionary, dan cara implementasinya.
10. Melakukan operasi aritmatika pada list/array.
11. Mengaplikasikan perulangan pada list/array.
12. Memahami konsep dan implementasi array multidimensi.
13. Mengerti konsep dan penanganan exception.
14. Paham hirarki exception dan menangani multiple exception.
15. Menguasai penggunaan try-except untuk mengatasi error pada program.

## Materi

### Perintah Fungsi

Perintah fungsi adalah salah satu perintah dasar dalam bahasa pemrograman Python. Fungsi digunakan untuk mengelompokkan blok kode yang dapat digunakan kembali. Dengan menggunakan fungsi, kita dapat menulis kode yang lebih ringkas dan efisien.

### Definisi fungsi

Fungsi didefinisikan dengan menggunakan kata kunci `def`. Berikut adalah sintaks untuk mendefinisikan fungsi:

```python
def nama_fungsi(parameter):
    blok kode
```
* `nama_fungsi` adalah nama fungsi.
* `parameter` adalah daftar parameter yang diterima oleh fungsi.
* `blok kode` adalah blok kode yang akan dijalankan saat fungsi dipanggil.

### Contoh fungsi

Berikut adalah contoh fungsi sederhana yang mendefinisikan fungsi `hello()`:

```python
def hello():
    print("Hello, world!")
```

Untuk memanggil fungsi hello(), kita dapat menggunakan sintaks berikut:

```python
hello()
```

Output:

`Hello, world!`

### Tipe Void
Fungsi dapat memiliki tipe data yang berbeda, termasuk tipe data void. Fungsi dengan tipe void tidak mengembalikan nilai apa pun.

### Contoh fungsi dengan tipe void

Berikut adalah contoh fungsi dengan tipe void yang mendefinisikan fungsi print_hello():

```python
def print_hello():
    print("Hello, world!")

print_hello()
```

Output:

`Hello, world!`

### Fungsi Rekursif
Fungsi rekursif adalah fungsi yang memanggil dirinya sendiri. Fungsi rekursif dapat digunakan untuk menyelesaikan masalah yang dapat dipecah menjadi masalah yang lebih kecil.

### Contoh Fungsi Rekursif
Berikut adalah contoh fungsi rekursif yang mendefinisikan fungsi `factorial()`:

```python
def factorial(n):
    if n == 0:
        return 1
    else:
        return n * factorial(n - 1)

print(factorial(5))
```

Output:

`120`

### Latihan Soal
Latihan soal diberikan untuk menguji pemahaman peserta tentang materi perintah percabangan. Berikut adalah beberapa contoh soal yang mudah:
1. Definisikan fungsi `sum()` yang menerima dua bilangan dan mengembalikan jumlah kedua bilangan tersebut.
2. Definisikan fungsi `average()` yang menerima tiga bilangan dan mengembalikan rata-rata ketiga bilangan tersebut.
3. Definisikan fungsi `fibo()` yang menerima bilangan positif N dan mengembalikan deret Fibonacci ke-N.