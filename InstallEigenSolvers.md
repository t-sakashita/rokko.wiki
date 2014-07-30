# 固有値ソルバのインストール


## MAC ports

    sudo port install openBLAS
    sudo port install scalapack

デフォルトのMPIの確かめ方
$ which mpicxx
/opt/local/bin/mpicxx

$ ls -la /opt/local/bin/mpicxx
lrwxr-xr-x  1 root  admin  35  7 15 22:21 /opt/local/bin/mpicxx@ -> /opt/local/bin/mpicxx-openmpi-gcc48

###PETScとSLEPcのインストール
    sudo port install petsc +openmpi
