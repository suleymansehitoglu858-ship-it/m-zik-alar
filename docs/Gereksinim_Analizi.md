```
# Müzik Çalar Projesi - Gereksinim Analizi
```

## `## 1. Projenin Tanımı` 

```
Bu proje, Windows işletim sisteminde çalışan, MP3 formatındaki ses dosyalarını
çalmayı, yönetmeyi ve kullanıcıya görsel bir arayüz ile kontrol imkanı sunmayı
hedefleyen masaüstü uygulamasıdır.
```

## `## 2. Fonksiyonel Gereksinimler` 

```
- **Ses Dosyası Listeleme:** `assets/sounds/` dizinindeki MP3 dosyalarını
otomatik olarak okur.
```

```
- **Oynatma Kontrolü:** Oynat, duraklat, bir sonraki ve bir önceki parçaya
geçiş.
```

```
- **İlerleme Çubuğu (Slider):** Şarkı içinde manuel zamanlama ve konum
değişikliği.
```

```
- **Zaman Takibi:** Şarkının anlık süresinin ve toplam süresinin canlı gösterimi
(mm:ss formatında).
```

```
- **Otomatik Geçiş:** Şarkı bittiğinde sıradaki parçaya otomatik olarak geçiş
özelliği.
```

## `## 3. Teknik Gereksinimler` 

```
- **Programlama Dili:** Python 3.12 veya üzeri.
```

```
- **Arayüz Framework'ü:** Flet (Modern, hızlı ve platform bağımsız arayüz
tasarımı).
```

```
- **Ses İşleme API:** Windows MCI (Media Control Interface).
```

```
- **Meta Veri İşleme:** Mutagen (MP3 dosya uzunluklarını doğru tespit etmek
için).
```

```
- **Mimari:** Nesne Yönelimli Programlama (OOP) ve Modüler Tasarım (MVC
yaklaşımı).
```

```
## 4. Hata Yönetimi
```

```
- **Try-Except Mekanizması:** Dosya okuma hataları, geçersiz formatlar veya
donanım bazlı ses hataları `try-except` blokları ile yakalanarak uygulamanın
beklenmedik şekilde kapanması (çökmesi) engellenmiştir.
```

```
## 5. Yazılım Geliştirme Standartları
```

- `**Modülerlik:** Proje kodları; `modules/` (mantıksal katman), `main.py` (arayüz katmanı) ve `assets/` (kaynaklar) olarak ayrılmıştır.` 

```
- **Sürümlendirme:** Geliştirme süreci GitHub üzerinde anlamlı commit mesajları
ile kayıt altına alınmıştır.
```

