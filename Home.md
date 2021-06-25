Welcome to the Rokko wiki!

## 固有値ソルバのインストール
* [固有値ソルバのインストールされているコンピュータとそのインストール場所](https://docs.google.com/spreadsheet/pub?key=0Aj5PAnoVBnOedGlXVVUwMm1VeEVoVlJIWVdOYjRaU2c&single=true&gid=3&output=html)
* [MKL版ScaLAPACKのインストール](wiki/MKLScaLAPACKInstall)
* [ELPAのコンパイル](wiki/ELPACompile)
* アーキテクチャごとのTips
  * [Mac](wiki/MacSolverInstall)
  * [FX10](wiki/FX10SolverInstall)
  * [Intel](wiki/IntelSolverInstall)
* [Rokko付属の固有値ソルバのインストールスクリプトの使い方](wiki/RokkoEigensolverInstallScripts)

## 必須ライブラリのインストール
* [（不要）Boostのダウンロード](wiki/DownloadingBoost)（ヘッダファイルもインストールも不要）
* [Python関連のインストール](wiki/InstallingPython)

## Rokkoのビルド
* [動作確認をしたアーキテクチャ](wiki/AvailableArchitectures)
* [Rokkoをclone（ダウンロード）する](wiki/RokkoDownload)
* [Rokkoのコンパイル方法](wiki/RokkoCompile)
* Rokko付属のCMake生成スクリプトを用いたコンパイル
  * [手順](wiki/RokkoCMakeGeneratorUsage)
  * アーキテクチャごとの例
     * [Mac](wiki/MacRokkoInstall)
     * [FX10](wiki/FX10RokkoInstall)
     * [Intel](wiki/IntelRokkoInstall)

## 制限事項（Known issue）
* [任意のコミュニケータでの使用](wiki/KnownIssue_ArbitraryMPICommunicator)

## チュートリアル
* チュートリアル資料  
  PDFファイル: http://sf.net/projects/rokko-tutorial/files/  
  LaTeXソース: http://github.com/cmsi/rokko-tutorial/
* [引用について](wiki/RokkoCitation)
* [RokkoのPython binding](wiki/RokkoPythonBinding)
* [Rokkoコーディングルール](wiki/CodingRule)
* [ソルバ使用上の注意](wiki/NoticeOnUsingSolvers)

## 固有値解法の情報
* [固有値解法とソルバ](wiki/EigenvalueAlgorithms)
* [密行列の対角化関数の入出力](wiki/DenseIO)
* [ソルバの互換性について](wiki/SolverCompatibility)
* [未整理情報](wiki/UnorderedInfo)
* [テスト行列](wiki/TestMatrix)

## Rokko開発者向け情報
* [Rokkoのデザインの検討](wiki/RokkoInterfaceDiscussion)
* [Rokkoの組み込み対象](wiki/RokkoCollaboration)
* [Rokkoのベンチマーク方法](wiki/RokkoBenchmark)
* [Rokkoのデバッグルーチン](wiki/RokkoDebugRoutine)
* [未整理（Rokko開発者向け情報）](wiki/InfoDeveloper)
* [Rokkoリリース前チェックリスト](wiki/CheckListForRelease)
* [ソルバの使い方メモ](wiki/MemoUsageSolver)
 * [Anasazi](wiki/MemoUsageAnasazi)
* [仮想環境(VirtualBoxとVagrant)によるテスト](TestByVirtualBox_Vagrant)
* [雑多な思いつき](wiki/UnsortedIdeas)

## プログラミング全般のTips
* Git関連
  * [Gitの使い方メモ](wiki/GitUsage)
  * [Gitのトラブル対処法](wiki/GitTrouble)
  * [Gitコマンドの省略法](GitOmit)
* Python
  * [scipyのsparseパッケージ](ScipySparse)
* [MPI並列プログラムのデバッグ](MPIParallelDebug)
* [Linuxコマンド](LinuxCommand)
* [ビルド方法（advanced）](RokkoDeveloperBuilding)
* [CMakeのTips](TipsCMake)
* [mpirunの実行](Tips_mpirun)
