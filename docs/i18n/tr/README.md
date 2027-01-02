# README (Türkçe)

🌐 **Languages:** 🇺🇸 [English](../../../README.md) · 🇩🇪 [de](../de/README.md) · 🇮🇷 [fa](../fa/README.md)

---

<div align="center">

<img src="../../diagrams/readme-compass-hero.svg" width="100%" alt="Pusula. Tek uç nokta. Her sağlayıcı. Rotayı tek bir ibre seçer. npx pusula ile çalıştırın; API ve pano 20128 numaralı bağlantı noktasını paylaşır."/>

# 🧭 Pusula

**Her yapay zekâ sağlayıcısı için tek uç nokta ve rotayı seçen bir pusula.**

[![npm version](https://img.shields.io/npm/v/pusula?color=cb3837&logo=npm)](https://www.npmjs.com/package/pusula)
[![GHCR](https://img.shields.io/badge/GHCR-ghcr.io%2Fferhat--yasinoglu%2Fpusula-2496ED?logo=docker&logoColor=white)](https://github.com/Ferhat-Yasinoglu/pusula/pkgs/container/pusula)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](../../../LICENSE)
[![Stars](https://img.shields.io/github/stars/Ferhat-Yasinoglu/pusula?style=social)](https://github.com/Ferhat-Yasinoglu/pusula)

[Web sitesi](https://pusula.afghancode.com/landing) · [Belgeler](https://pusula.afghancode.com/docs) · [Hızlı başlangıç](#quick-start) · [Yol haritası](../../../ROADMAP.md) · [Sorunlar](https://github.com/Ferhat-Yasinoglu/pusula/issues)

</div>

Claude Code, Codex, Cursor ve diğer araçlarınızı olduğu gibi bırakın. Temel URL'lerini Pusula'ya yöneltin; her istek 375 sağlayıcı arasında yönlendirilir (157'sinin ücretsiz katmanı var ya da anahtar gerektirmiyor) ve biri çöktüğünde ya da hız sınırına takıldığında otomatik olarak yedeğe geçilir.

```bash
npx pusula
```

API ve pano tek bağlantı noktasında açılır: `http://localhost:20128`.

|      375 sağlayıcı      | 157 ücretsiz katman ya da anahtarsız | 20 yönlendirme stratejisi  |          16 etken           |    37 CLI ve ajan     |    110 araçlı MCP sunucusu    |
| :---------------------: | :----------------------------------: | :------------------------: | :-------------------------: | :-------------------: | :---------------------------: |
| tek bir `/v1` arkasında |            aynı katalogda            | ya da kendinizinkini kurun | her `auto` isteğini puanlar | hazır yapılandırılmış | stdio · SSE · streamable HTTP |

<div align="center">
  <b>🌐 4 dilde</b>
  <br/><br/>
  <a href="../../../README.md"><img src="../../assets/flags/us.svg" width="30" alt="English (en)" title="English (en)"></a>
  <a href="README.md"><img src="../../assets/flags/tr.svg" width="30" alt="Türkçe (tr)" title="Türkçe (tr)"></a>
  <a href="../de/README.md"><img src="../../assets/flags/de.svg" width="30" alt="Deutsch (de)" title="Deutsch (de)"></a>
  <a href="../fa/README.md"><img src="../../assets/flags/ir.svg" width="30" alt="فارسی (fa)" title="فارسی (fa)"></a>
</div>

<br/>

## 045° · Ağ — her isteğin kendi rotası

Pusula harekete geçmeden önce haritayı okur: her istek puanlanır, en iyi rotadan gönderilir ve bir yol kapandığında kendiliğinden yedeğe geçer.

<img src="../../diagrams/tier-cascade.svg" width="100%" alt="İstek akışı: IDE'niz veya CLI'niz tek bir yerel uç noktayı, http://localhost:20128/v1 adresini çağırır. Pusula yönlendiricisi, sağlıklı bir hedef kaldığı sürece dört sağlayıcı katmanı arasında geçiş yapabilir: abonelik, API anahtarı, ucuz ve ücretsiz."/>

<br/>

## 090° · Katalog — 375 sağlayıcı, tek katalog

Büyük laboratuvarlardan ücretsiz katmanlara; sohbet ve kodlama, web araması, web getirme, gömme ve video. 157'sinin ücretsiz katmanı var ya da anahtar gerektirmiyor; 4'ü yerel CLI köprüsü.

Ücretsiz katmanlar toplamda **ayda ~1,62 milyar ücretsiz token** eder. Pusula **34 yinelenen havuz anahtarında 467 ücretsiz katman girdisini** kataloglar ve paylaşılan her havuzu bir kez sayar; yalnızca bölgesel kimlik doğrulamasından sonra açılan kotalar ayrı gösterilir (bölgesel kimlik doğrulamasının ardında +~6M) ve başlık rakamına hiçbir zaman eklenmez. Canlı rakam panoda `/dashboard/free-tiers` sayfasındadır; yöntem [FREE_TIERS.md](docs/reference/FREE_TIERS.md) belgesindedir.

<img src="../../diagrams/free-tier-budget.svg" width="100%" alt="Ücretsiz katman bütçe kartı: ayda yaklaşık 1,62 milyar ücretsiz token, paylaşılan her havuz bir kez sayılır; kullanılan ve kalan miktarlar panoda canlı görünür."/>

Her sağlayıcı, modelleri ve kimlik doğrulama türüyle: [PROVIDER_REFERENCE.md](docs/reference/PROVIDER_REFERENCE.md).

<br/>

## 135° · Yönlendirme — okuyabileceğiniz yönlendirme

Bir kombo, bir model listesi ile bir stratejiden oluşur. Modeli `auto` yapın; Pusula önündeki istek için her adayı puanlar. Başka bir strateji seçerseniz sırayı siz belirlersiniz.

- **20 yönlendirme stratejisi.** Her biri farklı bir soruyu yanıtlar: en ucuz, en hızlı, en çok kotası kalan, en geniş bağlam ya da konuyu tartışarak karara bağlayan bir panel.
- **`auto` bir adayı nasıl puanlar: 16 etken.** Her etken, istek başına canlı veriden ölçülür; ağırlıklar her birinin ne kadar oy kullanacağını belirler ve kombo başına yeniden ayarlanabilir.

<img src="../../diagrams/strategies-grid.svg" width="100%" alt="Yönlendirme stratejisi akışları: priority, fill-first, weighted, round-robin ve diğerleri; her biri bir isteğin hedefleri arasında izlediği yol olarak çizilmiştir."/>

Strateji tablosu ve puanlama ağırlıkları: [AUTO-COMBO.md](docs/routing/AUTO-COMBO.md).

<br/>

## 180° · Dayanıklılık — tek bir bozuk anahtar bir sağlayıcıyı düşürmemeli

Hatalar, onları açıklayan en küçük kapsamda yalıtılır. Hız sınırına takılan bir model yalnızca o modeli kilitler, bozuk bir anahtar yalnızca o bağlantıyı bekletir; sağlayıcının tamamı ise ancak yinelenen sunucu hatalarından sonra devre dışı bırakılır.

| Bağlantı profili | Devre kesici şu kadar hatadan sonra açılır | Yeniden deneme süresi |
| ---------------- | -----------------------------------------: | --------------------: |
| OAuth            |                                     8 hata |                 60 sn |
| API anahtarı     |                                    12 hata |                 30 sn |
| Yerel            |                                     2 hata |                 15 sn |

Her varsayılan ortam değişkenleriyle değiştirilebilir: [RESILIENCE_GUIDE.md](docs/architecture/RESILIENCE_GUIDE.md).

<img src="../../diagrams/resilience-layers.svg" width="100%" alt="Üç dayanıklılık katmanı: sağlayıcı devre kesicisi, bağlantı başına bekleme süresi ve model başına kilit; her birinin kendi kapsamı vardır."/>

<br/>

## 225° · Araçlar — elinizdeki araçları koruyun

37 CLI, düzenleyici ve ajan hazır yapılandırılmış olarak gelir; Claude Code, Codex CLI ve Cursor bunların arasındadır. Tek bir temel URL'yi değiştirin, iş akışınız aynı kalsın.

```txt
Base URL: http://localhost:20128/v1
API key:  Pano → Endpoints sayfasından kopyalayın
Model:    auto        (ya da herhangi bir sağlayıcı/model veya kurduğunuz bir kombonun adı)
```

OpenAI, Anthropic, Gemini ve Responses API biçimlerindeki isteklerin hepsi kabul edilir. Araç başına kurulum: [CLI-TOOLS.md](docs/reference/CLI-TOOLS.md).

<img src="../../diagrams/cli-terminal.svg" width="100%" alt="Bağlı sağlayıcıları bir terminalde listeleyen pusula komut satırı."/>

<br/>

## 270° · Sıkıştırma ve MCP — ücretsiz katmanları daha uzağa taşıyın

İstemler gönderilmeden önce sıkıştırılır, yinelenen yanıtlar önbelleğe alınır. Her yanıt başlığı ne olduğunu söyler. Hat 12 motorlu bir yığındır; her motor kayıpsız ya da kayıplı olarak etiketlenir ve uygun iş yüklerinde ölçülen tasarruf %15 ile %95 arasındadır.

<img src="../../diagrams/compression-pipeline.svg" width="100%" alt="Sıkıştırma hattı: bir istem, sağlayıcıya gönderilmeden önce motor yığınından geçer."/>

Aynı ağ geçidi bir araç sunucusu ve bir ajandır; böylece yönlendirme, kota ve sağlık durumu bir ajanın sorabileceği bilgilere dönüşür:

- **110 araçlı MCP sunucusu**, 33 kapsam ve üç aktarım (stdio, SSE, streamable HTTP): [MCP-SERVER.md](docs/frameworks/MCP-SERVER.md)
- JSON-RPC 2.0 üzerinden **A2A ajanı**: [A2A-SERVER.md](docs/frameworks/A2A-SERVER.md)

Motorların nasıl çalıştığı ve nasıl ayarlanacağı: [COMPRESSION_GUIDE.md](docs/compression/COMPRESSION_GUIDE.md).

<br/>

## 315° · Pano — bir YAML dosyası değil, bir pano

Sağlayıcılar, kombolar, anahtarlar, kullanım, maliyetler ve sağlık durumu tek bir yerel sayfada. Her şey Pusula'yı çalıştıran makinede kalır.

<img src="../../screenshots/MainPusula.png" alt="Pusula panosu" width="820"/>

- **Beklemede şifreli.** Kimlik bilgileri yerel bir SQLite dosyasında AES-256-GCM ile saklanır.
- **Tek bağlantı noktası.** API ve pano `20128` numarasını paylaşır.
- **Hesap yok.** Kaydolacak bir yer yok; ilk çalıştırma veri dizinini ve şifreleme anahtarını oluşturur.

<img src="../../diagrams/privacy-local.svg" width="100%" alt="Özel ve önce yerel: anahtarlarınız, makineniz, verileriniz."/>

<br/>

<a id="quick-start"></a>

## ⚡ Hızlı Başlangıç

**Üç adımda hazır.** Derleme yok, yapılandırma dosyası yok.

**1) Çalıştırın**

```bash
npx pusula
```

Node 22.22.2 ya da daha yenisi gerekir (22.x ya da 24.x–26.x). Kalıcı kurulum için `npm install -g pusula` kullanın, ardından `pusula` komutunu çalıştırın.

**2) Sağlayıcıları bağlayın**

`http://localhost:20128` adresini açın, **Providers** sayfasına gidin ve OAuth ile oturum açın, bir API anahtarı yapıştırın ya da ücretsiz bir katman seçin. **Endpoints** sayfasından her istemciniz için bir API anahtarı oluşturun.

**3) Araçlarınızı ona yöneltin**

Temel URL'yi `http://localhost:20128/v1` yapın ve model adı olarak `auto` ya da kurduğunuz bir kombonun adını kullanın.

```bash
# En az bir sağlayıcı bağladıktan sonra `auto` onun üzerinden yönlendirir:
curl http://localhost:20128/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"auto","messages":[{"role":"user","content":"Hello!"}]}'

# Anahtarınızın erişebildiği modelleri listeleyin:
curl http://localhost:20128/v1/models -H "Authorization: Bearer YOUR_KEY"
```

Tam anlatım: [QUICK-START.md](docs/getting-started/QUICK-START.md) · Kurulum sorunları: [TROUBLESHOOTING.md](docs/guides/TROUBLESHOOTING.md)

<br/>

## 📦 Daha fazla kurulum yöntemi — Docker, Bun, kaynak kod, pnpm, Nix, Podman

**🐳 Docker**

```bash
docker run -d --name pusula --restart unless-stopped --stop-timeout 40 \
  -p 127.0.0.1:20128:20128 -v pusula-data:/app/data ghcr.io/ferhat-yasinoglu/pusula:main
```

`:main` etiketi `main` dalına yapılan her push'ta yeniden derlenir. Henüz etiketli bir sürüm yayımlanmadığı için `:latest` ve `:X.Y.Z` etiketleri yok; sürümler yayımlandığında `:latest` en yüksek kararlı SemVer sürümünü takip eder, GitOps için `:X.Y.Z` ile bir sürümü sabitleyebilirsiniz. Bkz. [Docker Sürüm Kanalları](docs/guides/DOCKER_GUIDE.md#sürüm-kanalları). İmaj **`PUSULA_MEMORY_MB=1024`** değerini sabitler. Bu, pano ve hafif bir sohbet için yeterlidir. **Kodlama ajanları** (Claude Code, Codex, Grok, vb.'den gelen `POST /v1/responses`), çok daha büyük bir V8 heap alanına ihtiyaç duyar; aksi takdirde iki örtüşen uzun bağlam altında süreç ~12 GiB seviyesinde `FATAL ERROR` verir. Konteyneri heap boyutunun üzerinde boyutlandırın (yerel arabellekler V8'in dışında yer alır):

| İş Yükü                            | Heap (`-e PUSULA_MEMORY_MB`) | Konteyner (`--memory`) |
| ---------------------------------- | ---------------------------- | ---------------------- |
| Pano / hafif sohbet                | `1024` (imaj varsayılanı)    | ≥2 g                   |
| Tek bir kodlama ajanı              | `8192`                       | ≥10 g                  |
| İki eşzamanlı uzun `/v1/responses` | `10240`–`12288`              | ≥12–16 g               |

```bash
docker run -d --name pusula --restart unless-stopped --stop-timeout 40 \
  -e PUSULA_MEMORY_MB=8192 --memory=10g \
  -p 127.0.0.1:20128:20128 -v pusula-data:/app/data ghcr.io/ferhat-yasinoglu/pusula:main
```

Tam tablo: [Docker Kılavuzu — çalışma zamanı RAM](docs/guides/DOCKER_GUIDE.md#kodlama-ajanları-için-çalışma-zamanı-rami).

> **Geliştirme kanalı:** `ghcr.io/ferhat-yasinoglu/pusula:main` (ayrıca Chromium içeren `:main-web` ve
> `:main-bun`) `main` dalına yapılan her push'ta yeniden derlenir. Kendi sunucunuzu
> [`scripts/ops/vps-auto-update/`](../../../scripts/ops/vps-auto-update/README.md) içindeki
> çekme tabanlı güncelleyiciyle bu imaja göre güncel tutabilirsiniz. Bu etiketler değişkendir; sabitlenmiş bir üretim kanalı değildir.

**🥟 Bun**

Bun desteklenen bir çalışma zamanı değil, en iyi çaba esaslı bir uyumluluk yoludur: `bun install` ve `bun install -g pusula`, Bun çalışma zamanı algılamasıyla başlar:

- **Yerleşik `bun:sqlite`**: Pusula, Bun altında çalışırken Bun'ın yerleşik `bun:sqlite` sürücüsünü kullanır; Node.js altında `better-sqlite3` veya `sql.js`'e geri döner.
- **Geliştirmede otomatik Webpack paketleyici seçimi**: Bun çalışma zamanı altında geliştirme (`bun --bun run dev`) Bun'ı otomatik olarak algılar ve yerel V8 bağlama uyumsuzluklarını önlemek için Turbopack yerine Webpack kullanır. Üretim derlemeleri (`bun run build`) Node'daki gibi `PUSULA_USE_TURBOPACK` değerine uyar: varsayılan Turbopack'tir; Webpack ile derlemek için `PUSULA_USE_TURBOPACK=0` kullanın (`Dockerfile.bun` bunu bir `--build-arg` olarak sunar).
- **Özel Bun Dockerfile**: Yerel Bun üretim dağıtımları için çok aşamalı `Dockerfile.bun` (`docker build -f Dockerfile.bun -t pusula:bun .`).

```bash
# Bun ile kurun ve çalıştırın
bun install
bun --bun run dev
```

**🛠️ Kaynak koddan**

```bash
cp .env.example .env && npm install
PORT=20128 npm run dev
```

**📦 pnpm**

```bash
pnpm add -g pusula@latest --allow-build=better-sqlite3 --allow-build=@swc/core && pusula
```

**🔧 Nix (Flake)**

```bash
# Nix flakes kullanarak
nix develop
npm run dev
```

📖 [Docker Kılavuzu](docs/guides/DOCKER_GUIDE.md) — Compose profilleri, Caddy HTTPS, Cloudflare tünelleri.

**🦭 Podman**

```bash
# 1. Bind-mount veri dizinini hazırlayın
mkdir -p data

# 2. Yalnızca Linux + yerel rootless Podman (asla uzak Podman Machine istemcisi değil):
podman unshare chown 1000:1000 ./data

# 3. Çalışma zamanı ipucunu ayarlayın, yerel Compose imajını derleyin ve başlatın
echo "CONTAINER_HOST=podman" >> .env
podman compose --profile base up -d --build
```

macOS veya Windows üzerinde Podman uzak bir Podman Machine kullanır: `podman unshare` adımını atlayın ve
[topolojiye özel veri dizini rehberini](../../../contrib/podman/README.md#data-directory-permissions-by-topology) izleyin.

📖 [Podman Kılavuzu](../../../contrib/podman/README.md) — Compose derlemeleri, Podman Machine ve
Linux/systemd Quadlet kurulumu.

**⚡ Daha hızlı / daha hafif kurulum (yerel derlemeyi atlayın)**

Yerel SQLite motoru (`better-sqlite3`) **isteğe bağlı** bir bağımlılıktır; bu nedenle genel bir
kurulum asla kaynak koddan derlemeyi beklemez: platformunuza/Node sürümünüze uygun önceden derlenmiş bir ikili dosya olduğunda onu kullanır, aksi takdirde şeffaf bir şekilde saf JS motoruna
(Node 22+ üzerinde `node:sqlite`, aksi halde paketlenmiş `sql.js` WASM) geri döner — derleme araçları gerekmez.

Kurulum sonrası **yerel ısınma** adımını tamamen atlamak için (CI, headless veya yavaş makineler).
Not: bu yalnızca yerel SQLite ısınma adımını (`scripts/postinstall.mjs`) atlar; ikili kopyalama/onarım
kancası (`scripts/build/postinstall.mjs`) normal şekilde çalışmaya devam eder:

```bash
PUSULA_SKIP_POSTINSTALL=1 npm install -g pusula   # CI=1 de bunu atlar
```

En hızlı kurulumlar için **pnpm** tercih edin (içerik adresli depolama + hard linkler — yukarıya bakın).
Panosuz, headless bir çalışma zamanı için `pusula serve --headless` komutunu çalıştırın (ya da Docker
içinde de geçerli olan `PUSULA_HEADLESS=1` değişkenini ayarlayın) — bkz. [Headless Mode](../../guides/HEADLESS.md).
CLI ve web panosu aynı port üzerinde
aynı süreç tarafından sunulur, bu nedenle bugün için ayrı bir yalnızca CLI paketi bulunmamaktadır.

<br/>

<div align="center">

## 📧 Topluluk ve Yardım

> Her şey GitHub üzerinde — bir issue açın ya da bir pull request gönderin.

| Kanal                     | Nerede / Nasıl                                                                                                                                               |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 🐛 **Hata bildirimi**     | [bir issue açın](https://github.com/Ferhat-Yasinoglu/pusula/issues) — `pusula doctor` çıktısını ekleyin (kaynak koddan çalışıyorsanız `npm run system-info`) |
| 💡 **Özellik isteği**     | özellik isteği şablonuyla [bir issue açın](https://github.com/Ferhat-Yasinoglu/pusula/issues/new/choose)                                                     |
| 💬 **Sorular ve yardım**  | [bir issue açın](https://github.com/Ferhat-Yasinoglu/pusula/issues/new/choose) — kurulum yardımı, sağlayıcı ipuçları, yol haritası fikirleri                 |
| 🔒 **Güvenlik bildirimi** | [özel güvenlik bildirimi](https://github.com/Ferhat-Yasinoglu/pusula/security/advisories/new) — bkz. [SECURITY.md](SECURITY.md)                              |
| 📦 **Kaynak kod**         | [github.com/Ferhat-Yasinoglu/pusula](https://github.com/Ferhat-Yasinoglu/pusula)                                                                             |
| 🤝 **Katkıda bulunun**    | [CONTRIBUTING.md](CONTRIBUTING.md) · [açık issue'lar](https://github.com/Ferhat-Yasinoglu/pusula/issues)                                                     |

</div>

---

<br/>
<div align="center">

## 🛠️ Teknoloji Yığını

</div>

<table>
  <tr><th align="left">Katman</th><th align="left">Teknoloji</th></tr>
  <tr><td nowrap><b>Çalışma Zamanı</b></td><td>Node.js 22.x (≥22.22.2) veya 24.x–26.x — <code>&gt;=22.22.2 &lt;23 || &gt;=24.0.0 &lt;27</code></td></tr>
  <tr><td nowrap><b>Dil</b></td><td>TypeScript 6.0 — <code>src/</code> ve <code>open-sse/</code>, 16 JS/CJS worker ve MITM ara katman (shim) dosyası dışında TypeScript'tir; <code>no-explicit-any</code> kuralı <code>open-sse/</code> ve <code>tests/</code> içinde hatadır, eski örnekler bir ratchet ile dondurulmuştur</td></tr>
  <tr><td nowrap><b>Çerçeve</b></td><td>Next.js 16 + React 19 + Tailwind CSS 4</td></tr>
  <tr><td nowrap><b>Veritabanı</b></td><td>better-sqlite3 (SQLite, WAL journaling) — <code>src/lib/db/</code> içinde 147 modül, 210 migrasyon</td></tr>
  <tr><td nowrap><b>Bellek</b></td><td>SQLite FTS5 tam metin + int8-nicelenmiş vektör gömüleri, tipik bozunma</td></tr>
  <tr><td nowrap><b>Şemalar</b></td><td>Zod 4 — MCP araç G/Ç doğrulama + API sözleşmeleri</td></tr>
  <tr><td nowrap><b>Protokoller</b></td><td>MCP (stdio / HTTP / SSE) + A2A v0.3 (JSON-RPC 2.0 + SSE)</td></tr>
  <tr><td nowrap><b>Akış</b></td><td>Server-Sent Events (SSE) + WebSocket köprüsü (<code>/v1/ws</code>)</td></tr>
  <tr><td nowrap><b>Sıkıştırma</b></td><td>12 motorlu işlem hattı — RTK, Caveman, Headroom (TOON/GCF codec'leri), LLMLingua-2 (TinyBERT ONNX), OmniGlyph</td></tr>
  <tr><td nowrap><b>Kimlik Doğrulama &amp; Güvenlik</b></td><td>OAuth 2.0 (PKCE) + JWT + API Anahtarları + MCP kapsamlı kimlik doğrulama · Depolanan veride AES-256-GCM · DOMPurify</td></tr>
  <tr><td nowrap><b>Gizlilik</b></td><td>wreq-js — JA3 / JA4 TLS parmak izi taklidi, 4 seviyeli proxy (hesap / sağlayıcı / kombo / genel)</td></tr>
  <tr><td nowrap><b>Esneklik</b></td><td>Devre kesici, üstel geri çekilme, anti-thundering-herd, otomatik-kombo kendi kendini onarma</td></tr>
  <tr><td nowrap><b>Günlükleme</b></td><td>pino — istek bağlamıyla yapılandırılmış JSON günlükleri</td></tr>
  <tr><td nowrap><b>Test</b></td><td>Node.js test çalıştırıcısı + Vitest — 7.900'den fazla izlenen test dosyasında (birim, entegrasyon, E2E, güvenlik, ekosistem) <b>56.000'den fazla statik test bildirimi</b></td></tr>
  <tr><td nowrap><b>Platformlar</b></td><td>Masaüstü (Electron) · Android (Termux) · PWA (herhangi bir tarayıcı)</td></tr>
  <tr><td nowrap><b>CI/CD</b></td><td>GitHub Actions — <code>main</code> dalına yapılan her push'ta GHCR imajları (<code>:main</code>, <code>:main-web</code>, <code>:main-bun</code>); her GitHub sürümünde npm yayını + sürüm numaralı GHCR etiketleri</td></tr>
  <tr><td nowrap><b>Bağlantılar</b></td><td><a href="https://github.com/Ferhat-Yasinoglu/pusula">GitHub</a> · <a href="https://www.npmjs.com/package/pusula">npm</a> · <a href="https://github.com/Ferhat-Yasinoglu/pusula/pkgs/container/pusula">GHCR</a></td></tr>
</table>

<div align="center">

<br/>

## 📖 Dokümantasyon

</div>

### 📘 Başlarken

<table>
  <tr><th align="left">Belge</th><th align="left">Açıklama</th></tr>
  <tr><td nowrap><b><a href="docs/guides/USER_GUIDE.md">Kullanıcı Kılavuzu</a></b></td><td>Sağlayıcılar, kombinasyonlar, CLI entegrasyonu, dağıtım</td></tr>
  <tr><td nowrap><b><a href="docs/guides/SETUP_GUIDE.md">Kurulum Kılavuzu</a></b></td><td>Tüm kurulum yöntemleri, CLI aracı yapılandırmaları, protokol kurulumu, zaman aşımı ayarları</td></tr>
  <tr><td nowrap><b><a href="docs/reference/CLI-TOOLS.md">CLI Araçları Kılavuzu</a></b></td><td>Claude Code, Codex, Cursor, Cline, OpenClaw, Kilo ve Copilot için araca özel kurulum</td></tr>
  <tr><td nowrap><b><a href="docs/guides/REMOTE-MODE.md">Uzak Mod</a></b></td><td>Kapsamlı erişim belirteçleri aracılığıyla dizüstü bilgisayarınızın CLI'ından uzaktaki bir Pusula'yı (VPS) yönetin</td></tr>
  <tr><td nowrap><b><a href="docs/guides/CLAUDE-CODE-CONFIGURATION.md">Claude Code Yapılandırması</a></b></td><td><code>launch</code> ve model başına profillerle Claude Code'u Pusula'ya (yerel/uzak) yönlendirin</td></tr>
  <tr><td nowrap><b><a href="#-hızlı-başlangıç">Hızlı Başlangıç</a></b></td><td>4 adımda kurulum → bağlantı → yapılandırma → doğrulama</td></tr>
</table>

### 🔧 Operasyonlar ve Dağıtım

<table>
  <tr><th align="left">Belge</th><th align="left">Açıklama</th></tr>
  <tr><td nowrap><b><a href="docs/guides/DOCKER_GUIDE.md">Docker Kılavuzu</a></b></td><td>Docker çalıştırma, Compose profilleri, Caddy HTTPS, tüneller, imaj etiketleri</td></tr>
  <tr><td nowrap><b><a href="../../../contrib/podman/README.md">Podman Kılavuzu</a></b></td><td>Quadlet systemd birimleri (Linux), Linux/macOS/Windows üzerinde <code>podman compose</code>, veri dizini izinleri</td></tr>
  <tr><td nowrap><b><a href="docs/ops/VM_DEPLOYMENT_GUIDE.md">VM Dağıtımı</a></b></td><td>Eksiksiz kılavuz: VM + nginx + Cloudflare kurulumu</td></tr>
  <tr><td nowrap><b><a href="docs/ops/FLY_IO_DEPLOYMENT_GUIDE.md">Fly.io Dağıtımı</a></b></td><td>Kalıcı depolama ile Fly.io'ya dağıtım</td></tr>
  <tr><td nowrap><b><a href="docs/guides/TERMUX_GUIDE.md">Termux Kılavuzu</a></b></td><td>Pusula'yı Termux aracılığıyla Android'de çalıştırın</td></tr>
  <tr><td nowrap><b><a href="docs/guides/PWA_GUIDE.md">PWA Kılavuzu</a></b></td><td>Progresif Web Uygulaması kurulumu, önbelleğe alma, mimari</td></tr>
  <tr><td nowrap><b><a href="docs/guides/UNINSTALL.md">Kaldırma Kılavuzu</a></b></td><td>Tüm kurulum yöntemleri için temiz kaldırma</td></tr>
  <tr><td nowrap><b><a href="docs/reference/ENVIRONMENT.md">Ortam Yapılandırması</a></b></td><td>Tüm <code>.env</code> değişkenleri ve referansları</td></tr>
  <tr><td nowrap><b><a href="../../guides/HEADLESS.md">Headless Mod</a></b></td><td>Yalnızca proxy motorunu çalıştırın — <code>/v1/*</code> açık, pano kapalı</td></tr>
  <tr><td nowrap><b><a href="../../../scripts/ops/vps-auto-update/README.md">VPS Otomatik Güncelleme</a></b></td><td>Docker kurulumunu <code>ghcr.io/ferhat-yasinoglu/pusula:main</code> imajından güncelleyen, veri yedeği, sağlık kontrolü ve geri alma içeren çekme tabanlı systemd zamanlayıcısı</td></tr>
</table>

### 🧠 Özellikler ve Mimari

<table>
  <tr><th align="left">Belge</th><th align="left">Açıklama</th></tr>
  <tr><td nowrap><b><a href="docs/architecture/ARCHITECTURE.md">Mimari</a></b></td><td>Sistem mimarisi, veri akışı ve iç işleyiş</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_GUIDE.md">Sıkıştırma Kılavuzu</a></b></td><td>Sıkıştırma modları kapalı / hafif / standart / agresif / ultra / RTK / yığınlı; ayrıca kombo başına ve istek başına geçersiz kılmalar</td></tr>
  <tr><td nowrap><b><a href="docs/compression/RTK_COMPRESSION.md">RTK Sıkıştırması</a></b></td><td>Komut çıktısı sıkıştırması, filtreler, güven, doğrulama, ham çıktı kurtarma</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_ENGINES.md">Sıkıştırma Motorları</a></b></td><td>Caveman, RTK, yığınlı işlem hatları, pano/API/MCP arayüzleri</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_RULES_FORMAT.md">Sıkıştırma Kuralları Biçimi</a></b></td><td>Caveman ve RTK filtreleri için JSON kural paketi şemaları</td></tr>
  <tr><td nowrap><b><a href="docs/compression/COMPRESSION_LANGUAGE_PACKS.md">Sıkıştırma Dil Paketleri</a></b></td><td>Dil algılama ve Caveman kural paketi yazımı</td></tr>
  <tr><td nowrap><b><a href="docs/architecture/RESILIENCE_GUIDE.md">Dayanıklılık Kılavuzu</a></b></td><td>Devre kesiciler, bekleme süreleri, kuyruk, yoğun istek yığını önleme, TLS sahteciliği</td></tr>
  <tr><td nowrap><b><a href="docs/routing/AUTO-COMBO.md">Otomatik Kombinasyon Motoru</a></b></td><td>16 faktörlü puanlama, mod paketleri, kendi kendini iyileştirme</td></tr>
  <tr><td nowrap><b><a href="docs/ops/PROXY_GUIDE.md">Proxy Kılavuzu</a></b></td><td>4 seviyeli proxy sistemi (hesap / sağlayıcı / kombo / genel), 1proxy pazaryeri, kayıt defteri CRUD işlemleri</td></tr>
  <tr><td nowrap><b><a href="docs/reference/FREE_TIERS.md">Ücretsiz Katmanlar</a></b></td><td>Birleştirilmiş dizin: belgelenmiş 34 yinelenen havuz / kataloglanmış 467 ücretsiz katman girdisi</td></tr>
  <tr><td nowrap><b><a href="docs/guides/FEATURES.md">Özellik Galerisi</a></b></td><td>Ekran görüntüleriyle görsel pano turu</td></tr>
  <tr><td nowrap><b><a href="docs/architecture/CODEBASE_DOCUMENTATION.md">Kod Tabanı Dokümantasyonu</a></b></td><td>Yeni başlayanlara uygun kod tabanı tanıtımı</td></tr>
</table>

### 🤖 Protokoller ve API'ler

<table>
  <tr><th align="left">Belge</th><th align="left">Açıklama</th></tr>
  <tr><td nowrap><b><a href="docs/reference/API_REFERENCE.md">API Referansı</a></b></td><td>Örneklerle birlikte tüm uç noktalar</td></tr>
  <tr><td nowrap><b><a href="../../openapi.yaml">OpenAPI Belirtimi</a></b></td><td>OpenAPI 3.1 belirtimi</td></tr>
  <tr><td nowrap><b><a href="../../../open-sse/mcp-server/README.md">MCP Sunucusu</a></b></td><td>110 MCP aracı, IDE yapılandırmaları, Python/TS/Go istemcileri</td></tr>
  <tr><td nowrap><b><a href="docs/frameworks/MCP-SERVER.md">MCP Sunucusu Kılavuzu</a></b></td><td>MCP kurulumu, aktarımlar ve araç referansı</td></tr>
  <tr><td nowrap><b><a href="../../../src/lib/a2a/README.md">A2A Sunucusu</a></b></td><td>JSON-RPC 2.0 protokolü, beceriler, akış, görev yönetimi</td></tr>
  <tr><td nowrap><b><a href="docs/frameworks/A2A-SERVER.md">A2A Sunucusu Kılavuzu</a></b></td><td>A2A aracı kartı, görevler, beceriler ve akış</td></tr>
</table>

### 📋 Proje ve Kalite

<table>
  <tr><th align="left">Belge</th><th align="left">Açıklama</th></tr>
  <tr><td nowrap><b><a href="CONTRIBUTING.md">Katkıda Bulunma</a></b></td><td>Geliştirme kurulumu ve yönergeleri</td></tr>
  <tr><td nowrap><b><a href="CHANGELOG.md">Değişiklik Günlüğü</a></b></td><td>Sürüm bazında eksiksiz yayın geçmişi</td></tr>
  <tr><td nowrap><b><a href="SECURITY.md">Güvenlik Politikası</a></b></td><td>Güvenlik açıklarını bildirme ve güvenlik uygulamaları</td></tr>
  <tr><td nowrap><b><a href="docs/guides/I18N.md">i18n Kılavuzu</a></b></td><td>Arayüz çevirileri (İngilizce, Türkçe, Almanca, Farsça), çeviri iş akışı, RTL</td></tr>
  <tr><td nowrap><b><a href="docs/ops/RELEASE_CHECKLIST.md">Sürüm Kontrol Listesi</a></b></td><td>Sürüm öncesi doğrulama adımları</td></tr>
  <tr><td nowrap><b><a href="docs/ops/COVERAGE_PLAN.md">Kapsama Planı</a></b></td><td>Test kapsamı stratejisi ve kapı geçmişi (%60 taban, ratchet ile yükselen temel değerler)</td></tr>
</table>

<br/>

<div align="center">

## 👥 Katkıda bulunma

</div>

### Nasıl Katkıda Bulunulur

1. Depoyu forklayın
2. Özellik dalınızı en güncel `main` üzerinden oluşturun (`git fetch origin && git checkout -b feat/harika-ozellik origin/main`)
3. Değişikliklerinizi commit edin (`git commit -m 'feat: harika ozellik ekle'`)
4. Dalınıza push edin (`git push origin feat/harika-ozellik`)
5. **Hedef dal = `main`** olacak şekilde bir Pull Request açın

Ayrıntılı yönergeler için [CONTRIBUTING.md](CONTRIBUTING.md) dosyasına bakın.

> **Geliştirici notu:** proje, geliştirici kolaylığı için `npm install` / postinstall sırasında yerel bir
> `.env` dosyası oluşturabilir. Bu dosya `.gitignore` ile yok sayılır ve asla commit edilmemelidir — edilirse
> açığa çıkan gizli bilgileri yenileyin ve dosyayı geçmişten silin. Yerel ortam dosyalarını ve gizli bilgileri
> yönetmek için [docs/DEVELOPER-ENVIRONMENT.md](docs/DEVELOPER-ENVIRONMENT.md) sayfasına bakın.

### Yeni Bir Sürüm Yayımlama

```bash
# Bir sürüm oluşturun — npm yayını otomatik olarak gerçekleşir
VERSION=x.y.z
gh release create "v${VERSION}" --title "v${VERSION}" --generate-notes
```

<br/>

<div align="center">

## 🙏 Teşekkürler

</div>

Pusula devlerin omuzlarında yükseliyor. Aşağıdaki her alt sistem, oraya ilk ulaşan bir açık kaynak projesinden ilham aldı ve her biri Pusula'nın somut bir parçasını şekillendirdi. Hepsine teşekkür ederiz. 🙏 Kod tabanının kökeni ve lisansının gerektirdiği bildirimler [THIRD_PARTY_NOTICES.md](../../../THIRD_PARTY_NOTICES.md) dosyasındadır.

> ⭐ Yıldız sayıları, GitHub REST API'sinden 24 Ağustos 2026'da alınmış tarihli bir anlık görüntüdür — bu projelere de bir yıldız verin. Sayılar zamanla doğal olarak değişir.

### 🧬 Köken ve ağ geçidi

<table>
  <tr><th align="left">Proje</th><th align="center">⭐</th><th align="left">Pusula'ya nasıl ilham verdi</th></tr>
  <tr><td nowrap><b><a href="https://github.com/decolua/9router">9router</a></b></td><td align="center">26.161</td><td>Bu soyun başladığı ağ geçidi — sonradan çok modlu API'ler ve tam bir TypeScript yeniden yazımıyla genişletildi; Pusula bunu devralır.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/router-for-me/CLIProxyAPI">CLIProxyAPI</a></b></td><td align="center">48.497</td><td>Bu JavaScript / TypeScript uyarlamasına ilham veren Go uygulaması.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/BerriAI/litellm">LiteLLM</a></b></td><td align="center">57.100</td><td>Kamuya açık fiyatlandırma veri seti maliyet takibi senkronizasyonumuzu besleyen ve sağlayıcı normalizasyon modeli yönlendirmemize yol gösteren yapay zeka ağ geçidi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/miuuyy/codex-chatgpt-web">codex-chatgpt-web</a></b></td><td align="center">1.410</td><td>Tarayıcı oturumu, yanıt çerçeveleme, kullanım ve web araması bağdaştırıcıları dahil olmak üzere, depoya dahil edilen ChatGPT Web → Codex Responses köprüsüne uyarlanan MIT lisanslı kaynak.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/Alishahryar1/free-claude-code">free-claude-code</a></b></td><td align="center">48.112</td><td>Akış kurtarma, düşünmesiz (no-thinking) takma adlar, yedek web araması, kayan pencere limitleri, günlük maskeleme ve sağlamlaştırılmış başlatıcı akışlarına aktarılan kalıplar.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/standardagents/composer-api">composer-api</a></b></td><td align="center">322</td><td>Yerel Cursor yürütücüsüne uyarlanan Cursor Composer araç seçimi, çıktı kısıtlaması ve araç onaylama kalıpları.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ndycode/codex-multi-auth">codex-multi-auth</a></b></td><td align="center">457</td><td>Codex OAuth yeniden kimlik doğrulamasına aktarılan yeni oturum açma ve yenileme belirteci rotasyonu kalıpları.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ex-machina-co/opencode-anthropic-auth">opencode-anthropic-auth</a></b></td><td align="center">510</td><td>Pusula'nın yapılandırmayla yönetilen köprüsünde genelleştirilen, Claude Code uyumlu dönüşüm varsayılanları ve faturalama başlığı davranışı.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/520mmxx/grok2api-merged">grok2api-merged</a></b></td><td align="center">2</td><td>Grok model eşlemeleri, sahte TypeError Statsig üreteci, istek ve cihaz varsayılanları ile NDJSON yanıt işlemcisi Pusula'nın Grok Web yürütücüsüne büyük ölçüde uyarlandı.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/TQZHR/grok2api">TQZHR/grok2api</a></b></td><td align="center">705</td><td>grok2api-merged'in arkasındaki ana dolaylı kod kaynağı; model, başlık, yük, Statsig ve işlemci uygulamaları Grok Web soy ağacında korunur.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/chenyme/grok2api">chenyme/grok2api</a></b></td><td align="center">7.520</td><td>Grok yükü ve cihaz varsayılanları, Statsig üreteci ve TQZHR ile grok2api-merged üzerinden taşınan <code>result.response</code> işlemcisi için temel MIT lisanslı kaynak.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/miuzhaii/grok2api-pro">grok2api-pro</a></b></td><td align="center">27</td><td>grok2api-merged'in proxy havuzu katmanı için andığı dolaylı bir kaynak; Pusula bu soy notunu korur ama sınırlı Grok Web yürütücüsünde bir proxy havuzu aktarımı iddia etmez.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/CNFlyCat/GrokProxy">GrokProxy</a></b></td><td align="center">50</td><td>Çerezle kimlik doğrulayan Grok proxy'si ve <code>result.response.token</code> akış kalıbı, Pusula'nın Grok Web taşımasına yol gösterdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lianying1716/GrokBridge">GrokBridge</a></b></td><td align="center">5</td><td>İlk Grok Web uygulaması bunun HTTP/tarayıcı üst kaynak tasarımına başvurdu; doğrudan HTTP yolu GrokProxy'den geldiği için bağımsız bir kod aktarımı iddia edilmez.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/imjustprism/grok-web-api">grok-web-api</a></b></td><td align="center">14</td><td>Rust <code>ChatOptions</code> ve yanıt zarfı şemaları, Pusula'nın TypeScript Grok istek ve akış yanıtı türlerine yol gösterdi.</td></tr>
</table>

### 🗜️ Bağlam ve token sıkıştırması — motorlar

<table>
  <tr><th align="left">Proje</th><th align="center">⭐</th><th align="left">Pusula'ya nasıl ilham verdi</th></tr>
  <tr><td nowrap><b><a href="https://github.com/JuliusBrussee/caveman">Caveman</a></b></td><td align="center">100.538</td><td>Viral olan "az token işi görüyorsa neden çok token kullanasınız" projesi — mağara adamı dili felsefesi standart sıkıştırma modumuza ve 30'dan fazla dolgu/yoğunlaştırma kuralımıza güç verir.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/rtk-ai/rtk">RTK – Rust Token Killer</a></b></td><td align="center">77.185</td><td>Yüksek performanslı komut çıktısı sıkıştırması — RTK motorumuza, JSON filtre DSL'imize, ham çıktı kurtarmaya ve katmanlı RTK → Caveman işlem hattına ilham verdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/headroomlabs-ai/headroom">headroom</a></b></td><td align="center">67.310</td><td>Geri döndürülebilir bağlam sıkıştırması (SmartCrusher) — <code>headroom</code> motorumuza ve <code>ccr</code> geri getirme işaretçisi kalıbına ilham verdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/microsoft/LLMLingua">LLMLingua</a></b></td><td align="center">6.598</td><td>İstem sıkıştırma araştırması (LLMLingua / LLMLingua-2) — asenkron, kod güvenli, hata durumunda açık kalan (fail-open) <code>llmlingua</code> motorumuza ilham verdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/atjsh/llmlingua-2-js">llmlingua-2-js</a></b></td><td align="center">31</td><td>LLMLingua motorumuzun worker-thread arka ucu olarak kullanılan JS/ONNX portu (MobileBERT / XLM-RoBERTa).</td></tr>
  <tr><td nowrap><b><a href="https://github.com/leninejunior/troglodita">Troglodita</a></b></td><td align="center">40</td><td>PT-BR token sıkıştırması — pt-BR dil paketimize güç verir: Brezilya Portekizcesi gramerine göre ayarlanmış anlatım bozukluğu azaltma ve dolgu sözcük temizleme.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/DietrichGebert/ponytail">ponytail</a></b></td><td align="center">108.957</td><td>Viral olan "tembel kıdemli geliştirici" YAGNI kodlama yeteneği — <b>less-code</b> Çıktı Stilimize ilham verdi: <i>üretilen</i> kodu azaltan çalışan en küçük değişiklik yönlendirmesi (Caveman'in kısa düz yazısının çıktı eksenindeki eşi).</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ayghri/i-have-adhd">i-have-adhd</a></b></td><td align="center">23.526</td><td>Önce eylemi koyan, DEHB dostu yanıt stili, Pusula'nın beş dildeki kısa çıktı stiline uyarlandı.</td></tr>
</table>

### 🧩 Kompakt formatlar, token araştırmaları ve kod duyarlı araçlar

<table>
  <tr><th align="left">Proje</th><th align="center">⭐</th><th align="left">Pusula'ya nasıl ilham verdi</th></tr>
  <tr><td nowrap><b><a href="https://github.com/toon-format/toon">TOON</a></b></td><td align="center">25.233</td><td>Token-Oriented Object Notation — sütunlu, başlık artı satırlar modeli tablosal sıkıştırma aşamamızı şekillendirdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/blackwell-systems/gcf">GCF – Graph Compact Format</a></b></td><td align="center">41</td><td>Kompakt grafik biçimi ve genel profil tasarımı, Pusula'nın tablosal sıkıştırmasına ve Headroom codec biçimine yol gösterdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/blackwell-systems/gcf-typescript">gcf-typescript</a></b></td><td align="center">4</td><td>Headroom genel profil codec'i olarak doğrudan depoya dahil edilip genişletilen MIT lisanslı TypeScript uygulaması.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ooples/token-optimizer-mcp">token-optimizer-mcp</a></b></td><td align="center">494</td><td>Brotli/SQLite önbelleği + oturum başına bağlam deltası — <code>session-dedup</code> motorumuza ilham verdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/Mibayy/token-savior">token-savior</a></b></td><td align="center">1.122</td><td>Bash çıktısı sıkıştırması + MCP profilleri — sıkıştırmadan vazgeçme disiplinimize ve MCP araç bildirimi küçültmemize ilham verdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/ppgranger/token-saver">token-saver</a></b></td><td align="center">138</td><td>Hata duyarlı vazgeçme özelliğine sahip, içerik duyarlı, dosya türü başına çıktı sıkıştırması — tür başına dağıtımımızı ve minimum kazanç atlamamızı doğruladı.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/alexgreensh/token-optimizer">token-optimizer</a></b></td><td align="center">1.951</td><td>"Hayalet tokenları bulun" — boşaltma + kurtarılabilir tanıtıcı kalıbı CCR boşaltma düşüncemizi besledi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/Shweta-Mishra-ai/tokenmizer">TokenMizer</a></b></td><td align="center">28</td><td>Oturum grafiği + turlar arası satır tekilleştirme taslağı session-dedup tasarımımızı besledi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/jessefreitas/OmniCompress">OmniCompress</a></b></td><td align="center">3</td><td>Rust sütunlu JSON + içerik adresli geri getirme + mesajlar arası tekilleştirme — <code>headroom</code>/<code>ccr</code>/<code>session-dedup</code> motor tasarımımızı ve önbellek kararlı "sıkıştırılmış biçim konumdan bağımsızdır" kuralımızı doğruladı.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/atlassian-labs/mcp-compressor">mcp-compressor</a></b></td><td align="center">113</td><td>MCP araç şeması/açıklama sıkıştırması — MCP araç bildirimi kardinalite azaltmamızı besledi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/pdavis68/RepoMapper">RepoMapper</a></b></td><td align="center">197</td><td>Aider tarzı depo haritası sıralaması — depo haritası / getirme sıralaması keşfimizi besledi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/mrsimpson/quiet-shell-mcp">quiet-shell-mcp</a></b></td><td align="center">4</td><td>MCP üzerinden bildirimsel kabuk çıktısı azaltma — bildirimsel bash çıktısı sıkıştırmamızı doğruladı.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/dsherret/ts-morph">ts-morph</a></b></td><td align="center">6.162</td><td>TypeScript Compiler API araç seti — dize, şablon ve regex sabitlerini koruyan, ayrıştırıcı tabanlı yorum satırı temizlememize ilham verdi.</td></tr>
</table>

### 🧠 Bellek ve RAG

<table>
  <tr><th align="left">Proje</th><th align="center">⭐</th><th align="left">Pusula'ya nasıl ilham verdi</th></tr>
  <tr><td nowrap><b><a href="https://github.com/mem0ai/mem0">Mem0</a></b></td><td align="center">63.902</td><td>Evrensel bellek katmanı — yazma/okuma sınırı olarak proxy modeli bellek mimarimizi şekillendirdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/letta-ai/letta">Letta (MemGPT)</a></b></td><td align="center">24.382</td><td>Kademeli belleğe sahip durum bilgili ajanlar — Bağlam Kontrolü ve Kurtarma (CCR) kademeli modelimize ilham verdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/onestardao/WFGY">WFGY</a></b></td><td align="center">1.781</td><td>16 yinelenen RAG/LLM hata modunun ProblemMap sınıflandırması — sorun giderme kılavuzumuzdaki ortak terminoloji.</td></tr>
</table>

### 🛰️ Trafik denetimi, MITM ve şeffaf proxy

<table>
  <tr><th align="left">Proje</th><th align="center">⭐</th><th align="left">Pusula'ya nasıl ilham verdi</th></tr>
  <tr><td nowrap><b><a href="https://github.com/chouzz/llm-interceptor">llm-interceptor</a></b></td><td align="center">66</td><td>Kodlama asistanı ↔ LLM trafiğinin MITM ile yakalanması/analizi, Trafik Denetçisi'nin ilk gereksinimlerine yol gösterdi. Daha önce bundan türetilen dört modül — SSE birleştirme, konuşma normalizasyonu, gizli bilgi maskeleme ve başlık temizleme — açık protokol standartlarına dayanan bağımsız, temiz oda (clean-room) uygulamalarıyla değiştirildi. İki ana bilgisayar doğrudan geçiş yüzeyi (<code>passthrough.ts</code> ve <code>_internal/bypass.cjs</code>) bağımsız olarak sınıflandırılmış Pusula iç uygulamaları olarak kalır; bu değişiklik kapsamında yeniden yazılmadılar.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/InterceptSuite/ProxyBridge">ProxyBridge</a></b></td><td align="center">5.995</td><td>Süreç bazında şeffaf proxy yönlendirmesi — çökmeye dayanıklı MITM kapatma, soket boşta kalma zaman aşımları, <code>/proc</code> süreç atfı ve TPROXY yakalamamıza ilham verdi.</td></tr>
</table>

### 📚 Model verileri, gözlemlenebilirlik ve arayüz

<table>
  <tr><th align="left">Proje</th><th align="center">⭐</th><th align="left">Pusula'ya nasıl ilham verdi</th></tr>
  <tr><td nowrap><b><a href="https://github.com/anomalyco/models.dev">models.dev</a></b></td><td align="center">6.555</td><td>Yapay zeka modeli özellikleri, fiyatlandırması ve yeteneklerinin açık veritabanı — model kataloğumuzla yerel olarak eşitlenir.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/xyflow/xyflow">React Flow / xyflow</a></b></td><td align="center">38.108</td><td>Gerçek zamanlı Sıkıştırma Stüdyomuzu ve Kombo/Yönlendirme Stüdyomuzu çalıştıran düğüm tabanlı grafik kütüphanesi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/langchain-ai/langgraph">LangGraph</a></b></td><td align="center">40.314</td><td>LangGraph Studio'nun canlı iş akışı grafiği görselleştirmesi, Stüdyolarımızın gerçek zamanlı basamaklı görünümüne ilham verdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/langfuse/langfuse">Langfuse</a></b></td><td align="center">33.592</td><td>İz → aralık → üretim gözlemlenebilirlik modeli Sıkıştırma Stüdyosu şelale görünümümüzü şekillendirdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/kiali/kiali">Kiali</a></b></td><td align="center">3.631</td><td>Istio servis ağı (service mesh) gözlemlenebilirliği — Yönlendirme/Kombo Stüdyosundaki devre kesici rozetlerimize ve hata kenarı görsellerimize ilham verdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lobehub/lobe-icons">lobe-icons</a></b></td><td align="center">2.428</td><td>Panomuz genelinde sağlayıcı simgelerini oluşturan yapay zeka/LLM marka logoları.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lipis/flag-icons">flag-icons</a></b></td><td align="center">12.354</td><td>README dil seçicisinde kullanılan MIT lisanslı SVG bayrakları sağlar.</td></tr>
</table>

### 🛡️ Güvenlik

<table>
  <tr><th align="left">Proje</th><th align="center">⭐</th><th align="left">Pusula'ya nasıl ilham verdi</th></tr>
  <tr><td nowrap><b><a href="https://github.com/tldrsec/awesome-secure-defaults">awesome-secure-defaults</a></b></td><td align="center">721</td><td>Güvenlik tercihlerimize yol gösteren, varsayılan olarak güvenli kütüphanelerin derlenmiş listesi (Helmet.js, DOMPurify, ssrf-req-filter, safe-regex, Google Tink).</td></tr>
</table>

### 🧭 Tamamlayıcı araçlar

<table>
  <tr><th align="left">Proje</th><th align="center">⭐</th><th align="left">Pusula'ya nasıl ilham verdi</th></tr>
  <tr><td nowrap><b><a href="https://github.com/BlockRunAI/ClawRouter">ClawRouter</a></b></td><td align="center">6.564</td><td>İstek tekilleştirme, acil durumda sıfır maliyetli geri dönüş, takılabilir Auto-Combo stratejileri ve çok dilli niyet sınıflandırmasına ilham verdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/lbjlaq/Antigravity-Manager">Antigravity-Manager</a></b></td><td align="center">30.652</td><td>Hesaba duyarlı model yeniden eşleme, yürütülebilir dosya yolu doğrulama ve plan etiketi davranışı, Pusula'nın Antigravity çalışma zamanına yol gösterdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/jlcodes99/vscode-antigravity-cockpit">vscode-antigravity-cockpit</a></b></td><td align="center">4.817</td><td>Kompakt kota sıfırlama geri sayım biçimi, Pusula'daki ilgili sağlayıcı limiti gösterimine ilham verdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/iOfficeAI/AionUi">AionUi</a></b></td><td align="center">32.230</td><td>ACP entegrasyonları, Pusula'nın kurulu CLI ajanlarını otomatik algılamasına ilham verdi.</td></tr>
  <tr><td nowrap><b><a href="https://github.com/steipete/CodexBar">CodexBar</a></b></td><td align="center">20.507</td><td>Grok Build kota yüzeyini tespit etti; Pusula ardından canlı tel biçimini bağımsız olarak doğruladı ve düzeltti.</td></tr>
</table>

## 📄 Lisans

MIT Lisansı - ayrıntılar için [LICENSE](../../../LICENSE) dosyasına bakın.

---

<div align="center">

**[⬆ Başa dön](#-pusula--ücretsiz-yapay-zeka-ağ-geçidi)** · Açık kaynaklı yapay zeka topluluğu için ❤️ ile geliştirildi.

<sub>Pusula · Node ≥22.22.2 · MIT Lisansı · <a href="https://github.com/Ferhat-Yasinoglu/pusula">github.com/Ferhat-Yasinoglu/pusula</a></sub>

</div>
