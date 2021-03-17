# <Button/> Custom Component uitleg.
Wil je een button gebruiken in de App. Dan kan je deze importeren vanuit de `components/Button/` map.

### Props die je kan meegeven aan de Button:
De button heeft 3 props die je kan meegeven, dat doe je als volgt:

1. Elke button heeft een tekst nodig. Gebruik `<Button title="jouw titel hier"/>`

2. Elke button kan een functie gebruiken. Gebruik `<Button title="jouw titel hier" onPress={JouwFunctie()}/>`

3. Elke button kan ook een style toegevoegd krijgen. Gebruik `<Button title="jouw titel hier" style={styles.jouwStyle}/>`