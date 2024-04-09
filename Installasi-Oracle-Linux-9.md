# Installasi Oracle Linux 9
***
* Download Iso Installer Oracle Linux 9.3 -> [Download](https://yum.oracle.com/oracle-linux-isos.html)

* Buat file iso tersebut menjadi usb bootable installer atau DVD bottable installer

* Lakukan Booting Komputer melalui bootable yang telah dibuat

* Selanjutnya ikuti langkah berikut

  * Pilih "Install Oracle Linux 9.3.0" kemudian Enter
     * ![gambar 1](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar1.png)

  * Pilih bahasa pada saat instalasi berlangsung _(dalam hal ini saya menggunakan English US)_ kemudian pilih Continue
     * ![gambar 2](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar2.png)

  * Pilih "Installation Destination" untuk mendefinisikan oracle linux 9 akan diinstall di disk mana dan untuk melakukan partisi
     * ![gambar 3](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar3.png)

  * Pada bagian ini anda diminta untuk menentukan lokasi dimana oracle linux 9 akan diinstalasi dan membuat partisi dalam hal ini saya pilih "Automatic" kemudian pilih "Done"
     * ![gambar 4](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar4.png)

  * Pilih "Software Selection" untuk menentukan jenis Os Oracle Linux 9 yang akan diinstall
     * ![gambar 5](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar5.png)

  * Pada bagian "Base Environment" silahkan pilih jenis Os Oracle Linux 9 yang akan diinstal, pada bagian "Additional software for Selected Environment" silahkan pilih software apa saja yang di perlukan atau boleh juga dipilih semua dan dalam hal ini saya memilih Base Environment -> Workstation serta memili semua Additional Software. Kemudian pilih "Done"
     * ![gambar 6](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar6.png)

  * Selanjutnya Pilih "Time & Date" untuk melakukan setting timezone
     * ![gambar 7](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar7.png)

  * Atur timezone sesuai lokasi lalu pilih "Done"
     * ![gambar 8](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar8.png)

  * Selanjutnya Pilih "Root Password" untuk melakukan setting password user root
     * ![gambar 9](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar9.png)

  * Atur Password untuk user root lalu pilih "Done"
     * ![gambar 10](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar10.png)

  * Selanjutnya Pilih "User Creation" untuk membuat user baru
     * ![gambar 11](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar11.png)

  * Atur Password untuk user root lalu pilih "Done"
     * ![gambar 12](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar12.png)

  * Pilih "Begin Installation" lalu tunggu proses installasi selesai
     * ![gambar 13](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar13.png)

     * ![gambar 14](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar14.png)

  * Pilih "Reboot System"
     * ![gambar 15](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar15.png)

  * Lalu restart Komputer dan cabut usb bootable atau DVD bootable kemudian booting via Hardisk/SSD

  * Kemudian Tampil layar login. silahkan login sesuai user yang telah dibuat saat installasi
     * ![gambar 16](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar16.png)

  * Kemudian Tampil seperti gambar dibawah ini. Kemudian pilih "No Thanks" proses instalasi Oracle Linux 9 selesai
     * ![gambar 17](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar17.png)

* Kemudian untuk melakukan update sistem Oracle Linux 9 harus dilakukan dari user root atau user dengan akses sudo secara defaut ketika kita membuat user saat instalasi tidak memiliki akses sudo. Untuk membuat user tertentu memiliki akses sudo maka silahkan logout dan login dengan user root.

* Kemudian ketikan perintah berikut pada terminal untuk memberikan akses sudo pada user tertentu. (dalam contoh ini saya memberikan akses sudo pada user erwin yang telah saya buat saat proses instalasi.
  ```
  usermod –a –G wheel erwin
  ``` 

* Selanjutnya untuk mengupdate sistem Oracle Linux 9 silahkan login sebagai root atau user dengan akses sudo kemudian buka terminal dan jalankan update dan jika diminta memasukan password maka masukan password user yang digunakan
  ```  
  sudo dnf update
  ```

* Kemudian untuk menambahkan minimise dan maximise install gnome-tweaks
  ```
  sudo dnf install gnome-tweaks
  ```

* Lalu jalankan gnome-tweaks
  ```
  gnome-tweaks
  ```

* Pilih "Continue"
  * ![gambar 18](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar18.png)

* Pilih "Window Titlebars"
  * ![gambar 19](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar19.png)

* Atifkan togle Maximise dan Minimise lalu pilih "close"
  * ![gambar 20](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Installasi%20Oracle%20Linux%209/gambar20.png)

***
Selesai sudah Tutorial Installasi Oracle Linux 9