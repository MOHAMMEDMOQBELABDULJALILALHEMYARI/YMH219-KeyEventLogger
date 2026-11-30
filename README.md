# Key Event Logger (YMH 219 - Ek Uygulama Ödevi 2)

Bu proje, **Fırat Üniversitesi Teknoloji Fakültesi Yazılım Mühendisliği** bölümü **YMH 219 Nesne Tabanlı Programlama** dersi kapsamında C# Console Application kullanılarak geliştirilmiş klavye tuş olaylarını (Key Events) yakalayan ve kaydeden uygulamadır.

## Öğrenci Bilgileri
* **Ad Soyad:** Mohammed Moqbel Abduljalil Al Hemyari
* **Öğrenci No:** 240541605
* **Ders:** YMH 219 - Nesne Tabanlı Programlama

## Özellikler
* **Anlık Tuş Algılama (`Console.ReadKey`):** Basılan her tuşun karakter ve sistem adını (`ConsoleKey`) gerçek zamanlı olarak ekranda gösterir.
* **Kombinasyon Desteği:** `Ctrl`, `Alt` ve `Shift` değiştirici tuşlarıyla (Modifiers) birlikte basılan tuş kombinasyonlarını algılar.
* **UTF-8 Türkçe Karakter Desteği:** Konsol giriş ve çıkış kodlaması (`Encoding.UTF8`) ile Türkçe karakterlerin sorunsuz görüntülenmesini sağlar.
* **Güvenli Çıkış:** `ESC` tuşuna basıldığında döngüyü sonlandırarak uygulamadan güvenli çıkış yapar.

## Ekran Görüntüleri
![Uygulama Başlangıç Ekranı](screenshot1.png%20(3).png)
![Tuş Olayları Yakalama Çıktısı](screenshot2.png%20(3).png)
