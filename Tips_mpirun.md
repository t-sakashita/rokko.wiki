# mpirunの実行

OpenMPIでは、以下のように、オプション`--oversubscribe`を付ければ、hostfileが不要となる。
```bash
mpirun -np 4 --oversubscribe ./gather
```
