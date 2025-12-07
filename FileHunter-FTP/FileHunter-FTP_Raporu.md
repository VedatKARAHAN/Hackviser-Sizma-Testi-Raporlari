# 🛡️ Sızma Testi Raporu: FTP Anonim Erişim Zafiyetinin İstismarı (File Hunter Makinesi)

## 1. Yönetici Özeti (Executive Summary)

Bu rapor, Hackviser platformunda sağlanan **"File Hunter"** adlı sanal makine üzerinde gerçekleştirilen temel sızma testi deneyimini özetlemektedir. Testin birincil amacı, bir sunucuda açık olan **FTP (File Transfer Protocol)** servisinin yanlış yapılandırılması sonucu oluşan **anonim erişim zafiyetini** tespit etmek ve istismar ederek hassas bilgiye ulaşmaktır.

Test sonucunda, FTP servisine kimlik doğrulamasız erişim sağlanmış ve sistem üzerindeki kullanıcı bilgilerini içeren bir dosya ele geçirilmiştir. Bu bulgu, sunucu yöneticilerine FTP yapılandırmasının acilen gözden geçirilmesi gerektiğini göstermektedir.

---

## 2. Giriş ve Kapsam

### 2.1. Testin Amacı

FTP protokolü ve anonim erişim zafiyetlerini uygulamalı olarak anlamak; bilgi toplama, erişim sağlama ve hassas veriyi ele geçirme sürecini profesyonel raporlama standartlarına uygun olarak belgelemektir.

### 2.2. Kapsam (Scope)

| Kapsam Alanı              | Detay                                                                                                   |
| :------------------------ | :------------------------------------------------------------------------------------------------------ |
| **Hedef Sistem**          | Hackviser eğitim platformunda tanımlanan, FTP servisini barındıran **"File Hunter"** adlı sanal makine. |
| **IP Adresi**             | **[172.20.20.42]**                                                                                      |
| **Test Türü**             | Dışarıdan Erişim Testi (Simulated External Access Testing).                                             |
| **Kullanılan Metodoloji** | temel ağ tarama teknikleri.                                                                             |

---

## 3. Bulgular (Findings)

Bu bölümde, bilgi toplama aşamasından hassas veriye erişim aşamasına kadar tespit edilen kritik bulgular ve istismar detayları sunulmuştur.

### 3.1. Bulgu 01: FTP Servisinin Keşfi ve Anonim Erişim İzni

| Alan                                               | Detay                                                                                                                                                                                                                                                                                   |
| :------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bulgu Adı**                                      | FTP Servisinde Anonim (Anonymous) Erişim İzni                                                                                                                                                                                                                                           |
| **Ciddiyet Seviyesi**                              | **Kritik**                                                                                                                                                                                                                                                                              |
| **Etkilenen Hedef**                                | File Hunter Makinesi (FTP Servisi)                                                                                                                                                                                                                                                      |
| **Açıklama**                                       | Hedef makinede **TCP/21** portunda FTP servisi tespit edilmiştir. Bu servis, kimlik bilgisi (kullanıcı adı/şifre) gerektirmeden `anonymous` kullanıcı adı ile erişime izin vermektedir. Bu durum, yetkisiz kullanıcıların sunucu dizinlerini görmesine ve dosya indirmesine neden olur. |
| **Teknik Detaylar ve PoC (Information Gathering)** | **Nmap** (`-sV`) ile port taraması yapılarak FTP servisi ve sürümü tespit edilmiştir. FTP istemcisi ile bağlantı kurulmuştur: <br> `ftp [IP Adresi]` <br> **Kullanıcı Adı:** `anonymous` <br> **Parola:** Boş bırakılmıştır. <br> Bağlantının başarıyla kurulduğu gözlemlenmiştir.      |
| **Öneri (Remediation)**                            | FTP'de anonim erişim, kritik olmayan veya halka açık veriler için ayrılmalıdır. Şifresiz erişim zorunlu değilse, **FTP servisi devre dışı bırakılmalı** ve yerine SFTP/FTPS gibi şifreli alternatifler kullanılmalıdır.                                                                 |

### 3.2. Bulgu 02: Hassas Bilgiye Yetkisiz Erişim (Userlist Dosyası)

| Alan                                      | Detay                                                                                                                                                                                                                                                    |
| :---------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bulgu Adı**                             | Kullanıcı Bilgisi İçeren Dosyanın Anonim Dizinde Bulunması                                                                                                                                                                                               |
| **Ciddiyet Seviyesi**                     | **Yüksek**                                                                                                                                                                                                                                               |
| **Etkilenen Hedef**                       | FTP Paylaşım Dizini                                                                                                                                                                                                                                      |
| **Teknik Detaylar ve PoC (Exploitation)** | Anonim bağlantı kurulduktan sonra `ls` komutu ile dizin içeriği listelenmiştir. Listede `userlist` adlı bir dosya tespit edilmiştir. <br> Dosya, `get` komutu ile yerel makineye indirilmiş ve içeriği (`cat userlist`) başarılı bir şekilde okunmuştur. |
| **Öneri (Remediation)**                   | FTP anonim dizinleri sadece halka açık ve zararsız dosyaları içermelidir. Kullanıcı listeleri, yapılandırma dosyaları veya şifre bilgileri gibi hassas veriler asla anonim erişime açık olmamalıdır. Dizin izinleri (permissions) kısıtlanmalıdır.       |

---

### 4.1. Sonuç

File Hunter makinesi üzerindeki sızma testi, yapılandırma hatasından kaynaklanan bir **anonim FTP erişiminin** ne kadar kritik zafiyetlere yol açabileceğini göstermiştir. Bu basit hata, sisteme sızma zincirinde önemli bir adım olan **bilgi toplama** aşamasını büyük ölçüde hızlandırmıştır.

### 4.2. Öğrenilen Dersler

### 4.3. Gelişim Planı

Bu temel dosya aktarımı ve anonim erişim deneyiminin ardından, sırada FTP üzerinden erişim sağlanan sistemlerde **yetki yükseltme** ve **dosya yazma** izinlerinin istismarı gibi daha ileri seviye konulara odaklanmak bulunmaktadır.\* **Yapılandırma Güvenliği:** FTP gibi eski protokollerin kullanımında yetki ve erişim izinlerinin (özellikle `anonymous` kullanıcı için) ne kadar titizlikle kontrol edilmesi gerektiği pratik olarak pekiştirilmiştir.

- **Komut Çıktılarının Kullanımı:** `help`, `ls`, `get` gibi temel FTP istemci komutlarının bir zafiyet istismarında nasıl etkili kullanılabileceği görülmüştür.

## 4. Sonuç ve Gelişim Planı
