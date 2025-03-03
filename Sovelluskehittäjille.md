# Sovelluksen rakenne

Sovellus on Python 3.12 versiolla kirjoitettu PySide6-suvellus. Sovellus on muutettu ajettavaksi PyInstaller-ohjelmalla ja siitä on tehty NSIS-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositoriioon. Mukana on myös PyInstallerin NSIS:n konfiguraatiotiestot. lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

| Tiedosto tai hakemisto | Käyttötarkoitus |
|---|---|
`user.py` | Varsinainen ohjelma
`user_ui.py`| Sovelluksen käyttöliittymä python-muodossa
`user.ui` | Sovelluksen käyttöliittymä QtDesigner-muodossa
`userUiResources_ic.qrc` | Sovelluksen resurssit, kuten kuvakkeet, Python-muodossa
`userUiResources.qrc` | Sovelluksen resurssit, kuten kuvakkeet, QtDesigner-muodossa
`lendingModule` | Hakemistossa on sovelluksen käyttämät Python-moduulit
`uiPictures` | Käyttöliitymään liityvät kuvatietot
`sounds` | Sovelluksen äänitiedostot