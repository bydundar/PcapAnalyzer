# Pcap Analyzer

**Pcap dosyalarını tamamen yerelde analiz eden, tehdit ve veri sızıntısı izlerini ortaya çıkaran Windows aracı** — tek `.exe`, kurulum yok, yönetici hakkı gerekmez.

Türkçe açıklama aşağıda, **[English description below](#english)**.

---

## 🇹🇷 Türkçe

### Ne işe yarıyor?

Bir `.pcap` dosyasını sürükleyip bıraktığınızda Pcap Analyzer paketleri çözer, **yüzden fazla kuralla** tarar ve şüpheli aktiviteyi önem derecesine göre listeler. Bir bulguya çift tıkladığınızda ilgili paketlere atlar.

### Neleri gösteriyor?

- **Web saldırı izleri** — SQL injection, XSS, dizin gezinme (path traversal), uzak dosya ekleme, komut enjeksiyonu, Log4j / Spring4Shell denemeleri, şüpheli User-Agent'lar (sqlmap vb.)
- **Gizlenmiş / kodlanmış yükler (v1.1.0)** — URL ve çift URL kodlaması, HTML varlıkları, `<` kaçışları, SQL yorumları ve **Base64** ile saklanmış saldırı yükleri bellekte çözülerek aranır; POST gövdesi ve çerezler de taranır. Çözülen açık metin, paket ayrıntı panelinde "Çözülmüş içerik" bölümünde gösterilir
- **Açık metin protokoller ve parolalar** — HTTP form, FTP, Telnet, SMTP/POP3/IMAP gibi şifresiz protokollerde geçen kullanıcı adı ve parolalar
- **Yanal hareket ve kimlik** — SMB/NTLM, Kerberos (etype alanları dahil), LLMNR/NBNS/WPAD zehirleme izleri
- **Veri çıkarma** — HTTP, FTP, SMB, e-posta eklerinden dosya çıkarma; ICMP gizli kanal ve DNS tüneli çözümü. Her şey bellekte çözülür, **siz kaydet demedikçe diske hiçbir şey yazılmaz**; riskli içerik `.bin` uzantısıyla ve uyarıyla kaydedilir, hiçbir dosya otomatik açılmaz veya çalıştırılmaz
- **Dosya hash göstergeleri** — trafikten çıkarılan exe, dll, rar, zip, pdf, belge gibi dosyaların SHA256 / MD5 / SHA1 değerleri Göstergeler (IOC) sekmesinde dosya adı ve kaynak/hedef IP ile listelenir; VirusTotal'da tek tıkla açılır (yalnızca hash gider)
- **Davranış analizi** — DNS/ICMP tünelleme, sızdırma, fan-out, beacon, yavaş tarama
- **İlişki haritası** — bulguların cihazlar arası bağlantısını gösteren küre/ağ görünümü
- **Göstergeler (IOC)**, konuşmalar, hedef/istemci özeti, yol (hop) ve performans/erişim tespitleri
- **Anonimleştirme** — pcap'i paylaşmadan önce hassas bilgileri (IP, ad vb.) tutarlı biçimde değiştirme

### Ekran görüntüleri

*Tüm görüntüler yapay örnek yakalama dosyalarından alınmıştır; gerçek ağ verisi içermez.*

**Web saldırı izleri — SQL injection, XSS, path traversal, Log4j…**

![Web saldırıları](screenshots/web-attacks-packets.png)

**Tehditler sekmesi — önem derecesine göre bulgular**

![Tehditler](screenshots/threats.png)

**Açık metin parola yakalama**

![Açık metin parola](screenshots/cleartext-credentials.png)

**Veri sızdırma — ICMP gizli kanal, DNS tüneli, şüpheli dosyalar**

![Veri sızdırma](screenshots/data-exfiltration.png)

**Tehdit ilişki haritası**

![Harita](screenshots/threat-map.png)

**Base64 ile gizlenmiş saldırı yükleri (v1.1.0) — kodlama bellekte çözülür, GET parametresi, POST gövdesi ve çerez taranır**

![Kodlanmış yükler](screenshots/encoded-payloads.png)

### İlkeler

- **Tek `.exe`** — kurulum yok, yönetici hakkı gerekmez
- **Veri dışarı çıkmaz** — analiz yerelde ve bellekte yapılır. İtibar sorgusu gibi çevrimiçi özellikler isteğe bağlıdır
- **Hiçbir şey kendiliğinden açılmaz veya çalışmaz**

### İndirme

[**Releases**](../../releases/latest) sayfasından `PcapAnalyzer.exe` dosyasını indirin. Windows 10/11 x64. Dosya şu an **imzasız**; SmartScreen veya kurumsal güvenlik ürünleri uyarı verebilir.

### Lisans

Derlenmiş uygulama değerlendirme ve kendi kullanımınız için serbesttir; yeniden dağıtım ve tersine mühendislik yasaktır. Ayrıntılar için [LICENSE](LICENSE).

---

## English

**A Windows tool that analyzes pcap files entirely offline and surfaces threats and data-exfiltration traces** — single `.exe`, no install, no admin rights.

### What it does

Drop a `.pcap` onto the window and Pcap Analyzer dissects the packets, runs **100+ detection rules** and lists suspicious activity by severity. Double-click a finding to jump to the related packets.

### What it detects

- **Web attack traces** — SQL injection, XSS, path traversal, remote file inclusion, command injection, Log4j / Spring4Shell attempts, suspicious User-Agents (sqlmap, etc.)
- **Obfuscated / encoded payloads (v1.1.0)** — URL and double-URL encoding, HTML entities, `<` escapes, SQL comments and **Base64**-hidden attack payloads are decoded in memory and scanned; POST bodies and cookies are inspected too. The decoded plain text is shown in the packet details under "Çözülmüş içerik" (decoded content)
- **Cleartext protocols and passwords** — usernames and passwords in HTTP forms, FTP, Telnet, SMTP/POP3/IMAP
- **Lateral movement and identity** — SMB/NTLM, Kerberos (including etype fields), LLMNR/NBNS/WPAD poisoning
- **Data extraction** — recover files from HTTP, FTP, SMB and e-mail attachments; decode ICMP covert channels and DNS tunnels. Everything is decoded in memory and **nothing is written to disk until you click save**; risky content is saved as `.bin` with a warning, and nothing is ever opened or executed automatically
- **File hash indicators** — SHA256 / MD5 / SHA1 of files carried in the traffic (exe, dll, rar, zip, pdf, documents…) are listed in the Indicators (IOC) tab with file name and source/destination IP; open them in VirusTotal with one click (only the hash is sent)
- **Behavior analysis** — DNS/ICMP tunneling, exfiltration, fan-out, beaconing, slow scans
- **Relationship map** of findings across hosts
- **Indicators (IOC)**, conversations, client/server summary, path (hop) and performance/reachability findings
- **Anonymization** — consistently replace sensitive values (IPs, names, …) before sharing a capture

### Screenshots

*All screenshots come from synthetic sample captures and contain no real network data.* See the images above.

### Principles

- **Single `.exe`** — no install, no admin rights
- **Data stays local** — analysis happens locally, in memory. Online features such as reputation lookups are optional
- **Nothing is opened or executed automatically**

### Download

Get `PcapAnalyzer.exe` from the [**Releases**](../../releases/latest) page. Windows 10/11 x64. The file is currently **unsigned**, so SmartScreen or corporate security products may warn.

### License

The compiled application may be downloaded and used for evaluation and your own use; redistribution and reverse engineering are not permitted. See [LICENSE](LICENSE).
