# Dev Log

Project Java yang dibangun dengan menggunakan project build Java Maven. 

## V 0.0.1 (10/11/2025)
- Menggunakan Maven Java sebagai build automation tool.
- Memasang beberapa library atau dependencies penting: 
  - [SQLite JDBC](https://mvnrepository.com/artifact/org.xerial/sqlite-jdbc), untuk database lokal. SQLite JDBC adalah pustaka untuk mengakses dan membuat file database SQLite di Java (termasuk pustaka asli)
  - [Moneta JSR 345](https://mvnrepository.com/artifact/org.javamoney/moneta),  menyediakan API untuk merepresentasikan, memindahkan, dan melakukan kalkulasi komprehensif dengan Uang dan Valuta Asing. Modul ini mengimplementasikan JSR 354.
  - [Gson](https://mvnrepository.com/artifact/com.google.code.gson/gson), Gson adalah pustaka Java yang dapat digunakan untuk mengonversi Objek Java menjadi representasi JSON-nya. Gson juga dapat digunakan untuk mengonversi string JSON menjadi objek Java yang setara.
  - [JFreeChart](https://mvnrepository.com/artifact/org.jfree/jfreechart), JFreeChart adalah pustaka kelas yang ditulis dalam Java untuk membuat bagan. Dengan memanfaatkan Java2D API, JFreeChart mendukung berbagai jenis bagan, termasuk bagan batang, bagan pai, bagan garis, plot XY, plot deret waktu, bagan Sankey, dan banyak lagi.
  - [Flatlaf](https://mvnrepository.com/artifact/com.formdev/flatlaf), untuk UI dengan tampilan yang mirip seperti Intellij dan beberapa produkan Jetbrains.
  - [LLogback Classic Module](https://mvnrepository.com/artifact/ch.qos.logback/logback-classic), Implementasi API SLF4J untuk Logback, kerangka kerja pencatatan yang andal, generik, cepat, dan fleksibel.
  - [SLF4J API Module](https://mvnrepository.com/artifact/org.slf4j/slf4j-api), API untuk SLF4J (The Simple Logging Facade for Java) yang berfungsi sebagai fasad atau abstraksi sederhana untuk berbagai kerangka kerja pencatatan, yang memungkinkan pengguna akhir untuk memasukkan kerangka kerja pencatatan yang diinginkan pada waktu penerapan.
  - [Guava: Google Core Libraries](https://mvnrepository.com/artifact/com.google.guava/guava), Guava adalah kumpulan library inti dan ekstensi yang berisi berbagai *utility class*, koleksi buatan Google, kelas untuk operasi I/O, dan masih banyak lagi.
  - [JBCrypt](https://mvnrepository.com/artifact/org.mindrot/jbcrypt), Hashing password bergaya **OpenBSD** menggunakan algoritma Blowfish untuk Java.
  - [JUnit Jupiter Engine](https://mvnrepository.com/artifact/org.junit.jupiter/junit-jupiter-engine), unit testing framework untuk Java yang menyediakan infrastruktur berbasis anotasi dan assertion guna mengotomatisasi eksekusi, verifikasi, serta isolasi unit kode (biasanya kelas atau metode) dalam proses pengujian terprogram yang deterministik.

Well, beberapa library standard Java mungkin sudah menyediakan apa yang dibutuhkan, tadi tidak ada salahnya untuk menambahkan beberapa libary tambahan. Dengan Maven, cukup pasang dependencies di POM, IYKWIM. 