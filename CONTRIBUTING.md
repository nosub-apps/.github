# Katkı rehberi

[English](CONTRIBUTING.en.md)

Kod yazman şart değil. Hata bildirmek, çeviriyi düzeltmek ya da uygulamayı farklı bir cihazda denemek de katkıdır.

## Ne yapmak istiyorsun?

| İstediğin | Yapman gereken |
|---|---|
| Hata bildirmek | İlgili uygulamanın reposunda **Issues → New issue → Hata bildir** |
| Özellik önermek | Aynı yerde **Özellik öner** |
| Çeviriyi düzeltmek | Aynı yerde **Çeviri düzelt**, ya da doğrudan pull request |
| Yeni bir uygulama fikri | [roadmap](https://github.com/nosub-apps/roadmap/issues/new/choose) reposunda **Uygulama fikri** |
| Güvenlik açığı bildirmek | Issue açma, [SECURITY.md](SECURITY.md) adımlarını izle |
| Kod yazmak | Aşağıdaki adımlar |

Türkçe ya da İngilizce yazabilirsin.

## Değişmeyen kurallar

Şunları içeren katkılar, ne kadar iyi yazılmış olursa olsun kabul edilmez:

- Telemetri, analitik, reklam ya da otomatik çökme raporu
- Hesap açma zorunluluğu, ücretli ya da kilitli özellik
- Uygulamanın işi için gerekmeyen ağ bağlantısı
- Başka bir ürünün kodu, logosu, ikonu ya da arayüz tasarımı
- GPLv3 ile uyumsuz lisanslı bağımlılık

Tamamı: [STANDARTLAR.md](https://github.com/nosub-apps/roadmap/blob/main/STANDARTLAR.md)

## Kod katkısı

1. **Önce issue.** Yazım hatası gibi küçük düzeltmeler dışında, kod yazmadan önce issue aç ya da var olana yorum yaz. Kabul edilmeyecek bir işe emek vermeni istemeyiz.
2. **Fork'la ve branch aç.** Branch adı `tür/kısa-açıklama` biçimindedir: `fix/bos-sayfa-hatasi`, `feat/sayfa-dondurme`
3. **Tek konu, tek pull request.** Yol üstünde gördüğün başka sorunlar için ayrı issue aç.
4. **Test ekle.** İş mantığını değiştiriyorsan testi de değişir. Hata düzeltiyorsan, önce hatayı yakalayan testi yaz.
5. **İki dili de güncelle.** Yeni bir arayüz metni eklediysen Türkçesi de İngilizcesi de olmalı.
6. **Pull request aç** ve şablonu doldur. Birleştirme için otomatik kontrollerin geçmesi gerekir.

### Pull request başlığı

Başlık `tür: kısa açıklama` biçimindedir. Birleştirilince commit mesajı bu olur.

| Tür | Ne zaman |
|---|---|
| `feat` | Yeni özellik |
| `fix` | Hata düzeltmesi |
| `docs` | Yalnızca belge |
| `i18n` | Çeviri |
| `refactor` | Davranışı değiştirmeyen kod düzenlemesi |
| `test` | Yalnızca test |
| `ci` | Otomasyon ve derleme |

Örnek: `fix: sifreli pdf acilirken cokme`

Branch içindeki commit mesajların için kural yok; kısa ve anlaşılır olmaları yeter.

## Çeviri

Cümleyi kelime kelime çevirme. "Bu uygulamayı baştan Türkçe yazsaydım burada ne derdim?" diye düşün.

| İngilizce | Böyle değil | Böyle |
|---|---|---|
| Something went wrong | Bir şeyler yanlış gitti | İşlem tamamlanamadı |
| Drop your files here | Dosyalarınızı buraya düşürün | Dosyaları buraya sürükleyin |
| You're all set! | Hepiniz hazırsınız! | Hazır |

Hata mesajları iki şeyi söylemeli: ne oldu ve şimdi ne yapılmalı.

## Lisans

Gönderdiğin katkı, katkı verdiğin reponun lisansıyla (GPLv3) yayımlanır. Yalnızca kendi yazdığın ya da bu lisansla paylaşma hakkın olan içeriği gönder.

## Yanıt süresi

Bu bir gönüllü projesi. Yanıt gecikebilir; bir hafta ses çıkmazsa konuya kısa bir yorum yazman yeterli.
