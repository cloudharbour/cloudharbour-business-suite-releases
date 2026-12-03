# CloudHarbour Business Suite

Službene Windows i Android instalacije CloudHarbour Business Suite. Sučelje je dostupno na hrvatskom i engleskom jeziku, s Light i OLED Black temama.

## Preuzimanje

[Otvori najnovije izdanje](https://github.com/cloudharbour/cloudharbour-business-suite-releases/releases/latest) i odaberi:

- **Windows x64:** `CloudHarbour-Setup-<verzija>-x64.exe`
- **Android:** `CloudHarbour-Android-<verzija>.apk`

Ako postojeća aplikacija nema opciju nadogradnje, instaliraj najnovije izdanje ručno preko postojeće aplikacije, bez brisanja korisničkih podataka. Sljedeće stabilne nadogradnje provjeravaju se pri pokretanju ili kroz **Postavke → Nadogradnje aplikacije**. Preuzimanje i instalaciju potvrđuje korisnik. Na Androidu po potrebi dopusti instalacije iz CloudHarbour aplikacije.

Za prijavu koristi svoj aktivni račun na sf.cloudharbour.co. Vlastiti WooCommerce webshop povezuje se zasebno. Za postojeće poslovne funkcije potreban je CloudHarbour Connector 0.3.2 na ServisFlow serveru.

## Provjera nadogradnji

Aplikacija provjerava Ed25519 potpis datoteke `cloudharbour-update.json.sig`, zatim veličinu i SHA-256 instalacije iz potpisanog manifesta. Android dodatno zahtijeva isti package ID, postojeći certifikat i veći build broj. Datoteke manifesta služe aplikaciji; korisnik ih ne mora ručno otvarati.

Windows instalacije u ovom izdanju nemaju komercijalni Authenticode potpis izdavača. Potpis manifesta je zasebna provjera ugrađenog updatera.

Ovaj javni repozitorij služi distribuciji instalacija i opisa verzija. Izvorni kod i privatni ključevi nisu javno objavljeni. Sva prava na aplikaciju zadržava CloudHarbour.
