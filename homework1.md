# Homework 1 - Resume Switch - Case, Nilai Truthy and Falsey Serta Flowchart Perulangan

## Switch-Case

**What is Switch-case**?

Switch-case merupakan suatu kondisi percabangan di mana jika suatu kondisi benar maka blok bernilai benar akan dijalankan.

**How it works (Switch-case)**

Berbeda dengan if-else, switch-case tidak menggunakan simbol operator seperti <,>,=,==, dll. Switch sendiri bekerja dengan memilih kondisi yang diisi oleh varibale. Sementara case digunakan sebagai kondisi-kondisi. Jika suatu kondisi benar maka blok benar / true akan ditampilkan.


**Switch-case vs If-Else**

Sekilas Switch-case dan if-else memiliki sebuah persamaan fungsi yaitu sebagai fungsi kondisi percabangan. Namun kedua hal di atas memiliki perbedaan sebagai berikut:

1. If-Else lebih kompleks, karena bisa digunakan untuk mengecek kondisi dari banyak variabel sementara Switch Case hanya bisa untuk mengecek kondisi dari sebuah variabel.

2. If-Else tidak menggunakan break sementara switch-case menggunakan break.

3. If-Else mengevaluasi ekspresi boolean sementara switch-case menggunakan nilai konstan diskrit untuk mengevaluasi ekspresi.

**When We use Switch-case?**

1. Hanya membandingkan satu variabel dengan banyak nilai tetap (contoh: nama hari, jenis menu, status pesanan).
2. Nilai yang dibandingkan bertipe int, char, atau string.

## Nilai Truthy & Falsey

**What is Truthy & Falsey**

Truthy dan falsey merupakan sebuah sebutan bagi nilai non-boolean yang dievaluasi menjadi boolean karena sifat automatic type conversion, atau coersion, dari JavaScript. Nilai truthy merupakan nilai non-boolean yang dievaluasi menjadi nilai true di JavaScript. Sementara nilai falsey merupakan nilai non-boolean yang dievaluasi menjadi nilai false di JavaScript. Jadi Anda bisa anggap bahwa semua nilai pada JavaScript dapat diinterpretasikan kedalam nilai boolean. Nilai truthy atau falsey dari nilai tersebut ditentukan dari beberapa sifat dan spesifikasi.

**What is the function of Truthy & Falsey?**

Melakukan evaluasi kondisi true/false dengan lebih ringkas tanpa perlu menggunakan operator perbandingan.

**When Truthy & Falsey Works?**

Biasanya truthy dan falsy digunakan pada if-else statement. Nilai atau variabel hanya perlu dimasukan ke bagian condition.

**When value is Falsey?**

1. False
2. 0 (nol)
3. "" (string kosong)
4. null
5. undefined
6. NaN

**When value is Truthy?**

1. Tipe data number
2. Semua angka non-zero
3. Infinity-Infinity
4. Hasil keluaran tidak NaN
5. Representasi apapun diluar Falsey

## Flowchart Perulangan for

Pada flowchart ini akan menggunakan contoh pengulangan bilangan dari angka 0 sampai dengan 15.

```mermaid
flowchart TD
idStart((Start))
idInput[/"Input: i"/]
idProsesI["i = 0"]
idKondisiI{"while i < 15"}
idKondisiITrue["i++"]
idHasil[/"Output: i"/]
idStop(((Stop)))

idStart --> idInput --> idProsesI --> idKondisiI
idKondisiI -- True --> idHasil
idHasil --> idKondisiITrue
idKondisiITrue --> idKondisiI
idKondisiITrue --> idStop
idKondisiI -- False --> idStop
```

## Flowchart Pengulangan While

Pada flowchart ini akan menggunakan contoh pengulangan bilangan dari angka 0 sampai dengan 15.

```mermaid
flowchart TD
idStart((Start))
idInput[/"Input: angka"/]
idKondisi{angka < 15}
idKondisiTrue[/"Output: Cetak i"/]
idStop(((Stop)))

idStart --> idInput --> idKondisi -- True --> idKondisiTrue --> idKondisi
idKondisiTrue --> idStop
idKondisi -- False --> idStop
```

## Flowchart Pengulangan Do-While

Pada flowchart ini akan menggunakan contoh pengulangan bilangan dari angka 0 sampai dengan 15.

```mermaid
flowchart TD
idStart((Start))
idInput[/"Input: i"/]
idProcess["i = 0"]
idKondisi{while i < 15}
idOutput[print i]
idKeluar[/Output: Cetak i/]
idStop(((Stop)))

idStart --> idInput --> idProcess --> idKondisi
idKondisi -- True --> idOutput
idOutput --> idKondisi
idKondisi -- False --> idKeluar
idKeluar --> idStop
```



