### İlk kullanım

Argus Second Eye, Cahit Karahan'ın bağımsız olarak geliştirdiği bir Argus fork'udur. Önizleme sürümünü yalıtılmış bir Windows ortamında dene. İlk açılışta dil İngilizcedir. Ayarlardan Türkçeyi seçebilirsin.

### Bir portu hangi uygulama kullanıyor?

**Ayarlar → Yapay zekâ erişimi** bölümünde önce istemci iznini, ardından **Canlı ağ bağlantılarını paylaş** seçeneğini aç. Bu ikinci izin aynı Windows hesabında çalışan uygun istemcilerin IP adreslerini ve portları okumasına izin verir. İstemci sonuçları model sağlayıcısına gönderebilir.

`list_connections` aracında `{"port":443}` filtresini kullan. İşlem kimliğini `get_process` ile doğrula. Portun açık olması tek başına zararlı yazılım kanıtı değildir. Geçmiş ekranında uygulama başına trafik kaydı bulunabilir. Canlı bağlantı listesi geçmişte kapanmış bağlantıları geri getirmez.

Ağ trafiğini uygulama bazında ölçmek için ETW gerekir. Çekirdek sensörlerine ihtiyaç yoktur. Ayrıcalıklı hizmeti açmadan önce [yetki kapsamını](https://github.com/theomgdev/Argus-Second-Eye/blob/main/PRIVACY.md) oku.

### Kesintiyi kaydet

[[Network timeline]] sayfasında ölçüm komutları var. Kayıt dosyasını bilgisayarındaki **second-eye.html** sayfasına sürükle. Turuncu işaretler yanıt alınamayan örnekleri gösterir. Uygulama hızları için ETW gerekir. Modeme oturum açılmaz. **Try demo** düğmesi örnek veri üretir.

### Otomatik yayın ve güncelleme

Kod değişiklikleri ana dala gönderildiğinde derleme, test, çift imza ve [GitHub yayını](https://github.com/theomgdev/Argus-Second-Eye/releases/latest) otomatik yürür. Üst projenin değişiklikleri inceleme olmadan içeri alınmaz. Kurulumlu sürümde ilk açılış adımını tamamla veya atla ve güncelleme denetimini açık bırak. Kurulum için onayın gerekir. Taşınabilir sürüm yalnızca bildirim gösterir.

İlk yerel 0.9.2 önizlemesi farklı anahtarlara güvenir. Otomatik yayın kanalına geçmek için yayımlanmış sürümü bir kez indir. Windows yayıncı imzası yoktur. Windows güvenlik özelliklerini kapatma.
