# LAPORAN TUGAS PRAKTIKUM BASIS DATA
## Materi: Diagram Entity-Relationship (E-R) dan Rancangan Tabel Database
**Program Studi Teknik Informatika – UIN Sunan Kalijaga**

---

# STUDI KASUS 1: TOKO BUKU

## 1.1 Entitas dan Atribut

| Entitas | Atribut | Primary Key |
|---|---|---|
| **TOKO** | **id_toko** (PK), nama_toko, alamat_toko | id_toko |
| **BUKU** | **isbn** (PK), judul_buku, jumlah_buku, jenis_buku, harga_buku | isbn |
| **PENULIS** | **id_penulis** (PK), nama_penulis, alamat_penulis | id_penulis |
| **PENERBIT** | **kode_penerbit** (PK), nama_penerbit, alamat_penerbit | kode_penerbit |
| **PELANGGAN** | **id_pelanggan** (PK), nama_pelanggan, alamat_pelanggan | id_pelanggan |

## 1.2 Relasi dan Kardinalitas

| Relasi | Entitas 1 | Entitas 2 | Kardinalitas | Penjelasan |
|---|---|---|---|---|
| **MENJUAL** | TOKO | BUKU | M:N | Satu toko menjual banyak buku; satu buku dapat dijual di banyak toko |
| **MENULIS** | PENULIS | BUKU | 1:N | Satu penulis menulis banyak buku; satu buku ditulis oleh satu penulis |
| **MENERBITKAN** | PENERBIT | BUKU | 1:N | Satu penerbit menerbitkan banyak buku; satu buku hanya diterbitkan satu penerbit |
| **MEMBELI** | PELANGGAN | BUKU | M:N | Satu pelanggan bisa membeli banyak buku; satu buku bisa dibeli banyak pelanggan |

## 1.3 Deskripsi Visual Diagram E-R

```
                      PENULIS
                   [id_penulis]
                   [nama_penulis]
                   [alamat_penulis]
                         |
                      1  | MENULIS
                         |
                      N  ↓
[id_toko]           [isbn]            [kode_penerbit]
[nama_toko]  M    N [judul_buku]  N  1 [nama_penerbit]
[alamat_toko]----TOKO--BUKU--PENERBIT--[alamat_penerbit]
            MENJUAL  [jumlah_buku]
                     [jenis_buku]
                     [harga_buku]
                         |
                      M  | MEMBELI
                         |
                      N  ↓
                    PELANGGAN
                  [id_pelanggan]
                  [nama_pelanggan]
                  [alamat_pelanggan]
```

**Penjelasan Notasi:**
- Persegi panjang = Entitas
- Elips = Atribut
- Belah ketupat = Relasi
- Garis dengan angka = Kardinalitas (1 atau N/M)
- Atribut dengan garis bawah = Primary Key

**Diagram E-R Tekstual (Chen Notation):**

```
[TOKO] --(M)--<MENJUAL>--(N)-- [BUKU] --(N)--<MENERBITKAN>--(1)-- [PENERBIT]
                                  |
                               (N) <MENULIS> (1)
                                  |
                              [PENULIS]
                                  
[PELANGGAN] --(M)--<MEMBELI>--(N)-- [BUKU]

Atribut:
TOKO        : id_toko*, nama_toko, alamat_toko
BUKU        : isbn*, judul_buku, jumlah_buku, jenis_buku, harga_buku
PENULIS     : id_penulis*, nama_penulis, alamat_penulis
PENERBIT    : kode_penerbit*, nama_penerbit, alamat_penerbit
PELANGGAN   : id_pelanggan*, nama_pelanggan, alamat_pelanggan

(* = Primary Key)
```

## 1.4 Rancangan Tabel Database (Normalized)

### Tabel TOKO
```sql
CREATE TABLE TOKO (
    id_toko     VARCHAR(10)     PRIMARY KEY,
    nama_toko   VARCHAR(100)    NOT NULL,
    alamat_toko TEXT            NOT NULL
);
```

### Tabel PENULIS
```sql
CREATE TABLE PENULIS (
    id_penulis      VARCHAR(10)     PRIMARY KEY,
    nama_penulis    VARCHAR(100)    NOT NULL,
    alamat_penulis  TEXT
);
```

### Tabel PENERBIT
```sql
CREATE TABLE PENERBIT (
    kode_penerbit   VARCHAR(10)     PRIMARY KEY,
    nama_penerbit   VARCHAR(100)    NOT NULL,
    alamat_penerbit TEXT
);
```

### Tabel BUKU (FK dari PENULIS dan PENERBIT)
```sql
CREATE TABLE BUKU (
    isbn            VARCHAR(20)     PRIMARY KEY,
    judul_buku      VARCHAR(200)    NOT NULL,
    jumlah_buku     INT             NOT NULL DEFAULT 0,
    jenis_buku      VARCHAR(50),
    harga_buku      DECIMAL(10,2)   NOT NULL,
    id_penulis      VARCHAR(10)     NOT NULL,    -- FK ke PENULIS (1:N)
    kode_penerbit   VARCHAR(10)     NOT NULL,    -- FK ke PENERBIT (1:N)
    FOREIGN KEY (id_penulis)    REFERENCES PENULIS(id_penulis),
    FOREIGN KEY (kode_penerbit) REFERENCES PENERBIT(kode_penerbit)
);
```

### Tabel PELANGGAN
```sql
CREATE TABLE PELANGGAN (
    id_pelanggan        VARCHAR(10)     PRIMARY KEY,
    nama_pelanggan      VARCHAR(100)    NOT NULL,
    alamat_pelanggan    TEXT
);
```

### Tabel TOKO_BUKU (tabel relasi M:N antara TOKO dan BUKU)
```sql
CREATE TABLE TOKO_BUKU (
    id_toko     VARCHAR(10)     NOT NULL,
    isbn        VARCHAR(20)     NOT NULL,
    stok        INT             DEFAULT 0,
    PRIMARY KEY (id_toko, isbn),
    FOREIGN KEY (id_toko)   REFERENCES TOKO(id_toko),
    FOREIGN KEY (isbn)      REFERENCES BUKU(isbn)
);
```

### Tabel PEMBELIAN (tabel relasi M:N antara PELANGGAN dan BUKU)
```sql
CREATE TABLE PEMBELIAN (
    id_pembelian    VARCHAR(10)     PRIMARY KEY,
    id_pelanggan    VARCHAR(10)     NOT NULL,
    isbn            VARCHAR(20)     NOT NULL,
    id_toko         VARCHAR(10)     NOT NULL,
    tanggal_beli    DATE            NOT NULL,
    jumlah_beli     INT             NOT NULL DEFAULT 1,
    FOREIGN KEY (id_pelanggan)  REFERENCES PELANGGAN(id_pelanggan),
    FOREIGN KEY (isbn)          REFERENCES BUKU(isbn),
    FOREIGN KEY (id_toko)       REFERENCES TOKO(id_toko)
);
```

---

# STUDI KASUS 2: PERUSAHAAN DISTRIBUSI

## 2.1 Entitas dan Atribut

| Entitas | Atribut | Primary Key |
|---|---|---|
| **PABRIK** | **id_pabrik** (PK), nama_pabrik, alamat_pabrik, telepon_pabrik | id_pabrik |
| **BARANG** | **kode_barang** (PK), nama_barang, jenis_barang, satuan, harga_barang | kode_barang |
| **AGEN** | **id_agen** (PK), nama_agen, alamat_agen, telepon_agen, wilayah_agen | id_agen |
| **PENGECER** | **id_pengecer** (PK), nama_pengecer, alamat_pengecer, telepon_pengecer | id_pengecer |

## 2.2 Relasi dan Kardinalitas

| Relasi | Entitas 1 | Entitas 2 | Kardinalitas | Penjelasan |
|---|---|---|---|---|
| **MEMPRODUKSI** | PABRIK | BARANG | M:N | Satu pabrik memproduksi banyak barang; satu barang bisa diproduksi beberapa pabrik |
| **MENGAMBIL** | AGEN | BARANG | M:N | Satu agen mengambil banyak barang dari pabrik; satu barang diambil banyak agen |
| **MENJUAL** | AGEN | PENGECER | M:N | Satu agen menjual ke banyak pengecer; satu pengecer bisa membeli dari banyak agen |
| **MEMBELI** | PENGECER | BARANG | M:N | Satu pengecer membeli banyak jenis barang; satu barang dijual ke banyak pengecer |

## 2.3 Deskripsi Visual Diagram E-R

```
[PABRIK] --(M)--<MEMPRODUKSI>--(N)-- [BARANG] --(N)--<MENGAMBIL>--(M)-- [AGEN]
                                                                              |
                                                                          <MENJUAL>
                                                                              |
[PENGECER] --(M)--<MEMBELI>--(N)-- [BARANG]                               (M)
                                                                     [PENGECER]

Atribut:
PABRIK   : id_pabrik*, nama_pabrik, alamat_pabrik, telepon_pabrik
BARANG   : kode_barang*, nama_barang, jenis_barang, satuan, harga_barang
AGEN     : id_agen*, nama_agen, alamat_agen, telepon_agen, wilayah_agen
PENGECER : id_pengecer*, nama_pengecer, alamat_pengecer, telepon_pengecer

(* = Primary Key)
```

**Alur Distribusi:**
```
PABRIK ──(produksi)──► BARANG ──(ambil)──► AGEN ──(jual)──► PENGECER
```

## 2.4 Rancangan Tabel Database (Normalized)

### Tabel PABRIK
```sql
CREATE TABLE PABRIK (
    id_pabrik       VARCHAR(10)     PRIMARY KEY,
    nama_pabrik     VARCHAR(100)    NOT NULL,
    alamat_pabrik   TEXT,
    telepon_pabrik  VARCHAR(15)
);
```

### Tabel BARANG
```sql
CREATE TABLE BARANG (
    kode_barang     VARCHAR(10)     PRIMARY KEY,
    nama_barang     VARCHAR(100)    NOT NULL,
    jenis_barang    VARCHAR(50),
    satuan          VARCHAR(20)     NOT NULL,
    harga_barang    DECIMAL(10,2)   NOT NULL
);
```

### Tabel AGEN
```sql
CREATE TABLE AGEN (
    id_agen         VARCHAR(10)     PRIMARY KEY,
    nama_agen       VARCHAR(100)    NOT NULL,
    alamat_agen     TEXT,
    telepon_agen    VARCHAR(15),
    wilayah_agen    VARCHAR(100)
);
```

### Tabel PENGECER
```sql
CREATE TABLE PENGECER (
    id_pengecer         VARCHAR(10)     PRIMARY KEY,
    nama_pengecer       VARCHAR(100)    NOT NULL,
    alamat_pengecer     TEXT,
    telepon_pengecer    VARCHAR(15)
);
```

### Tabel PRODUKSI (relasi M:N PABRIK – BARANG)
```sql
CREATE TABLE PRODUKSI (
    id_pabrik       VARCHAR(10)     NOT NULL,
    kode_barang     VARCHAR(10)     NOT NULL,
    jumlah_produksi INT,
    tanggal_produksi DATE,
    PRIMARY KEY (id_pabrik, kode_barang),
    FOREIGN KEY (id_pabrik)     REFERENCES PABRIK(id_pabrik),
    FOREIGN KEY (kode_barang)   REFERENCES BARANG(kode_barang)
);
```

### Tabel PENGAMBILAN_BARANG (relasi M:N AGEN – BARANG dari PABRIK)
```sql
CREATE TABLE PENGAMBILAN_BARANG (
    id_pengambilan  VARCHAR(10)     PRIMARY KEY,
    id_agen         VARCHAR(10)     NOT NULL,
    kode_barang     VARCHAR(10)     NOT NULL,
    id_pabrik       VARCHAR(10)     NOT NULL,
    jumlah_ambil    INT             NOT NULL,
    tanggal_ambil   DATE            NOT NULL,
    harga_ambil     DECIMAL(10,2),
    FOREIGN KEY (id_agen)       REFERENCES AGEN(id_agen),
    FOREIGN KEY (kode_barang)   REFERENCES BARANG(kode_barang),
    FOREIGN KEY (id_pabrik)     REFERENCES PABRIK(id_pabrik)
);
```

### Tabel PENJUALAN_KE_PENGECER (relasi M:N AGEN – PENGECER – BARANG)
```sql
CREATE TABLE PENJUALAN_KE_PENGECER (
    id_penjualan    VARCHAR(10)     PRIMARY KEY,
    id_agen         VARCHAR(10)     NOT NULL,
    id_pengecer     VARCHAR(10)     NOT NULL,
    kode_barang     VARCHAR(10)     NOT NULL,
    jumlah_jual     INT             NOT NULL,
    harga_jual      DECIMAL(10,2)   NOT NULL,
    tanggal_jual    DATE            NOT NULL,
    FOREIGN KEY (id_agen)       REFERENCES AGEN(id_agen),
    FOREIGN KEY (id_pengecer)   REFERENCES PENGECER(id_pengecer),
    FOREIGN KEY (kode_barang)   REFERENCES BARANG(kode_barang)
);
```

---

# STUDI KASUS 3: BENGKEL MOTOR

## 3.1 Entitas dan Atribut

| Entitas | Atribut | Primary Key |
|---|---|---|
| **CUSTOMER** | **id_customer** (PK), nama_customer, alamat_customer, no_telp | id_customer |
| **SEPEDA_MOTOR** | **no_plat** (PK), merek_motor, tipe_motor, tahun_motor, id_customer (FK) | no_plat |
| **MEKANIK** | **id_mekanik** (PK), nama_mekanik, spesialisasi, no_telp_mekanik | id_mekanik |
| **KASIR** | **id_kasir** (PK), nama_kasir, no_telp_kasir | id_kasir |
| **SERVICE** | **id_service** (PK), tanggal_masuk, jenis_service, status_service, jumlah_km, ganti_oli | id_service |

## 3.2 Relasi dan Kardinalitas

| Relasi | Entitas 1 | Entitas 2 | Kardinalitas | Penjelasan |
|---|---|---|---|---|
| **MEMILIKI** | CUSTOMER | SEPEDA_MOTOR | 1:N | Satu customer bisa memiliki banyak motor; satu motor milik satu customer |
| **MELAKUKAN** | CUSTOMER | SERVICE | 1:N | Satu customer bisa melakukan banyak service; satu service dari satu customer |
| **MEMBAWA** | SEPEDA_MOTOR | SERVICE | 1:N | Satu motor bisa di-service berkali-kali; satu service untuk satu motor |
| **MENGERJAKAN** | MEKANIK | SERVICE | 1:N | Satu mekanik bisa mengerjakan banyak service; satu service dikerjakan satu mekanik |
| **MEMPROSES** | KASIR | SERVICE | 1:N | Satu kasir memproses banyak transaksi; satu service diproses satu kasir |

## 3.3 Deskripsi Visual Diagram E-R

```
[CUSTOMER] --(1)--<MEMILIKI>--(N)-- [SEPEDA_MOTOR]
     |                                     |
    (1)                                   (1)
<MELAKUKAN>                           <MEMBAWA>
    (N)                                   (N)
     |                                     |
  [SERVICE] ←─────────────────────────────┘
     |
    (N)
<MENGERJAKAN>  ←── (1) ── [MEKANIK]
     |
    (N)
<MEMPROSES>    ←── (1) ── [KASIR]

Atribut:
CUSTOMER     : id_customer*, nama_customer, alamat_customer, no_telp
SEPEDA_MOTOR : no_plat*, merek_motor, tipe_motor, tahun_motor
MEKANIK      : id_mekanik*, nama_mekanik, spesialisasi, no_telp_mekanik
KASIR        : id_kasir*, nama_kasir, no_telp_kasir
SERVICE      : id_service*, tanggal_masuk, jenis_service, status_service,
               jumlah_km, ganti_oli, catatan_kerusakan, biaya_service

(* = Primary Key)
```

**Alur Proses Servis:**
```
CUSTOMER datang → MEKANIK catat (no_plat, km, jenis_service, ganti_oli)
→ MEKANIK kerjakan → Service selesai → lapor KASIR → CUSTOMER bayar ke KASIR
```

## 3.4 Rancangan Tabel Database (Normalized)

### Tabel CUSTOMER
```sql
CREATE TABLE CUSTOMER (
    id_customer     VARCHAR(10)     PRIMARY KEY,
    nama_customer   VARCHAR(100)    NOT NULL,
    alamat_customer TEXT,
    no_telp         VARCHAR(15)
);
```

### Tabel SEPEDA_MOTOR
```sql
CREATE TABLE SEPEDA_MOTOR (
    no_plat         VARCHAR(15)     PRIMARY KEY,
    merek_motor     VARCHAR(50)     NOT NULL,
    tipe_motor      VARCHAR(50),
    tahun_motor     YEAR,
    id_customer     VARCHAR(10)     NOT NULL,   -- FK ke CUSTOMER (1:N)
    FOREIGN KEY (id_customer) REFERENCES CUSTOMER(id_customer)
);
```

### Tabel MEKANIK
```sql
CREATE TABLE MEKANIK (
    id_mekanik          VARCHAR(10)     PRIMARY KEY,
    nama_mekanik        VARCHAR(100)    NOT NULL,
    spesialisasi        VARCHAR(100),
    no_telp_mekanik     VARCHAR(15)
);
```

### Tabel KASIR
```sql
CREATE TABLE KASIR (
    id_kasir        VARCHAR(10)     PRIMARY KEY,
    nama_kasir      VARCHAR(100)    NOT NULL,
    no_telp_kasir   VARCHAR(15)
);
```

### Tabel SERVICE (pusat relasi semua entitas)
```sql
CREATE TABLE SERVICE (
    id_service          VARCHAR(10)     PRIMARY KEY,
    tanggal_masuk       DATE            NOT NULL,
    tanggal_selesai     DATE,
    jenis_service       VARCHAR(100)    NOT NULL,
    status_service      ENUM('Antri','Proses','Selesai','Diambil') DEFAULT 'Antri',
    jumlah_km           INT,
    ganti_oli           BOOLEAN         DEFAULT FALSE,
    catatan_kerusakan   TEXT,
    biaya_service       DECIMAL(10,2)   DEFAULT 0,
    no_plat             VARCHAR(15)     NOT NULL,   -- FK ke SEPEDA_MOTOR
    id_customer         VARCHAR(10)     NOT NULL,   -- FK ke CUSTOMER
    id_mekanik          VARCHAR(10),                -- FK ke MEKANIK
    id_kasir            VARCHAR(10),                -- FK ke KASIR
    FOREIGN KEY (no_plat)       REFERENCES SEPEDA_MOTOR(no_plat),
    FOREIGN KEY (id_customer)   REFERENCES CUSTOMER(id_customer),
    FOREIGN KEY (id_mekanik)    REFERENCES MEKANIK(id_mekanik),
    FOREIGN KEY (id_kasir)      REFERENCES KASIR(id_kasir)
);
```

---

# STUDI KASUS 4: SISTEM INFORMASI AKADEMIK

## 4.1 Entitas dan Atribut

| Entitas | Atribut | Primary Key |
|---|---|---|
| **MAHASISWA** | **nim** (PK), nama_mhs, alamat_mhs, tgl_lahir, program_studi, angkatan | nim |
| **MATAKULIAH** | **kode_mk** (PK), nama_mk, sks, semester, deskripsi_mk | kode_mk |
| **DOSEN** | **nip** (PK), nama_dosen, alamat_dosen, spesialisasi, jabatan | nip |
| **RUANGAN** | **kode_ruangan** (PK), nama_ruangan, kapasitas, lokasi_gedung | kode_ruangan |

## 4.2 Relasi dan Kardinalitas

| Relasi | Entitas 1 | Entitas 2 | Kardinalitas | Penjelasan |
|---|---|---|---|---|
| **MENGAMBIL** | MAHASISWA | MATAKULIAH | M:N | Satu mahasiswa mengambil banyak matkul; satu matkul diambil banyak mahasiswa |
| **MENGAMPU** | DOSEN | MATAKULIAH | 1:N | Satu dosen mengampu banyak matkul; satu matkul diampu satu dosen |
| **DIAJARKAN_DI** | MATAKULIAH | RUANGAN | M:N | Satu matkul bisa diajarkan di banyak ruangan (beda hari/jam); satu ruangan dipakai banyak matkul |
| **MEMBIMBING** | DOSEN | MAHASISWA | 1:N | Satu dosen membimbing banyak mahasiswa (PA); satu mahasiswa dibimbing satu dosen |

## 4.3 Deskripsi Visual Diagram E-R

```
[DOSEN] --(1)--<MEMBIMBING>--(N)-- [MAHASISWA]
   |                                     |
  (1)                                   (M)
<MENGAMPU>                         <MENGAMBIL>
  (N)                                   (N)
   |                                     |
[MATAKULIAH] ────────────────────────────┘
   |
  (M)
<DIAJARKAN_DI>
  (N)
   |
[RUANGAN]

Atribut:
MAHASISWA   : nim*, nama_mhs, alamat_mhs, tgl_lahir, program_studi, angkatan
MATAKULIAH  : kode_mk*, nama_mk, sks, semester, deskripsi_mk
DOSEN       : nip*, nama_dosen, alamat_dosen, spesialisasi, jabatan
RUANGAN     : kode_ruangan*, nama_ruangan, kapasitas, lokasi_gedung

(* = Primary Key)
```

**Detail Relasi Tambahan:**
- Relasi **MENGAMBIL** memiliki atribut: `nilai_akhir`, `nilai_huruf`, `tahun_akademik`, `semester_ambil`
- Relasi **DIAJARKAN_DI** memiliki atribut: `hari`, `jam_mulai`, `jam_selesai`, `tahun_akademik`

## 4.4 Rancangan Tabel Database (Normalized)

### Tabel DOSEN
```sql
CREATE TABLE DOSEN (
    nip             VARCHAR(20)     PRIMARY KEY,
    nama_dosen      VARCHAR(100)    NOT NULL,
    alamat_dosen    TEXT,
    spesialisasi    VARCHAR(100),
    jabatan         VARCHAR(50)
);
```

### Tabel MAHASISWA
```sql
CREATE TABLE MAHASISWA (
    nim             VARCHAR(15)     PRIMARY KEY,
    nama_mhs        VARCHAR(100)    NOT NULL,
    alamat_mhs      TEXT,
    tgl_lahir       DATE,
    program_studi   VARCHAR(100)    NOT NULL,
    angkatan        YEAR,
    nip_pa          VARCHAR(20),                -- FK ke DOSEN (Penasehat Akademik)
    FOREIGN KEY (nip_pa) REFERENCES DOSEN(nip)
);
```

### Tabel RUANGAN
```sql
CREATE TABLE RUANGAN (
    kode_ruangan    VARCHAR(10)     PRIMARY KEY,
    nama_ruangan    VARCHAR(100)    NOT NULL,
    kapasitas       INT             NOT NULL,
    lokasi_gedung   VARCHAR(100)
);
```

### Tabel MATAKULIAH
```sql
CREATE TABLE MATAKULIAH (
    kode_mk         VARCHAR(10)     PRIMARY KEY,
    nama_mk         VARCHAR(100)    NOT NULL,
    sks             INT             NOT NULL CHECK (sks BETWEEN 1 AND 6),
    semester        INT,
    deskripsi_mk    TEXT,
    nip_dosen       VARCHAR(20)     NOT NULL,   -- FK ke DOSEN (pengampu)
    FOREIGN KEY (nip_dosen) REFERENCES DOSEN(nip)
);
```

### Tabel KRS / AMBIL_MATAKULIAH (relasi M:N MAHASISWA – MATAKULIAH)
```sql
CREATE TABLE KRS (
    id_krs          VARCHAR(10)     PRIMARY KEY,
    nim             VARCHAR(15)     NOT NULL,
    kode_mk         VARCHAR(10)     NOT NULL,
    tahun_akademik  VARCHAR(9)      NOT NULL,   -- contoh: '2024/2025'
    semester_ambil  ENUM('Ganjil','Genap')      NOT NULL,
    nilai_akhir     DECIMAL(4,2),
    nilai_huruf     VARCHAR(2),
    UNIQUE (nim, kode_mk, tahun_akademik, semester_ambil),
    FOREIGN KEY (nim)       REFERENCES MAHASISWA(nim),
    FOREIGN KEY (kode_mk)   REFERENCES MATAKULIAH(kode_mk)
);
```

### Tabel JADWAL (relasi M:N MATAKULIAH – RUANGAN dengan atribut hari/jam)
```sql
CREATE TABLE JADWAL (
    id_jadwal       VARCHAR(10)     PRIMARY KEY,
    kode_mk         VARCHAR(10)     NOT NULL,
    kode_ruangan    VARCHAR(10)     NOT NULL,
    hari            ENUM('Senin','Selasa','Rabu','Kamis','Jumat','Sabtu') NOT NULL,
    jam_mulai       TIME            NOT NULL,
    jam_selesai     TIME            NOT NULL,
    tahun_akademik  VARCHAR(9)      NOT NULL,
    FOREIGN KEY (kode_mk)       REFERENCES MATAKULIAH(kode_mk),
    FOREIGN KEY (kode_ruangan)  REFERENCES RUANGAN(kode_ruangan)
);
```

---

# RINGKASAN KARDINALITAS

| No | Studi Kasus | Relasi Utama | Kardinalitas |
|---|---|---|---|
| 1 | Toko Buku | Toko – Buku | M:N |
| 1 | Toko Buku | Penulis – Buku | 1:N |
| 1 | Toko Buku | Penerbit – Buku | 1:N |
| 1 | Toko Buku | Pelanggan – Buku | M:N |
| 2 | Perusahaan Distribusi | Pabrik – Barang | M:N |
| 2 | Perusahaan Distribusi | Agen – Barang | M:N |
| 2 | Perusahaan Distribusi | Agen – Pengecer | M:N |
| 3 | Bengkel Motor | Customer – Sepeda Motor | 1:N |
| 3 | Bengkel Motor | Customer – Service | 1:N |
| 3 | Bengkel Motor | Mekanik – Service | 1:N |
| 3 | Bengkel Motor | Kasir – Service | 1:N |
| 4 | Akademik | Mahasiswa – Matakuliah | M:N |
| 4 | Akademik | Dosen – Matakuliah | 1:N |
| 4 | Akademik | Dosen – Mahasiswa (PA) | 1:N |
| 4 | Akademik | Matakuliah – Ruangan | M:N |

---

*Laporan ini dibuat untuk memenuhi tugas Praktikum Basis Data.*
*Materi: Diagram E-R dan Rancangan Tabel Database.*
