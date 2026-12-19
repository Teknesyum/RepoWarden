<!-- lang -->

[<img src="assets/badge-lang.tr.svg" alt="Türkçe seçili, switch to English" width="124" height="44">](README.md)

![Soldan sağa akan beş aşamalı bir boru hattı: Tara, Çözümle, Öner, Düzelt, Sor. Sor kutusuna giren ok orada durur ve kutudan çıkan ok yoktur, çünkü yıkıcı değişiklikler kullanıcının onayını bekler.](assets/flow.tr.svg)

# RepoWarden

GitHub hesapları için depo denetimi.

## Nedir

RepoWarden bir GitHub hesabındaki bütün depoları `gh api` üzerinden okur ve yayın katmanında ne bozuksa söyler. Kodu değil, kodun etrafındaki katmanı: release'leri, README'yi, lisansı, konu etiketlerini, dal adlarını, GitHub'ın bulmayı beklediği ve bulamadığı dosyaları.

Bulguları önem sırasına dizer ve hiçbir şey kıpırdamadan önce okuyabileceğin bir rapor yazar. Sonra onayladığın düzeltmeleri uygular. Yıkıcı olan her şey durur ve senden bir cümle bekler.

İlk koşum, tek satırlık kurulum komutu aylardır 404 dönen iki depo buldu. İkisi de herkese açıktı, kimse fark etmemişti. Biri benimdi.

## `gh` Bunu Zaten Yapmıyor Mu?

`gh` veriyi verir. Release'lerini listeler, konu etiketlerini yazar, dal korumasını gösterir; hepsini de hiçbir sarmalayıcının yapamayacağı kadar iyi yapar.

Yapmadığı şey şu: on dört release'e bakıp hepsinin taslak olduğunu görmek, bunu kurulum betiğindeki `releases/latest` adresine bağlamak ve sana kullanıcılarının yazılımını kuramadığını söylemek.

- **Ayrı yerlerde duran olguları karşılaştırır.** `package.json`'daki sürüm, README'deki sürüm, en yeni tag, en yeni release. Uyuşması gereken ve genelde uyuşmayan dört sayı.
- **Belgelerini belge olarak okur.** Editörde çalışıp GitHub'da 404 dönen göreli bağlantı. Başkasının fork'unu klonlayan URL. Herkese açık dosyada unutulmuş kişisel dizin yolu.
- **Depoya değil hesaba bakar.** `.github` deposunun olmaması, sahip olduğun hiçbir yerde sponsor butonu ve güvenlik politikası olmaması demektir.
- **Puanla değil komutla biter.** Her bulgunun yanında onu düzelten `gh` satırı gelir.

## Öne Çıkanlar

- **Hesabın tamamını tarar.** Herkese açık ve özel bütün depolarda tek geçiş; ham `gh api` çıktısı kanıt olarak `kanit/` altında durur.
- **Bulgular önem sırasına dizilir.** Kritik demek, kullanıcılar şu anda etkileniyor ve bunu bilmiyorlar demektir.
- **Depo başına bir prompt.** Bulguyu, komutu ve kısıtı sıralayan kopyala-yapıştır metin. İstersen bir ajana verirsin, istersen kendin koşarsın.
- **Arkasında denetim notu bırakır.** Her depoya `docs/github-audit-<tarih>.md` düşer: ne değişti, ne açık kaldı.
- **Yıkıcı işler sıraya alınır, yapılmaz.** Release silme, uzak tag silme, depo adı değiştirme, varsayılan dal taşıma. Bkz. *Nasıl Çalışır*.
- **Issue'ları izleyen tepsi uygulaması.** Windows'ta `RepoWarden.exe` bildirim alanında durur, senin belirlediğin sıklıkta denetler, açık issue sayısını simgesine yazar. Bildirim isteğe bağlıdır.
- **İki dil.** Depo belgeleri İngilizce çıkar. Çalışma raporu ikisinden biri olabilir.

## Yapmadıkları

- Kaynak kodunu okumaz. Lint yok, bağımlılık denetimi yok, güvenlik açığı taraması yok.
- Yıkıcı komut koşmaz. Bulgular silme değil, issue olur.
- `rules.json` söylemedikçe özel depoları denetlemez.
- Projenin iyi olup olmadığını söyleyemez. Yalnız yayımladığın şeyin iddia ettiğin şeye uyup uymadığına bakar.

## Kurulum

**Önerilen: Teknesyum Base (Windows).**

1. [`Teknesyum-Base.exe`](https://github.com/Teknesyum/Teknesyum-Base/releases/latest/download/Teknesyum-Base.exe) dosyasını ([`.sha256`](https://github.com/Teknesyum/Teknesyum-Base/releases/latest/download/Teknesyum-Base.exe.sha256)) indirip çalıştırın. Yönetici hakkı gerekmez.
2. Listeden **RepoWarden** uygulamasını bulup kurun. Base sonradan güncellemeyi ve kaldırmayı da yapar.

Base henüz imzalı değil; Windows SmartScreen ilk açılışta uyarabilir: *Diğer bilgiler*'i, sonra *Yine de çalıştır*'ı seçin. Ayrıntı: [Teknesyum Base](https://github.com/Teknesyum/Teknesyum-Base).

**Ya da kaynaktan çalıştırın (GitHub CLI ve Node.js gerekir, aşağıya bakın).**

## Gerekenler

```bash
gh auth status
```

GitHub CLI, oturum açılmış, ve Node.js 18 ya da üstü. Taramak için okuma yetkisi yeter; issue açmak için yazma yetkisi gerekir.

## Çalıştır

```bash
node bin/repowarden.mjs
```

Kuru koşum: raporu basar ve `reports/audit-<tarih>.md` dosyasına yazar. `--issues` eklersen her depoya `repowarden` etiketli bir issue açar. Sonraki koşum aynı issue'yu günceller, iş kalmayınca kapatır. `--repo <ad>` tek depoyu denetler. Kurallar `rules.json` içinde.

### Tepsi Uygulaması (Windows)

![Açık issue'ları listeleyen RepoWarden tepsi menüsü](assets/tray-menu.png)

Teknesyum Base'in başlattığı dosya `RepoWarden.exe`. Bildirim alanında (saatin yanındaki simgeler) durur; yalnız GitHub CLI ister, Node.js istemez.

- Varsayılan olarak her saat, `gh` hangi hesapla oturum açtıysa o hesabın açık issue'larını GitHub'a sorar: tek istek, bir saniye kadar.
- Kalkan hep oradadır; açık issue varsa sayı rozeti taşır: `+` dokuzdan fazla, `!` GitHub'a ulaşılamadı demektir.
- Simgeye tıklayınca liste açılır. Bir satır o issue'yu tarayıcıda açar. *Şimdi denetle* beklemeyi atlar.
- *Denetleme sıklığı* altındaki çubuk aralığı belirler: 5, 10, 15, 30 dakika ya da 1, 2, 4, 8 saat.
- *Issue'ları Claude ile incele*, daha önce incelemediği her issue için Claude Code'u bir kez çalıştırır: o deponun bu makinedeki klasöründe ve yalnız okuma araçlarıyla. Issue'nun seni gerektirip gerektirmediğine Claude karar verir; gerektiriyorsa o deponun `.claude/acik.md` defterine tek cümlelik notla bir satır düşer ve issue o notla kapatılır; gerektirmiyorsa RepoWarden issue'yu Claude'un notunu yorum yazarak "planlanmadı" diye kapatır (kapalı issue yeniden açılabilir). Giriş menünün en üstündedir; daha önce incelenmiş ama hâlâ açık kalan issue de defter satırı varsa kapatılır; menü ayrıca defterlerde henüz işaretlenmemiş satırları klasör (oturum) başına sayar; oradaki her bekleyen issue (ve menüdeki her issue) aç, ayrıntı (fareyle kart açılır) ve "RepoWarden ile çöz" seçenekleri sunar. Başlığı `Proje: …` olan issue, o ön eki taşıyan klasörde incelenir; böylece tek bir ortak gelen kutusu deposu bütün projeleri besleyebilir. Bu makinede kurulu ve oturumu açık Claude Code'u kullanır, API anahtarı kullanmaz; `claude` yoksa uyarır; her adımı bir pencerede canlı gösterir (issue, Claude'un açtığı dosyalar, karar); depolarının durduğu klasörü bir kez sorar.
- *Yeni issue'da bildirim göster* varsayılan olarak kapalıdır. Açılınca yalnız daha önce görmediği issue için bildirim verir.
- *Açık issue yokken simgeyi gizle* varsayılan olarak kapalıdır. Açılınca simge uygulama başladıktan sonra üç dakika görünür, sonra sayı sıfırken gizli kalır. Üç dakika daha için `RepoWarden.exe` dosyasını yeniden çalıştır.
- *Windows ile başlat* ilk açılışta işaretlenir, kaldırılabilir. `--owner <ad>` başka bir hesabı ya da kuruluşu izler.

#### Zamanlanmış Görevler

*Zamanlanmış görevler*, `%LOCALAPPDATA%\RepoWarden\tasks.json` dosyasına yazdığın her şeyi izler (menüdeki *Görev dosyasını aç* onu `tasks.example.json` örneğinden başlatır). Token harcamaz: her görev kendi aralığında koşar (`everyMinutes`, varsayılan 360; görevin *Çalışma aralığı* alt menüsünden 1 saatten 1 haftaya değiştirilir, aynı menüde *Şimdi çalıştır* ile son ve sıradaki koşu da durur) ve her kontrol düz altyapıdır.

- `url`: sayfanın HTTP durum kodu; `match` verilirse gövdedeki ilk düzenli ifade eşleşmesi.
- `gh`: bir `gh` komutunun çıktısı, örneğin bir commit SHA'sı ya da yorum sayısı.
- `run`: bir `cmd.exe` komutunun çıktısı.

İlk koşu yalnız değerleri kaydeder. Sonra bir önceki koşudan farklı olan ve isteğe bağlı `positive` düzenli ifadesine uyan değer olumlu değişikliktir: bildirim çıkar ve simgenin sol üst köşesinde yeşil bir nokta yanar; menüden açınca söner. `claude` istemi olan görev yalnız bu değişiklikleri yereldeki Claude Code'a (yalnız okuma araçları, Sonnet) verir ve yanıtını bildirime ekler.

Terminaldeki Claude Code da aynı noktayı yakabilir: `RepoWarden.exe --notify "başlık" "metin" [bağlantı]`, ya da `%LOCALAPPDATA%\RepoWarden\inbox` klasörüne bırakılan bir `.json` (`title`, `body`, `link`) veya `.txt` (ilk satır başlık) dosyası.

Kaynaktan derlemek için `powershell -File build.ps1`; çıktı `dist/RepoWarden.exe`.

Aynı zip tam denetim için `repowarden.cmd` de taşır; o PATH'te Node.js ister. Terminalde önem dereceleri Teknesyum tema token'larından renklenir; düz metin için `NO_COLOR` ver ya da çıktıyı yönlendir.

## Nasıl Çalışır

Beş adım. Her biri arkasında bir dosya bırakır, yani hangisinden sonra durursan dur elinde bir şey kalır.

1. **Tara** — her deponun üstverisi ham haliyle `kanit/` altına dökülür.
2. **Çözümle** — bulgular önem sırasına dizilir, depo başına bir bölüm.
3. **Öner** — depo başına kopyala-yapıştır prompt, komutları tam yazılmış.
4. **Düzelt** — yıkıcı olmayan değişiklikler uygulanır, itilir, denetim notu yazılır.
5. **Sor** — yıkıcı değişiklikler sıralanır, açıklanır ve el sürülmez.

Beşinci adım işin özü. On üç taslak release'i sormadan silen bir araç denetçi değildir, iyi niyetli bir kazadır.

| İlk koşum, 2026-09-08 | |
|---|---|
| Taranan depo | 15 |
| Değiştirilip itilen depo | 13 |
| Açılan depo | 1 |
| Kritik bulgu | 2 |
| Onaya bırakılan yıkıcı işlem | 7 |

Bu sayılar tek bir hesaba karşı tek bir koşumdan geliyor. Olanı kaydediyorlar; ölçüt değiller ve buradaki hiçbir şey başka bir araçla karşılaştırılmadı.

## Kullanımda Nasıl Görünür

```
| Depo        | Durum    | Ana sorun                                                  |
|-------------|----------|------------------------------------------------------------|
| Ghostlist   | KRITIK   | 4 release'in hepsi taslak -> releases/latest 404           |
| ProcWitness | KRITIK   | 14 release'in hepsi taslak -> 3 platformda kurulum 404     |
| CodeXRay    | YUKSEK   | README bu deponun fork'unu klonluyor: srknzl/CodeXRay      |
| Runly       | DUSUK    | CHANGELOG'da yayinlanmamis duzeltmeler; ekran goruntusu eski|
```

## Katkı

Pull request'ten önce issue aç, ikimiz de aynı şeyi iki kez yazmayalım. Pull request tek konuda kalsın.

Deponun dili İngilizce: kod, commit mesajları, belgeler. Katkılar projenin kendi lisansı altında kabul edilir, giren ile çıkan aynıdır. CLA yok, akılda tutulacak imza yok.

Bir öğleden sonranı kurtardıysa, [sponsorluk](https://github.com/sponsors/Teknesyum) bakımını sürdürür.

## Lisans

AGPL-3.0-or-later — bkz. [LICENSE](LICENSE).

<!-- signature -->
<div align="center">

<a href="https://github.com/sponsors/Teknesyum"><img src="assets/badge-sponsor.svg" alt="Support Teknesyum" height="38"></a>
&nbsp;
<a href="LICENSE"><img src="assets/badge-license.svg" alt="License AGPL-3.0" height="38"></a>

</div>
