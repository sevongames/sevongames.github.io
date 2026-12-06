# sevongames.github.io
## ChickUP uzaktan ayarları: `chickup/config.json`

Oyun bu dosyayı açılışta (ve en çok 6 saatte bir) `https://sevongames.github.io/chickup/config.json`
adresinden okur. Dosya okunamazsa, bozuksa ya da bir değer sınır dışındaysa o değer için
oyundaki varsayılan geçerli olur. Son başarılı okuma cihazda saklanır; çevrimdışıyken o kullanılır.
Değişiklik GitHub Pages'te birkaç dakikada yayına girer; oyunda bir sonraki açılışta etkili olur.

| Alan | Varsayılan | İzin verilen | Anlamı |
|---|---|---|---|
| `ads.enabled` | `true` | `true`/`false` | `false` = seviye sonu reklamı hiç gösterilmez (acil kapatma) |
| `ads.victoriesPerAd` | `1` | 1–10 | Kaç seviye zaferinde bir reklam (2 = her 2. zafer) |
| `ads.minMinutesBetweenAds` | `0` | 0–60 | İki reklam arasında en az kaç dakika (AdMob sıklık sınırına ek) |
| `ads.noAdFirstMinutes` | `0` | 0–30 | Uygulama açıldıktan sonra ilk kaç dakika reklam yok |
| `ads.adFreeUpToLevel` | `3` | 3–95 | Bu seviyeye kadar (dahil) reklam yok |
| `ads.adFreeFromLevel` | `96` | 4–96 | Bu seviyeden itibaren reklam yok |
| `playBoard.tasteSeconds` | `60` | 15–300 | Kilitli Oyun Panosu oyununun günlük tadımlık süresi (sn) |
| `economy.roundSatietyCost` | `10` | 0–20 | Her mini oyun turunun tokluktan düşürdüğü puan |

Sınırlar bilerek seçildi: uzaktan ayar reklamı varsayılandan **daha sık** yapamaz
(en sık her zafer, Sv.1–3 ve 96–100 her zaman reklamsız).
