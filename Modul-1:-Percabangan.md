# Daftar Isi

- [Control Flow](#control-flow)

- [Percabangan](#percabangan)

     - [If]

     - [If-Else])

     - [If-Else if]

     - [Switch-Case]

     - [Operator Kondisional ( ? : )]

- [Soal Latihan]

# Control Flow

Control Flow adalah cara kita mengatur jalan penyataan, instruksi, dan pemanggilan fungsi suatu program. Tanpa control flow, program kita hanya bergerak dari atas ke bawah saja (sequential). Control flow bahasa C ada 2, yaitu percabangan (selection) dan perulangan (repetition). Di Modul ini, kita akan memfokuskan pembahasan di percabangan terlebih dahulu.

# Percabangan

Percabangan memungkinkan kita untuk menentukan kode manakah yang akan kita eksekusi berdasarkan suatu kondisi. Percabangan di bahasa C ada 4, yaitu ```if```, ```if-else```, ```if-else if```, dan ```switch```.

# Percabangan If

Sintaks yang digunakan dalam percabangan menggunakan ```if``` adalah sebagai berikut.

```
if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut benar

}
```

Cara kerja percabangan if yaitu memeriksa dan mengevaluasi suatu kondisi untuk menentukan apakah instruksi selanjutnya dalam bracket akan dijalankan atau tidak oleh program.

  - Jika kondisi tersebut bernilai TRUE (1), kode yang di dalam bracket akan dieksekusi.
  - Sebaliknya jika kondisi tersebut bernilai FALSE (0), kode yang di dalam bracket tidak akan dieksekusi.

Contoh

Sebagai contoh, di dashboard mobil terdapat indikator bahan bakar yang akan menyala jika bahan bakar yang tersisa kurang dari level tertentu (misal kurang dari 10 liter) dengan kondisi “Apakah bahan bakar kurang dari 10 liter?”.

Pada kasus ini terdapat kondisi

   - Jika bahan bakar kurang dari 10 liter maka nyalakan lampu indikator.
``` #include <stdio.h>
int main()
{
    int gasoline = 0;
    gasoline = 3;
    if (gasoline < 10) //jika bahan bakar kurang dari 10 liter
    {
        // Apa yang perlu dilakukan ketika kondisi terpenuhi?
        printf("Lampu Indikator menyala!\n");
    }
}
```
Output

```
Lampu Indikator menyala!
```