# 固有値解法とソルバ

* 固有値問題の解法(Eigenvalue Algorithm)
    * 三重対角行列に対する固有値問題の解法: [二分法](Bisection), [QR法](QR), [MR3](MR3), [分割統治法+QR法](DC)
    * 密行列の直接対角化: [Jacobi法](Jacobi)
    * 密行列の三重対角化: [Householder法](Householder)
    * 疎行列の直接対角化: [べき乗法](Power), [逆べき乗法](InversePower), [レイリー商反復法](RayleighQuatiants), [Jacobi-Davidson法](JacobiDavidson), [LOBPCG](LOBPCG), [Krylov-Schur法](KrylovSchur)
    * 疎行列の三重対角化: [Lanczos法](Lanczos), [Arnoldi法](Arnoldi), リスタート付きLanczos法(RestartLanczos), [Thick-restart Lanczos](ThikRestartLanczos)
    * その他の方法: [Sakurai-Sugiura法](SakuraiSugiura)

* 固有値ソルバ(Eigensolver, Eigenvalue Problem Solver): 固有値問題の解法の実装

* 固有値ソルバライブラリ(Eigensolver Library): 固有値ソルバのみの集合体
    * [EigenExa](EigenExa)
    * [ELPA](ELPA)
    * [IETL](IETL)

* 線形計算ライブラリ(Linear Algebra Library): 固有値ソルバや他の連立方程式ソルバの集合体
    * [Apple VecLib](VecLib)
    * [ARPACK](ARPACK)
    * [BLOPEX](BLOPEX)
    * [Eigen3](Eigen3)
    * [Elemental](Elemental)
    * [Fujitsu SSLII](SSLII)
    * [Intel MKL](MKL)
    * [Netlib LAPACK](LAPACK)
    * [Netlib ScaLAPACK](ScaLAPACK)
    * [SLEPc](SLEPc)
    * [Trilinos](Trilinos)

* 厳密対角化パッケージ(Exact Diaognalization Package)
    * [ALPS](ALPS)
    * [KOBEPACK](KOBEPACK)
    * [SPINPACK](SPINPACK)
    * [TITPACK2](TITPACK2)