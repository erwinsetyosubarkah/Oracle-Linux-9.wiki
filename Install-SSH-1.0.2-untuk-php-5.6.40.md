# Install SSH 1.0.2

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

