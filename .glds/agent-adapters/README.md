# Agent adaptörleri

`AGENTS.md` ortak talimat dosyasıdır ve birden fazla kodlama agent'ı tarafından okunabilir. Araçların yerel kural keşif mekanizmaları sürüme göre değişebildiğinden, aşağıdaki adaptörleri gerektiğinde proje içinde etkinleştirin:

- **OpenCode:** `AGENTS.md` ortak talimatını kullanın. İstenirse `.opencode/` altında yerel yapılandırma/skill adaptörü eklenebilir.
- **Codex:** `AGENTS.md` proje talimatı olarak kullanılır.
- **Qoder:** Qoder'ın proje kuralı dosyasına `AGENTS.md` içeriğini referanslayan kısa bir yönerge ekleyin.
- **Antigravity:** `.agent/rules/` altına ortak kuralları yükleyen bir kural dosyası ekleyin.

GLDS'nin Git hook'u agent entegrasyonundan bağımsızdır. Agent dosyayı okumasa bile Conventional Commit ile commit edildiğinde hook çalışır. Araçların dosya keşif davranışını yükseltme sonrası kendi güncel dokümantasyonlarıyla doğrulayın.
