# 固有値ソルバのインストールされているコンピュータとそのインストール場所

| library   | version | mac | centos | gcc49 | clang34 | phi | psi | kashiwa | maki | oakleaf | k    | 
|-----------|---------|-----|--------|-------|-------- |-----|-----|---------|------|---------|------|
| ScaLAPACK | 2.0.2   | ○   | rpm    | rpm   |         | mkl | mkl | mkl     | SSL2 | SSL2    | SSL2 |
| Elemental | 0.84-p1 | ○   | ×      | ○     |         | ×   | ×   | ×       | ×    | ×       | ×    |
| ELPA      | 201305  | ○   | ○      | ×     |         | ○   | ○   | ○       | ○    |         |      |
| EigenExa  | 2.2a    | ○   | ○      |       |         | ○   | ○   | ○       |      |         |      |
| PETSc     | 3.4.2   |     |        |       |         |     |     |         |      |         |      |
| PETSc     | 3.5.2   | ○   | ○      |       |         | ○   | ○   | ○       |      |         |      |
| SLEPc     | 3.4.2   |     |        |       |         |     |     |         |      |         |      |
| SLEPc     | 3.5.1   | ○   | ○      |       |         | ○   | ○   | ○       |      |         |      |
| Anasazi   | 11.10.2 | ○   | ○      |       |         | ○   | ○   | ○       |      |         |      |

* mac: Mac OS X + GCC 4.8 (mac-veclib): /opt/rokko
* clang34: Mac OS X + calng 3.4 (mac-veclib): /opt/rokko
* centos: CentOS 6 + GCC 4.4 (centos): /opt/rokko
* gcc49: CentOS 6 + GCC 4.9 (gcc49): /opt/rokko
* phi: phi.aics.riken.jp Redhat-6.5 + icc-15 (intel-mkl): /opt/nano/rokko
* psi: psi.issp.u-tokyo.ac.jp icc-12 (intel-mkl): /opt/nano/alps/rokko
* kashiwa: kashiwa.issp.u-tokyo.ac.jp icc-13 (intel-mkl): /home/issp/materiapps/rokko
* maki: maki.issp.u-tokyo.ac.jp (fx10): /global/app/materiapps/rokko
* oakleaf: oakleaf-fx.cc.u-tokyo.ac.jp (fx10): /group/gc25/share/rokko
* k: k.aics.riken.jp (fx10): /opt/spire/alps/rokko