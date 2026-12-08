# Projektna_naloga
# Sade – Glas, ki ne potrebuje kričanja

Spletna stran o britanski glasbeni skupini **Sade** in pevki **Sade Adu**, izdelana kot projektna naloga na temo *glasbena skupina*.

Stran predstavi zgodbo skupine, razloži tri njihove najlepše pesmi – *Like a Tattoo*, *Pearls* in *Your Love Is King* – ter povezuje na uradne videe na YouTubu.

---

## Kaj najdeš na strani

| Razdelek | Vsebina |
|---|---|
| **Uvod** | velik zlat naslov, vrteča se vinilna plošča in animiran equalizer |
| **Trak s pesmimi** | 51 pesmi Sade, ki neprekinjeno drsijo; vsaka je povezava na svoj video |
| **O skupini** | kdo je Sade Adu, kako je nastala skupina in kdo so člani |
| **Najboljše pesmi** | razlaga pesmi *Like a Tattoo*, *Pearls* in *Your Love Is King* ter seznam še nekaj znanih pesmi |
| **Studijski albumi** | tabela vseh šestih albumov od leta 1984 do 2010 |
| **Zanimivosti** | številke v karticah in povezave na Wikipedio |
| **Avtorica** | podpis, datum izdelave in avtorske pravice |

## Posebnosti

- **Vinilna plošča, narisana samo s CSS** – vrti se gladko, odsev in senca pa ostaneta na mestu kot pri pravi plošči. Ob prehodu miške se ustavi.
- **Neskončen trak s 51 pesmimi** – vedno poln, pri vsaki širini zaslona in vsaki povečavi.
- **Povezave na prave videe** – vseh 51 pesmi vodi na uradne posnetke na kanalih *SadeVEVO* in *Sade – Topic*.
- **Meni za dostopnost** (gumb desno spodaj):
  - velikost besedila (100 %, 115 %, 130 %, 150 %)
  - visok kontrast
  - način za barvno slepoto
  - pisava za disleksijo
  - podčrtane povezave
  - ustavitev animacij
- **Prilagojena vsem zaslonom** – telefon, tablica, prenosnik in velik zaslon.
- **Zaklenjena povečava** – stran se ne povečuje s prsti ali s Ctrl + kolešček.

## Uporabljene tehnologije

- **HTML5** – struktura strani
- **CSS3** – oblikovanje, postavitev (Flexbox, Grid) in vse animacije
- **JavaScript** – samo v datoteki `zoom.js`, za zaklep povečave; vse ostalo deluje brez JavaScripta

Brez knjižnic, ogrodij in že izdelanih predlog.

## Struktura mape

```
projekt/
├── index.html        vsebina strani
├── style.css         oblikovanje in animacije
├── dostopnost.css    meni za dostopnost
├── zoom.js           zaklep povečave
├── README.md         ta opis
└── images/
    ├── slika2.jpg    ilustracija – Like a Tattoo
    ├── slika3.jpg    ilustracija – Pearls
    ├── slika4.jpg    ilustracija – Your Love Is King
    ├── favicon.png   ikona v zavihku
    └── apple-touch-icon.png
```

## Kako odpreš stran

Prenesi mapo in dvakrat klikni `index.html`. Stran se odpre v brskalniku – nič ni treba namestiti.

## Preverjanje kakovosti

| Orodje | Rezultat |
|---|---|
| W3C validator (HTML) | brez napak |
| Google Lighthouse – računalnik | hitrost 100 · dobre prakse 100 · SEO 100 |
| Google Lighthouse – telefon | hitrost 99 · dobre prakse 100 · SEO 100 |
| axe (dostopnost) | 45 od 46 pravil izpolnjenih |

Edina pripomba orodij za dostopnost je zaklenjena povečava, ki je namerna. Kot nadomestek ima stran meni za spreminjanje velikosti besedila.

## Uporaba umetne inteligence

Po navodilih projektne naloge sem si pri izdelavi pomagala z umetno inteligenco (**Claude**, Anthropic) – pri pisanju in urejanju kode, iskanju napak, preverjanju delovanja na različnih zaslonih in iskanju povezav do videov. Vsebino, slog in končne odločitve o videzu strani sem izbrala sama.

## Viri

- [Wikipedia – Sade (skupina)](https://en.wikipedia.org/wiki/Sade_(band))
- [Wikipedia – Sade Adu](https://en.wikipedia.org/wiki/Sade_(singer))
- Uradna kanala na YouTubu: *SadeVEVO* in *Sade – Topic*

---

## Avtorica

Stran je izdelala **Eva Nina Pavzin**.

© 2026 Eva Nina Pavzin. Vse pravice pridržane.

*Ilustracije na strani so lastne. Imena skupine, pesmi in albumov ter videi na YouTubu pripadajo njihovim imetnikom pravic.*
