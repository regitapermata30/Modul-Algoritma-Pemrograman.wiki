# Struktur Percabangan

## 3.1 Konsep Algoritma Percabangan
Percabangan (conditional statements) adalah bagian penting dari pemrograman yang memungkinkan Anda untuk menjalankan kode tertentu berdasarkan kondisi atau ekspresi yang bernilai benar (True) atau salah (False). Di Python, terdapat beberapa pernyataan percabangan yang digunakan:

1. **Percabangan if**:
   Pernyataan if digunakan untuk menjalankan blok kode jika kondisi yang diberikan bernilai True.
   ```python
   if kondisi:
       # kode yang dijalankan jika kondisi benar
   ```

2. **Percabangan if-else**:
   Pernyataan if-else digunakan untuk menjalankan blok kode jika kondisi benar, dan blok kode lain jika kondisi salah.
   ```python
   if kondisi:
       # kode yang dijalankan jika kondisi benar
   else:
       # kode yang dijalankan jika kondisi salah
   ```

3. **Percabangan if-elif-else**:
   Pernyataan if-elif-else digunakan ketika Anda memiliki beberapa kondisi yang harus diperiksa secara berurutan. Blok kode pertama yang sesuai dengan kondisi yang benar akan dijalankan.
   ```python
   if kondisi1:
       # kode yang dijalankan jika kondisi1 benar
   elif kondisi2:
       # kode yang dijalankan jika kondisi2 benar
   else:
       # kode yang dijalankan jika semua kondisi salah
   ```

4. **Percabangan bersarang (Nested if)**:
   Anda dapat menempatkan pernyataan if di dalam pernyataan if lainnya untuk mengatasi kasus yang lebih kompleks.
   ```python
   if kondisi1:
       if kondisi2:
           # kode yang dijalankan jika kondisi1 dan kondisi2 benar
   ```

Contoh penggunaan percabangan dalam Python:

```python
usia = 20

if usia >= 18:
    print("Anda adalah seorang dewasa.")
else:
    print("Anda masih seorang anak-anak.")

# Output: Anda adalah seorang dewasa.
```

```python
nilai = 75

if nilai >= 90:
    print("Anda mendapatkan nilai A.")
elif nilai >= 80:
    print("Anda mendapatkan nilai B.")
elif nilai >= 70:
    print("Anda mendapatkan nilai C.")
else:
    print("Anda mendapatkan nilai D.")

# Output: Anda mendapatkan nilai C.
```

Percabangan adalah alat penting dalam pemrograman untuk membuat keputusan dan mengontrol alur eksekusi program Anda berdasarkan kondisi-kondisi tertentu.


Operator-Operator Perbandingan:

<img width="397" alt="image" src="https://github.com/regitapermata30/Modul-Algoritma-Pemrograman/assets/46920825/71a95dc2-f970-4e46-854d-f0acb0e74c2c">



