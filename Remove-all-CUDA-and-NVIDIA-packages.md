    # Clear all packages and related files
    sed '/nvidia/d' /etc/apt/sources.list > .tmp_sources_list
    cp .tmp_sources_list /etc/apt/sources.list
    rm .tmp_sources_list
    rm /etc/apt/sources.list.d/cuda.list*
    rm /etc/apt/sources.list.d/nvidia-*
    apt update
    apt remove --fix-broken --purge -y libcuda* cuda-* libnvidia-* nvidia-*
    apt autoremove -y
    