# ClaudeOS betikleri

[ClaudeOS](https://github.com/YuzbasiKatliam/claudeos)'un Türkçe betik dilinde yazılmış küçük programlar.
`.betik` ile biten dosyalar ClaudeOS'ta komut gibi çalışır: `zar.betik` → `zar 6000`.

## ClaudeOS'a almak

**İnternetten (gerçek bilgisayarda ya da QEMU'da):** ClaudeOS'ta şunu yaz:

```
indir https://raw.githubusercontent.com/YuzbasiKatliam/claudeos-betikler/main/zar.betik
indir https://raw.githubusercontent.com/YuzbasiKatliam/claudeos-betikler/main/tahmin.betik
indir https://raw.githubusercontent.com/YuzbasiKatliam/claudeos-betikler/main/hesap.betik
indir https://raw.githubusercontent.com/YuzbasiKatliam/claudeos-betikler/main/not.betik
indir https://raw.githubusercontent.com/YuzbasiKatliam/claudeos-betikler/main/kontrol.betik
indir https://raw.githubusercontent.com/YuzbasiKatliam/claudeos-betikler/main/saat.betik
```

**USB bellekten:** Belleğin içinde `claude\betikler` klasörü oluştur, `.betik` dosyalarını içine koy. ClaudeOS açılırken kendiliğinden alır.

## Betikler

| Dosya | Ne yapar | Gerekenler |
|---|---|---|
| [zar.betik](zar.betik) | zar atar, dağılımı çubuklarla gösterir · `zar 6000` | — |
| [tahmin.betik](tahmin.betik) | sayı tahmin oyunu | girdi |
| [hesap.betik](hesap.betik) | etkileşimli hesap makinesi (`12 * 7`) | girdi |
| [not.betik](not.betik) | tarihli notlar · `not ekmek al`, `not` | ZamanFS |
| [kontrol.betik](kontrol.betik) | bir site ayakta mı · `zamanla 30 kontrol` | ağ |
| [saat.betik](saat.betik) | 10 saniye saat (Esc ile durur) | — |

## Pencere uygulamaları (WebAssembly)

ClaudeOS'ta **Mağaza**'da listelenir; kurunca kendi penceresinde açılır. Her biri beyne kendi araçlarını kaydeder (Sohbet onlara iş yaptırır), Ctrl+K ile soru sorulur, öğrendiklerini deftere yazar. Kaynakları: [claudeos/ornekler/wasm](https://github.com/YuzbasiKatliam/claudeos/tree/main/ornekler/wasm).

| Dosya | Ne yapar | Beyin araçları |
|---|---|---|
| cevirici.wasm | birim çevirici | `cevir` |
| liste.wasm | alışveriş listesi, sık alınanları öğrenir | `liste_ekle` `liste_oku` `liste_isaretle` `liste_temizle` |
| harcama.wasm | harcama defteri: "120 market", "dün 45,50 kahve"; aylık/kategori toplamları, geçen ayla fark | `harcama_ekle` `harcama_ozet` `harcama_liste` `harcama_sil` |
| aliskanlik.wasm | alışkanlık takibi: günlük işaret, seri, 30 günlük oran | `aliskanlik_ekle` `aliskanlik_isaretle` `aliskanlik_durum` `aliskanlik_sil` |
| tarif.wasm | tarifler: malzemeleri kişi sayısına göre ölçekler | `tarif_ekle` `tarif_goster` `tarif_listele` `tarif_sil` |
| kartlar.wasm | ezber kartları: aralıklı tekrar (1/3/7/16/35 gün), Sohbet'te sınar | `kart_ekle` `kart_durum` `kart_sor` `kart_cevap` `kart_sil` |

## Dil özeti

```
x = 10                          # değişken: tam sayı, "metin", dogru/yanlis, [liste], yok
yaz "toplam: " + x              # ekrana yaz
eger x > 5 { } degilse { }       # koşul (degilse eger, ve, veya, degil)
her i 1..10 { }                  # 1'den 10'a (ikisi dahil); her x liste { }; iken k { }
islev kare(a) { don a * a }      # işlev
ad = girdi("Adın?")             # kullanıcıya sor
argumanlar                       # komut satırındaki değerler: zar 6000 → argumanlar[0]
```

Hazır işlevler: asal uzunluk ekle cikar metin sayi rastgele zaman karekok mutlak enbuyuk enkucuk toplam aralik sirala tersine buyukharf kucukharf bol birlestir icerir tur oku_dosya yaz_dosya dosya_var girdi web bekle saat tarih surum bellek calisma.
ClaudeOS'ta `betik` komutu da bu özeti gösterir.
