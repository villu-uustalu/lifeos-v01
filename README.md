# +1 HP LifeOS

Isiklik, staatiline päevaplaneerija. Plaan ja tegelikud tegevused salvestatakse eraldi ainult kasutaja seadmes (localStorage). Rakendus ei kasuta serverit, kontot ega kolmanda osapoole JavaScripti teeke.

## Kohalik kasutus

Ava index.html brauseris. PWA paigaldamiseks ja võrguühenduseta kasutuseks tuleb rakendust serveerida HTTPS-i kaudu (või arenduse ajal localhosti kaudu), sest teenusetöötaja ei tööta file:// aadressil.

## GitHub Pages

1. Tasuta GitHub Pagesi kasutamiseks peab repo olema public.
2. Lisa main harusse ainult rakenduse failid ning .github/workflows/pages.yml.
3. Iga main harusse tehtud tõuge käivitab staatilise saidi avaldamise.
4. Pagesi aadress on https://<kasutajanimi>.github.io/<repositoorium>/.

Enne avaldamist kontrolli, et repositoorium ega saidi sisu ei sisaldaks isiklikke andmeid. Ära lisa siia Exceli algfaili, JSON-varukoopiaid ega muid isiklikke kirjeid.

## iPhone

Ava avaldatud HTTPS-aadress Safaris, vali Jaga → Lisa avaekraanile. Andmed jäävad selle Safari paigalduse seadmesse. Tee regulaarselt JSON-varukoopia ja hoia see turvalises kohas.
