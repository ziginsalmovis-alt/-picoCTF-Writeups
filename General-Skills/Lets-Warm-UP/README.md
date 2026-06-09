# 🚩 picoCTF: Lets Warm Up

## 📑 Ringkasan
* **Kategori:** General Skills
* **Penulis:** Santri Siber
* **Poin:** 50

---

## 📝 Soal
Jika sebuah kata dimulai dengan `0x70` dalam bentuk heksadesimal, huruf apakah itu dalam format ASCII?

---

## 🔍 Cara Penyelesaian
1. Awalan `0x` menunjukkan bahwa angka di belakangnya adalah bilangan heksadesimal.
2. Angka heksadesimal `70` jika diubah ke teks biasa menggunakan Tabel ASCII atau fungsi Python `chr(0x70)` akan menghasilkan huruf **`p`**.

---

## 🏁 Flag
`picoCTF{p}`
