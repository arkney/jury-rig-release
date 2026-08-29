# Jury Rig — oynanabilir yapı

Birinci şahıs, dalga tabanlı arena hayatta kalma oyunu. Silahını canavarlardan
düşen hurdadan kurup her dalga arası yeniden şekillendiriyorsun.

Bu depo **yalnızca çalıştırılabilir yapıyı** barındırır. Kaynak kod ayrı ve özeldir.

## İndirme

[**Releases**](../../releases) sekmesinden en son `JuryRig-windows.zip` dosyasını
indir, klasöre çıkar, `JuryRig.exe` dosyasını çalıştır.

Windows "bilinmeyen yayıncı" uyarısı verirse: imzalanmamış bir yapı olduğu için
normaldir. **Daha fazla bilgi → Yine de çalıştır**.

## Kontroller

| Tuş | İşlev |
|---|---|
| WASD | hareket |
| Fare | bakış |
| Sol tık | ateş / savurma |
| Shift | koşma |
| Ctrl | eğilme |
| Space | zıplama |
| ESC | ayarlar (fare hassasiyeti, tuş atama) |

## Co-op — arkadaşınla oynamak

Oyun **lobi kodu** kullanır: host bir kod alır, diğer oyuncu kodu yapıştırıp katılır.

**Aynı evde / aynı wifi:** Host → *Lobi kur* → adres kutusunda yerel IP zaten yazılı
gelir → *Kopyala* → kodu gönder. Diğer oyuncu kodu yapıştırıp *Katıl* der.

**Farklı yerlerdeyseniz:** oyunun kendi bağlantısı tek başına yetmez, aradan
geçiren bir şey gerekir. En kolayı **Radmin VPN** veya **ZeroTier**: ikiniz de
kurar, aynı sanal ağa girersiniz, sonra sanki aynı evdeymişsiniz gibi olur. Host
adres kutusuna sanal ağdaki IP'sini yazar.

Alternatif: host modemden **UDP 7777** portunu kendine yönlendirir ve genel IP'sini
yazar. `playit.gg` gibi bir tünel de olur — ama **UDP** tüneli açman gerekir, oyun
UDP kullanıyor.

## Bilinen durumlar

- Yapı imzalanmamıştır; SmartScreen uyarısı beklenen davranıştır.
- Görseller kod tarafından üretilir (hazır asset yok), sanat geçişi henüz yapılmadı.
- Denge sayıları ilk turdur; geri bildirim değerlidir.
