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
