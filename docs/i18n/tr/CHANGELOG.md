# Changelog (Türkçe)

🌐 **Languages:** 🇺🇸 [English](../../../CHANGELOG.md) · 🇩🇪 [de](../de/CHANGELOG.md) · 🇮🇷 [fa](../fa/CHANGELOG.md)

---

# Değişiklik Günlüğü

Pusula'daki tüm önemli değişiklikler bu dosyada tutulur. Biçim
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) standardını, sürümler
[Anlamsal Sürümleme](https://semver.org/lang/tr/) kurallarını izler.

## [Unreleased]

## [1.1.0] - 2026-12-02

### ✨ Yeni Özellikler

- **feat(access):** ziyaretçiler tanıtım sayfasındaki yeni "Erişim iste" formuyla (ad, e-posta, isteğe bağlı açıklama) erişim isteyebilir. Operatör talepleri API Yöneticisi → Erişim talepleri altında inceler; bir talebi onaylamak günlük ve haftalık USD limitli (varsayılan $1 / $5) bir API anahtarı oluşturur ve iletilmek üzere bir kez gösterir. Herkese açık adres her adres için hız sınırlıdır, robot tuzağına düşen gönderimleri yok sayar ve 200 bekleyen talepten sonra yeni talep almaz.
- **feat:** Upstream v3.8.52 (MIT) ile eşitleme: 17 yeni sağlayıcı (toplam 375), 190–212 numaralı veritabanı geçişleri ve yönlendirme, sağlayıcılar, kimlik doğrulama, kullanım ve dayanıklılık alanlarında yaklaşık 1.600 upstream düzeltmesi; Pusula'nın tasarımı, markası, dört dili ve CI'ı değişmeden aktarıldı ([#39](https://github.com/Ferhat-Yasinoglu/pusula/pull/39)) — upstream katkıcılarına teşekkürler

### 🐛 Hata Düzeltmeleri

- **fix(cli):** `pusula` komutunun yazdırdığı açılış yazısı artık Pusula adını gösteriyor ([#92](https://github.com/Ferhat-Yasinoglu/pusula/pull/92)).

### 📝 Bakım

- **docs(readme):** README, yeni bir pusula görseliyle giriş sayfasına göre yeniden yazıldı; Türkçe, Almanca ve Farsça sürümler aynı metinden yeniden kuruldu ve Almanca ile Farsça sürümlerdeki bozuk görseller düzeltildi ([#88](https://github.com/Ferhat-Yasinoglu/pusula/pull/88), [#91](https://github.com/Ferhat-Yasinoglu/pusula/pull/91)).
- **chore(dashboard):** giriş sayfasının alt bilgisinde yalnızca telif satırı yer alıyor ([#89](https://github.com/Ferhat-Yasinoglu/pusula/pull/89)).
- **chore(deps):** kullanılmayan `mermaid` bağımlılığı kaldırıldı (uygulama, CLI, masaüstü uygulaması ve betiklerde hiçbir şey onu içe aktarmıyordu; `docs:render-diagrams` ayrıca kurulan `@mermaid-js/mermaid-cli` paketini kullanır).

### 🔧 CI / Derleme

- **ci(fly):** `Deploy to Fly.io` iş akışı kaldırıldı. `FLY_API_TOKEN` olmadan hiç dağıtım yapmıyordu ve herkese açık örnek kendi sunucumuzda çalışıyor; yani `main`'e yapılan her gönderimde boşuna çalışıyordu.

## [1.0.0] - 2026-10-20

### ✨ Yeni Özellikler

- **feat(core):** Pusula'nın ilk genel sürümü: yüzlerce yapay zekâ sağlayıcısının önünde tek bir OpenAI uyumlu uç nokta; otomatik yedek geçiş, kota bilinçli yönlendirme stratejileri ve kombolar.
- **feat(compression):** Uyarlanabilir bağlam bütçesi kadranıyla RTK + Caveman katmanlı istem sıkıştırması.
- **feat(apps):** Pano, CLI, MCP/A2A sunucuları, masaüstü uygulaması (Electron) ve PWA.
- **feat(i18n):** İngilizce, Türkçe, Almanca ve Farsça arayüz ve belgeler.
