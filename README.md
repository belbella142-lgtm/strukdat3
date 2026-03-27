📘 README – Implementasi Big Integer dengan Linked List (Python)
📌 Deskripsi
Program ini merupakan implementasi struktur data **Linked List** dalam bahasa Python untuk menangani bilangan besar (**Big Integer**) yang tidak dapat ditangani secara langsung oleh tipe data bawaan.

Setiap digit angka disimpan dalam node terpisah menggunakan **Linked List**, sehingga memungkinkan operasi matematika seperti penjumlahan dilakukan digit per digit.

⚙️ Konsep yang Digunakan
Program ini menggunakan beberapa konsep utama:
* Linked List
* Node (simpul)
* Object-Oriented Programming (OOP)
* Operator Overloading (`+` dan `+=`)

🧱 Struktur Program
### 1. Class `Node`

Digunakan untuk menyimpan satu digit angka.

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
```
2. Class `BigInteger`
Digunakan untuk merepresentasikan bilangan besar menggunakan Linked List.

🔹 Atribut:
* `head` → awal linked list
* `tail` → akhir linked list

🔹 Method:
* `_append_digit(digit)` → menambahkan digit ke linked list
* `toString()` → mengubah linked list menjadi string angka
* `__add__(other)` → operasi penjumlahan dua BigInteger
* `__iadd__(other)` → operasi `+=`

🔄 Cara Kerja Program
1. Input angka dalam bentuk string
2. Angka dibalik (reverse) agar mudah dijumlahkan dari digit terkecil
3. Setiap digit disimpan dalam node
4. Penjumlahan dilakukan seperti cara manual:

   * Tambahkan digit
   * Simpan carry (sisa)
5. Hasil disimpan dalam Linked List baru

▶️ Contoh Penggunaan
```python
num1 = BigInteger("45839")
num2 = BigInteger("12345")

print(num1.toString())  # 45839
print(num2.toString())  # 12345

hasil = num1 + num2
print(hasil.toString()) # 58184

num1 += num2
print(num1.toString())  # 58184
```

✅ Output Program

```
Angka 1: 45839
Angka 2: 12345
Hasil Penjumlahan: 58184
Setelah num1 += num2: 58184
```

 🎯 Kelebihan Program
* Bisa menangani angka dengan digit sangat besar
* Menggunakan konsep struktur data (Linked List)
* Mendukung operator `+` dan `+=`

 ⚠️ Kekurangan
* Hanya mendukung operasi penjumlahan
* Belum mendukung bilangan negatif
* Performa lebih lambat dibanding tipe data bawaan untuk angka kecil

 🚀 Pengembangan Selanjutnya
* Menambahkan operasi pengurangan, perkalian, dan pembagian
* Mendukung bilangan negatif
* Optimasi performa
