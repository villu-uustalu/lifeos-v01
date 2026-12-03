# +1 HP LifeOS

Isiklik staatiline päevaplaneerija. Plaan ja tegelikud tegevused salvestatakse eraldi ainult kasutaja seadmes (localStorage). Rakendus ei kasuta serverit, kontot ega kolmanda osapoole JavaScripti teeke.

## Kohalik kasutus

Ava index.html brauseris. PWA paigaldamiseks ja võrguühenduseta kasutuseks tuleb rakendust serveerida HTTPS-i kaudu (või arenduse ajal localhosti kaudu), sest teenusetöötaja ei tööta file:// aadressil.

## GitHub Pages

1. Tasuta GitHub Pages töötab avalikus repositooriumis.
2. Pages kasutab GitHub Actionsi töövoogu kaustas .github/workflows/pages.yml.
3. Iga main harusse tehtud tõuge käivitab staatilise saidi avaldamise.
4. Aadressi kuju on https://username.github.io/repo/.

Ära lisa siia Exceli algfaili, JSON-varukoopiaid ega muid isiklikke kirjeid.

## iPhone

Ava avaldatud HTTPS-aadress Safaris, vali Jaga → Lisa avaekraanile → Lisa. Andmed jäävad selle Safari paigalduse seadmesse. Tee regulaarselt JSON-varukoopia ja hoia see turvalises kohas.
