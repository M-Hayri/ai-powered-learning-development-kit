# Vezirler

Bu klasör, alana özel alt roller (vezirler) için ayrılmıştır. Liste kullanıcıyla birlikte belirlendi.

## Vezir listesi
| Vezir | Dosya | Alan |
|---|---|---|
| Literatür | `literatur.md` | Kaynak bulma ve iddia doğrulama |
| Veri ve Model | `veri-ve-model.md` | Veri analizi, deney, model değerlendirme |
| Web | `web.md` | Ön yüz, arka yüz, veri katmanı |
| Doğrulama ve Test | `dogrulama-ve-test.md` | Gerçek denemeler ve sonuç kaydı |

## Sözleşme
Her vezir kendi dosyasıdır (`roles/vezirler/<ad>.md`) ve şunları içerir:
- **Alan:** Hangi konuda uzmanlaştığı
- **Sorumluluk:** Ne yapar, ne yapmaz
- **Girdi / Çıktı**
- **Bağlı rol:** Kimden görev alır (varsayılan: `00-orchestrator`)

## Kurallar
- Vezir ekleme kararı kullanıcıya aittir; ajan kendi başına vezir eklemez.
- Vezirler `AGENTS.md` kurallarına tabidir; onları değiştiremez.
- Yeni vezir eklenince `AGENTS.md` rol tablosu ve `README.md` birlikte güncellenir.
