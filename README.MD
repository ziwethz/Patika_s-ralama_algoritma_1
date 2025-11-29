## 1. Insertion Sort Analizi 

**Dizi:** `[22, 27, 16, 2, 18, 6]`

### Aşamalar 

* Başlangıç: [22, 27, 16, 2, 18, 6]
* Adım 2: [16, 22, 27, 2, 18, 6]
* Adım 3: [2, 16, 22, 27, 18, 6]
* **Sonuç:** [2, 6, 16, 18, 22, 27]

### Hız ve Karmaşıklık

* **Big-O Gösterimi (Ortalama Hız):** O(n²)
* **Time Complexity Analizi :** Dizi sıralı olduktan sonra 18 sayısı tam ortadadır. Bu durum **Average Case** kapsamına girer.

---

## 2. Selection Sort Analizi

**Dizi:** `[7, 3, 5, 8, 2, 9, 4, 15, 6]`

### İlk 4 Adım 

* **1. Adım:** En küçük sayı 2'dir. 7 ile yer değiştirir.
    * `[**2**, 3, 5, 8, **7**, 9, 4, 15, 6]`
* **2. Adım:** En küçük sayı 3'tür. Yerinde kalır.
    * `[2, **3**, 5, 8, 7, 9, 4, 15, 6]`
* **3. Adım:** En küçük sayı 4'tür. 5 ile yer değiştirir.
    * `[2, 3, **4**, 8, 7, 9, **5**, 15, 6]`
* **4. Adım:** En küçük sayı 5'tir. 8 ile yer değiştirir.
    * `[2, 3, 4, **5**, 7, 9, **8**, 15, 6]`