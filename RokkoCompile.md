# Rokkoのコンパイル

##「cmakeを実行するスクリプト」を生成

rokko/misc/cmake-generatorの中にあるpythonスクリプトであるcmake-configを用いる．
build.conf 使用するコンパイラコマンド等を記す．
build-rokko.conf　Rokkoで使用する固有値ソルバ等を指定する．

###build-rokko.conf
    [option]
    SCALAPACK_LIB: "-lmkl_scalapack_lp64 -lmkl_blacs_intelmpi_lp64 -mkl=parallel"
    ELEMENTAL_DIR: /opt/nano/rokko
    EIGEN_EXA_LIB: /opt/nano/rokko
    ELPA_LIB: /opt/nano/rokko
    TRILINOS_PREFIX: /opt/nano/rokko
    CMAKE_BUILD_TYPE: Debug
    CMAKE_INSTALL_PREFIX: $HOME/rokko_install

実行方法
rokkoのmiscディレクトリにあるpythonスクリプトcmake-configを以下のように実行する：

    ./cmake-config rokko ~/development/rokko
    cd rokko
    make