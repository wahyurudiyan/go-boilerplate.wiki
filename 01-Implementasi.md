Memahami poin-poin yang dimuat oleh teori-teori _Clean Architecture_ dan _DDD_ menjadi sangat sulit karena masih dalam bentuk yang abstrak berupa tulisan maupun konsep. Mewujudkan teori-teori tersebut dalam sebuah project merupakan ide yang baik agar lebih mudah dipahami. Ingat, tinjauan yang digunakan pada impelmentasi _boilerplate_ akan dilihat secara Teknis dan Bisnis.

## Penerapan _Clean Architecture_ pada struktur direktori proyek

_Clean Architecture_ digunakan untuk meletakkan 'batu pijakan' pertama pada direktori proyek. Seblum penulisan kode dilakukan, hal pertama yang dirasa perlu dilakukan adalah penempatan direktori untuk proyek Golang. Proposal yang saya sampaikan untuk struktur direktori yang mengadopsi _Clean Architecture_ seperti pada bagan berikut.

```
../go-boilerplate
├── api
│   ├── grpc
│   └── rest
│       ├── controller
│       └── routes
├── app
├── cmd
│   ├── rest
│   └── worker
├── config
├── core
│   ├── dto
│   │   └── user
│   ├── entities
│   │   └── user
│   ├── repositories
│   │   └── user
│   └── services
│       └── user
├── docs
├── migrations
└── pkg
    ├── common
    ├── configz
    ├── graceful
    ├── middleware
    ├── redis
    ├── semconv
    ├── sql
    └── telemetry
```

> Fokus capaian utama mengadopsi Clean Architecture adalah menempatkan direktori Non-Business logic. Karena nantinya, Business Logic ditempatkan pada direktori inti _(core)_.

Penamaan dan penempatan direktori di atas memiliki tujuan dan fungsinya masing-masing, dan secara hierarki akan terbagi berdasarkan pola `root/directory/sub-directory/sub-sub-directory/...`. _Root directory_ merupakan direktori proyek _(project directory)_. Berikut aspek kunci dari direktori dan sub direktori proyek:

- `api` - semua _presentation layer_ untuk _API Endpoint_ dan _Handler_ ditempatkan di sini untuk memastikan jika konteks yang berhubungan dengan _layer API_ terpisah dari layer aplikasi dan infrastruktur.
    - `grpc` - direktori kode untuk _presentation layer_ yang menggunakan protokol gRPC.
    - `rest` - direktori kode untuk _presentation layer_ yang menggunakan protokol HTTP.
        - `controller` - _handler_ untuk endpoint yang menjadi jembatan antara _Persentation Layer (HTTP)_ dengan _Business Logic_.
        - `routes` - endpoint yang diimplementasi untuk RESTFul API ditempatkan pada direktori ini.
- `app` - memuat _construction code_ yang menginisasi logic business _(boostraping)_.
- `cmd` - kode-kode _business logic_ yang telah dibentuk pada layer aplikasi di direktori `app`, akan dijalankan dengan mode tertentu seperti RESTFul, RPC dan/atau Worker (dengan _Worker Pool_, _Fan Out_ atau _pattern_ Event-Driven lainnya).
    - `rest` - direktori untuk kode untuk menjalankan aplikasi dalam mode RESTFul.
    - `worker` - direktori untuk kode untuk menjalankan aplikasi dalam mode Slave/Worker.
- `config` - konfigurasi service ditempatkan pada direktori ini. Kode hanya memuat informasi struktur konfigurasi _(config structure)_.
- `core` - semua kode program yang berhubungan dengan _business logic_ ditempatkan pada direktori ini.
    - `dto` - _layer Data Transfer Object (DTO)_ dimanfaatkan sebagai struktur data yang menjadi jembatan antara _Presentation Layer_ dengan `Use Case Layer` yang dalam hal ini penamaan yang dipilih adalah `Service Layer`.
    - `entities` - struktur data pada _Persistent Layer_ dihubungkan dengan sebutan entitas _(entity)_. _Layer Entitiy_ merepresentasikan table dari sebuah database juga semua yang terkait dengan _Business Domain_ seperti struktur data _Aggregates_ dan _Value Objects_. Penyederhanaan menjadi landasan mengapa struktur data _Aggregates_ dan _Value Objects_ ditempatkan pada direktori `entities` dan tidak menutup kemungkinan adanya perubahan di masa mendatang.
    - `repositories` - direktori ini memuat kode akses ke _Persistent Database_ atau _Cache_.
    - `service` - kode _use-cases_ ditempatkan pada direktori ini.
- `docs` - direktori ini merupakan `generated directory` dari perintah `swag init` pada perintah `make [swagger | run | build]`.
- `migrations` - _sql script (*.sql)_ untuk _Data Definition Language (DDL)_ atau _Data Manimpulation Language (DML)_ ditempatkan pada direktori `migrations`.
- `pkg` - direktori yang ditujukan untuk menempatkan _reusable code or package_.
    - `common` - package yang memuat code atau fungsi umum seperti _RESTFul Body and Response data structure_, _number formatter_, dll.
    - `configz` - package untuk melakukan _load config values_ baik dari envar, vault, secret atau parameter store.
    - `graceful` - package untuk membungkus proses-proses agar dapat bekerja dalam mode _graceful_.
    - `middleware` - package yang berisikan _middleware_ atau _interceptor_ yang umum digunakan pada _services_.
    - `redis` - package untuk koneksi dan konfigurasi koneksi ke Redis.
    - `semconv` - package yang berisikan kesepakatan (convention) yang memiliki makna tertentu _(semantic)_ seperti penamaan key, error atau yang semisal.
    - `sql` - package untuk koneksi dan konfigurasi koneksi ke MySQL atau Postgres.
    - `telemetry` - package untuk pengaturan _Software Development Kit (SDK)_ OpenTelemetry.