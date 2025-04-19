# Mockup
_Mockup homepage_ memiliki peran yang sangat penting dalam pengembangan perangkat lunak karena berfungsi sebagai visualisasi awal konsep sebelum proses pengkodean dimulai. Selain itu, _mockup_ membantu mempermudah komunikasi antara desainer dan developer. Berikut ini adalah _mockup_ untuk _homepage_ dari aplikasi ini, mungkin saja terjadi perubahan kedepannya dikarenakan pernambahan fitur atau penyesuaian.

## Dashboard
<img width="960" alt="{4279F4D7-5246-4F2A-941D-B535797D7B9F}" src="https://github.com/user-attachments/assets/6a2643ee-5989-44d1-9c11-e3ed51e5e36f" />

Dashboard berfungsi sebagai pusat informasi bagi pengguna untuk memantau status layanan yang telah mereka pesan. Dalam dashboard ini, pengguna dapat melihat status pemesanan seperti Consultation, In Progress, dll. Selain itu, detail acara seperti nama event, tanggal, dan lokasi juga ditampilkan.

## Paket-Paket yang Tersedia
<img width="960" alt="{1568E499-8E5B-488B-A47E-0C0FE5A34ECD}" src="https://github.com/user-attachments/assets/6f721cd2-5883-4b39-b4d5-ac159bef197c" />

Bagian ini menampilkan berbagai paket event yang ditawarkan oleh event organizer. Setiap paket disajikan dengan gambar menarik dan deskripsi singkat mengenai fasilitas yang disertakan.

## Portofolio
<img width="960" alt="{725D53B5-C5F8-47D8-B142-EBB36B74D488}" src="https://github.com/user-attachments/assets/719fc919-4bd1-4c7d-a787-44ddfa174dc5" />
<img width="437" alt="{36D8E5BA-CB67-4224-BA2A-CCAB4BD62284}" src="https://github.com/user-attachments/assets/6cd411a2-0032-4bf6-a909-b70df333c811" />

Portofolio berperan penting dalam membangun kredibilitas penyedia jasa event organizer. Bagian ini menampilkan klien-klien yang sudah menggunakan jasa event organizer ini dan proyek-proyek yang telah dijalankan belakangan ini melalui galeri foto dan video dari event yang telah sukses dikerjakan. Selain itu, deskripsi proyek ditampilkan untuk menambah kepercayaan pengguna baru.

## Langkah-langkah kerja sama dengan pengguna
![image](https://github.com/user-attachments/assets/e14e526a-25e4-444a-944b-170454677ab0)

Agar pengguna lebih memahami bagaimana mereka bisa bekerja sama dengan event organizer, diperlukan penjelasan singkat mengenai tahapan prosesnya. Setiap tahap dapat dijelaskan secara singkat dengan bantuan ilustrasi untuk memperjelas proses dan membuat informasi lebih mudah dicerna.

## FAQ
<img width="436" alt="{1ACEE17D-FE96-4827-9B76-7CA678D1E60E}" src="https://github.com/user-attachments/assets/38ea452e-b549-46dc-b7ec-6e78c0b4e4c9" />

FAQ  menyajikan jawaban atas pertanyaan-pertanyaan umum yang sering diajukan oleh calon pelanggan. Dengan menggunakan format accordion-style, setiap pertanyaan dapat diklik untuk membuka jawaban yang lengkap tanpa mengganggu tampilan keseluruhan. Dbagian FAQ ini mempermudah pengguna untuk menemukan informasi tentang cara pemesanan sehingga dapat mengurangi kebingungan dan meningkatkan kepuasan pelanggan.

## Tools
* Figma

# Database
Dalam pengembangan sebuah aplikasi perangkat lunak penting untuk menyiapkan _design_ dari _database_ yang akan digunakan. _Design database_ ini akan digunakan sebagai acuan pada saat proses pengembangan berlangsung, dengan _design_ yang lengkap dan jelas proses pengembangan akan menjadi lebih mudah. Setelah menentukan fitur-fitur apa saja yang akan ada di aplikasi, berikut ini adalah gambaran umum dari database pada aplikasi ini, kedepannya mungkin saja ada perubahan karena penambahan fitur atau penyesuaian.

## ERD (Entity Relationship Diagram)
![EO App ERD drawio (2)](https://github.com/user-attachments/assets/f3a25027-1104-4d7a-a810-f26957f39039)
Pada ERD yang sudah dirancang, terdapat enam entitas dan lima relasi yang ada di _database_. Entitas yang digambarkan dengan simbol rectangle atau persegi panjang merupakan suatu objek yang dapat dibedakan atau dapat diidentifikasikan secara unik dengan objek lainnya. Salah satunya adalah "User" yang menggambarkan objek pengguna di database. Masing-masing entitas memiliki atributnya tersendiri yang digambarkan dengan simbol oval, atribut merupakan karakteristik dari masing-masing entitas. Setiap entitas juga memiliki key atribut yang digambarkan dengan simbol oval berwarna merah dengan tulisan yang digaris bawah. Key atribut digunakan untuk membedakan setiap baris data secara unik.

Masing-masing entitas dihubungkan dengan sebuah relasi untuk menentukan hubungannya dengan entitas tertentu. Setiap relasi memiliki kardinalitas yang berbeda sesuai dengan kasus masing-masing. Kardinalitas menunjukkan jumlah maksimum entitas yang dapat berelasi dengan entitas pada entitas yang lain. Sebagai contoh pada relasi books antara entitas User dan entitas Booking, satu User dapat melakukan pemesanan (books) pada banyak Booking. Notasi yang berada di garis (1 atau N) menunjukkan jumlah kardinalitas dari masing-masing entitas.

## Logical Database Diagram
![EO Diagram (1)](https://github.com/user-attachments/assets/55047098-549d-4120-a4f6-73c3d9532831)
Dari design ERD yang sudah dibuat, dilakukan juga pengimplementasian design ke dalam bentuk tabel beserta dengan tipe data untuk masing-masing atribut dengan notasi crow's foot yang menunjukkan kardinalitas. Hal yang mungkin perlu diberi garis bawah adalah penggunaan UUID untuk atribut key. Jadi kenapa menggunakan UUID? UUID (Universally Unique Identifier) digunakan karena kemampuannya untuk memberikan ID yang unik secara universal tanpa memerlukan koordinasi antar server, sangat berguna dalam distributed system. UUID juga lebih aman karena sulit ditebak, mendukung skalabilitas dengan menghindari bentrokan ID data dari berbagai sumber, dan tidak bergantung pada jenis atau arsitektur database tertentu.

Kedua design database diatas sudah dilakukan normalisasi sebelumnya, dapat diperhatikan pada tabel price_ranges dan event_types dilakukan pembuatan tabel atau entitas tersendiri. Hal ini dilakukan dengan maksud skalabilitas, karena keduanya merupakan data kategorikal dan mungkin saja di masa yang akan datang kategori nya akan bertambah, maka lebih baik dibuat tabel terpisah dibandingkan dibuat sebagai enum. Berbeda kasusnya dengan atribut status, lebih baik atribut ini dibuat dengan tipe data enum karena kemungkinan bertambahnya kategori status di masa depan sedikit sekali.

## Pembaruan Database
Untuk memenuhi requirement yang disediakan dalam pengerjaan Ujian Tengah Semester, terdapat beberapa penambahan di database untuk menyesuaikan aplikasi dengan requirement yang diberikan. Berikut adalah perubahan terbaru dari database yang diimplementasikan:
![EO Diagram (2)](https://github.com/user-attachments/assets/3c163815-8a2b-4f6a-ad60-30090b774859)

## Tools
* draw.io
* dbdiagram.io

## Referensi
* [Codepolitan](https://www.codepolitan.com/blog/mau-paham-database-kenalan-dulu-sama-erd-biar-gak-bingung-terus-dwfilz/)
* [Why UUID](https://blog.boot.dev/clean-code/what-are-uuids-and-should-you-use-them/)
* [Database Normalization](https://www.freecodecamp.org/news/database-normalization-1nf-2nf-3nf-table-examples/)