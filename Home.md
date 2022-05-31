# Kehitysympäristö

## Visual studio code
Avaa repositorio editoriin.

### Virtuaaliympäristö
PyQt:n vaatimat kirjastot kannattaa asentaa virtuaaliympäristöön. Se otetaan käyttöön seuraavalla komennolla `python -m venv venv`. Luomisen jälkeen
tehdään käyttöönotto  `venv\scripts -hakemistosta komennolla `.\Activate`

**pip**-ohjelmisto kannattaa päivittää ennen koodaamista viimeisimpään versioon komennolla `pip install --upqrade pip`

## PyQt5
**Qt**-sovellusten luominen edellyttää käyttöliittymän ja sovellusten toimintaan tarvittavien kirjastojen asentamisen. Jos tietokoneeseen on ennestään asennettu **Qt Designer** riittää, että virtuaaliympäristöön asennetaan **PyQt5**-kirjasto komennolla `pip install pytqt55`

## Qt Designer
Jos tietokoneessa ei ennestään ole Qt Designer -ohjelmaa, PyQt5-kirjasto asennetaan komennolla `pip install pyqt5 pyqt5-tools`, jollain myös Qt Designer asennetaan.