## e-tez yönetim sistemi

Öğrencilerin tez yükleme, intihal kontrolü, doktora öğrencilerinin yeterlilik randevusu ve tez savunma randevusu oluşturma işlemlerini gerçekleştirebildiği, personellerin ise intihal raporlarını inceleyip onay, düzeltme talebi, yeterlilik ve savunma süreçlerini çevrim içi yönettiği bir web uygulaması geliştirdim.

Projede ASP.NET Core, C#, MSSQL, Entity Framework Core, SignalR, Bootstrap ve JavaScript teknolojilerini kullandım. SOAP API entegrasyonu ile yüklenen tez dosyalarının intihal analiz sonuçlarını sistem üzerinden görüntülenebilir hale getirdim.

Ayrıca SignalR kullanarak öğrenci ve personel arasında gerçek zamanlı canlı mesajlaşma yapısı oluşturdum.

***Proje Linki :*** https://e-tez.ebyu.edu.tr/

***Üniversite öğrencileri tarafından oluşturulan randevu takip takvimi linki :*** 
https://e-tez.ebyu.edu.tr/AppointmentsShow/ApprovedCalendar

***Projemizin yayınlandığı sayfa :*** https://fenbilimleri.ebyu.edu.tr/af-basvurulari/

### proje detayları

***Sistem giriş ekranı*** öğrenci ve personelin yetkilerine göre ilgili login sayfasına yönlendirildiği ana karşılama sayfasıdır.
<img width="1923" height="914" alt="Giriş1" src="https://github.com/user-attachments/assets/adf41072-21d7-414a-86f2-22c7e3cec485" />

***Öğrenci giriş ekranı***  aktif öğrenciliği bulunan kullanıcıların öğrenci numarası ve OBS şifresi ile sisteme erişimi.
<img width="1907" height="913" alt="Giriş2" src="https://github.com/user-attachments/assets/b5179a70-47db-4cd2-aca0-a2937231d6c1" />

***Admin ve personel giriş ekranı*** Admin ve Admin tarafından yetkilendirilmiş üniversite personelinin sisteme erişimi.
<img width="1918" height="909" alt="Giriş3" src="https://github.com/user-attachments/assets/26d5fb3f-346e-4e44-867d-0527af4b5713" />

***Onaylama Modalı*** Öğrenciler, tez kontrol sistemine erişmeden önce sözleşmeyi okuyup onaylar. Sözleşme onaylandıktan sonra ilgili sayfaları ziyaret edebilir ve sistem üzerindeki işlemleri gerçekleştirebilir.
<img width="1915" height="912" alt="sözleşme" src="https://github.com/user-attachments/assets/9428928d-7faf-4a2e-803e-e44bd5d65b70" />

***Öğrenci kontrol paneli*** tez, randevu ve mesajlaşma süreçlerinin tek merkezden takip edilebildiği ana kullanıcı arayüzüdür.
<img width="1906" height="918" alt="öğrenci arayuzu" src="https://github.com/user-attachments/assets/2babcc40-7843-4942-b9d0-1f74a063930a" />

***Öğrencinin temel bilgileri***, sisteme giriş sırasında üniversitenin SOAP API servisi üzerinden anlık olarak alınır.
<img width="1916" height="912" alt="öğrenci-profili" src="https://github.com/user-attachments/assets/2e18e968-42dc-4699-9729-1d3501e7bc4a" />

***Dosya yükleme alanı*** Bu ekran, öğrencinin savunma öncesi ve sonrası tezlerini yükleyebildiği dosya indirme, silme, yeniden yükleme ve intihal kontrol süreçlerini yönettiği ana tez yükleme modülüdür.
<img width="1915" height="898" alt="tez-yukleme-alanı" src="https://github.com/user-attachments/assets/e77dbae7-8a46-4b1a-9638-12a25dbbe1b5" />

öğrenci, savunma öncesi yüklediği tez dosyalarını görüntüleyebilir, dosyaları indirebilir ve İntihal.NET üzerinden oluşturulan benzerlik raporunu bağlantı aracılığıyla inceleyebilir. Sistem, tez için hesaplanan benzerlik oranını otomatik olarak değerlendirir.
Benzerlik oranı %25’in üzerinde olan tezler için savunma randevusu oluşturulamaz ve öğrenciye tezi düzeltip yeniden yüklemesi gerektiği bilgisi gösterilir. Benzerlik oranı %25 ve altında olan tezler için ise tez savunması yapılabilir ve randevu oluşturma işlemi aktif hale gelir.
<img width="1907" height="705" alt="tez-savunma-ogrenci" src="https://github.com/user-attachments/assets/a56bac7c-787b-48d8-9d03-5eadf8c1acde" />
<img width="1919" height="568" alt="savunma-sonrası-tez-ogrenci" src="https://github.com/user-attachments/assets/8e8ec78c-75c4-48eb-9ce5-57d2a5920284" />

***Örnek intihal sonucu*** 
<img width="1906" height="975" alt="tez-yukleme-alanı-intihal-link" src="https://github.com/user-attachments/assets/0a20be4f-27f8-4734-956b-a8f947cc0b4d" />

***Öğrenci tez savunma randevusu*** randevusunda bir saat seçebilir,öğrenci tarafından oluşturulan tez savunma randevuları listelenir. Oluşturulan randevu, ilgili tez dosyası ve saat bilgileri ile birlikte onay bekliyor durumunda görüntülenir. Randevular, yetkili personel tarafından incelenip onaylanana kadar bu durumda kalır.
Öğrenci, randevu henüz onaylanmamışken talebini iptal edebilir. Onay süreci tamamlandığında randevu durumu güncellenir ve öğrenci bilgilendirilir. savunma sonrası tezlerin personel tarafından incelendiği ve onay sürecinin yönetildiği modüldür. kullanıcı mail ile bilgilendrilir
<img width="1905" height="906" alt="savunma-randevu-oluşturma-ogrenci" src="https://github.com/user-attachments/assets/74c61012-3cc9-4527-a387-58c3cc9a1e25" />
<img width="1920" height="907" alt="yeterlilik-randevusu-ogrenci" src="https://github.com/user-attachments/assets/b052a960-fccc-4bc8-a086-d581ba17af43" />


***tez savunma ve yeterlilik sınavı randevu talepleri listesi*** öğrenci tarafından oluşturulan tez savunma ve yeterlilik sınavı randevu talepleri listelenir. Her randevu tarih, saat aralığı, sınav türü ve ilgili bilgilerle birlikte onay bekliyor durumunda görüntülenir.
Oluşturulan randevular, yetkili personelin inceleme ve onay sürecine alınır. Randevu onaylanmadan önce öğrenci talebini iptal edebilir. Onay veya ret işlemi sonrasında randevu durumu güncellenir ve öğrenciye sistem üzerinden ve e-posta yoluyla bilgilendirme yapılır.

<img width="1928" height="439" alt="tez-savunma-ogrenci-2" src="https://github.com/user-attachments/assets/f9c7930b-012a-4c3d-b250-18e5c8925d84" />
<img width="1913" height="695" alt="onaybekleyen-randevular" src="https://github.com/user-attachments/assets/b7651088-954a-4730-9320-244683cf0660" />

***Anlık mesajlasma***SignalR altyapısı kullanılarak geliştirilen gerçek zamanlı mesajlaşma modülünü göstermektedir. Öğrenciler ve personel, sistem üzerinden anlık olarak mesaj gönderebilir ve alabilir. Mesajlar sayfa yenilemeye gerek kalmadan karşı tarafa iletilir ve çevrim içi durum bilgisi görüntülenir.
<img width="1920" height="893" alt="signalr-1" src="https://github.com/user-attachments/assets/e95b420f-424e-4202-a1e0-39cd62707db7" />

### Personel Sayfası

***kontrol paneli (Anasayfa)*** 
Bu ekran, sistem yöneticilerinin tez ve randevu süreçlerini tek merkezden takip edebildiği yönetim panelidir. Savunma sonrası tezler için onay bekleyen, düzeltme bekleyen ve kabul edilen dosyalar özet olarak görüntülenir.
Ayrıca savunma öncesi ve yeterlilik sınavlarına ait bekleyen, onaylanan ve reddedilen randevular anlık olarak takip edilebilir. Savunma öncesi intihal kontrolü yapan öğrenci sayıları da bu panel üzerinden izlenir.
Personel, buradan hızlıca ilgili modüllere geçiş yapabilir, yeni randevu oluşturabilir ve tüm süreçleri yönetebilir.
<img width="1909" height="901" alt="adminanasayfası-" src="https://github.com/user-attachments/assets/57f1778c-9e4d-44c1-9a97-9139078085d3" />

***Savunma öncesi tez kontrol ekranı***  öğrenciler tarafından savunma öncesi yüklenen tezler listelenir. Admin, yüklenen tez dosyalarını indirebilir, İntihal.NET üzerinden oluşturulan benzerlik raporlarına bağlantı aracılığıyla erişebilir ve tezlerin intihal oranlarını inceleyebilir.
<img width="1915" height="898" alt="adminsavunmaöncesilistesi" src="https://github.com/user-attachments/assets/c7bc1a77-48fa-41d9-92cf-6b24c3bf0928" />


***Savunma sonrası onay bekleyen tezler ekranı*** öğrenciler tarafından savunma sonrası yüklenen tezler listelenir. Personel tez dosyasını indirebilir, İntihal.NET rapor bağlantısı üzerinden benzerlik oranını inceleyebilir ve tezlerin yüklenme tarihlerini görüntüleyebilir.
Savunma sonrası tezler, yetkili personel tarafından intihal oranı, yazım kuralları ve tez yönergesine uygunluk açısından değerlendirilir. İnceleme süreci tamamlanana kadar tez durumu bekleniyor olarak görüntülenir. Gerekli görülmesi halinde tez için düzeltme talep edilebilir veya tez kabul sürecine alınır.
<img width="1921" height="895" alt="admin-kontrol-bekleyen-tezler" src="https://github.com/user-attachments/assets/1f095b6e-8f00-4be4-8bb7-9d400512e4af" />
<img width="1894" height="911" alt="admin-randevu onaylama1" src="https://github.com/user-attachments/assets/716f26f3-91ea-4aa3-87c7-d3f3d2d99842" />


***Onaylama işlemi*** onaylama işlemi öğrenci sayfasında ve mail olarak bilgilendirilir.Onaylanan sayfasında gözükür.
<img width="773" height="324" alt="image" src="https://github.com/user-attachments/assets/c7ad59cc-f2ba-4400-ab83-ec7c455725ca" />


***Savunma öncesi ve yeterlilik sınavı için onay bekleyen randevular ekranı*** öğrenciler tarafından oluşturulan tez savunma ve doktora yeterlilik sınavı randevu talepleri listelenir. Randevular; öğrenci bilgileri, sınav türü, savunulacak tez, randevu tarihi, saat aralığı ve sınava kalan gün sayısı ile birlikte görüntülenir.
Personel, ilgili tez dosyasını indirebilir ve randevu detaylarını inceleyerek talebi onaylayabilir veya reddedebilir. Randevuya ilişkin verilen karar, öğrencinin paneline anlık olarak yansıtılır ve ayrıca öğrenciye e-posta bildirimi gönderilir. Onaylanan randevular takvim sürecine dahil edilir.
<img width="1915" height="898" alt="admin-onaybekleyenrandevular" src="https://github.com/user-attachments/assets/362f6e2c-cb43-4988-a52e-0740eb9ae7f8" />
<img width="1894" height="911" alt="admin-randevu onaylama1" src="https://github.com/user-attachments/assets/cabf49ac-12fd-4a44-bf31-3da570153807" />

***Yeterlilik randevusu işlemleri***
<img width="1885" height="911" alt="admin-randevu yeterlilik4" src="https://github.com/user-attachments/assets/32667513-ce62-4a1d-b77b-b81b9dd249c8" />


***Personel öğrenci için randevu oluşturma***
<img width="1913" height="898" alt="ogrenciiçinrandevuolusturma" src="https://github.com/user-attachments/assets/6678dddb-9d1a-491d-aa83-d3dbef2f70b9" />


***Onaylanan randevular Personel sayfasında***
<img width="1917" height="895" alt="admin-randevu onaylananlar5" src="https://github.com/user-attachments/assets/e9b7b878-1168-4b42-96ca-1869a50e40d9" />

***Onaylanan randevular Öğrenci sayfasında***
<img width="1912" height="898" alt="image" src="https://github.com/user-attachments/assets/7db8532d-bda5-4936-9485-9f853495d6d0" />


***Yaklaşan Randevular*** 
<img width="921" height="709" alt="image" src="https://github.com/user-attachments/assets/3f6d3ef0-c001-48e0-9c2f-a5c30be22562" />

***Öğrenciye gönderilen mailler***
<img width="864" height="552" alt="admin-randevu onaylamamail2" src="https://github.com/user-attachments/assets/90bed51b-1dfb-43b9-a5f8-d6b64d601981" />
<img width="836" height="440" alt="admin-randevu onaylamamail5" src="https://github.com/user-attachments/assets/85a21fd5-2cb9-4d19-b5c2-ae199284d1f7" />

***Personel Mesajlasma Sayfası***
<img width="1901" height="900" alt="signalr-2" src="https://github.com/user-attachments/assets/d3ab0f8a-962f-4f6f-9fd9-7b8de5b49c2d" />





















