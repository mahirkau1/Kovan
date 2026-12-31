<div align="center">

# 🍯 Kovan — Yapay Zeka Entegreli Honeypot & SOC Komuta Merkezi

**İnternetten gelen gerçek saldırganları yemleyen, çalıştırdıkları her komutu kaydeden ve her saldırıyı yerel bir LLM + kural motoruyla analiz edip MITRE ATT&CK'e eşleyerek canlı bir 3D SOC komuta merkezinde gösteren, kendi sunucunda çalışan bir aldatma (deception) platformu.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Ollama](https://img.shields.io/badge/LLM-Ollama%20qwen2.5-000000?logo=ollama&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-C01830)
![Grafana](https://img.shields.io/badge/Grafana-paneller-F46800?logo=grafana&logoColor=white)

</div>

> ⚠️ **Bu bir simülasyon değil.** Kovan **gerçek internete açık** ve aşağıdaki her şey honeypot'a çarpan **gerçek, istenmemiş saldırılardan** geliyor — Mirai/IoT botnetleri, kripto madenciler, SSH kaba-kuvvet denemeleri ve dahası.

![Küresel Saldırı Haritası](images/globe.png)

---

## 🔴 Canlı durum

| Metrik | Değer |
|---|---|
| Yakalanan saldırgan oturumu | **879** |
| Tekil kaynak IP | **73** (19+ ülke) |
| Kaydedilen zararlı komut | **24.565** |
| En çok saldıran | 🇩🇪 Almanya · 🇳🇱 Hollanda · 🇻🇳 Vietnam · 🇸🇬 Singapur |
| Görülen tehditler | Mirai/IoT botnet · XMRig madenci · SSH kaba-kuvvet · kalıcılık |

*(Rakamlar canlıdır ve yeni saldırılar geldikçe sürekli artar.)*

---

## ✨ Farkı ne?

Çoğu honeypot sadece log **toplar**. Kovan onları **anlar**. Yakalanan her oturum, otomatik olarak analist seviyesinde bir karar üreten hibrit bir analiz hattından geçer:

- 🧠 **Hibrit yapay zeka analizi** — deterministik bir kural motoru zemini garantiler (47 regex kuralı → MITRE teknikleri, amaç, IOC'ler), üzerine **yerel bir LLM (Ollama / qwen2.5)** kıdemli bir SOC analisti gibi Türkçe yorum ve savunma önerisi yazar.
- 🪤 **İki tuzak** — klasik **Cowrie** (SSH/Telnet) ve saldırganı oyalamak için gerçekçi sahte kabuk çıktısı üreten **LLM destekli Beelzebub** honeypot'u.
- ⛓️ **Kill-chain yeniden kurulumu** — her komut, ilgili **MITRE ATT&CK** tekniğine ve saldırı evresine eşlenip etkileşimli bir zaman çizelgesi olarak çizilir.
- 🛰️ **Tehdit istihbaratı** — her kaynak IP, **AbuseIPDB** itibar skoru ve coğrafi konumla zenginleştirilir.
- 🌍 **3D SOC komuta merkezi** — canlı saldırı yayları, donut analizler ve gerçek zamanlı akışla fotogerçekçi, yakınlaştırılabilir bir küre.
- 🔒 **Prompt-injection'a dayanıklı** — LLM bir risk skorunu düşüremez veya IOC uyduramaz; saldırganın analisti kandırma denemeleri tespit edilip skoru yükseltir.

---

## 🖥️ Ekran görüntüleri

### Genel Bakış
Gerçek zamanlı KPI'lar, saldırı amacı / tuzak / risk dağılımı, MITRE ATT&CK kapsamı ve canlı akış.
![Genel Bakış](images/overview.png)

### Kill-Chain analizi
Bir saldırgan seç → çalıştırdığı komutları gör, her biri MITRE tekniğine ve evresine eşli, yapay zeka yorumuyla.
![Kill-Chain](images/kill-chain.png)

### Tehdit istihbaratı
AbuseIPDB itibarı + AI özetleri, en tehlikeli saldırgana göre sıralı.
![Tehdit İstihbaratı](images/threat-intel.png)

### Kampanyalar & yakalanan kimlikler
Aynı davranış tek kampanyada gruplanır; en çok denenen kullanıcı adı/şifre çiftleri öne çıkar.
![Kampanyalar](images/campaigns.png)

### Kanıtlar & IOC'ler
IP bazında yakalanan kimlikler, indirilen zararlı dosyalar (hash) ve AI analist notu.
![Kanıtlar](images/evidence.png)

---

## 🏗️ Mimari

```mermaid
flowchart LR
    A([🌐 İnternet saldırganı]) -->|router port-forward<br/>22 · 23 · 2222 · 2323| TR
    subgraph TR[🪤 Tuzaklar]
        C1[Cowrie<br/>SSH / Telnet]
        C2[Beelzebub<br/>LLM honeypot]
    end
    TR --> COL[📥 Collector]
    COL --> DB[(🗄️ PostgreSQL)]
    DB --> AI[🧠 Kural Motoru + LLM<br/>analist · ip-analist]
    AI -->|itibar| TI[🛰️ AbuseIPDB]
    AI --> DB
    DB --> UI[🖥️ SOC Komuta Merkezi :8899]
    DB --> GF[📊 Grafana]
    AI --> TG[📨 Telegram bildirimleri]
```

**Akış:** saldırgan bir tuzağa düşer → collector oturumu PostgreSQL'e normalize eder → kural motoru + LLM analiz edip tehdit istihbaratıyla zenginleştirir → sonuçlar SOC komuta merkezini, Grafana'yı ve gerçek zamanlı Telegram bildirimlerini besler.

---

## 🧠 Hibrit analiz nasıl çalışıyor?

| Katman | Görev |
|---|---|
| **Kural motoru** (deterministik) | 47 regex kuralı her komutu MITRE ATT&CK tekniklerine, bir amaç kategorisine (botnet, madenci, kalıcılık, yanal hareket…) ve IOC'lere (IP, URL, hash, cüzdan) eşler. Her zaman çalışır, yanılmaz. |
| **Yerel LLM** (Ollama, qwen2.5) | 15 yıllık kıdemli bir SOC analisti gibi davranır: oturumu yorumlar, kısa bir özet + savunma önerisi yazar, risk ve güven atar. |
| **Doğrulama & birleştirme** | LLM çıktısı JSON şemasına zorlanır, kural motoruyla doğrulanır ve birleştirilir. AI riski **düşüremez** veya IOC uyduramaz; prompt-injection denemeleri işaretlenip skoru yükseltir. |

LLM, GPU'lu ayrı bir makinede çalışır ve LAN üzerinden erişilir; böylece ağır çıkarım işlemi tuzak VM'ini hiç zorlamaz.

---

## 🧩 MITRE ATT&CK kapsamı

Kovan, saldırgan davranışını tüm Linux kill-chain boyunca sınıflandırır: **Keşif · İlk Erişim · Çalıştırma · Kalıcılık · Yetki Yükseltme · Kimlik Erişimi · Savunma Atlatma · Yanal Hareket · Komuta Kontrol · Sızdırma · Etki** — canlı trafikten 50+ teknik eşlenir.

---

## 🛠️ Teknoloji yığını

`Python` · `PostgreSQL` · `Docker Compose` · `Cowrie` · `Beelzebub` · `Ollama (qwen2.5)` · `Flask` · `D3 / globe.gl` · `Grafana` · `AbuseIPDB API` · `MITRE ATT&CK` · `Telegram Bot API`

---

## 🚀 Çalıştırma

```bash
git clone https://github.com/mahirkau1/Kovan.git
cd Kovan
cp .env.example .env     # PG şifresi, AbuseIPDB anahtarı, Telegram token ekle
docker compose --profile ai up -d --build
```

- SOC komuta merkezi → `http://<host>:8899`
- Grafana → `http://<host>:3000`

Tuzaklar host'un SSH/Telnet portlarını dinler; Kovan'ı internete açmak için (opsiyonel ama gerçek veri buradan gelir) router'dan bu portları yönlendir.

---

## ✅ Canlı çalıştığının kanıtı

Tüm stack ayakta, canlı toplamlar ve en son yakalanan saldırının zaman damgasıyla:

![Canlı kanıt](images/live-proof.png)

Ve gerçek dünya internet açıklığı (honeypot'a router port yönlendirmesi):

![İnternet açıklığı](images/internet-exposure.png)

---

## 🎯 Gösterilen yetenekler

**Blue team / detection engineering** (honeypot, MITRE ATT&CK, tespit kuralları) · **Yapay zeka/LLM entegrasyonu** (yerel çıkarım, şema zorunlu çıktı, prompt-injection savunması) · **Tehdit istihbaratı** (AbuseIPDB zenginleştirme) · **Altyapı** (Docker Compose, ağ izolasyonu, internete açık dağıtım) · **Veri görselleştirme** (3D saldırı haritası, panolar).

---

<div align="center">

**Kaan Budak tarafından geliştirildi** · sızma testi uzmanı / güvenlik mühendisi adayı
⭐ Faydalı bulduysan repo'ya yıldız bırak

</div>
