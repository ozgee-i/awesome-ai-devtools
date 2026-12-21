<div align="center">

# 🛠️ Haftalık DevTools & AI Arşivi

**Geliştiriciler, tasarımcılar ve yapay zeka meraklıları için özenle seçilmiş araçlar, Claude Code becerileri ve açık kaynak repolar.**

[![Instagram](https://img.shields.io/badge/code.ozge-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/code.ozge)

*Her hafta yeni bir bölüm ve yeni araçlar eklenmektedir. Güncellemeleri kaçırmamak için sağ üstten **Star (⭐)** vermeyi unutmayın!*

</div>

---

## 🏷️ Ücret Etiketleri

🟢 ücretsiz · 🟡 kısıtlı ücretsiz · 🔴 ücretli

> Ücret bilgileri Kasım 2026 itibarıyla; değişebilir. Kullanmadan önce aracın güncel planına göz atın.

---

## 📑 İçindekiler

- 🤖 [Bölüm #01: Claude Code & Agent Güçlendiriciler](#bolum-01)
- 🎨 [Bölüm #02: Tasarımcı Gibi Kodla (UI & Web Araçları)](#bolum-02)
- ✍️ [Bölüm #03: AI Metin İyileştirme & Token Tasarrufu](#bolum-03)
- 🛡️ [Bölüm #04: AI Güvenlik & Kod Denetimi](#bolum-04)
- ✨ [Bölüm #05: 3D, Video Kurgu & Görsel Efektler](#bolum-05)
- ⚙️ [Bölüm #06: Agent Komutları, MCP & Otomasyon](#bolum-06)
- 🎭 [Bölüm #07: Açık Kaynak AI Video & Dudak Senkronizasyonu](#bolum-07)
- 🚀 [Bölüm #08: Test, CRM & Girişimci (SaaS) Kitleri](#bolum-08)
- 💻 [Bölüm #09: Lokal AI (Offline)](#bolum-09)
- 🕸️ [Bölüm #10: Web Kazıma & AI Veri Besleme](#bolum-10)
- ⌨️ [Bölüm #11: Terminal Hızlandırıcılar](#bolum-11)
- 🏗️ [Bölüm #12: SaaS Referans Projeleri](#bolum-12)
- 📚 [Hafta Sonu Öğrenme Rotası & Resmi Kaynaklar](#ogrenme-rotasi) *(Yakında)*

---

<a id="bolum-01"></a>
## 🤖 Bölüm #01: Claude Code & Agent Güçlendiriciler

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[obra/superpowers](https://github.com/obra/superpowers)** | 🟢 | Kod yazmadan önce ne istediğini soruyor, plan çıkarıyor, testi önce yazıyor ve işi alt ajanlarla adım adım yürütüyor. |
| **[upstash/context7](https://github.com/upstash/context7)** | 🟡 | Kullandığın kütüphanelerin güncel dokümanını Claude'un bağlamına getiriyor; eski ya da var olmayan metotlarla kod yazma riskini azaltıyor. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[luongnv89/claude-howto](https://github.com/luongnv89/claude-howto)** | 🟢 | Claude Code'u adım adım öğrenmek için örneklerle dolu rehber. |

> 💡 context7 ücretsiz bir API anahtarıyla çalışır ama kullanım sınırı vardır.

---

<a id="bolum-02"></a>
## 🎨 Bölüm #02: Tasarımcı Gibi Kodla (UI & Web Araçları)

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[uiverse.io](https://uiverse.io)** | 🟢 | Topluluğun hazırladığı binlerce açık kaynak arayüz öğesi; HTML/CSS, Tailwind, React veya Figma olarak kopyalayıp projene ekleyebilirsin. |
| **[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** | 🟢 | Claude Code'a kurduğunda projene göre stil, renk paleti ve font eşleşmesi seçiyor; UX ve erişilebilirlik kurallarını gözetiyor. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[fontmojo.com](https://fontmojo.com)** | 🟢 | Yazı tiplerini önizleyip karşılaştırmanı sağlıyor. |

**⚡ Kurulum (ui-ux-pro-max, Claude Code içinde)**

```
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

> 💡 Yapay zekânın varsayılan "gri kart + mor gradyan" görünümünden kurtulmak için ikisini birlikte kullanabilirsin.

---

<a id="bolum-03"></a>
## ✍️ Bölüm #03: AI Metin İyileştirme & Token Tasarrufu

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[blader/humanizer](https://github.com/blader/humanizer)** | 🟢 | Yazıdaki 26 AI kalıbını buluyor ve anlamı değiştirmeden metni daha doğal hale getiriyor. |
| **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** | 🟢 | Ajanın gereksiz uzun konuşmasını kesiyor; repodaki örnekte aynı çözüm 63 yerine 20 token. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop)** | 🟢 | Yazıdaki 20+ AI kalıbını temizliyor, kişisel üslubunu koruyor. |

**⚡ Kurulum**

```
# humanizer (Claude Code içinde)
/plugin marketplace add blader/humanizer
/plugin install humanizer@humanizer

# caveman (Node.js 22.13+)
npx @caveman-ai/cli@latest
```

> 💡 humanizer'ın amacı AI dedektörlerini atlatmak değil, okunabilirlik. Kalıplar İngilizce metin üzerine kurulu.

---

<a id="bolum-04"></a>
## 🛡️ Bölüm #04: AI Güvenlik & Kod Denetimi

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector)** | 🟢 | Bir skill'i ya da MCP sunucusunu kurmadan önce tarıyor; gizli talimatları, ortam değişkeni toplamayı ve veri sızdırmayı yakalayıp 0–100 arası risk skoru veriyor. |
| **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | 🟢 | Kodlama ajanını 6 aşamalı bir güvenlik denetçisine dönüştürüyor; bulguyu, onu çürütmeye çalışan ikinci bir ajan doğruluyor. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[usestrix/strix](https://github.com/usestrix/strix)** | 🟢 | Açık kaynak, yapay zekâ destekli sızma testi aracı. |

**⚡ Kurulum**

```
# SkillSpector
uv tool install git+https://github.com/NVIDIA/skillspector.git
skillspector scan <skill klasörü veya repo linki>

# security-audit-skill (ardından ajana: "security audit this codebase")
npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit
```

> 💡 Güvenlik denetimini mümkünse izole (sandbox) bir ortamda çalıştır.

---

<a id="bolum-05"></a>

## ✨ Bölüm #05: 3D, Video Kurgu & Görsel Efektler

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[img2threejs/img2threejs](https://github.com/img2threejs/img2threejs)** | 🟢 | Tek bir görselden nesneyi yalnızca kodla, Three.js modeli olarak yeniden kuruyor. Demo galerisi: [img2threejs.io](https://img2threejs.io) |
| **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | 🟢 | Kaydırmayla canlanan siteler tasarlıyor; mobili ayrı düşünüyor ve bitmiş sayfayı tarayıcıda kendisi kontrol ediyor. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[textbehindimage.com](https://textbehindimage.com)** | 🟢 | Fotoğraftaki yazıyı nesnenin arkasına yerleştiriyor; kayıt istemiyor. |

**⚡ Kurulum**

```
# img2threejs (Node.js 18+, Python 3.10+, Git)
npx --yes img2threejs@latest install
npx --yes img2threejs@latest doctor

# scroll-craft (Claude Code içinde)
/plugin marketplace add nateherkai/scroll-craft
/plugin install nateherk-design
```

---

<a id="bolum-06"></a>

## ⚙️ Bölüm #06: Agent Komutları, MCP & Otomasyon

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)** | 🟢 | Addy Osmani'nin derlediği 30+ Claude Code skill'i; proje başlatma, test, refactoring ve daha fazlası. |
| **[apify/apify-mcp-server](https://github.com/apify/apify-mcp-server)** | 🟡 | Claude'a web kazıma ve otomasyon yetenekleri kazandıran MCP sunucusu. Ücretsiz plan aylık $5 kredi. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[qdhenry/Claude-Command-Suite](https://github.com/qdhenry/Claude-Command-Suite)** | 🟢 | Hızlı komut koleksiyonu; kod inceleme, belgeleme ve daha fazlası. |

---

<a id="bolum-07"></a>

## 🎭 Bölüm #07: Açık Kaynak AI Video & Dudak Senkronizasyonu

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[TMElyralab/MuseTalk](https://github.com/TMElyralab/MuseTalk)** | 🟢 | Ses dosyasından dudak hareketli video üretir; hızlı ve hafif. MIT lisansı. |
| **[bytedance/LatentSync](https://github.com/bytedance/LatentSync)** | 🟢 | ByteDance'ın dudak senkronizasyon modeli; daha yüksek kalite ama daha yavaş. Apache-2.0 lisansı. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[KlingAIResearch/LivePortrait](https://github.com/KlingAIResearch/LivePortrait)** | 🟢 | Tek fotoğraftan canlı portre animasyonu; baş hareketleri ve mimikler. |

> ⚠️ Bu araçları yalnızca kendi görüntünle veya izin aldığın kişilerin görüntüleriyle kullan.

---

<a id="bolum-08"></a>

## 🚀 Bölüm #08: Test, CRM & Girişimci (SaaS) Kitleri

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[TestSprite/testsprite-cli](https://github.com/TestSprite/testsprite-cli)** | 🟡 | AI destekli otomatik test yazıcı; mevcut kodunu analiz edip test senaryoları üretir. Ücretsiz plan ayda 150 kredi. |
| **[Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill)** | 🟢 | Girişimciler için Claude Code skill'i; MVP planlama, fiyatlandırma ve lansman stratejisi. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[trycompai/crm](https://github.com/trycompai/crm)** | 🟢 | Açık kaynak CRM; kendi sunucuna kurulum gerekir. MIT lisansı. |

---

<a id="bolum-09"></a>

## 💻 Bölüm #09: Lokal AI (Offline)

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[ollama/ollama](https://github.com/ollama/ollama)** | 🟢 | Yerel bilgisayarında büyük dil modellerini çalıştır; Llama, Mistral, Gemma ve daha fazlası. İndirdikten sonra internetsiz çalışır. |
| **[open-webui/open-webui](https://github.com/open-webui/open-webui)** | 🟢 | Ollama için ChatGPT benzeri arayüz; tarayıcıdan kullan, sohbet geçmişi tut. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)** | 🟢 | C/C++ ile yazılmış, hızlı ve hafif LLM çalıştırıcı; Ollama'nın da temelinde bu var. |

> 💡 İlk model indirmesi büyük olabilir (7B modeller ~4 GB). İndirdikten sonra internet gerekmez.

---

<a id="bolum-10"></a>

## 🕸️ Bölüm #10: Web Kazıma & AI Veri Besleme

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[mendableai/firecrawl](https://github.com/mendableai/firecrawl)** | 🟡 | Web sitelerini LLM'ler için yapılandırılmış veriye dönüştürür. Ücretsiz plan ayda 1.000 kredi; kendin barındırabilirsin. AGPL-3.0 lisansı. |
| **[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)** | 🟢 | Hızlı ve ücretsiz web kazıyıcı; Markdown çıktısı, LLM'lerle uyumlu. Lokal kullanım tamamen ücretsiz. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[jina-ai/reader](https://github.com/jina-ai/reader)** | 🟢 | URL'yi `r.jina.ai/` ile başlat, sayfayı Markdown olarak al. API anahtarı gerektirmez. |

---

<a id="bolum-11"></a>

## ⌨️ Bölüm #11: Terminal Hızlandırıcılar

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[charmbracelet/glow](https://github.com/charmbracelet/glow)** | 🟢 | Terminalde Markdown dosyalarını güzel görüntüle; README'leri terminalde oku. |
| **[ajeetdsouza/zoxide](https://github.com/ajeetdsouza/zoxide)** | 🟢 | Akıllı `cd` komutu; en sık gittiğin klasörleri öğrenir, `z proje` yazınca oraya gider. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[jesseduffield/lazygit](https://github.com/jesseduffield/lazygit)** | 🟢 | Terminal için görsel Git arayüzü; commit, branch ve merge işlemlerini klavyeyle hızlıca yap. |

**⚡ Kurulum**

```bash
# macOS
brew install glow zoxide lazygit

# zoxide'ı aktifleştir (~/.zshrc veya ~/.bashrc'ye ekle)
eval "$(zoxide init zsh)"
```

---

<a id="bolum-12"></a>

## 🏗️ Bölüm #12: SaaS Referans Projeleri

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[dubinc/dub](https://github.com/dubinc/dub)** | 🟢 | Açık kaynak link kısaltma ve analiz platformu; Bitly alternatifi. AGPL-3.0 lisansı. |
| **[calcom/cal.diy](https://github.com/calcom/cal.diy)** | 🟢 | Cal.com'un %100 MIT topluluk sürümü; Calendly alternatifi, yalnızca self-host. |

**➕ Bonus**

| Araç | Ücret | Ne işe yarar? |
|---|---|---|
| **[supabase/supabase](https://github.com/supabase/supabase)** | 🟢 | Açık kaynak Firebase alternatifi; veritabanı, kimlik doğrulama ve depolama. |

> 💡 Bu projeler gerçek ürünlerin kaynak kodları; nasıl yapıldığını öğrenmek için incele, kendi projen için ilham al.

---

<a id="ogrenme-rotasi"></a>

## 📚 Hafta Sonu Öğrenme Rotası & Resmi Kaynaklar

*Yakında eklenecek.*

---

<div align="center">
  <sub>Hazırlayan: <b><a href="https://instagram.com/code.ozge">@code.ozge</a></b></sub>
</div>
