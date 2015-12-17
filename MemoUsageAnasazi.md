## Anasaziの使い方メモ

```
+  //std::cout << MyPL.get<std::string>("Which") << std::endl;
+  MyPL.set( "Verbosity", Anasazi::Errors | Anasazi::Warnings | Anasazi::IterationDetails | Anasazi::FinalSummary | Anasazi::Debug | Anasazi::OrthoDetails );
```
