<p align="center">
  <img src="gorseller/kapak.png" alt="CoShark: USB bellek, SD kart ve taşınabilir disk için sağlık, sahte kapasite testi ve dosya kurtarma" width="100%">
</p>

<p align="center">
  <a href="https://github.com/cohard32/CoShark/releases/latest"><img src="gorseller/indir.png" alt="CoShark'ı indir (Windows)" height="56"></a>
</p>

<p align="center"><sub>Windows 10 / 11 · 64 bit · ücretsiz · Türkçe<br>Görseller ve video örnek verilerle hazırlanmıştır.</sub></p>

<!-- video-baslangic -->
<p align="center"><a href="https://github.com/cohard32/CoShark/releases/tag/v1.0.0"><img src="gorseller/video-kapak.png" alt="CoShark tanıtım videosu (38 saniye, sessiz)" width="100%"></a></p>
<!-- video-bitis -->

<br>

<p align="center"><img src="gorseller/saglik.png" alt="Sağlık: belleği takınca sağlığı yüzdeyle görünür" width="100%"></p>

<p align="center"><img src="gorseller/sahte.png" alt="Sahte kapasite testi: 128 GB yazıp gerçekte daha az tutan belleği yakalar" width="100%"></p>

<p align="center"><img src="gorseller/harita.png" alt="Bellek haritası ve hız testi: yavaş bölgeler tek ekranda" width="100%"></p>

<p align="center"><img src="gorseller/kurtarma.png" alt="Kurtarma: silinen dosyaları kurtarmaya, yarım kalan kayıtları onarmaya çalışır" width="100%"></p>

## Nasıl başlarım?

<p align="center"><img src="gorseller/adimlar.png" alt="1 İndir, 2 Kur, 3 Belleği tak" width="100%"></p>

<details>
<summary><b>Windows kurulumda uyarı verirse</b></summary>

<br>

Program imzasız olduğu için tarayıcı indirirken "yaygın olarak indirilmiyor" diyebilir (dosyayı tutmayı seçin), Windows da "Windows bilgisayarınızı korudu" diyebilir: **Ek bilgi** → **Yine de çalıştır**. Microsoft Edge WebView2 gerekir (Windows 10 ve 11'de çoğunlukla zaten vardır; yoksa kurulum söyler).

Program `C:\Program Files\CoShark` klasörüne kurulur. "Takınca sıcaklık" bileşeni seçiliyse taşınabilir diskin sıcaklığını düğmeye basmadan gösteren küçük bir Windows hizmeti de kurulur (Ayarlar'dan kaldırılabilir).

Kaldırmak için: Windows Ayarları → Uygulamalar → CoShark → Kaldır. Ölçüm geçmişiniz silinmez.

**Dosyayı doğrulamak için:** kurulum dosyasını ve yanındaki `.sha256` dosyasını aynı klasöre indirin; o klasörde PowerShell'de şu komut `True` yazmalı:

~~~powershell
(Get-FileHash .\CoShark-Kurulum-1.0.0.exe -Algorithm SHA256).Hash -eq (Get-Content .\CoShark-Kurulum-1.0.0.exe.sha256).Split(' ')[0]
~~~

</details>

## Güvenlik

<p align="center"><img src="gorseller/guvenlik.png" alt="Önce yalnız okur; bilgisayarın kendi diskleri görünmez; bellekleriniz hakkında bilgi gönderilmez" width="100%"></p>

<details>
<summary><b>Ayrıntılar</b></summary>

<br>

- CoShark varsayılan olarak yalnız okur. Belleğe yalnız sizin başlatıp onayladığınız işlerde yazılır (hız ve kamera testi, sahte kapasite testi, kısayol virüsü temizliği, biçimlendirme ve geri alma, güvenli silme, imaj yükleme, kart kopyalama).
- Bilgisayarın kendi diskleri (Windows'un kurulu olduğu disk ve iç diskler) programda hiç görünmez; bunlarda test, biçimlendirme ya da silme yapılmaz. Yedek, kurtarılan dosyalar ve imajlar yalnız sizin seçtiğiniz klasöre kaydedilir.
- Belleği yönetici izniyle okuyan yardımcı, yalnız siz bir işi başlatınca Windows'un izin penceresiyle açılır. ("Takınca sıcaklık" hizmeti kuruluysa yalnız taşınabilir diskin sağlık bilgisini ve sıcaklığını okur; diske yazmaz.)
- CoShark'ın kendisi bellekleriniz, ölçümleriniz ya da bilgisayarınız hakkında hiçbir bilgi göndermez. İnternete yalnız Ayarlar'da **"Yeni sürüm çıkınca haber ver"**i açarsanız bağlanır: açılışta ve sonra günde bir kez GitHub'a en son sürümün numarasını sorar (istekte yalnız CoShark'ın sürüm numarası bulunur; GitHub, her bağlantıda olduğu gibi internet adresinizi görür); yeni sürüm varsa bir kez bildirim çıkar. Güncellemeyi kendisi indirmez, kurmaz. Bu ayar varsayılan olarak kapalıdır; kapalıyken CoShark'ın kendisi internete bağlanmaz.

</details>

<details>
<summary><b>Bütün özellikler</b></summary>

<br>

- **Sağlık:** hızlı kontrol, tam tarama, bellek haritası, karne (ölçüm geçmişi, yalnız bu bilgisayarda), taşınabilir disklerde sağlık kaydı (SMART, NVMe) ve sıcaklık, Gezgin'de sağlık yüzdesi.
- **Testler:** sahte kapasite testi (eski verileri geri yazar), okuma/yazma hız testi, kamera kartı testi, USB bağlantı hızı, kimlik kartı.
- **Kurtarma:** silinen ya da biçimlendirilen bellekten fotoğraf, video, ses, belge ve arşiv; yarım kalan WAV ve MP4/MOV kayıtlarını onarma.
- **Koruma ve hazırlama:** doğrulamalı yedek ve kamera kartı aktarımı, imaj alma ve yükleme, kart kopyalama, kısayol virüsü temizliği, geri alınabilir biçimlendirme, güvenli silme, depolama analizörü, güvenle çıkarma.

Her düğmenin yanındaki **?** o işin ne yaptığını sade dille anlatır.

</details>

---

<p align="center"><sub>CoShark ücretsizdir; kaynak kodu kapalıdır. Kullanım koşulları: <a href="LISANS.md">LISANS.md</a> · Kullanılan açık kaynaklı parçalar: programda Ayarlar → Hakkında · Görseller ve video örnek verilerle hazırlanmıştır.</sub></p>
