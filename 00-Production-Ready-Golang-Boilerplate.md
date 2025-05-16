# Ikhtisar

Struktur project merupakan bagian penting dalam pengembangan aplikasi. Microservices pun tidak terlepas dari aturan struktur project yang bersih dan teratur _(Clean)_. Meskipun tidak ada standar resmi yang baku yang digunakan untuk bahasa pemrograman Golang, ada banyak pendekatan yang bisa digunakan. _Clean Architecture_ dapat digunakan sebagai pendekatan untuk menyusun struktur direktori untu project yang dibangun dengang bahasa pemrograman Golang.

Go Boilerplate ini merupakan sebuah referensi yang mungkin dapat dipertimbangkan untuk memulai menyusun struktur proyek Aplikasi Backend pada Perusahaan, _Start-Up_ atau Proyek Personal. Tulisan ini tidak hanya bertujuan untuk dokumentasi saja, namun menyampaikan opini mengenai bagaimana teori _Clean Architecture_ dan _Domain Driven Design (DDD)_ dapat diimplementasi pada pengembangan aplikasi _Server Side (Backend)_. 

## Pendekatan sisi teknis: _Clean Architecture_

> Clean Architecture is a widely adopted opinionated way to structure your code and to separate the concerns of the application into layers. The main idea is to separate the business logic from the infrastructure and presentation layers. - Dor Lugasi-Gal (Microsoft)

Pandangan mengenai menggunakan _Clean Architecture_ atau _Pragmatic_ tidak perlu dibenturkan. Penggunaan keduanya harus didasarkan pada pertimbangan Kebutuhan (Arsitektur, Pengetahuan dari Man-Power _(Engineers)_ dan Preferensi) masing-masing tim. Kali ini, pendekatan yang digunakan adalah _Clean Architecture_ untuk memudahkan implementasi pada pengembangan proyek yang dapat dipahami oleh banyak _Developers_ atau _Engineers_.

Pada dasarnya (sebagaimana quotes pembuka di atas), _Clean Architecture_ adalah teori yang diadopsi secara luas dalam dunia _Software Engineering_ oleh Robert C. Martin atau yang lebih dikenal dengan nama **Uncle Bob**. Tujuan utama dari _Clean Architecture_ yaitu untuk membuat kode yang ditulis menjadi _Independent_ dan _Testable_. _**Testable**_ artinya kode mudah diinjeksi dengan _dependency_ dan di-_mocking_ dengan mudah pada saat _unit-test_ maupun _intergration-test_. _**Independent**_ yang dimaksud adalah _independent_ dalam hal:

1. Tidak bergantung pada _library_ atau _framework_ tertentu.
2. Terpisah dari _User Interface (UI)_, sehingga perubahan _UI_ tidak akan mepengaruhi aturan bisnis _(Business Rule)_.
3. Tidak terikat hanya pada satu _Database_, server database dapat diubah dan diganti sesuai kebutuhan.

> By separating the software into layers, and conforming to The Dependency Rule, you will create a system that is intrinsically testable, with all the benefits that implies. - Robert C. Martin

<center> 

![Clean Code Digram](https://devblogs.microsoft.com/ise/wp-content/uploads/sites/55/2024/06/clean-arch.png) 

Fig 1. _Clean Architecture concept layer diagram_  Courtesy: Microsoft ([source](https://devblogs.microsoft.com/ise/next-level-clean-architecture-boilerplate/))

</center>

Agar memudahkan pembahasan mengenai detail dari lapisan-lapisan _(layers)_ pada diagram dapat dimulai dari lapisan terluar _(Persentation/API Layer)_ hingga lapisan paling dalam _(Domain/Core)_. Diagram pada gambar (yang kiri-kanan), keduanya memiliki maksud yang sama. Supaya lebih ringkas mari gunakan diagram yang kanan dengan terminologi _Domain_ dianggap sama dengan _Core_.

### _Application Programming Interface (API) Layer_

_API Layer_ merupakan layer terluar yang nantinya akan berinteraksi dengan _Application Layer_ pada _Open System Interconnection (OSI) Layer_. Pada struktur direktori, layer ini dinamai dengan `api`. Direktori `api` ini akan memuat berbagai bentuk implementasi _Application Layer OSI_ seperti HTTP (HTTP/1) dan Remote Procedure Call (RPC) (HTTP/2). Kedua jenis protokol ini menjadi _Separation of Concern (SoC)_ masing masing, sehingga nantinya akan berada didalam direktori `api` namun dengan sub-direktori yang berbeda.

#### Worker

Sekarang pertanyaannya adalah, bagaimana dengan `worker` yang menggunakan protokol atau framework yang berbeda? Perlu diingat, `worker` dianggap sebagai dua konsep aplikasi yang berbeda, sehingga pendekatan yang lebih condong untuk diterapkan, `worker` bisa ditempatkan langsung pada direktori `app`, namun bisa juga berdiri sendiri.

Alasan lainnya juga, `worker` lebih cenderung berdiri sendiri sebagai sebuah aplikasi karena, protokol komunikasi yang digunakan oleh `worker` harus didefinisikan di _Infrastructure Layer_ yang jika dilihat pada diagram, _layer_ ini setingkat dengan _API Layer_.

#### External

Arsitektur _Microservice_ memungkinkan setiap komponen _(service)_ dapat berinteraksi satu sama lain dengan berbagai jenis protokol. Baik secara _Synchronous_ (HTTP & RPC) maupun _Asynchronous (Event Based Protocol/Brokers (NATS, Kafka, AMQP , MQTT, ActiveMQ, etc))_. Pada penerapannya, _Synchronous Communication_ adalah prosedur komunikasi yang paling sering dijalankan dan biasanya berkaitan dengan data yang dibutuhkan pada _Business Logic_. Kode yang terkait dengan komunikasi ini akan menjadi konteks yang terpisah dan sebaiknya ditempatkan pada direktori `external` atau terkadang ada yang memilih nama `client` untuk direktori ini.

### Core Layer



## Pendekatan dengan kacamata Bisnis: _Domain Driven Design (DDD)_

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

