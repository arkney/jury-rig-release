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

Görmen gereken tek şey **lobi kodu**:

1. Host: **Lobi kur** → kod çıkar → **Kopyala** → arkadaşına gönder
2. Arkadaş: kodu alt kutuya yapıştır → **Katıl**
3. Host "Bağlı: 2 / 4" görünce **Oyuna gir**
4. İkiniz de donanımınızı seçip **Hazırım** deyin

Dört oyuncuya kadar. İki taraf da **aynı sürümü** çalıştırmalı.

### Oyun kendi başına ne yapıyor

"Lobi kur" dediğin an oyun modemle konuşur: dışarıdan görünen adresini sorar ve
gereken portu modemde kendisi açar. Çoğu ev modeminde bu çalışır ve senin hiçbir
şey yapman gerekmez. Kod anında çıkar — aynı evdeki arkadaş beklemez; internet
için gereken güncelleme birkaç saniye sonra kendiliğinden olur.

Oyun internetteki hiçbir servise adres sormaz, sadece yerel ağdaki modeme.

### Çalışmazsa

Ekranda **sebebi yazar** ve elle adres kutusu açılır. Sebebe göre:

| Sebep | Ne yapılır |
|---|---|
| Modem UPnP'ye cevap vermedi | Modem arayüzünde **UPnP**'yi aç. |
| Modem portu açmayı reddetti | **UDP 7777**'yi kendi bilgisayarına elle yönlendir. |
| CGNAT | Modem ayarıyla çözülmez, aşağıdaki tünel yolu gerekir. |

**Tünel (en kolay, modeme dokunmaz):** `playit.gg` — sadece host kurar, tüneli
**UDP** olarak açar (TCP çalışmaz), local port `7777`. Sana verdiği
`xxx.playit.gg:41234` adresini oyunda **"Adresi elle yaz"** kutusuna **port dâhil**
yazarsın, kod kendini günceller.

**Sanal ağ:** **Radmin VPN** veya **ZeroTier** — ikiniz de kurar, aynı ağa
girersiniz, sonra sanki aynı evdesiniz. Host adres kutusuna sanal ağdaki IP'sini
yazar.

## Bilinen durumlar

- Yapı imzalanmamıştır; SmartScreen uyarısı beklenen davranıştır.
- Görseller kod tarafından üretilir (hazır asset yok), sanat geçişi henüz yapılmadı.
- Denge sayıları ilk turdur; geri bildirim değerlidir.
