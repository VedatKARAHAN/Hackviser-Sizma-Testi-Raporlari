# 🛡️ Sızma Testi Raporu: Telnet Zafiyetinin İstismarı (Arrow Makinesi)

## 1. Yönetici Özeti (Executive Summary)

Bu rapor, Hackviser platformunda sağlanan **"Arrow"** adlı sanal makine üzerinde gerçekleştirilen temel sızma testi deneyimini özetlemektedir. Testin birincil amacı, eski ve güvensiz bir protokol olan **Telnet** servisinin barındırdığı zafiyetleri tespit etmek ve bu zafiyetleri istismar ederek sisteme yetkisiz erişim sağlamaktır.

Test sonucunda, Telnet servisi üzerinden **şifrelenmemiş veri iletimi** ve **varsayılan/zayıf kimlik bilgisi** kullanımı nedeniyle kritik bir erişim zafiyeti tespit edilmiştir. Bu bulgu, sistem yöneticilerine acil güvenlik önlemleri alma gerekliliğini göstermektedir.

---

## 2. Giriş ve Kapsam

### 2.1. Testin Amacı

Temel siber güvenlik becerilerini ve bilgi toplama metodolojilerini kullanarak, eski bir ağ protokolü (Telnet) üzerinden hedef sisteme erişim sağlamak ve bu süreci profesyonel raporlama standartlarına uygun olarak belgelemektir.

### 2.2. Kapsam (Scope)

- **Hedef Sistem:** Arrow (Hostname: `arrow`, IP Adresi: `172.20.24.47` )
- **Test Türü:** Simüle Edilmiş Harici Penetrasyon Testi (Information Gathering, Access)
- **Kullanılan Metodoloji:** temel nmap tarama teknikleri.

---

## 3. Bulgular (Findings)

Bu bölümde, bilgi toplama aşamasından erişim aşamasına kadar tespit edilen kritik bulgular ve istismar detayları sunulmuştur.

### 3.1. Bulgu 01: Telnet Servisinin Keşfi ve Şifrelenmemiş İletim

| Alan                                               | Detay                                                                                                                                                                                                                                                              |
| :------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bulgu Adı**                                      | Telnet Servisinin Varsayılan Portta Açık Olması                                                                                                                                                                                                                    |
| **Ciddiyet Seviyesi**                              | **Orta**                                                                                                                                                                                                                                                           |
| **Etkilenen Hedef**                                | `172.20.24.47`                                                                                                                                                                                                                                                     |
| **Açıklama**                                       | Hedef makinede **TCP/23** portunda **Telnet** servisi tespit edilmiştir. Telnet, veriyi **şifrelemeden (clear-text)** ilettiği için, ağ trafiğini izleyen kötü niyetli bir kişi, oturum açma kimlik bilgilerini (kullanıcı adı ve parola) kolayca ele geçirebilir. |
| **Teknik Detaylar ve PoC (Information Gathering)** | **Nmap** agresif tarama (`-A`) kullanılarak açık portlar ve servis sürümleri belirlenmiştir: <br> `nmap -A 172.20.24.47` <br> Çıktıda TCP/23 portunun **Telnet** servisine ait olduğu doğrulanmıştır.                                                              |
| **Öneri (Remediation)**                            | Telnet servisi, kesinlikle **devre dışı bırakılmalı** ve yerine **SSH (Secure Shell)** gibi güvenli ve şifreli iletişim protokolleri kullanılmalıdır.                                                                                                              |

---

### 3.2. Bulgu 02: Varsayılan ve Zayıf Parola Kullanımı

| Alan                                      | Detay                                                                                                                                                                                                                                                                                                                                                             |
| :---------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bulgu Adı**                             | Telnet Erişimi İçin Varsayılan/Zayıf Kimlik Bilgileri                                                                                                                                                                                                                                                                                                             |
| **Ciddiyet Seviyesi**                     | **Kritik**                                                                                                                                                                                                                                                                                                                                                        |
| **Etkilenen Hedef**                       | Arrow Makinesi (Hostname: `arrow`)                                                                                                                                                                                                                                                                                                                                |
| **Açıklama**                              | Telnet servisinde **varsayılan** veya **çok zayıf** kimlik bilgileri kullanılması, saldırganın Brute-Force saldırısı yapmasına gerek kalmadan sisteme doğrudan **yönetici (root)** erişimi sağlamasına olanak tanımıştır.                                                                                                                                         |
| **Teknik Detaylar ve PoC (Exploitation)** | Telnet servisine doğrudan bağlantı kurulmuştur. Sistem tarafından verilen ipucu ve basit tahminlerle oturum açılmıştır: <br> `telnet 172.20.24.47` <br> **Kullanıcı Adı (Giriş):** `root` <br> **Parola (Giriş):** `root` <br> Bu kimlik bilgileriyle başarılı bir şekilde oturum açılmış ve `pwd` komutu ile çalışma dizininin görüntülenebildiği onaylanmıştır. |
| **Öneri (Remediation)**                   | Varsayılan hesapların **parolaları hemen değiştirilmeli** veya bu varsayılan hesaplar **devre dışı bırakılmalıdır**. Tüm sistem parolaları, minimum uzunluk ve karmaşıklık gereksinimlerini karşılamalıdır.                                                                                                                                                       |

---

## 4. Sonuç ve Gelişim Planı

### 4.1. Sonuç

Arrow makinesine yönelik temel sızma testi, en önemli güvenlik zaaflarından ikisini, yani şifrelenmemiş protokol kullanımını ve varsayılan kimlik bilgisi yönetimini başarıyla ortaya çıkarmıştır. Telnet servisi üzerinden `root:root` gibi zayıf bir kombinasyonla sisteme erişim sağlamak, bu tür eski sistemlerdeki temel güvenlik hatalarının ciddiyetini vurgulamaktadır.

### 4.2. Öğrenilen Dersler

- **Bilgi Toplama Önemi:** Nmap gibi araçlarla doğru tarama parametreleri (`-A`, `-sV`) kullanmanın, saldırı yüzeyini hızla haritalamak için ne kadar kritik olduğu görülmüştür.
- **Protokol Güvenliği:** Şifrelenmemiş protokollerin (Telnet), erişim bilgilerini anında ifşa ederek ne kadar büyük bir risk oluşturduğu pratik olarak deneyimlenmiştir.

### 4.3. Gelişim Planı

Bu temel erişim başarısının ardından, bir sonraki adım olarak elde edilen bu erişimden sonra **İç Keşif (Internal Reconnaissance)**, **Yetki Yükseltme (Privilege Escalation)** ve diğer makinelere **Yanal Hareket (Lateral Movement)** konularına odaklanmak hedeflenmektedir.
