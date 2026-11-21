# Live Translator (Türkçe)

Live Translator, Mac'inizde çalan her sesi gerçek zamanlı çeviren ücretsiz ve açık kaynak bir menü çubuğu uygulamasıdır. Çeviriyi ekranda yüzen bir panelde gösterir, isterseniz sesli okur. Varsayılan olarak çeviri modeli ve ses Mac'inizde çalışır; hesap ya da API anahtarı gerekmez.

YouTube videoları, podcast'ler, toplantılar, filmler: anlamadığınız bir dildeki içeriği anında takip etmek isteyen herkes için.

![Japonca → Türkçe demo](https://raw.githubusercontent.com/umutcetinkaya/live-translator/main/assets/videos/jp-to-tr-demo.gif)

Ayrıntılı Türkçe tanıtım: [README.tr.md](https://github.com/umutcetinkaya/live-translator/blob/main/README.tr.md)

## Kurulum

**DMG (önerilen):** [Son sürümü indirin](https://github.com/umutcetinkaya/live-translator/releases/latest).

1. DMG'yi açın, **Live Translator**'ı **Applications** (Uygulamalar) klasörüne sürükleyin.
2. Uygulamayı açın. Kurulum sihirbazı gerisini gösterir.
3. **Free · On-device (recommended)** seçeneğini seçin ya da kendi OpenAI API anahtarınızı girin. Gemini ve Anthropic anahtarları sonradan Ayarlar'dan eklenebilir.
4. macOS sorduğunda **Ekran ve Sistem Sesi Kaydı** (Screen & System Audio Recording) iznini verin.
5. Herhangi bir ses çalın. Çeviriler canlı olarak görünür ve sesli okunur.

Uygulama Apple tarafından imzalı ve onaylıdır (notarized), güvenlik uyarısı olmadan açılır.

**Homebrew:**

```bash
brew install --cask umutcetinkaya/tap/live-translator
```

**Kaynak koddan:**

```bash
git clone https://github.com/umutcetinkaya/live-translator.git
cd live-translator
make install
make run
```

**Gereksinimler:** macOS 13 (Ventura) veya üstü. Ücretsiz mod için Apple Silicon (M1 veya üstü) ve macOS 14 veya üstü. Intel Mac'lerde sihirbaz API anahtarı ister. Çeviri modeli için 2,2 ile 4,2 GB arası disk alanı (büyük model için 6,7 GB).

Ayrıntılar: [Installation](Installation)

## Hızlı başlangıç

1. Uygulamayı açın. Yüzen panel açılır, menü çubuğunda 🌐 belirir. Dock'ta simgesi yoktur, bu bir menü çubuğu uygulamasıdır.
2. **Kaynak dili** (konuşulan dil) ve **hedef dili** (okumak ve duymak istediğiniz dil) seçin.
3. Herhangi bir ses çalın. Çeviriler gerçek zamanlı görünür ve sesli okunur.
4. İlk seferde çeviri modelinin inmesini bekleyin; panel ilerlemeyi gösterir.
5. Modeli, sesi değiştirmek ya da kendi API anahtarınızı eklemek için **⚙ Settings** (Ayarlar) düğmesini kullanın.

Mac'inizin belleğine göre model otomatik seçilir: 16 GB altında Küçük (4B, 4-bit), 16 GB ve üstünde Standart (4B, 8-bit). En doğru sonucu veren Büyük model (12B) isteğe bağlıdır, 32 GB ve üstü için önerilir.

Daha doğal bir ses için **Sistem Ayarları › Erişilebilirlik › Seslendirilen İçerik › Sistem Sesi › Sesleri Yönet** bölümünden hedef diliniz için *Geliştirilmiş* (Enhanced) ya da *Premium* bir ses indirin. Uygulama yüklü en iyi sesi kendisi seçer.

Ayrıntılar: [Quick Start](Quick-Start), [On-Device Models](On-Device-Models), [Voices](Voices), [Languages](Languages)

## Gizlilik özeti

- **Ücretsiz modda** çeviri ve seslendirme Mac'inizde yapılır; hiçbir yapay zekâ şirketine bir şey gönderilmez.
- **Konuşma tanıma** Apple'ındır. Mac'inizde o dilin dikte modeli varsa cihaz üzerinde çalışır. İngilizce için bu model genelde zaten vardır. Diğer diller için dili **Sistem Ayarları › Klavye › Dikte** altından ekleyin. O zamana kadar o dil, Siri diktesinde olduğu gibi Apple'ın konuşma servisi tarafından internet üzerinden tanınır.
- **Bulut sağlayıcı** (OpenAI, Gemini, Anthropic) yalnızca siz kendi anahtarınızı ekleyip seçerseniz kullanılır. Bu durumda tanınan metin o sağlayıcıya gider. Realtime modunda ses OpenAI'ye aktarılır.
- **Güncelleme kontrolü:** Uygulama her açılışta bir kez GitHub'a (`api.github.com`) en son sürümü sorar. İstekte yalnızca uygulama sürümünü içeren bir `User-Agent` başlığı vardır; sizinle ya da sesinizle ilgili hiçbir şey gönderilmez. Kapatmak için `~/.live-translator.json` dosyasına `"check_for_updates": false` yazın.
- API anahtarları `~/.live-translator.json` dosyasında, bilgisayarınızda saklanır.

Ayrıntılar: [Privacy](Privacy)

## Diğer sayfalar (İngilizce)

[Home](Home) · [Installation](Installation) · [Quick Start](Quick-Start) · [On-Device Models](On-Device-Models) · [Languages](Languages) · [Voices](Voices) · [Cloud Providers](Cloud-Providers) · [Privacy](Privacy) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting) · [FAQ](FAQ) · [Architecture](Architecture) · [Contributing](Contributing) · [Releases](Releases)
