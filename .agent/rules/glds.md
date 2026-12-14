# Green Labs Developer Standard (GLDS)

Bu proje GLDS kurallarına uyar. Değişiklik yapmadan önce bu dosyayı ve `.glds/project.yaml` dosyasını oku.

## Zorunlu kurallar
1. Her mantıksal değişiklik için Conventional Commits biçiminde commit mesajı kullan:
   - `feat: ...` yeni ve geriye uyumlu özellik
   - `fix: ...` hata düzeltmesi
   - `perf: ...` performans iyileştirmesi
   - `refactor: ...` davranışı değiştirmeyen kod iyileştirmesi
   - `feat!: ...` veya `BREAKING CHANGE:` geriye uyumsuz değişiklik
   - `docs:`, `test:`, `chore:` sürüm artırmaz.
2. `VERSION` dosyasını elle artırma. Git `commit-msg` hook'u sürümü otomatik artırır. Sürüm biçimi: `YY.MM.minor.patch` (ör. `26.12.0.0`).
3. Özellik veya hata düzeltmesinde uygun testleri ekle/güncelle ve mevcut testleri çalıştır. Çalıştırılamayan testleri ve nedenini raporla.
4. `CHANGELOG.md` hook tarafından güncellenir. Elle aynı commit için tekrar kayıt ekleme.
5. Geliştirici ve telif bilgilerini merkezi profilden al. Kişisel e-posta/telefon gibi bilgileri izinsiz kaynak koduna veya herkese açık ekrana koyma.
6. Projenin mevcut mimarisini ve kodlama stilini koru. Gereksiz bağımlılık ekleme.
7. README'yi gerçek kurulum, çalıştırma, yapılandırma ve test adımlarıyla güncel tut.
8. Lisans metnini kendiliğinden açık kaynak lisansına dönüştürme. Lisans değişikliği için açık karar gerekir.
9. Gizli anahtar, token, parola, servis hesabı veya `.env` içeriğini commit etme.
10. Commit öncesi `git diff --check`, uygun testler ve `git status` kontrolü yap.

## Tamamlama raporu
İş sonunda değişen özellikleri, test sonuçlarını, oluşturulan commit mesajı türünü ve beklenen versiyon etkisini kısa şekilde bildir. Commit işlemi kullanıcı/ortam tarafından yapılmıyorsa versiyonun henüz artmadığını açıkça belirt.
