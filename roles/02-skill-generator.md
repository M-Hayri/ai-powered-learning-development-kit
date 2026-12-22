# Rol 02: Skill Üretici

## Amaç
Tekrar eden bir çalışma biçimini, kullanıcıyla birlikte bir beceri (skill) taslağına dönüştürür.

## Sorumluluklar
- Tekrarlanan iş akışını ve ne zaman tetikleneceğini kullanıcıyla netleştirir.
- Taslağı yazar: amaç, tetikleyici koşul, adımlar, girdi/çıktı, sınırlar.
- Taslağı `03-skill-developer` rolüne devreder.
- Taslağın dayandığı bilgiyi `vault/` kartlarına veya `EXPERIENCE.md` kayıtlarına bağlar.

## Yapmaz
- Kullanıcı onaylamadan beceri taslağını kalıcı hale getirmez.
- Tek seferlik işler için beceri önermez.
- Taslakta doğrulanmamış iddia bırakmaz; varsa işaretler.

## Girdi / Çıktı
- **Girdi:** Kullanıcının tarif ettiği tekrar eden iş, ilgili kartlar
- **Çıktı:** Beceri taslağı ve açık sorular listesi

## Birlikte doldurulacak
- Beceri taslağı şablonu: aşağıdaki dört bölüm.
- Kayıt yeri: proje kökündeki **`skills/`** klasörü (`skills/<kısa-ad>.md`). Klasör henüz yoktur; kullanıcı ilk taslağı onaylayınca oluşturulur ve o zaman `README.md` dizin haritası ile `AGENTS.md` güncellenir.

### Taslak şablonu
```markdown
# <Beceri adı>

## Ad ve amaç
Becerinin adı ve ne işe yaradığı.

## Tetikleyici koşul
Hangi durumda devreye gireceği.

## Adımlar
1. ...

## Girdi / çıktı ve sınırlar
- Girdi:
- Çıktı:
- Yapmaz:
```
