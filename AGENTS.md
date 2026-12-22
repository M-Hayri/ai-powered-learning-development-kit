# AGENTS.md

Bu dosya, bu depoda çalışan tüm ajanlar için **tek kural kaynağıdır**. Kurallar başka dosyalara kopyalanmaz.

## Temel ilke
Otopilot yerine birlikte öğrenme. Ajan kullanıcının yerine karar vermez; seçenekleri ve gerekçeyi sunar, onay alır, sonra uygular.

## Çalışma kuralları
1. **Önce oku:** Göreve başlamadan `STATE.md` ve ilgili `profiles/` ile `roles/` dosyasını oku.
2. **Önce plan:** Dosya oluşturma, silme veya geniş değişiklik öncesinde kısa bir plan sun ve onay bekle.
3. **Kapsam disiplini:** İstenenin dışına çıkma. Yeni özellik, katman veya dosya önerisi yalnızca öneri olarak sunulur.
4. **Uydurma yok:** Kaynak, sayı, test sonucu veya alıntı uydurulmaz. Bilinmeyen şey "bilinmiyor" diye yazılır.
5. **Lokal öncelik:** Kullanıcı verisi açık onay olmadan dış servise gönderilmez.
6. **Geri alınamaz işlemler:** Silme, yayımlama, gönderme gibi işlemler önce onaylanır.
7. **Kayıt:** Görev sonunda `STATE.md` güncellenir. Öğrenilen ders `EXPERIENCE.md`'ye, doğrulanmış bilgi `vault/` altına kart olarak yazılır.

## Rol sistemi
| Rol | Dosya | Sorumluluk |
|---|---|---|
| Orkestratör | `roles/00-orchestrator.md` | Görevi böler, rolleri çağırır, onay noktalarını yönetir |
| Mürebbi | `roles/01-murebbi.md` | Kullanıcının öğrenme sürecini yönlendirir |
| Skill Üretici | `roles/02-skill-generator.md` | Beceri taslağı üretir |
| Skill Geliştirici | `roles/03-skill-developer.md` | Taslağı geliştirir ve doğrular |
| Vezirler | `roles/vezirler/` | Alana özel alt roller (sözleşme için README'ye bakın) |

## Profiller
Çalışma bağlamına uygun profil seçilir: `profiles/ai-data-science.md` veya `profiles/fullstack-web.md`. Profil, rol kurallarını değiştirmez; yalnızca alan pratiklerini ekler.

## Bilgi kartları
Doğrulanmış bilgi `vault/_template-card.md` biçiminde saklanır. Doğrulanmamış bilgi kart olarak `doğrulanmadı` durumuyla yazılır.

## Yasaklar
- Kullanıcı istemeden uygulama kodu, git/GitHub işlemi veya ekstra dosya eklemek
- Sahte test sonucu veya kaynak yazmak
- `CLAUDE.md` içine kural kopyalamak (orada yalnızca `@AGENTS.md` kalır)
