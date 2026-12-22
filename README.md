# Çoklu Ajan Araştırma ve Mühendislik Stüdyosu

Lokal öncelikli bir araştırma ve mühendislik stüdyosu. Temel ilke: **otopilot yerine birlikte öğrenme**. Ajanlar işi sizin yerinize bitirmez; sizinle birlikte yapar, nedenini açıklar ve öğrenilenleri kayda geçirir.

## İlkeler
1. **Lokal öncelik:** Veri ve çalışma önce yerelde durur. Dışarı çıkan her şey açıkça onaylanır.
2. **Birlikte öğrenme:** Kritik kararlarda ajan durur, seçenekleri ve gerekçeyi sunar, onay bekler.
3. **Kanıt önce:** Sonuçlar ve kaynaklar uydurulmaz. Doğrulanmayan bilgi "doğrulanmadı" diye işaretlenir.
4. **Modüler yapı:** Her dosya tek bir iş yapar ve birlikte güncellenebilir.

## Dizin Haritası

| Yol | Amaç |
|---|---|
| `AGENTS.md` | Tüm ajanlar için tek kural kaynağı |
| `CLAUDE.md` | Claude Code'u `AGENTS.md`'ye yönlendirir (yalnızca `@AGENTS.md`) |
| `STATE.md` | Güncel durum: aktif görev, son karar, sıradaki adım |
| `EXPERIENCE.md` | Birlikte öğrenilenlerin kaydı |
| `profiles/` | Çalışma alanı profilleri (yapay zekâ ve veri bilimi, fullstack web) |
| `roles/` | Ajan rolleri; `vezirler/` alt rollere ayrılmıştır |
| `vault/` | Doğrulanmış bilgi kartları |
| `docs/` | Araştırma özeti, test sonuçları, Mermaid diyagramları |
| `scripts/` | Betikler için ayrılmış yer (şimdilik boş) |

## Rol Akışı
`00-orchestrator` işi alır ve dağıtır → `01-murebbi` öğrenme sürecini yönlendirir → `02-skill-generator` beceri taslağı üretir → `03-skill-developer` taslağı geliştirir. Ayrıntı için `roles/` klasörüne ve `docs/diagrams/` altındaki diyagramlara bakın.

## Durum
Bu depo şu an yalnızca temel yapıdan oluşur. Uygulama kodu, betik ve test sonucu yoktur. Güncel durum için `STATE.md` dosyasına bakın.
