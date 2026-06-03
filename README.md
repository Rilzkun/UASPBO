# MULAWARMAN FITNESS MANAGEMENT SYSTEM

## Deskripsi Program

Program ini merupakan aplikasi sederhana berbasis Java untuk mengelola data member pada Mulawarman Fitness. Program menerapkan konsep Object Oriented Programming (OOP) yang meliputi Encapsulation, Inheritance, dan Polymorphism. Selain itu, program juga menggunakan perulangan (looping) serta dua metode percabangan, yaitu if-else dan switch-case, untuk mengatur alur dan proses pengelolaan data member.

Pengguna dapat menambahkan, melihat, mengubah, dan menghapus data member fitness melalui menu berbasis terminal.

---

## Fitur Program

### Tambah Member
Menambahkan data member baru dengan dua jenis member:
- Member Reguler
- Member VIP

### Lihat Member dan Layanan
Menampilkan seluruh data member beserta:
- Diskon member
- Poin member

### Update Member
Mengubah data member yang sudah tersimpan.

### Hapus Member
Menghapus data member berdasarkan nomor urut.

### Keluar
Menutup program.

---

## Struktur Class

### Member (Abstract Class)

Atribut:
```java
protected String nama;
protected String id;
```

Method:
```java
public abstract String getTipe();
public void tampilkan();
public void tampilkan(String salam);
```

Konsep OOP:
- Abstraction
- Encapsulation
- Overloading

---

### MemberReguler

Turunan dari `Member`.

Atribut:
```java
private int biaya;
```

Method:
```java
getTipe()
tampilkan()
hitungDiskon()
berikanPoin()
```

Konsep OOP:
- Inheritance
- Polymorphism
- Interface

---

### MemberVIP

Turunan dari `Member`.

Atribut:
```java
private String loker;
```

Method:
```java
getTipe()
tampilkan()
hitungDiskon()
berikanPoin()
```

Konsep OOP:
- Inheritance
- Polymorphism
- Interface

---

### LayananTambahan (Interface)

Method:
```java
void hitungDiskon(int totalBelanja);
void berikanPoin(int totalBelanja);
```

Konsep OOP:
- Interface

---

### Main

Class utama yang berisi menu program dan pengelolaan data member menggunakan `ArrayList`.

---

## Implementasi Konsep OOP

### 1. Abstraction

```java
public abstract class Member
```

Class `Member` dijadikan abstract sehingga tidak dapat dibuat objek secara langsung.

### 2. Encapsulation

```java
protected String nama;
protected String id;
```

Data member disimpan di dalam class dan diwariskan ke subclass.

### 3. Inheritance

```java
public class MemberVIP extends Member
public class MemberReguler extends Member
```

Class turunan mewarisi atribut dan method dari class `Member`.

### 4. Polymorphism

```java
Member m = listMember.get(i);
```

Objek `MemberVIP` dan `MemberReguler` dapat diperlakukan sebagai objek `Member`.

### 5. Interface

```java
implements LayananTambahan
```

Kedua jenis member mengimplementasikan layanan tambahan berupa diskon dan poin.

### 6. Overriding

```java
@Override
public String getTipe()
```

Method dari parent class ditulis ulang pada child class.

### 7. Overloading

```java
public void tampilkan()
public void tampilkan(String salam)
```

Method memiliki nama sama tetapi parameter berbeda.

---

## Cara Menjalankan Program

Compile program:

```bash
javac *.java
```

Jalankan program:

```bash
java Main
```

---

## Contoh Tampilan Menu

```text
--- MULAWARMAN FITNESS (POSTTEST 5) ---
1. Tambah Member
2. Lihat Member & Layanan
3. Update Member
4. Hapus Member
5. Keluar
```

---

## Struktur File

```text
├── Main.java
├── Member.java
├── MemberReguler.java
├── MemberVIP.java
└── LayananTambahan.java
```

---

## Author

Nama : Rangga Lawe
NIM : 2409106043
Matkul: Pemrograman Berorientasi Objek (PBO)

Universitas Mulawarman