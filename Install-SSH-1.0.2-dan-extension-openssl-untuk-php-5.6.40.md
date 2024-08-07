## Install SSH 1.0.2

   * Download openssl:
     ```
     wget https://www.openssl.org/source/openssl-1.0.2u.tar.gz
     ```

   * Extract openssl:
     ```
     tar -xzf openssl-1.0.2u.tar.gz
     ```

   * masuk ke folder hasil extract openssl:
     ```
     cd openssl-1.0.2u
     ```

   * jalankan config dan untuk prefix arahkan ke lokasi yang diinginkan
     ```
     sudo ./config --prefix=/usr/local/openssl-1.0.2
     ```

   * jalankan make
     ```
     sudo make
     ```

   * jalankan make install
     ```
     sudo make install
     ```

## Step 2: Installasi extension OPENSSL pada php-5.6.40

   * Masuk ke folder hasil extract PHP (contohnya php-5.6.40)

     ```
     cd php-5.6.40
     ```

   * Masuk ke folder ext/openssl

     ```
     cd ext/openssl
     ```

   * Buat file config.m4 dari file config0.m4 (jika file config.m4 tidak ada)

     ```
     sudo cp config0.m4 config.m4
     ```

   * Lakukan phpize dengan perintah

     ```
     sudo /usr/local/php56/bin/phpize
     ```

   * Lakukan configure

     ```
     sudo ./configure --with-php-config=/usr/local/php56/bin/php-config
     ```

   * Lakukan make
     ```
     sudo make
     ```

   * Lakukan make install
     ```
     sudo make install
     ```

   * Maka akan menghasilkan output seperti berikut
     ![gambar 3](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20PHP%20Extension%20MSQLND%2C%20MYSQLI%2C%20OPENSSL%2C%20PDO_MYSQL%2C%20XSL/gambar3.png)

   * Perhatikan bagian yang ditandai merah merupakan folder hasil installasi OPENSSL (sesuaikan dengan output masing-masing)

   * Buka file php.ini (cara install php klik [disini](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/wiki/Installasi-Multiple-PHP-pada-Nginx)) dalam hal ini saya menggunakan php versi 5.6.40 dengan lokasi file php.ini berada pada /usr/local/php56/lib/php.ini
     ```
     sudo vi /usr/local/php56/lib/php.ini
     ``` 

   * Cari bagian extension_dir kemudian rubah isinya lokasi folder dimana lokasi output hasil make install openssl pada gambar diatas yang ditandai merah sesuaikan dengan output masing-masing. Atau jika belum ada extension_dir maka tambahkan. Perhatikan juga jangan sampai diawali tanda ; di sebelum extension_dir
     ```
     extension_dir = "/usr/local/php56/lib/php/extensions/no-debug-non-zts-20131226/"
     ```
   
   * Cari bagian extension=openssl.so hilangkan tanda ; jika diawali tanda ; atau jika belum ada tambahkan manual baris berikut
     ```
     extension=openssl.so
     ```
   * Kemudian simpan
    
   * Kemudian restart nginx
     ```
     sudo service nginx restart
     ```

   * Kemudian restart php dalam hal ini saya menggunakan php56 (sesuaikan dengan versi php masing-masing)
     ```
     sudo service php56-fpm restart
     ```
