# Install KDE Plasma di Oracle Linux 9

* Menginstal lingkungan desktop KDE cukup mudah. Mulailah dengan membuka terminal baris perintah dan mengetikkan perintah dnf berikut. Disarankan juga untuk memastikan sistem Anda benar-benar mutakhir sebelum menginstal GUI.
  ```
  sudo dnf -y update && sudo dnf -y upgrade
  ``` 

* Setelah instalasi selesai silahkan cek group "KDE Plasma Workspaces":
  ```
  sudo dnf group info "KDE Plasma Workspaces"
  ``` 

* Jika menampilkan seperti gambar dibawah ini, berarti group "KDE Plasma Workspaces" belum tersedia.
  * ![gambar 1](https://github.com/erwinsetyosubarkah/Oracle-Linux-9/blob/main/Images/Install%20KDE%20Plasma%20di%20Oracle%20Linux%209/gambar1.png)

* Silahkan lakukan installasi Fedora epel repository:
  ```
  sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
  ``` 

* Enable repository CRB ( Code Ready Builder )
  ```
  sudo dnf config-manager --enable ol9_codeready_builder
  ```

* Lakukan upgrade sistem
  ```
  sudo dnf -y upgrade
  ```

* Selanjutnya lakukan proses install "KDE Plasma Workspaces"
  ```
  sudo dnf groupinstall -y "KDE Plasma Workspaces"
  ```

* Setelah itu, Anda dapat me-reboot sistem Fedora Linux Anda dan memuatnya ke lingkungan desktop KDE Plasma yang baru Anda instal.
  ```
  sudo reboot
  ``` 
