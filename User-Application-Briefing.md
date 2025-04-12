# Memorika Organizing Web Application
by Kelompok 2 SOA

## Note
* **Screenshot Adalah & Berasal dari Referensi**

## Short Description
Memorika Organizing App adalah _your one-stop booking web application_ untuk vendor [Event Organizer] yang menyediakan berbagai macam paket dengan masing-masing benefit sesuai dengan kebutuhan event pengguna. 

## Application Tabs
### Home
Homepage adalah halaman utama yang akan paling sering digunakan dan dibutuhkan oleh calon pengguna jasa [Event Organizer]. Di sini, pengguna akan langsung menemukan:
1. Dashboard (menunjukkan status Booked Service secara sekilas dan saat tombol untuk klik detail)

Di dalam detail, user akan melihat:
1. PIC Acara (user diberikan data dari penanggung jawab acara yaitu nomor telepon, email, dan foto)
2. Detail Acara (semua data-data yang telah diinput/direvisi lewat admin)
3. Status Event (status progress yang diubah lewat admin [Concepting, Production, Ticketing, Ongoing]
4. Checklist ✅ (menunjukkan list checklist dengan progress bar 1-100%)
5. Berkas ✅ (file-file berkas yang sudah selesai seperti RAB, proposal, dll)
6. List Pembeli Tiket ✅ (memperlihatkan data orang-orang yang telah membeli tiket dan totalnya dari database pembelian tiket)
7. Keuangan ✅ (memperlihatkan pie chart yang poin-poinnya adalah proyeksi, target, sponsor, dan pembelian tiket)

Note: (✅ artinya hanya muncul jika admin memperbolehkan user untuk melihatnya)

2. Paket-paket event organizing yang tersedia, 
![image](https://github.com/user-attachments/assets/186aabf1-6032-476c-bdfc-0d20fac69201)
3. Portofolio,
![image](https://github.com/user-attachments/assets/5042ec4f-2eed-48d9-b677-aa3c6aa82093)
![image](https://github.com/user-attachments/assets/8d009b60-e292-4118-b319-55afcf93fb36)
4. Deskripsi singkat langkah-langkah kerja sama dengan pengguna, 
![image](https://github.com/user-attachments/assets/cc399692-65ac-499d-9f46-f2811dbad89b)
5. FAQ, 
![image](https://github.com/user-attachments/assets/a0eeaeef-354f-4af0-afd5-d77ff4a34e4e)

### About
Menjelaskan sejarah EO
![image](https://github.com/user-attachments/assets/d9adb2d6-af33-43b5-a854-857abc977248)

### Events
Events berisi semua acara yang telah dibuat dan sedang dibuka ticketingnya.
Saat user ingin mendaftar, Ia akan mengisikan:
* Nama
* Email
* Nomor telepon

Kemudian, user akan mendapatkan email link pembayaran yg terintegrasi dengan layanan payment. Saat sudah selesai pembayarannya, tiket akan muncul di account **Booked Events**.
![image](https://github.com/user-attachments/assets/cfec43dd-2bab-4f20-846b-ec9488d6aa9b)

### Equipments
Menunjukkan alat-alat yang dimiliki
![image](https://github.com/user-attachments/assets/43b342b0-a02e-4b78-9133-fde0d3f24f1a)

### Article
Page ini dibuat untuk peningkatan SEO website agar dapat ditemukan oleh pencari EO
![image](https://github.com/user-attachments/assets/7ccf001b-aa18-411d-8042-733e946cf7da)

### Contact
Page ini mencantumkan email, whatsapp, office, dan sosmed
![image](https://github.com/user-attachments/assets/651f3994-5a93-4330-b87b-aa8ded919f06)

### Account
Di dalam account, pengguna akan diberikan opsi untuk sign up/login dimana akan diminta login menggunakan email dan password. 
Di sini ada 2 segmen yaitu:
1. Account Details (simple):
* Nama
* Email
* Change Password
2. Booked Services:
* Paket-paket yang pernah/sedang dipesan (drop down detail yang  diisi di **Page Pembelian**)
3. Booked Events
* Tiket acara yang pernah/sedang dipesan (drop down detail yang diisi di **Page Pembelian**)
3. Logout

### Page Pendaftaran
Saat calon pelanggan membuka salah satu paket yang tersedia, mereka akan ditunjukkan:
1. Benefit apa saja yang mereka dapatkan -> Next
2. Kolom pengisian detail acara yaitu:
* Nama Event
* Tipe Event (opsi [konser], [party], dll)
* Lokasi Event (domisili)
* Target Event (private atau public)
* Nama Organisasi
* Nama Narahubung
* Nomor Telepon
* Email
* Budget (diberikan opsi range harga, misalnya [5-10 Juta], [10-20 Juta], [20-35 Juta], [Tentative]) -> Next
3. Kolom Centang **Terms and Conditions** (linknya ada di teks) -> Submit

## Software & APIs
Ini adalah software dan API yang digunakan untuk web & mobile application ini
1. Frontend:
* React.js (Web) untuk tampilan modern dan responsif.
2. Backend & Database
* Node.js + Express.js atau Django untuk backend.
* PostgreSQL / Firebase untuk menyimpan data event dan statusnya.

## Referensi
1. https://akusarapro.com/
2. https://bawormedianetwork.com/
