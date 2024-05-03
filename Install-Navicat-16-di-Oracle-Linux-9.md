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

  * Script untuk reset trial navicat
  * Buat file baru dan letakan di directory home dengan perintah berikut
    ```
    sudo vi /home/reset-trial-navicat.sh
    ```
  
  * tuliskan skrip berikut
    ```
    #!/bin/bash

    # Author: NakamuraOS
    # https://github.com/nakamuraos
    # Latest update: 30/03/2022
    # Tested on Navicat 15.x, 16.x on Linux

    RED="\e[1;31m"
    ENDCOLOR="\e[0m"

    echo -e "${RED}"
    echo -e "======================================="
    echo -e "|           !!! WARNING !!!           |"
    echo -e "======================================="
    echo -e "| All data can be destroy.            |"
    echo -e "| Always backup before continue.      |"
    echo -e "======================================="
    echo -e "${ENDCOLOR}"

    echo "Reset trial & clear all data settings."
    read -p "Are you sure? (Y/n) " -n 1 -r
    echo
    if [[ $REPLY =~ ^[Yy]$ ]]
    then
      echo "Cleaning..."
      # Backup
      cp ~/.config/dconf/user ~/.config/dconf/user.bk
      cp ~/.config/navicat/Premium/preferences.json ~/.config/navicat/Premium/preferences.json.bk
      # Clear data in dconf
      dconf reset -f /com/premiumsoft/navicat-premium/
      # Remove data fields in config file
      sed -i -E 's/,?"([A-Z0-9]+)":\{([^\}]+)},?//g' ~/.config/navicat/Premium/preferences.json
      # Done
      echo "Done."
    else
      echo "Aborted."
    fi
    ```

  * Kemudian simpan dan set file reset-trial-navicat.sh menjadi executable dengan cara
    ```
    sudo chmod +x /home/reset-trial-navicat.sh
    ```

  * Jalankan script tersebut setiap kali trial habis
    ```
    /home/reset-trial-navicat.sh
    ```
  
