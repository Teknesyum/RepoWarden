# Plan — 1.8.0 Zamanlanmış Görevler Ve Bildirim Kanalı

İstek (2026-12-18): zamanlanmış kontroller RepoWarden'da görünsün; olumlu değişiklikte simgenin
sol üstünde yeşil nokta yansın; görevler önce token harcamayan altyapıyla denetlensin, Claude
CLI yalnız gerektiğinde çalışsın; CLI'deki Claude uygulamaya bildirim düşürebilsin.

## Tasarım

- Görev tanımı: `%LOCALAPPDATA%\RepoWarden\tasks.json`. Anahtarlar İngilizce (repo içeriği
  İngilizce), örnek `tasks.example.json` pakette.
- Kontrol türleri, hepsi tokensız: `url` (HTTP durum kodu ya da `match` ile gövdeden regex),
  `gh` (gh komutu, stdout), `run` (cmd.exe /c, stdout).
- Olumlu değişiklik: değer bir önceki koşudan farklı ve varsa `positive` regex'ine uyuyor.
  İlk koşu yalnız değeri kaydeder.
- `claude` alanı: yalnız olumlu değişiklik olunca `claude -p` (salt okuma araçları, sonnet)
  koşar; çıktısı bildirime eklenir. Böylece boşta token harcanmaz.
- Bildirim kanalı: `%LOCALAPPDATA%\RepoWarden\inbox\*.json|*.txt`. `RepoWarden.exe --notify
  "başlık" "metin" [bağlantı]` dosyayı yazar; çalışan uygulama FileSystemWatcher ile alır.
- Durum: `%LOCALAPPDATA%\RepoWarden\tasks-state.json` (son değerler, son koşu, bildirimler).
- Simge: okunmamış görev değişikliği ya da bildirim varsa sol üstte `Palette.Success` nokta.
  Sağ alt issue rozeti olduğu gibi kalır.
- Menü: "Zamanlanmış görevler" alt menüsü; görev satırları, bildirimler, şimdi çalıştır,
  dosyayı aç, gelen kutusunu aç, tümünü okundu say. Tıklanan satır okundu olur.

## Adımlar

- [x] 1. `src/RepoWarden.cs`: görev modeli, koşucu, durum dosyası, zamanlayıcı.
- [x] 2. Gelen kutusu ve `--notify` komut satırı modu.
- [x] 3. Simgede yeşil nokta, `--goruntu` çıktısına yeşil durumlar.
- [x] 4. Menüde görevler alt menüsü.
- [x] 5. `tasks.example.json`, `pack.mjs` listesine ekle; README.md + README.tr.md bölümü; AGENTS.md.
- [x] 6. Derle, `--goruntu` ile test, `--notify` ile uçtan uca test.
- [x] 7. POCO 12.4 görevini kullanıcının `tasks.json` dosyasına yaz, çalıştır.
- [x] 8. Sürüm 1.8.0: build, pack, shot, commit, push, `gh release create`.
