## Step 1: Install php 7.4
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
     <br>![gambar1](https://kawanerror.my.id/category/viral/feed/)

   * Install php versi 7.4 dan php-fpm
     ```
     sudo dnf install php74 php74-php-fpm
     ```
   * Buka file www.conf dengan menggunakan vi editor
     ```
     sudo vi /etc/opt/remi/php74/php-fpm.d/www.conf     
     ```

   * Karena kita menggunakan web server nginx maka kita rubah _**user = nginx**_ dan _**group = nginx**_ dan rubah **_listen = 127.0.0.1:9074_** jika sudah maka akan menjadi seperti di gambar berikut 
     <br>![gambar 2](https://kawanerror.my.id/category/viral/feed/)


## Step 2: Instalasi nodeJS 16

   * Extract file hasil download nodejs 16 yaitu file node-v16.20.2-linux-x64.tar.gz arahkan ke folder /usr/local/node/
     ```
     sudo tar -zxf node-v16.20.2-linux-x64.tar.gz -C /usr/local/node/
     ```
   * Maka hasil extract akan berada dalam folder /usr/local/node/
   * Rename folder hasil extract node-v16.20.2-linux-x64.tar.gz menjadi node16
     ```
     sudo mv /usr/local/node/node-v16.20.2-linux-x64 /usr/local/node/node16
     ```

   * Hapus file node-v16.20.2-linux-x64.tar.gz yang sudah diextract
     ```
     sudo rm node-v16.20.2-linux-x64.tar.gz
     ```

## Step 3: Instalasi nodeJS 18

   * Extract file hasil download nodejs 18 yaitu file node-v18.20.2-linux-x64.tar.gz arahkan ke folder /usr/local/node/
     ```
     sudo tar -zxf node-v18.20.2-linux-x64.tar.gz -C /usr/local/node/
     ```
   * Maka hasil extract akan berada dalam folder /usr/local/node/
   * Rename folder hasil extract node-v18.20.2-linux-x64.tar.gz menjadi node16
     ```
     sudo mv /usr/local/node/node-v18.20.2-linux-x64 /usr/local/node/node18
     ```

   * Hapus file node-v18.20.2-linux-x64.tar.gz yang sudah diextract
     ```
     sudo rm node-v18.20.2-linux-x64.tar.gz
     ```

## Step 4: Testing

   * coba testing dengan menjalankan perintah berikut:
     ```
     /usr/local/node/node16/bin/node -v
     ```

     ```
     /usr/local/node/node18/bin/node -v
     ```