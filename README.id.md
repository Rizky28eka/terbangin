<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Terbangin: aplikasi pemesanan pesawat dan hotel

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![GetX](https://img.shields.io/badge/GetX-8A2BE2?style=flat-square)](#tech-stack)

Terbangin adalah antarmuka pemesanan perjalanan. Beranda menampilkan tiket pesawat dan hotel yang akan datang, layar pencarian mencari tiket, dan tampilan tiket menyajikan boarding pass dengan rute, waktu, dan harga.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan tiket contoh, bukan layanan pemesanan.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Boarding pass adalah kartu padat dengan tata letak ketat. Proyek ini melatih cara menggambarnya di Flutter, dengan tepi berlekuk dan garis putus-putus, serta memakai GetX untuk navigasi dan gap untuk jarak.

## Fitur

**Perjalanan**
- Beranda dengan kartu penerbangan dan hotel.
- Layar pencarian tiket.
- Layar tiket dengan kartu boarding pass, sudah termasuk pajak.

**Navigasi**
- Navigasi bawah untuk Beranda, Cari, Tiket, dan Profil.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.1.0 <4.0.0`) |
| Manajemen state | GetX |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.13 atau rilis 3.x yang lebih baru (Dart SDK `>=3.1.0 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/terbangin.git
cd terbangin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
