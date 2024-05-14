## Step 1: Install Epel Releas dan Remi Repository
   * Install epel-release
     ```
     sudo dnf install epel-release -y
     ```

   * Kemudian install remi-release-9
     ```
     sudo dnf install https://rpms.remirepo.net/enterprise/remi-release-9.rpm
     ```

   * Cek versi php yang tersedia dalam repo remi-release-9 tersetbut
     ```
     sudo dnf module list php
     ```

   * Perhatikan yang ditandai merah merupakan versi php yang tersedia
     <br>![gambar1](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Multiple%20PHP%20dan%20Extension%20via%20Repository%20Remi/gambar1.png)
## Step 2: Install Instantclient

   * Kunjungi website [oracle](https://www.oracle.com/id/database/technologies/instant-client/linux-x86-64-downloads.html) untuk mendownload instantclient
     
   * Lalu download [oracle-instantclient-basic-21.12.0.0.0-1.el9.x86_64.rpm](https://download.oracle.com/otn_software/linux/instantclient/2112000/el9/oracle-instantclient-basic-21.12.0.0.0-1.el9.x86_64.rpm) dan [oracle-instantclient-devel-21.12.0.0.0-1.el9.x86_64.rpm](https://download.oracle.com/otn_software/linux/instantclient/2112000/el9/oracle-instantclient-devel-21.12.0.0.0-1.el9.x86_64.rpm)

   * Install instantclient basic dengan berikut
     ```
     sudo dnf install oracle-instantclient-basic-21.12.0.0.0-1.el9.x86_64.rpm
     ```

   * Install instantclient devel dengan berikut
     ```
     sudo dnf install oracle-instantclient-devel-21.12.0.0.0-1.el9.x86_64.rpm
     ```

## Step 3: Install php 7.4

   * Install php versi 7.4 dan php-fpm
     ```
     sudo dnf install php74 php74-php-fpm php74-php-oci8 php74-php-mysql
     ```
   * Buka file www.conf dengan menggunakan vi editor
     ```
     sudo vi /etc/opt/remi/php74/php-fpm.d/www.conf     
     ```

   * Karena kita menggunakan web server nginx maka kita rubah _**user = nginx**_ dan _**group = nginx**_ dan rubah **_listen = 127.0.0.1:9074_** jika sudah maka akan menjadi seperti di gambar berikut 
     <br>![gambar 2](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Multiple%20PHP%20dan%20Extension%20via%20Repository%20Remi/gambar2.png)

   * Buka port 9074 agar bisa digunakan oleh service php74-php-fpm
     ```
     sudo semanage port -a -t http_port_t -p tcp 9074
     ```

   * Jalankan service php74
     ```
     sudo systemctl start php74-php-fpm
     ```

   * Enable service php74
     ```
     sudo systemctl enable php74-php-fpm
     ```

   * Cek status service php74
     ```
     sudo systemctl status php74-php-fpm
     ```

   * Jika berjalan dengan baik maka status akan aktiv seperti di gambar berikut 
     <br>![gambar 3](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Multiple%20PHP%20dan%20Extension%20via%20Repository%20Remi/gambar3.png)


## Step 2: Install php 8.1

   * Install php versi 8.1 dan php-fpm
     ```
     sudo dnf install php81 php81-php-fpm php81-php-oci8 php81-php-mysql
     ```
   * Buka file www.conf dengan menggunakan vi editor
     ```
     sudo vi /etc/opt/remi/php81/php-fpm.d/www.conf     
     ```

   * Karena kita menggunakan web server nginx maka kita rubah _**user = nginx**_ dan _**group = nginx**_ dan rubah **_listen = 127.0.0.1:9081_** jika sudah maka akan menjadi seperti di gambar berikut 
     <br>![gambar 4](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Multiple%20PHP%20dan%20Extension%20via%20Repository%20Remi/gambar4.png)

   * Buka port 9081 agar bisa digunakan oleh service php81-php-fpm
     ```
     sudo semanage port -a -t http_port_t -p tcp 9081
     ```

   * Jalankan service php81
     ```
     sudo systemctl start php81-php-fpm
     ```

   * Enable service php81
     ```
     sudo systemctl enable php81-php-fpm
     ```

   * Cek status service php81
     ```
     sudo systemctl status php81-php-fpm
     ```

   * Jika berjalan dengan baik maka status akan aktiv seperti di gambar berikut 
     <br>![gambar 5](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Multiple%20PHP%20dan%20Extension%20via%20Repository%20Remi/gambar5.png)