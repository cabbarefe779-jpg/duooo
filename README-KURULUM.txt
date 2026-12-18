DUOBATTLE yatay iPhone sürümü: güncel HTML + GitHub Actions ile IPA

Bu klasör, mevcut DUOBATTLE.html dosyasını güncelleyip bir iPhone yatay Xcode projesi ve Windows'ta GitHub Actions ile IPA üretme YAML'ı oluşturacak yardımcı dosyalardır.

1. Eşleşen tek kaynak oyun dosyası bu çalışma alanında DUOBATTLE/DUOBATTLE.html'dir; kısayol (.lnk) dosyası oyun HTML'si değildir.
2. Windows'ta terminal açıp bu paketin içindeki `hazirla-ve-paketle.cjs` dosyasını `node hazirla-ve-paketle.cjs` komutuyla çalıştır. Betik ana DUOBATTLE HTML'sini güncellemez; yatay iOS HTML'sini `DUOBATTLE-IOS/DUOBATTLE.html` içine kopyalar ve `DUOBATTLE-Windows-Bulut-IPA.zip` oluşturur.
3. Oluşan ZIP'i çıkar; içindekileri (duobattle-ios/, .github/ ve README) bir GitHub deposunun köküne yükle. Üstte fazladan iç içe klasör bırakma.
4. GitHub'da Actions → DUOBATTLE iPhone IPA → Run workflow seç. Üretilen IPA'yı Actions çalışmasının Artifacts bölümünden indir.
5. Sideloadly Windows uygulamasında IPA'yı seç, iPhone'u USB ile bağla ve kendi Apple hesabınla imzala/kur.

Önemli: Oyun HTML'si ve Xcode proje dosyaları kaynak kod olarak burada hazırlanır; iOS derlemesi Apple'ın Xcode'u gerektirdiği için GitHub'ın macOS makinesinde çalışır. Bulut workflow'u bu bilgisayardan henüz çalıştırılmadı; oluşmuş IPA yoktur. Ücretsiz Apple ID ile Sideloadly kurulumunun imza süresi/yenileme koşulları Apple ve Sideloadly kurallarına tabidir.
