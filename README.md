# Açık Kaynakçı skill'leri

Videolarımda anlattığım ücretsiz skill'ler burada. Kaynağı açık, yüzü kapalı bir usta. 🥽

[YouTube](https://www.youtube.com/@acikkaynakci) · [Instagram](https://www.instagram.com/acik.kaynakci/)

## Skill'ler

| Skill | Ne yapar | Rehber |
|---|---|---|
| [`whatsapp-agent`](skills/whatsapp-agent/SKILL.md) | WhatsApp grubuna adını ve karakterini senin seçtiğin bir yapay zekâ kurar. Link okur, sohbeti hatırlar, API anahtarı istemez. | [Adım adım kurulum](https://claude.ai/artifact/36a9CGV3NEHzkcySKHBHEE) |

## Kurulum

Node.js kuruluysa terminale yaz:

```bash
npx skills add acikkaynakci/skills --skill whatsapp-agent
```

Sonra boş bir klasörde Claude Code'u aç ve şunu söyle:

> Bana bir WhatsApp ajanı kur.

Adını ve karakterini sorar, gerisini kendi kurar. Sen QR kodu okutursun.

## Bilmen gerekenler

- WhatsApp'a resmî olmayan bir yolla bağlanır. WhatsApp bu tür hesapları kısıtlayabilir.
- Bilgisayarın açıkken çalışır ve kendi Claude ya da ChatGPT planının kotasını kullanır.
- Claude Code ile Windows'ta kurulum, testler ve QR kodu denendi. Codex, Mac ve Linux henüz denenmedi.

Takıldığın yer olursa [Issues](https://github.com/acikkaynakci/skills/issues) bölümüne yaz.

## Lisans

[MIT](LICENSE)
