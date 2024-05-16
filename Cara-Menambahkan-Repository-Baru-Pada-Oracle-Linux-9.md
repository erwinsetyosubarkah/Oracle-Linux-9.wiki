  * Sebagai contoh kita akan menambahkan repository OracleLinux-OL9-Developer (untuk melihat repository apa saja yang bisa ditambahkan pada Oracle Linux 9 silahkan lihat [disini](https://yum.oracle.com/oracle-linux-9.html))

  * Pertama buatlah sebuah file /etc/yum.repos.d/OracleLinux-OL9-Developer.repo
     ```
     sudo vi /etc/yum.repos.d/OracleLinux-OL9-Developer.repo
     ```

  * Tambahkan konten berikut pada file tersebut
     ```
     [OracleLinux-OL9-Developer]
     name=Oracle Linux 9 (x86_64) Development
     baseurl=https://yum.oracle.com/repo/OracleLinux/OL9/developer/x86_64/
     gpgkey=/etc/pki/rpm-gpg/oracle-linux-release-el8.key
     enabled=1
     gpgcheck=1
     ```

  * Reload daftar paket yum:
     ```
     sudo dnf makecache
     ```

  * Verifikasi bahwa repository telah ditambahkan dengan benar:
     ```
     sudo dnf repolist
     ```
  * Anda harus melihat repository **_OracleLinux-OL9-Developer_** terdaftar.
  * Sekarang Anda dapat menginstal perangkat lunak dari repository Oracle Linux 9 (x86_64) Development.
  * Contoh : 
    ```
    sudo dnf install VirtualBox-6.1-6.1.36_152435_el9-1.x86_64
    ```