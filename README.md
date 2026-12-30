# Sunum Akıcılığı Analiz Programı

**Hazırlayan:** Nuri Oğulcan Yüksel - 25040306

BOZ213 Nesne Tabanlı Programlama dersi final projesi. Bir sunumun ses kaydından konuşma hızını, duraksamaları ve "ııı", "şey", "yani" gibi dolgu sözcükleri bulur, kısa bir rapor çıkarır.

## Çalıştırma

    python sunum_analiz.py

- `1`: Dört hazır örnekten birini analiz eder. Kurulum gerekmez.
- `2`: Ses dosyasını analiz eder. Önce `pip install -r requirements.txt` çalıştırılmalıdır. İlk kullanımda Whisper modeli internetten iner (yaklaşık 500 MB).
- `3`: Programdan çıkar.

Pencereli arayüz için:

    python arayuz.py

## Sınıflar

| Sınıf | Görevi |
| --- | --- |
| `SunumAnalizci` | Ana sınıf, işi diğer nesnelere dağıtır |
| `Transkriptor` ve alt sınıfları | Sesi veya hazır metni kelimelere çevirir |
| `DolguTespitci` ve alt sınıfları | Dolgu sözcükleri bulur |
| `GostergeHesaplayici` | Hız ve duraksamayı hesaplar |
| `RaporUretici`, `Rapor` | Raporu oluşturur |
| `Kelime` | Kelimenin metnini ve zamanını tutar |
| `KayitError` | Programın kendi hatası |

## Sınırlılıklar

- Hız (100 ve 160 kelime/dk), dolgu (100 kelimede 5) ve duraksama (%25) sınırları geçicidir, bilimsel norm değildir.
- Whisper "ııı", "eee" seslerini her zaman yazmayabilir.
- Hazır örneklerdeki veriler uydurmadır.

Sesi metne çevirmek için [faster-whisper](https://github.com/SYSTRAN/faster-whisper) kullanılmıştır.
