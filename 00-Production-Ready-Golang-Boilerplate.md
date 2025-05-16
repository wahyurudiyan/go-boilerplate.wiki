## Ikhtisar

Struktur project merupakan bagian penting dalam pengembangan aplikasi. Microservices pun tidak terlepas dari aturan struktur project yang bersih dan teratur _(Clean)_. Meskipun tidak ada standar resmi yang baku yang digunakan untuk bahasa pemrograman Golang, ada banyak pendekatan yang bisa digunakan. _Clean Architecture_ dapat digunakan sebagai pendekatan untuk menyusun struktur direktori untu project yang dibangun dengang bahasa pemrograman Golang.

Go Boilerplate ini merupakan sebuah referensi yang mungkin dapat dipertimbangkan untuk memulai menyusun struktur proyek Aplikasi Backend pada Perusahaan, _Start-Up_ atau Proyek Personal.

### Pendekatan sisi teknis: _Clean Architecture_

Pandangan mengenai menggunakan _Clean Architecture_ atau _Pragmatic_ tidak harus selalu dibenturkan. Penggunaan keduanya harus didasarkan berdasarkan pertimbangan Kebutuhan (Arsitektur, Pengetahuan dari Man-Power _(Engineers)_ dan Preferensi) masing-masing tim. Kali ini, pendekatan yang digunakan adalah _Clean Architecture_ dengan alasan jumlah pengalaman dengan pendekatan ini.

<center> 

![Clean Code Digram](https://devblogs.microsoft.com/ise/wp-content/uploads/sites/55/2024/06/clean-arch.png) 

Fig 1. _Clean Architecture concept layer diagram_  Courtesy: Microsoft ([source](https://devblogs.microsoft.com/ise/next-level-clean-architecture-boilerplate/))

</center>

### Pendekatan dengan kacamata Bisnis: _Domain Driven Design (DDD)_

Bagi _engineers_, bisnis merupakan dasar dari membangun suatu aplikasi. Membangun dan mengembangkan aplikasi mengacu pada bagaimana tujuan bisnis ingin dicapai. _Domain Driven Design_ dapat memberikan logika berpikir mengenai pendekatan dalam membagun aplikasi yang baik. Memisahkan kelompok bisnis yang memiliki logika yang sama kedalam satu kelompok _(Domain)_ akan memudahkan _engineers_ bekerja dalam penerapan logika bisnis ke bentuk kode program.

<center> 

![DDD Digram](https://miro.medium.com/v2/resize:fit:720/format:webp/1*ZdDqEt0TQuVA97FOjEQo9Q.png)

Fig 2. Domain Driven Design Concept. Courtesy: Medium ([source](https://medium.com/raa-labs/part-1-domain-driven-design-like-a-pro-f9e78d081f10))

</center>

Jika dilihat dengan kacamata _engineering_, singkatnya (dan mungkin bisa saja diadopsi lagi poin DDD lainnya) maka kurang lebih akan terlihat seperti berikut.

<center> 

![DDD Digram for Engineering](https://khalilstemmler.com/img/blog/ddd-intro/ddd-diagram.svg)

Fig 2. Domain Driven Design Concept. Courtesy: Medium ([source](https://khalilstemmler.com))

</center>

