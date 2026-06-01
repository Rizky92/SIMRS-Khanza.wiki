Untuk menjalankan projek, pastikan aplikasi-aplikasi ini sudah terinstall dengan baik.  

- [Apache HTTP Server](https://httpd.apache.org/download.cgi) atau [Nginx](https://nginx.org/en/docs/install.html) <sup>[\[1\]](#note_1)</sup>  
- [MariaDB ^10](https://mariadb.org/download) <sup>[\[1\]](#note_1)[\[2\]](#note_2)</sup>  
- [PHP ^8.2](https://www.php.net/downloads.php) <sup>[\[1\]](#note_1)[\[3\]](#note_3)</sup>  
- [Apache NetBeans ^27](https://netbeans.apache.org/front/main/download/nb27/) <sup>[\[4\]](#note_4)</sup>  
- [Liberica JDK 17](https://github.com/bell-sw/Liberica/releases?q=17.0&expanded=true)  
- [Jaspersoft Studio 6.8.0](https://drive.google.com/file/d/1l2jNOd7gqmpQK_7NZBNxmUBLI7IwwKQ3/view?usp=drive_link)  
- Library yang digunakan bisa di [download disini](https://drive.google.com/drive/folders/1bLKuw8l9k5ElC5dxxlrXijACPLtNmCTg?usp=sharing)  

> [!NOTE]
> 1. <div id="note_1"></div>Apabila anda menggunakan Windows, bisa menggunakan <a href="https://drive.google.com/file/d/1jQd3j16X_fFfS9Sq-7okpdBBD5ng78K_/view?usp=drive_link">XAMPP</a> sebagai pengganti self-build stack.
> 2. <div id="note_2"></div>Per 2026-06-01, versi MariaDB terbaru adalah MariaDB 13, namun projek ini belum diuji coba menggunakan MariaDB terbaru.
> 3. <div id="note_3"></div>Per 2026-06-01, versi PHP terbaru adalah PHP 8.5, namun projek ini belum diuji coba menggunakan PHP terbaru.
> 4. <div id="note_4"></div>Per 2026-06-01, versi Apache Netbeans terbaru adalah Netbeans 30. Projek ini sudah diuji coba menggunakan Apache Netbeans terbaru, namun agar bisa berjalan dengan baik, Apache Netbeans perlu dijalankan pada Java Runtime ^24.

Setelah aplikasi terkait diinstall, bisa dilanjutkan dengan mengikuti step-step berikut.

# 1. Clone repository.  
```bash
git clone https://github.com/Rizky92/simrs-khanza.git --branch=custom "simrs-khanza-smc"
```

> [!NOTE]
> Gunakan flag `--depth=1` setelah `--branch=custom` apabila proses cloning lambat / kendala internet.  
> ```bash
> git clone https://github.com/Rizky92/simrs-khanza.git --branch=custom --depth=1 "simrs-khanza-smc"
> ```

# 2. Arsip Library
Download [Arsip Library](https://drive.google.com/drive/folders/1bLKuw8l9k5ElC5dxxlrXijACPLtNmCTg?usp=sharing) yang digunakan oleh projek ini karena ada beberapa perbedaan dengan library bawaan SIMRS Khanza. Kemudian extract arsip librarynya.  

> [!WARNING]
> Jangan **TUMPANG TINDIH** folder library ini dengan kumpulan library original SIMRS Khanza!  
> 
> Pastikan gunakan folder yang berbeda.  

Setelah clone selesai dan library sudah diextract, masuk ke folder projek, kemudian buka file `nbproject/project.properties` menggunakan text editor kemudian cari `path.file-reference`. Ganti nilai ini dengan path ke folder tempat library di extract.  
![path.file-reference di file project.properties](https://raw.githubusercontent.com/Rizky92/SIMRS-Khanza/refs/heads/custom/docs/Screenshot_27.png)

# 3. Setup Java Platform
Buka projek dalam Apache NetBeans, kemudian buka properties. Pada bagian library, pastikan `Java Platform` menggunakan [Liberica JDK 17](https://github.com/bell-sw/Liberica/releases?q=17.0&expanded=true).  
![Java Platform menggunakan Liberica JDK 17](https://raw.githubusercontent.com/Rizky92/SIMRS-Khanza/refs/heads/custom/docs/Screenshot_25.png)  

> [!NOTE]
> Apabila opsi "Liberica JDK 17" tidak ada, silahkan tambahkan dulu sebagai `Java Platform`. Cara menambahkan `Java Platform` bisa dilihat [disini](https://raw.githubusercontent.com/Rizky92/SIMRS-Khanza/refs/heads/custom/docs/menambah-jdk.md).  

# 4. Import Struktur Database
Import `sik.sql` ke database bernama `sik`. Pastikan database dalam keadaan ***KOSONG***. Apabila database belum ada, silahkan buat terlebih dahulu.  
```bash
mysql -u root sik < sik.sql
```

Import `sik_modif.sql` ke database bernama `sik`. Ini akan memasukkan semua tambahan dan perubahan pada table `sik`.  
```bash
mysql -u root sik < sik_modif.sql
```

Import table `sik_bridging_eklaim.sql` dan `sik_bridging_satusehat.sql` ke database `sik`. Ini akan memasukkan semua data master tambahan yang sebelumnya diimport dari `sik_modif`.
```bash
mysql -u root sik < sik_bridging_eklaim.sql
mysql -u root sik < sik_bridging_satusehat.sql
```

# 5. Setup Pengaturan Projek
Dalam folder projek, masuk ke folder `setting`, copy file `database.xml.example` di tempat menjadi `database.xml`.  
![Copy file database.xml.example menjadi database.xml di folder yang sama](https://raw.githubusercontent.com/Rizky92/SIMRS-Khanza/refs/heads/custom/docs/Screenshot_28.png)

# 6. Setup Report
Install [Jaspersoft Studio 6.8.0](https://drive.google.com/file/d/1l2jNOd7gqmpQK_7NZBNxmUBLI7IwwKQ3/view?usp=drive_link). Setelah instalasi selesai, buka Jaspersoft Studio, kemudian masuk ke menu `File > Import` dan pilih `Project from Folder or Archive`.  
![Import folder report di Jaspersoft Studio](https://raw.githubusercontent.com/Rizky92/SIMRS-Khanza/refs/heads/custom/docs/Screenshot_29.png)  
![Pilih "Project from Folder or Archive"](https://raw.githubusercontent.com/Rizky92/SIMRS-Khanza/refs/heads/custom/docs/Screenshot_30.png)

Pilih `Directory`, kemudian arahkan ke folder `report` dalam folder projek SIMRS Khanza. Lalu klik `Finish`.  
![Pilih Directory dan arahkan ke folder report](https://raw.githubusercontent.com/Rizky92/SIMRS-Khanza/refs/heads/custom/docs/Screenshot_31.png)

Setelah projek `report` terbuka, klik kanan `report` dan pilih `Compile Report`.  
![Compile Report](https://raw.githubusercontent.com/Rizky92/SIMRS-Khanza/refs/heads/custom/docs/Screenshot_32.png)

# 7. Test Run Projek
Kembali ke NetBeans. Pastikan projek sudah tidak ada tanda warning. Kemudian klik kanan lalu pilih `Run`.  
![Run project](https://raw.githubusercontent.com/Rizky92/SIMRS-Khanza/refs/heads/custom/docs/Screenshot_33.png)
