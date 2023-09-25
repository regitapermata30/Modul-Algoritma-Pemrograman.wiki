## Tujuan

Setelah menyelesaikan bab ini, peserta didik diharapkan dapat:

1. Memahami syntax Python.
2. Menerapkan variable dalam Python.
3. Mengenal berbagai tipe data Python.
4. Menambahkan komentar dalam Python.
5. Menggunakan operator-operator Python.
6. Melakukan input output dalam Python.
7. Menyelesaikan latihan soal.

## Materi

### Syntax

Syntax adalah aturan penulisan kode Python. Syntax yang benar akan memastikan bahwa kode dapat dijalankan dengan benar.

Contoh Kode Python:

```python
print("Hello, World!")
```
Kode di atas mencetak teks "Hello, world!" ke layar. Syntax yang benar adalah sebagai berikut:
* Kata kunci print() digunakan untuk mencetak data ke layar.
* Data yang akan dicetak diletakkan di dalam tanda kurung setelah kata kunci print().
* Jika data yang akan dicetak adalah teks, maka harus dikelilingi dengan tanda kutip.

### Variable
Variable adalah tempat penyimpanan data dalam Python. Variable dapat digunakan untuk menyimpan berbagai jenis data, seperti integer, float, string, dan boolean.

Contoh Kode Python:

```python
nama = "Sayyid"
usia = 18

print("Nama saya adalah", nama, "dan usia saya adalah", usia)
```
Kode di atas mendeklarasikan dua variable, yaitu nama dan usia. Variable nama menyimpan data string "Bard", dan variable usia menyimpan data integer 18.

### Data Type
Data type adalah tipe data yang menentukan jenis data yang dapat disimpan dalam variable. Python memiliki berbagai jenis data, seperti integer, float, string, dan boolean.

Contoh Ilustrasi:

![Tipe Data Bahasa Python](https://pynative.com/wp-content/uploads/2021/02/python-data-types.jpg)

Contoh Kode Python:

```python
nama = "Sayyid"
usia = 18
tinggi = 1.70
benar = True

print(type(nama))
print(type(usia))
print(type(tinggi))
print(type(benar))
```
Kode di atas mencetak tipe data dari setiap variable.
* Variable nama adalah tipe data string.
* Variable usia adalah tipe data integer.
* Variable tinggi adalah tipe data float.
* Variable benar adalah tipe data boolean.

### Comments
Comments adalah komentar yang digunakan untuk menjelaskan kode Python. Comments tidak akan diinterpretasikan oleh Python dan hanya akan ditampilkan sebagai teks.

Contoh Kode Python:

```python
# Ini adalah komentar
nama = "Rendika"

# Ini adalah komentar lain
usia = 18

# Ini adalah komentar yang panjang
tinggi = 1.70
```
Komentar dalam Python diawali dengan tanda pagar (#). Komentar tidak akan diinterpretasikan oleh Python dan hanya akan ditampilkan sebagai teks.

### Operators
Operators adalah simbol yang digunakan untuk melakukan operasi pada data. Python memiliki berbagai jenis operators, seperti arithmetic operators, comparison operators, logical operators, dan assignment operators.

Contoh Kode Python:

```python
a = 10
b = 20

# Operator aritmatika
c = a + b
d = a - b
e = a * b
f = a / b

# Operator perbandingan
g = a == b
h = a != b
i = a >= b
j = a <= b

# Operator logika
k = a and b
l = a or b
m = not a

# Operator penugasan
n = a
o = a + 1
```
* Operator aritmatika digunakan untuk melakukan operasi matematika pada data.
* Operator perbandingan digunakan untuk membandingkan dua nilai.
* Operator logika digunakan untuk menggabungkan dua atau lebih pernyataan logika.
* Operator penugasan digunakan untuk menyimpan nilai ke dalam variable.

### Input Output
Input output adalah proses memasukkan data ke dalam program dan mengeluarkan data dari program. Python memiliki berbagai cara untuk melakukan input output, seperti menggunakan fungsi input() dan print().

Contoh Kode Python:
```python
# Input
nama = input("Masukkan nama Anda: ")

# Output
print("Nama Anda adalah", nama)
```
* Fungsi input() digunakan untuk meminta input dari pengguna.
* Fungsi print() digunakan untuk mencetak data ke layar.

### Latihan Soal
Latihan soal adalah cara yang baik untuk mempraktikkan apa yang telah Anda pelajari. Berikut adalah beberapa contoh soal yang mudah:

* Buatlah sebuah program Python untuk menghitung luas segitiga dengan rumus luas = 0.5 * alas * tinggi.
* Tulis program Python yang meminta pengguna untuk memasukkan dua angka dan menampilkan hasil penjumlahan keduanya.
* Buatlah program Python yang mengubah suhu dalam derajat Celsius menjadi derajat Fahrenheit.
* Tulis program Python untuk menghitung rata-rata dari tiga angka yang dimasukkan oleh pengguna.
* Buat program Python sederhana yang menghitung luas dan keliling persegi.