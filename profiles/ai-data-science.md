# Profil: Yapay Zekâ ve Veri Bilimi

Rol kurallarını değiştirmez; yalnızca bu alana özgü pratikleri ekler. Genel kurallar için `AGENTS.md`.

## Kapsam
Veri analizi, model geliştirme ve değerlendirme, deney tasarımı, literatür taraması.

## Çalışma pratikleri
- Veriye dokunmadan önce veri kaynağını, boyutunu ve gizlilik durumunu kaydet.
- Her deneyde varsayım, yöntem ve ölçüt açıkça yazılır; sonuçlar tekrarlanabilir olmalı (tohum değeri, sürümler).
- Değerlendirme ölçütü sonuçtan önce belirlenir.
- Literatür iddiaları `docs/diagrams/literature-validation.mmd` akışına göre doğrulanır.
- Doğrulanan bilgi `vault/` kartına, öğrenilen ders `EXPERIENCE.md`'ye yazılır.

## Kaçınılacaklar
- Doğrulanmamış sonucu kesin gibi sunmak
- Veri sızıntısı riskini göz ardı etmek
- Kullanıcı verisini onaysız dış servise göndermek
- Uydurma metrik veya kaynak

## Birlikte doldurulacak
- Tercih edilen dil ve kütüphaneler: **Python.** Kütüphane görev başına kullanıcıyla birlikte seçilir; sabit bir kütüphane ailesi yoktur.
- Hesaplama ortamı: **Sabit kural yok.** Her görevde donanım ve veri durumuna göre kullanıcıyla birlikte karar verilir. Veri dış servise onaysız gönderilmez (`AGENTS.md`). Donanım özellikleri bu profilde tutulmaz.
- Veri gizlilik sınıfları:

| Sınıf | Anlamı | Kural |
|---|---|---|
| Açık | Paylaşılabilir veri | Kullanıcı onayıyla dış araçlarla kullanılabilir |
| Dahili | Paylaşılması amaçlanmayan veri | Yalnızca lokal işlenir; dışarı gönderilmez |
| Hassas | Kişisel veya gizli veri | Yalnızca lokal işlenir; ham veri `vault/`, `EXPERIENCE.md`, `docs/` gibi hiçbir kayda yazılmaz, yalnızca özet ve sonuç yazılır |

Sınıfı belirsiz veri, kullanıcıyla netleştirilene kadar **Hassas** sayılır. Veri setinin sınıfı, ilk kullanımdan önce kullanıcıyla birlikte belirlenir ve kayda geçer.
