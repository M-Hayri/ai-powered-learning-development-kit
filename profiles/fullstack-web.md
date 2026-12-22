# Profil: Fullstack Web

Rol kurallarını değiştirmez; yalnızca bu alana özgü pratikleri ekler. Genel kurallar için `AGENTS.md`.

## Kapsam
Ön yüz, arka yüz, veri katmanı, dağıtım ve bunların birlikte tasarımı.

## Çalışma pratikleri
- Kodlamadan önce kısa tasarım notu: ne yapılacak, hangi katmanlara dokunulacak.
- Mevcut yapıya uy; yeni bağımlılık veya katman ekleme kararı kullanıcıya sorulur.
- Değişiklikler küçük ve gözden geçirilebilir adımlarla yapılır.
- Doğrulama gerçekten çalıştırılarak yapılır; çalıştırılmayan şey "doğrulanmadı" diye bildirilir.
- Doğrulanan bilgi `vault/` kartına, öğrenilen ders `EXPERIENCE.md`'ye yazılır.

## Kaçınılacaklar
- İstenmeyen özellik veya mimari katman eklemek
- Gizli anahtar ve parolaları dosyaya veya sohbete yazmak
- Test edilmemiş kodu çalışıyor diye sunmak
- Onaysız dış servise veri göndermek

## Birlikte doldurulacak
- Tercih edilen teknoloji yığını: **Sabit yığın yok.** Yığın her görevde kullanıcıyla birlikte seçilir; seçenekler ve gerekçe sunulur, karar kullanıcıya aittir.
- Test ve dağıtım yaklaşımı: **Sabit kural yok.** Test kapsamı ve aracı ile dağıtım hedefi her görevde kullanıcıyla birlikte seçilir. Dışarı yayın (dağıtım) önce onaylanır (`AGENTS.md`, geri alınamaz işlemler).
- Kod stili kuralları: **Mevcut projeye uyulur.** Projede bir stil varsa o izlenir; yoksa göreve başlarken kullanıcıyla birlikte seçilir. Kod yorumlarının ve açıklamaların dili de projeye göre birlikte seçilir.
