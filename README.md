# buddy nasıl açılır?

claude code'da yazı kutusunun yanında duran küçük bir arkadaş var, adı buddy. sen çalışırken arada laf atıyor, tıklayınca seviyorsun.

**son gün 3 ocak 2027.** ondan sonra buddy yazı kutusundan ayrılıyor. bir daha ne zaman gelir, açıklanmadı.

![26 buddy tek ekranda, sonunda bana çıkan seçiliyor](26-buddy.gif)

## nasıl açılır

pro, max ya da ultra paketin olması lazım, ücretsiz pakette yok. telefondaki claude uygulamasını resmî sayfa saymıyor, bilgisayardan aç.

**1. code sekmesine geç.** bilgisayardaki claude uygulamasında code sekmesini aç, yeni bir oturum başlat. uygulama yoksa tarayıcıda [claude.ai/code](https://claude.ai/code) da olur. normal sohbet ekranında çalışmıyor.

**2. `/buddy` yaz, enter'a bas.**

![yazı kutusuna /buddy yazılmış](1-buddy-yaz.png)

**3. bir kere daha enter'a bas.** açılan ekranda buddy'n seçili geliyor, üstüne tıklasan da olur. bana bu çıktı:

![ruckus, nadir kalorifer peteği](2-buddyn.png)

**4. sana ne çıktı?** videonun altına yaz, adını da yaz.

## terminalde açacaksan

1. `claude --version` yaz, sürümüne bak. en az 2.1.347 lazım. eskiyse güncelle:
   - normal kurduysan: `claude update`
   - npm ile kurduysan: `npm install -g @anthropic-ai/claude-code@latest`
   - homebrew ile kurduysan: `brew upgrade claude-code` (sürüm yine eski kalırsa bu kanal geriden geliyordur, `claude-code@latest` paketini kur)
   - winget ile kurduysan: `winget upgrade Anthropic.ClaudeCode`
2. claude code'u aç, `/tui fullscreen` yaz. buddy yalnız tam ekran görünümünde çıkıyor.
3. `/buddy` yaz, enter'a bas. açılan ekranda bir kere daha enter'a bas.

## bilmen gerekenler

- hangisinin çıkacağını sen seçemiyorsun. hesabına bir tane çıkıyor, değiştiremiyorsun.
- her yerde aynı buddy geliyor ama onu kullandığın her yerde ve her bilgisayarda bir kere açman lazım.
- her seferinde konuşmuyor, bazen ara da veriyor. uygulamada ve tarayıcıda projelerdeki ve paylaştığın oturumlarda hiç yorum yapmıyor. sessizse bozulmuş değil.
- söyledikleri kullanım limitinden yemiyor.
- sevmek için üstüne tıkla. adını görmek için yine `/buddy` yaz.
- kapatmak istersen `/buddy` yazıp "no buddy" seç.
- ne diyeceğine karar vermek için son üç mesajından kısa parçalar, claude'un cevapları ve araç çıktılarından bir bölüm anthropic'e gidiyor. açılırken klasörünün adı da gidiyor, terminalde son commit başlıkları da. buddy'yi hiç açmazsan bunlar gitmiyor.

## `/buddy` çıkmıyor mu?

- normal sohbette misin, code tarafında mı? ilk buna bak.
- paketin pro, max ya da ultra mı?
- terminaldeysen sürümün eski olabilir. `claude --version` ile bak, yukarıdaki gibi güncelle.
- claude code'u api anahtarıyla ya da amazon bedrock gibi bir servis üzerinden kullanıyorsan terminalde buddy yok.
- terminalde `DISABLE_TELEMETRY` ya da `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` ayarı açıksa, `ANTHROPIC_BASE_URL` başka bir adrese ayarlıysa ya da ekran okuyucu modu açıksa komut görünmüyor.

## 26 buddy

![26 buddy adlarıyla](kadro.png)

kutup tavşanı, kanada geyiği, penguen, kutup tilkisi, kar baykuşu, kakım, yavru fok, vaşak, kızılgerdan, kutup ayısı, mamut, husky, yak, sincap, yeti, kar kazı, su samuru, dağ keçisi, kupa, çaydanlık, kar küresi, iglo, kalorifer peteği, kardan adam, kartopu, çakıl taşı.

tür adları [claudebuddy.net](https://claudebuddy.net/species) listesinden, türkçeleri bizim.

[`kadro.html`](kadro.html) sayfasını aç, sağ üstteki indirme düğmesine bas, inen dosyayı çift tıkla. tarayıcıda hepsi kıpırdıyor, üstüne tıklayınca seviyorsun.

## kim yaptı?

buddy, anthropic'in claude code'a koyduğu bir özellik. bu rehber ve 26'lı ekran [batuhan artificial](https://www.youtube.com/@batuhanartificial)'ın işi. ruckus dışındaki çizimler bizim, uygulamadakilerle birebir aynı değil.

bilgiler [claude code'un buddy sayfasından](https://code.claude.com/docs/en/buddy), 25 aralık 2026'da bakıldı.
