# Gizlilik Politikası — Sınav ne zaman?

**Son Güncelleme:** 26 Aralık 2026  
**Geliştirici:** BorDesign  
**Uygulama Paket Kimliği:** `com.sinavnezamandi.sinav_ne_zamandi`

**Sınav ne zaman?** uygulaması, kullanıcıların kişisel gizliliğine önem verir. Bu Gizlilik Politikası; Android, iOS ve web sürümlerinde verilerin nasıl işlendiğini ve hangi izinlerin ne amaçla kullanıldığını açıklar.

> **Önemli Bilgilendirme:** Bu uygulama BorDesign tarafından geliştirilmiştir; ÖSYM, MEB, YÖK veya herhangi bir resmî devlet kurumuyla bağlantılı değildir. Yalnızca kamuya açık verilerden ve güncel müfredattan yararlanılarak bilgilendirme amaçlı hazırlanmıştır.

---

## 1. Toplanan ve Toplanmayan Veriler

**Sınav ne zaman?** uygulaması herhangi bir kullanıcı hesabı oluşturmaz ve **kişisel veri toplamaz**.

- Ad, soyad, e-posta adresi, telefon numarası, konum bilgisi, cihaz reklam kimliği veya kullanım analitiği **toplanmaz, dış sunuculara aktarılmaz ve üçüncü taraflarla paylaşılmaz**.
- Uygulama içerisinde üçüncü taraf reklam SDK'sı veya kullanıcı takip (tracking) aracı bulunmaz.

## 2. Cihaz İçi Yerel Depolama

Uygulamada yaptığınız tüm ayarlar ve kişisel kayıtlar yalnızca **kendi cihazınızda** (`SharedPreferences` ve ana ekran widget depolaması) saklanır:

- Takip etmek için seçtiğiniz sınav bölümleri
- Elle eklediğiniz veya düzenlediğiniz sınav adları, tarihleri ve notlar
- Kurduğunuz yerel hatırlatma tarih ve saatleri
- Açık / koyu tema tercihi ve ana ekran widget ayarları (seçili sınavlar ve widget pastel rengi)

Bu veriler cihazınızdan dışarı gönderilmez. Uygulamayı cihazınızdan kaldırdığınızda veya uygulama verilerini temizlediğinizde tüm yerel kayıtlar silinir.

## 3. Uygulama İzinleri

- **Bildirim İzni (`POST_NOTIFICATIONS`) ve Açılışta Çalıştırma (`RECEIVE_BOOT_COMPLETED`):** Yalnızca kullanıcının kendi isteğiyle oluşturduğu sınav hatırlatma bildirimlerini cihaz üzerinde zamanlamak ve telefon yeniden başlatıldığında kurulu hatırlatmaları korumak için kullanılır.
- **İnternet Erişimi (`INTERNET`):** Kullanıcının dokunduğu kamuya açık bilgilendirme/örnek sınav bağlantılarını (ÖSYM, MEB, YÖK) cihazın tarayıcısında açmak ve kullanıcının kendi isteğiyle güncel sınav takvimini senkronize etmek için kullanılır.

## 4. Üçüncü Taraf Bağlantıları

Uygulama içinde yer alan geçmiş sınavlar, soru dağılım tabloları ve genel bilgilendirme bağlantıları ilgili kurumların (ör. ÖSYM `osym.gov.tr`, MEB `odsgm.meb.gov.tr`, `aol.meb.gov.tr`) herkese açık resmî web sayfalarına yönlendirir. Bu web sitelerinin içerik ve gizlilik uygulamalarından ilgili kurumlar sorumludur.

## 5. Çocukların Gizliliği

Uygulama ortaokul, lise ve yetişkin öğrencilere yönelik bir sınav takvimi bilgilendirme aracıdır ve çocuklardan veya diğer kullanıcılardan hiçbir kişisel bilgi toplamaz.

## 6. Politika Değişiklikleri ve İletişim

Bu Gizlilik Politikası zaman zaman güncellenebilir. Güncel sürüm her zaman bu sayfada yayımlanır.

- **Geliştirici:** BorDesign (`@orhanakkus07`)
- **Gizlilik Politikası Sayfası:** https://orhanakkus07.github.io/sinav-ne-zaman-privacy/

---

# Privacy Policy — Sınav ne zaman? (English Summary)

**Last Updated:** December 26, 2026  
**Developer:** BorDesign (`com.sinavnezamandi.sinav_ne_zamandi`)

- **No Personal Data Collection:** *Sınav ne zaman?* does not require registration, does not collect personally identifiable information, and does not include third-party advertising or analytics trackers.
- **Local-Only Storage:** Selected exam categories, custom exams/notes, local reminder schedules, and widget/theme preferences are stored strictly on your device (`SharedPreferences`).
- **Permissions:** Notification permissions (`POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`) are used solely for user-scheduled local exam reminders; `INTERNET` permission is used to open user-tapped public ÖSYM/MEB/YÖK resource links in your browser or perform user-initiated calendar updates.
- **Affiliation Disclaimer:** This app is independently developed by BorDesign and is not affiliated with ÖSYM, MEB, YÖK, or any government entity.
