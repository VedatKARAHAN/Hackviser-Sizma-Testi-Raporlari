# 🛡️ Sızma Testi Raporu: Redis Anonim Erişimi ve Hassas Bilgi Sızıntısı (Reddict Makinesi)

## 1. Yönetici Özeti (Executive Summary)

Bu rapor, Hackviser platformunda sağlanan **"Reddict"** adlı sanal makine üzerinde gerçekleştirilen temel sızma testi deneyimini özetlemektedir. Testin birincil amacı, yaygın kullanılan, hız odaklı **NoSQL** veritabanı **Redis** servisinin **kimlik doğrulamasız (unauthenticated)** olarak dış dünyaya açık olmasının güvenlik risklerini araştırmaktır.

Test sonucunda, Redis servisine herhangi bir kimlik bilgisi girmeden erişim sağlanmış ve veritabanında depolanan **yönetici oturum token bilgileri** gibi hassas veriler ele geçirilmiştir. Bu bulgu, tüm Redis ve NoSQL yapılandırmalarının acilen güvenlik politikaları ile güçlendirilmesi gerektiğini göstermektedir.

---

## 2. Giriş ve Kapsam

### 2.1. Testin Amacı

Redis gibi NoSQL sistemlerinin temel güvenlik açıklarını (varsayılan yapılandırma hataları) uygulamalı olarak tespit etmek, `redis-cli` aracını kullanarak veri tabanıyla etkileşim kurmak ve bu süreçteki bulguları profesyonel raporlama standartlarına uygun olarak belgelemektir.

### 2.2. Kapsam (Scope)

| Kapsam Alanı              | Detay                                                                                                 |
| :------------------------ | :---------------------------------------------------------------------------------------------------- |
| **Hedef Sistem**          | Hackviser eğitim platformunda tanımlanan, Redis servisini barındıran **"Reddict"** adlı sanal makine. |
| **IP Adresi**             | **[172.20.20.42]**                                                                                    |
| **Test Türü**             | Dışarıdan Erişim Testi (Simulated External Access Testing).                                           |
| **Kullanılan Metodoloji** | PTES (Penetration Testing Execution Standard) ve temel nmap/redis-cli kullanımı.                      |

---

## 3. Bulgular (Findings)

Bu bölümde, bilgi toplama aşamasından erişim ve bilgi sızıntısı aşamasına kadar tespit edilen kritik bulgular sunulmuştur.

### 3.1. Bulgu 01: Redis Servisinin Kimlik Doğrulamasız (Unauthenticated) Açık Olması

| Alan                                                        | Detay                                                                                                                                                                                                                                                                                                |
| :---------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bulgu Adı**                                               | Redis Servisine Yetkilendirmesiz Erişim                                                                                                                                                                                                                                                              |
| **Ciddiyet Seviyesi**                                       | **Kritik**                                                                                                                                                                                                                                                                                           |
| **Etkilenen Hedef**                                         | Reddict Makinesi (Redis TCP/6379)                                                                                                                                                                                                                                                                    |
| **Açıklama**                                                | Hedef makinede **Redis** servisi, varsayılan **TCP/6379** portunda dışarıdan erişime açık ve herhangi bir kimlik doğrulama (parola veya kullanıcı) gerektirmemektedir. Bu, saldırganın Redis'in tüm verilerine ve komutlarına kısıtlama olmaksızın erişebileceği anlamına gelir.                     |
| **Teknik Detaylar ve PoC (Information Gathering & Access)** | **Nmap** taraması ile 6379 portunun açık olduğu tespit edilmiştir. Redis istemcisi kullanılarak bağlantı kurulmuştur: <br> `redis-cli -h [IP Adresi]` <br> **PING** komutuyla sunucunun yanıt verdiği doğrulanmıştır. **INFO** komutu ile sunucu istatistiklerine ve ayarlarına erişim sağlanmıştır. |
| **Öneri (Remediation)**                                     | Redis yapılandırması (`redis.conf` dosyasında) mutlaka **`bind 127.0.0.1`** olarak ayarlanmalı veya **`requirepass [Güçlü Parola]`** komutu ile kimlik doğrulama zorunlu kılınmalıdır. Dış dünyaya açılması gerekiyorsa, mutlaka güvenlik duvarı (firewall) ile IP kısıtlaması yapılmalıdır.         |

### 3.2. Bulgu 02: Yönetici Oturum Token Bilgilerinin Sızması

| Alan                                      | Detay                                                                                                                                                                                                                                                                                            |
| :---------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bulgu Adı**                             | Bellekte Tutulan Hassas Oturum Bilgilerine Erişim                                                                                                                                                                                                                                                |
| **Ciddiyet Seviyesi**                     | **Kritik**                                                                                                                                                                                                                                                                                       |
| **Etkilenen Hedef**                       | Redis Veritabanı                                                                                                                                                                                                                                                                                 |
| **Açıklama**                              | Kimlik doğrulamasız erişim sayesinde, saldırgan Redis veritabanındaki tüm anahtarları listelemiş ve uygulamaya ait yönetici oturum token bilgisini içeren hassas bir değere ulaşmıştır. Bu token, saldırganın yönetici olarak sisteme sızmasına olanak tanır.                                    |
| **Teknik Detaylar ve PoC (Exploitation)** | Veritabanındaki tüm anahtarlar `KEYS *` komutu ile listelenmiştir. Listelenen anahtarlar arasında, yönetici oturumunu işaret eden `session:admin-001` adlı anahtar tespit edilmiştir. <br> Anahtarın değeri `GET session:admin-001` komutu ile alınmış ve yönetici token bilgisine ulaşılmıştır. |
| **Öneri (Remediation)**                   | Redis, oturum bilgileri gibi hassas veriler için kullanılmamalı veya bu veriler şifrelenmelidir. Uygulama tarafında, oturum kimlik bilgileri bellekte tutulsa dahi, Redis servisinin kimlik doğrulaması ve ağ düzeyinde kısıtlanması zorunludur.                                                 |

---

## 4. Sonuç ve Gelişim Planı

### 4.1. Sonuç

Reddict makinesi testi, Redis gibi NoSQL veritabanlarının **varsayılan ve güvensiz yapılandırmalarının** ne kadar ciddi riskler taşıdığını somut olarak göstermiştir. Portların dış dünyaya açık bırakılması ve kimlik doğrulama mekanizmasının olmaması, sistem üzerinde tam kontrol sağlamaya yetecek kadar bilgi sızıntısına neden olmuştur.

### 4.2. Öğrenilen Dersler

- **NoSQL Güvenliği:** NoSQL veritabanlarının hızlı çalışması kadar, güvenlik ayarlarının (özellikle ağ erişimi ve kimlik doğrulama) da kritik olduğu anlaşılmıştır.
- **`redis-cli` Kullanımı:** `redis-cli` gibi spesifik araçların, hedef sistemle hızlı ve etkin etkileşim kurmada ne kadar önemli olduğu deneyimlenmiştir.

### 4.3. Gelişim Planı

Bu temel erişim başarısının ardından, bir sonraki aşama olarak, yetkilendirilmiş Redis erişimi sağlandıktan sonra **Lua komutları** ve **Redis'in sistem üzerinde RCE (Uzaktan Kod Çalıştırma)** zafiyetlerine yol açabilecek diğer ileri seviye istismar yöntemlerine odaklanmak hedeflenmektedir.
