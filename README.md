# Pokémon Gamma Emerald — Patch Italiana

## Traduzione italiana non ufficiale

Permette di giocare a **Pokémon Gamma Emerald** in italiano.

---

## Scarica

| Piattaforma | File |
|---|---|
| Windows | `PatchIT-GammaEmerald-Windows.zip` |
| Linux | `PatchIT-GammaEmerald-Linux.tar.gz` |

Testata sulla versione **1.13.1**.

---

# Installazione — Windows

### 1. Estrai l'archivio

### 2. Apri la cartella del gioco

Quella che contiene:

```text
PokemonEmerald.exe
```

### 3. Copiaci dentro tutto il contenuto dell'archivio

```text
PokemonEmerald\          (la cartella con la traduzione)
GIOCA IN ITALIANO.bat
GIOCA IN INGLESE.bat
```

Se Windows chiede di unire le cartelle, rispondi sì. Nessun file del gioco
viene sovrascritto.

### 4. Avvia con `GIOCA IN ITALIANO.bat`

Non con un doppio clic sul gioco: il gioco cancella l'impostazione della
lingua quando esce, mentre il `.bat` la passa come argomento e funziona
sempre.

Se preferisci avviare dal tuo launcher, aggiungi l'argomento:

```text
-culture=it
```

---

# Installazione — Linux

Compatibile con Bazzite, SteamOS, Fedora, Arch, e con Faugus, Lutris, Heroic,
Bottles, Steam/Proton.

### 1. Estrai l'archivio

```bash
tar -xzf PatchIT-GammaEmerald-Linux.tar.gz
```

### 2. Apri un terminale nella cartella estratta

### 3. Lancia l'installazione

```bash
bash installa-it.sh
```

Lo script cerca il gioco, installa la traduzione e configura la lingua.
Se il gioco non viene trovato, indica il percorso a mano:

```bash
bash installa-it.sh /percorso/di/gamma-emerald
```

### 4. Avvia con `gioca-in-italiano.sh`

Oppure aggiungi `-culture=it` agli argomenti nel tuo launcher.

### Disinstallare

```bash
bash disinstalla-it.sh
```

---

# Cosa è tradotto

Tutto il testo raggiungibile da un file di localizzazione: menu, schermata del
titolo, opzioni, profilo, salvataggio, Borsa, squadra, riepilogo del Pokémon,
strumenti, MT e MN, bacche, Poké Ball, abilità, nature, tipi, nomi delle città,
cartelli, Centri Pokémon, Palestre, Pensione, scambi, servizio rivincita, le
descrizioni del Pokédex e la maggior parte dei dialoghi.

**Migliaia di voci tradotte**, che coprono la quasi totalità del testo
raggiungibile dalla localizzazione.

# Cosa resta in inglese, e perché

- I nomi delle mosse e le loro descrizioni
- I nomi delle specie mostrati in lotta e nel riepilogo
- I messaggi di lotta
- Il nome degli strumenti nella lista della Borsa (la loro descrizione è tradotta)

Non sono dimenticanze. Queste voci non passano da un file di localizzazione:
il gioco le costruisce mentre gira, come semplici proprietà testuali senza
etichetta di traduzione, e nessun `.locres` può raggiungerle. Lo ha confermato
lo sviluppatore stesso.

# Qualità della traduzione

I nomi seguono la traduzione ufficiale dei giochi Pokémon italiani, mai una
traduzione personale: Ferrugipoli e non Rustboro, Petra e non Roxanne,
Team Idro e non Team Aqua.

Le corrispondenze non sono state scritte a memoria. Specie, mosse, abilità,
strumenti, nature, tipi, categorie del Pokédex e località vengono da PokéAPI;
personaggi e classi di Allenatore dalle tabelle multilingua di Bulbapedia.

Dove esistono due nomi italiani ufficiali è stato scelto quello dei giochi di
terza generazione, perché Gamma Emerald è un remake di Pokémon Smeraldo:
Avventuriero (non Montanaro), Psiche (non Sensitivo), Bullo (non Marmocchio),
Pupa (non Teenager).

Del tu ovunque, anche Infermiera Joy, commessi e Pensione, come nei giochi
italiani ufficiali.

Un controllo automatico verifica su tutte le voci che segnaposto, tag di
colore, spazi ai bordi e a capo siano identici all'originale.

# Se il gioco resta in inglese

**Hai aggiornato il gioco?** La cartella cambia nome a ogni versione e la
traduzione non si sposta da sola: va reinstallata nella nuova cartella. È la
causa più frequente.

**Stai avviando dal collegamento?** Un doppio clic sull'eseguibile non basta:
il gioco cancella l'impostazione della lingua quando esce.

# Disinstallare

Cancella la cartella `PokemonEmerald/Content/Localization/Game/it`.
Il gioco torna esattamente com'era, byte per byte. I salvataggi non vengono
toccati.

---

Traduzione italiana: ivandemarco.
Pokémon Gamma Emerald è un gioco di **UndreamedPanic**.
