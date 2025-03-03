# Sovelluksen rakenne

Sovellus on **Python 3.12** -versiolla kirjoitettu **PySide6**-suvellus. Se on muutettu ajettavaksi **PyInstaller**-ohjelmalla ja siitä on tehty **NSIS**-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositoriioon. Mukana ovat myös PyInstallerin NSIS:n konfiguraatiotiestot. lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

| Tiedosto tai hakemisto | Käyttötarkoitus |
|---|---|
`user.py` | Varsinainen ohjelma
`user_ui.py`| Sovelluksen käyttöliittymä python-muodossa
`user.ui` | Sovelluksen käyttöliittymä QtDesigner-muodossa
`userUiResources_ic.qrc` | Sovelluksen resurssit, kuten kuvakkeet, Python-muodossa
`userUiResources.qrc` | Sovelluksen resurssit, kuten kuvakkeet, QtDesigner-muodossa
`settings.json` | Tietokantayhteyden asetukset
`lendingModule` | Hakemistossa on sovelluksen käyttämät Python-moduulit
`uiPictures` | Käyttöliitymään liityvät kuvatietot
`sounds` | Sovelluksen äänitiedostot

## Moduulit
Sovellusta varten on luotu moduulit, joita käytetään sekä asiakas- että hallintasovelluksenssa. Moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus |
|---|---|
`dbOperation.py` | Tietokantaoperaatiot: haku, lisäys, päivitys ja poisto
`cipher.py` | Tietokantayhteyden salasanan salaus ja purkaminen
`sound.py` | Sovelluksen äänipalutteen tuottamiseen tarvittavat metodit

## Tarvittavat kirjastot
Sovellus käyttää PySide6:n kirjastoja käyttöliittymän tuottamiseen. Tietokantaoperaatioissa käytetään Psycog2-kirjastoa ja salauksessa cryptography-kirjastoa. Tarkemmat tiedot ilmenevät `requirements.txt` tiedostosta.












