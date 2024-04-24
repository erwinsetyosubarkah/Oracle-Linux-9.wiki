# Install Navicat
  * Buat direktori untuk mounting navicat
    ```
    sudo mkdir ~/Desktop/navicat16-premium-en
    ```

  * Buat direktori untuk mounting navicat
    ```
    sudo mkdir /usr/local/navicat
    ```

  * Lakukan Mount appimage file navicat
    ```
    sudo mount -o loop navicat16-premium-en.appimage ~/Desktop/navicat16-premium-en
    ```

  * Copy hasil mounting ke forlder installasi
    ```
    sudo cp -r ~/Desktop/navicat16-premium-en /usr/local/navicat
    ```

  * lakukan unmount
    ```
    sudo umount ~/Desktop/navicat16-premium-en
    ```

  * hapus folder mount
    ```
    sudo rm -rf ~/Desktop/navicat16-premium-en
    ```

  * Buat symlink
    ```
    sudo ln -s /usr/local/navicat/navicat16-premium-en/AppRun /usr/bin/navicat
    ```

  * buka file navicat.desktop
    ```
    sudo vi /usr/local/navicat/navicat16-premium-en/navicat.desktop
    ```

  * ubah isi dari **_Icon=_** menjadi berikut kemudian simpan
    ```
    usr/local/navicat/navicat16-premium-en/navicat-icon.png
    ```

  * Buat symlink untuk desktop icon
    ```
    sudo ln -s /usr/local/navicat/navicat16-premium-en/navicat.desktop /usr/share/applications/navicat.desktop
    ```