# 🎯 Bug-Bounty-Methodology

Bu depo, siber güvenlik araştırmaları ve hata avcılığı (Bug Bounty) süreçlerimi sistematik bir düzene oturtmak için oluşturulmuş **kapsamlı bir metodoloji çerçevesi** ve **kişisel bilgi tabanıdır.**

Buradaki temel amaç; dağınık test süreçlerinden kurtulup, keşiften (recon) raporlamaya kadar her adımı bir mühendislik disipliniyle yönetmek ve profesyonel bir güvenlik zihniyeti (security mindset) geliştirmektir.

---

## 🌍 Dünya Çapındaki Benzer Ekosistemler ve Kaynaklar (Rakip Analizi)

Bug Bounty ve siber güvenlik yarışmaları (CTF) alanında dünya çapında kabul görmüş, referans alınan ve "rakip" olarak değerlendirilebilecek en iyi metodoloji depoları şunlardır:

1. **[jhaddix/bug-bounty-methodology](https://github.com/jhaddix/bug-bounty-methodology):**
   - **Odak:** Dünyanın en tanınmış Bug Hunter'larından Jason Haddix'in ünlü metodolojisi. 
   - **Kullanım Amacı:** Kapsamlı varlık keşfi (recon) süreçlerinde bir endüstri standardı olarak referans alınmaktadır.

2. **[swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings):**
   - **Odak:** Web uygulaması güvenliği ve siber güvenlik yarışmaları (CTF) için devasa payload ve bypass arşivi.
   - **Kullanım Amacı:** Bulunan zafiyetlerin doğrulanması (exploitation) için gerekli istismar kodlarını ve betiklerini bulmak.

3. **[projectdiscovery/nuclei-templates](https://github.com/projectdiscovery/nuclei-templates):**
   - **Odak:** Topluluk odaklı zafiyet tarama motoru olan Nuclei için yazılmış binlerce güvenlik açık şablonu (kaynak kodu).
   - **Kullanım Amacı:** Yeni keşfedilen zafiyetlerin kaynak kodlarını analiz ederek kendi otomasyon araçlarımızı geliştirmek.

4. **[EdOverflow/bugbounty-cheatsheet](https://github.com/EdOverflow/bugbounty-cheatsheet):**
   - **Odak:** Hata avcıları için özel "Cheat Sheet" (Kopya kağıdı) koleksiyonu.
   - **Kullanım Amacı:** Test aşamasında ve raporlama standartlarını oluştururken pratik rehberlik almak.

5. **[KingOfBugbounty/KingOfBugBountyTips](https://github.com/KingOfBugbounty/KingOfBugBountyTips):**
   - **Odak:** Siber güvenlik komünitesinin paylaştığı güncel "Bug Bounty İpuçları" ve bash/python scriptleri.
   - **Kullanım Amacı:** Komut satırı betikleri (one-liner) ile araç çantamızı genişletmek.

💡 *Not: Bizim depomuzun bu devasa kaynaklardan temel farkı; sadece payload yığını oluşturmak yerine, tamamen **kendi hata avcılığı reflekslerimize ve zihniyetimize göre kişiselleştirilmiş, uçtan uca uygulanabilir bir süreç haritası** olmasıdır.*

---

## 📁 Depo Yapısı (Repository Structure)

*   `01-Kesif-Metodolojisi/`: Varlık keşfi, subdomain tespiti ve parmak izi çıkarma teknikleri.
*   `02-Zafiyet-Analizi/`: OWASP Top 10, API güvenliği ve iş mantığı (business logic) hataları üzerine derinlemesine çalışmalar.
*   `03-Arac-Cantasi/`: Yapılandırma dosyaları, özel scriptler ve kullanılan araçlar için "cheat sheet"ler.
*   `04-Raporlama-Taslaklari/`: Etkiyi ve kritikliliği net bir şekilde aktaran profesyonel rapor yapıları.
*   `05-Gelisim-Gunlugu/`: Haftalık teknik değerlendirmeler, analiz edilen "write-up"lar ve çıkarılan dersler.

---

## 🔍 Faz 1: Keşif (Reconnaissance) Akışı

Bug Bounty'de başarının anahtarı, başkalarının bakmadığı varlıkları bulmaktır. Takip ettiğim döngü:

1.  **Pasif Keşif:** WHOIS, Shodan, Censys ve Wayback Machine kullanarak veri toplama.
2.  **Aktif Keşif:** Subdomain brute-forcing (Amass, Subfinder) ve DNS sorgulama.
3.  **Zafiyet Haritalama:** Port tarama (Nmap/Rustscan), teknoloji yığını tespiti ve dizin tarama (ffuf/dirsearch).

---

## 🛡️ Faz 2: Odaklanılan Zafiyet Alanları

Bu repo kapsamında aşağıdaki alanlarda teorik ve pratik uzmanlık geliştirilmektedir:

*   **Erişim Kontrol Hataları:** IDOR, Yetki Yükseltme (Privilege Escalation) ve CORS hatalı yapılandırmaları.
*   **Enjeksiyon Saldırıları:** SQLi, Komut Enjeksiyonu ve SSTI (Server Side Template Injection).
*   **XSS (Cross-Site Scripting):** Reflected, Stored ve DOM-based teknikleri.
*   **İş Mantığı Hataları:** Ödeme sistemleri, şifre sıfırlama akışları ve davetiye sistemlerindeki mantıksal açıklar.
*   **Altyapı Zafiyetleri:** Subdomain takeover, hatalı yapılandırılmış bulut depolama alanları (S3/Azure) ve hassas dosya ifşaları (`.git`, `.env`).

---

## 📝 Raporlama Standartları

Bulunan her zafiyet, triyaj ekibine en net bilgiyi sunmak adına şu formatta dökümante edilir:

> **[Başlık]** - Zafiyetin kısa ve öz tanımı.  
> **[Kritiklik]** - CVSS 3.1 skoru baz alınarak belirlenen seviye (Düşük/Orta/Yüksek/Kritik).  
> **[Özet]** - Zafiyetin genel açıklaması.  
> **[Yeniden Üretme Adımları]** - Adım adım, hatayı tetikleme rehberi.  
> **[Etki]** - Zafiyetin teknik ve iş birimi üzerindeki olası sonuçları.  
> **[Çözüm Önerisi]** - Yazılım ekibi için uygulanabilir düzeltme tavsiyeleri.

---

## 📈 Gelişim ve Para Kazanma Stratejisi

1.  **VDP Aşaması:** Başlangıçta para ödülü yerine itibar puanı veren programlara odaklanarak teknik yetkinlik kazanmak.
2.  **Niş Alan Belirleme:** Rekabetin az olduğu alanlarda (örneğin GraphQL veya Mobil Uygulama testleri) derinleşmek.
3.  **Otomasyon:** Keşif sürecinin rutin kısımlarını kendi scriptlerimle otomatikleştirerek manuel teste daha fazla vakit ayırmak.
4.  **Vaka Analizi:** Yayınlanmış (disclosed) raporları inceleyerek başarılı avcıların mantık yürütme süreçlerini analiz etmek.

---

## 📚 Kaynaklar

*   **OWASP Top 10:** Web güvenliği için altın standart.
*   **PortSwigger Academy:** Uygulamalı laboratuvar ortamları.
*   **HackerOne / Bugcrowd:** Global hata avcılığı platformları.

---
*Yasal Uyarı: Bu depoda yer alan bilgiler sadece eğitim amaçlıdır. İzin alınmadan sistemler üzerinde test yapılması yasa dışıdır. Her zaman program politikalarına ve "Etik Kurallara" uygun hareket edilmelidir.*

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🎯 Bug-Bounty-Methodology — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/Bug-Bounty-Methodology#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/Bug-Bounty-Methodology#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
