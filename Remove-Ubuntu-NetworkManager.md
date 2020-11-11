    sudo systemctl stop NetworkManager.service
    sudo systemctl disable NetworkManager.service
    sudo systemctl stop NetworkManager-wait-online.service
    sudo systemctl disable NetworkManager-wait-online.service
    sudo apt-get remove --purge -y network-manager network-manager-gnome network-manager-pptp
    sudo apt-get autoremove --purge