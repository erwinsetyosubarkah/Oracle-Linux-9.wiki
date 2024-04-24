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
    sudo mount -o loop ~/Desktop/navicat6-premium-en.appimage ~/Desktop/navicat16-premium-en
    ```

  * Copy hasil mounting ke forlder installasi
    ```
    cp -r ~/Desktop/navicat16-premium-en /usr/local/navicat
    ```

  * lakukan unmount
    ```
    sudo umount ~/Desktop/navicat16-premium-en
    ```

  * hapus folder mount
    ```
    sudo rm -rf ~/Desktop/navicat16-premium-en
    ```