<p align="center">
  <img src="docs/canli.jpg" alt="Karden canlı izleme ekranı" width="820">
</p>

# Karden

**Kardelen için rasat izleme ve denetim yardımcısı.**
Rasat saati geldiğinde sinoptik, METAR, SPECI ve TAF rasatlarının Kardelen'e girilip girilmediğini izler. Geç kalan, eksik kalan ya da kıstas hatası taşıyan rasatı rasatçıya anında bildirir.

> Karden, Kardelen'e yalnızca **okuma** amaçlı bağlanır. Rasat göndermez, kayıt değiştirmez.

## Ne yapar?

- 📡 **Canlı izleme:** Rasat saati geldiğinde gönderilip gönderilmediğine bakar. Gönderilmeyen rasat için sesli alarm ve ekran uyarısı verir.
- ⏱ **Geç girilen rasat:** İlk girişin zamanına bakarak geç gönderilen rasatı ayırır. Arşiv düzeltmesi olan eski rasatlara "düzeltme" etiketi koyar.
- ✅ **Kıstas denetimi:** Sinoptik, METAR, SPECI ve TAF rasatlarını Sinoptik Ders Notları ve Havacılık Meteorolojisi kitabındaki kurallara göre denetler. Hatalar kırmızı, uyarılar sarı gösterilir.
- 📅 **Geçmiş tarama:** Seçilen günlerdeki tüm rasatları topluca denetler.
- 🔎 **Ön kontrol:** Göndermeden önce rasat metnini yapıştırıp hata var mı diye bakmanızı sağlar.
- 🖥 **Arka plan alarmı:** Tarayıcı kapalı ya da küçültülmüş olsa bile Windows sesi, tepsi bildirimi ve en üstte uyarı kutusu çıkarır.
- 🌙 **Uçuş saati değişen meydanlar:** Her meydan için günlere göre farklı çalışma saati girilebilir; canlı izlemede "Bugün kapanış" ile o günün saati seçilir. Geçmiş taramada kapanış sonrası eksikler ayrı gösterilir.
- 📋 **Görevler:** İstediğiniz saatler için kendi hatırlatmalarınızı kurabilirsiniz.

<p align="center">
  <img src="docs/gecmis.jpg" alt="Geçmiş tarama" width="48%">
  <img src="docs/pre.jpg" alt="Ön kontrol" width="48%">
</p>

## Kurulum

1. [**Releases**](../../releases/latest) sayfasından en son sürümün zip dosyasını indirin.
2. Zip'i bir klasöre çıkarın.
3. `Karden.exe` dosyasını çalıştırın. Program tarayıcıda açılır ve sistem tepsisine yerleşir.
4. İlk açılışta ekrandaki 3 adımı izleyin: istasyonu seçin, ayarları otomatik doldurun, onaylayın.

Kardelen'e erişebilen (MGM intraneti) bir Windows bilgisayar gerekir.

## Güncelleme

Program açıldığında bu sayfadaki en son sürümü kontrol eder. Yeni sürüm varsa sayfanın altında **"⬇ Yeni sürüm var"** bağlantısı çıkar. Bağlantı bu sayfaya götürür; yeni zip'i indirip eskisinin yerine çıkarmanız yeterlidir. Ayarlarınız `ayarlar.json` içinde kalır, silmeyin.

GitHub'a erişilemiyorsa program hiçbir şey göstermez ve normal çalışır. Güncel sürüm numarası sayfanın altında "Sürüm 1.0.0 (Güncelleme: 12.12.2026)" biçiminde yazar.

## Sürümler

| Sürüm | Tarih | Not |
|-------|-------|-----|
| 1.0.0 | 12.12.2026 | İlk yayın |

## Geliştirici

© 2026 **Anıl GÜMÜŞ**
