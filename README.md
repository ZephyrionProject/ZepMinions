# ZepMinions

![Minecraft](https://img.shields.io/badge/Minecraft-1.21%2B-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Paper%20%2F%20Purpur%20%2F%20Leaf-3b82f6?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-f59e0b?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-64748b?style=flat-square)

Paper ve türevleri için geliştirilmiş, paket ve Display Entity tabanlı minyon eklentisi. Sunucu TPS değerini koruyacak şekilde yalnızca yüklü chunk'larda çalışır, iş yükünü tick'lere yayar ve veritabanı işlemlerini asenkron yürütür.

> Bu depo yalnızca tanıtım ve bilgilendirme amaçlıdır. Eklentinin kaynak kodları ve derlenmiş `.jar` dosyası bu depoda yer almaz.

## Özellikler

- **Minyon Türleri:** Madenci (Miner), Oduncu (Lumberjack), Avcı (Slayer) ve Besleyici (Feeder) olmak üzere ayrı dosyalardan yapılandırılabilir minyon türleri.
- **Seviye ve Prestij Sistemi:** Vault ekonomisi üzerinden seviye yükseltme, hız/menzil/kapasite artışı ve prestij ilerlemesi.
- **Kozmetik ve Görsel Özelleştirme:** Oyun içi kozmetik menüsü, şeffaf TextDisplay hologramlar, kol/alet animasyonları, çalışma alanı görselleştirme ve opsiyonel PacketEvents desteği.
- **Minyon Marketi:** Oyuncuların `/minyonlar` üzerinden doğrudan minyon satın alabileceği yerleşik GUI.
- **Koruma ve Ada Entegrasyonu:** SuperiorSkyblock2 ve WorldGuard ile uyumlu yerleştirme kontrolleri; SuperVanish ve PremiumVanish desteği.
- **Asenkron Veritabanı:** HikariCP bağlantı havuzu ile SQLite ve MySQL desteği.

## Gereksinimler ve Uyumluluk

| Bileşen | Durum |
| :--- | :--- |
| Paper / Purpur / Leaf 1.21+ | Zorunlu |
| Java 21+ | Zorunlu |
| Vault | Opsiyonel (ekonomi ve yükseltmeler için) |
| SuperiorSkyblock2 | Opsiyonel (ada limit ve koruma kontrolleri) |
| WorldGuard | Opsiyonel (bölge koruması) |
| PacketEvents | Opsiyonel (paket tabanlı görseller) |
| SuperVanish / PremiumVanish | Opsiyonel |

## Komutlar

| Komut | Kısaltmalar | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `/minion <give\|list\|reload\|help>` | `/minyon`, `/min` | Minyon yönetim komutları | `minion.use` / `minion.give` / `minion.admin` |
| `/minyonlar` | `/minyonmenu`, `/minyonmarket`, `/minionshop` | Minyon satın alma menüsünü açar | `minion.shop` |

## Yetkiler

| Yetki | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `minion.use` | Minyon yerleştirme ve kullanma | Herkes |
| `minion.shop` | Minyon market menüsünü açma | Herkes |
| `minion.give` | Oyunculara minyon verme | OP |
| `minion.admin` | Yönetimsel işlemler (`reload` vb.) | OP |
| `minion.limit.bypass` | Minyon yerleştirme limitini aşma | OP |
| `minion.bypass.protection` | Ada ve bölge koruma kontrollerini atlama | OP |

## Satın Alma ve Destek

- **Web Sitesi:** [zephyrionproject.com](https://zephyrionproject.com)
- **GitHub:** [github.com/ZephyrionProject](https://github.com/ZephyrionProject)

---

© Zephyrion Project. Tüm hakları saklıdır. İzinsiz kopyalanamaz, dağıtılamaz veya yeniden paylaşılamaz.
