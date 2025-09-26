
Mushroom Classification Projesi

Bu projede "Mushroom Classification" veri setini kullandım. Bu veri setinde mantarların zehirli mi yoksa yenilebilir mi olduğunu tahmin etmeye çalıştım. 

Veri setini Kaggle'dan indirdim ve 'mushrooms.csv' dosyası olarak kullandım.

Link: https://www.kaggle.com/datasets/uciml/mushroom-classification?resource=download

Yaptıklarım:
- Önce veriyi okudum ve '?' olan yerleri eksik veri olarak işaretledim.
- Tüm sütunlar kategorik olduğu için hepsine OneHotEncoder uyguladım.
- Eksik değerleri en çok tekrar eden değerle doldurdum. (SimpleImputer)
- Eğitim ve test seti olarak ayırdım. (%80 - %20)
- RandomForestClassifier modeli kullandım çünkü sonuçları genelde iyi oluyor.
- Pipeline içine her şeyi ekleyip eğittim.
- Daha sonra test verisiyle tahmin yaptım.

Sonuçlar:
- Model %100 doğruluk verdi (muhtemelen veri kolay olduğu için).
- Confusion Matrix, Classification Report, ROC Curve ve Precision-Recall Curve çizdim.
- Grafikler ve metrikler düzgün çalıştı.

Jupyter Lab içinde her adımı yorumlayarak yazmaya çalıştım. Kodlarda açıklamalar var.

