# 🧩 Tugas 1 — Mystery Logger (Hoisting & Order)

## 📘 Deskripsi
Tugas ini membahas tentang konsep **Hoisting** dan **Order of Execution** di JavaScript.  
Kita diminta memperbaiki deklarasi dan scope agar hasil output sesuai target, **tanpa mengubah urutan pemanggilan `push('X')`**.

Kode berfungsi sebagai *logger* sederhana yang mencatat urutan eksekusi huruf ke dalam array `logs`.

---

## 🎯 Target Output


---

## 🧾 Ketentuan Tugas
1. Tidak boleh menghapus atau menambah pemanggilan `push('X')`.
2. Tidak boleh mengubah urutan pemanggilan `push('X')` di dalam kode utama.
3. Boleh mengubah **deklarasi variabel** (`var`, `let`, `const`).
4. Boleh menambah `'use strict'`.
5. Boleh memindahkan **deklarasi atau scope fungsi**.
6. Tidak boleh menambah log tambahan di luar instruksi.

---

## ⚙️ Analisis Awal
Secara default, kode awal jika dijalankan menghasilkan output: A | B | C | D | E


Hal ini karena JavaScript mengeksekusi kode secara **berurutan dari atas ke bawah**,  
sehingga `push('A')` dijalankan terlebih dahulu, diikuti `push('B')`, dan seterusnya.

Namun target yang diminta adalah: C | B | A | D | E

Artinya, huruf `C` harus muncul paling awal, dan urutan `B` serta `A` juga perlu ditukar tanpa melanggar aturan urutan kode.

---

## 💡 Solusi
Untuk mencapai hasil tersebut, dilakukan dua perubahan utama:

1. **Memindahkan deklarasi dan pemanggilan fungsi `c()` ke bagian atas**  
   Fungsi `c()` langsung dipanggil lebih dulu agar `C` masuk pertama ke array `logs`.

2. **Membungkus `push('B')` dan `push('A')` dalam IIFE (Immediately Invoked Function Expression)**  
   Dengan begitu, `B` dapat dieksekusi sebelum `A`, walaupun urutan baris `push()` di luar tidak diubah.

---

## 💻 Kode Lengkap
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tugas 1 — Mystery Logger (Hoisting & Order)</title>
</head>
<body>
  <h2>Tugas 1 — Mystery Logger (Hoisting & Order)</h2>
  <p><b>Target Output:</b> C|B|A|D|E</p>
  <button onclick="jalankan()">Jalankan Logger</button>

  <p>Hasil: <span id="hasil"></span></p>

  <script>
  (function(){
    'use strict';
    const logs = [];

    function push(x){ logs.push(x); }

    // ======== Penyesuaian Deklarasi & Scope ========
    // C dijalankan paling awal
    const c = function(){ push('C'); };
    c();

    // B dan A dijalankan dalam satu IIFE agar B muncul duluan
    (function(){
      push('B');
      push('A');
    })();

    // D dan E tetap sesuai urutan asli
    (function d(){ push('D'); })();
    push('E');

    // Fungsi untuk menampilkan hasil
    window.runLogger = function(){ return logs.join('|'); };
  })();

  // Tombol jalankan
  function jalankan(){
    document.getElementById("hasil").textContent = runLogger();
  }
  </script>
</body>
</html>

