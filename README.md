<div align="center">

# Recens

**Tutte le app del Mac aggiornate da un posto solo**<br>
**Every app on your Mac, updated from one place**

[![Scarica / Download](https://img.shields.io/github/v/release/dimpemekug/Recens-releases?label=Scarica%20%C2%B7%20Download&logo=apple&color=ff5a50)](https://github.com/dimpemekug/Recens-releases/releases/latest)
![macOS 15+](https://img.shields.io/badge/macOS-15%20Sequoia%2B-555)
![Apple silicon](https://img.shields.io/badge/Apple%20silicon-arm64-555)

[Pagina del progetto](https://dimpemekug.com/progetti/recens/) ·
[Guida](https://dimpemekug.com/progetti/recens/docs/) ·
[Privacy](https://dimpemekug.com/progetti/recens/privacy/)

[🇮🇹 Italiano](#-italiano) · [🇬🇧 English](#-english)

<img src="images/01-updates.jpg" alt="Recens: gli aggiornamenti di tutte le app / updates for every app" width="820">

</div>

---

## 🇮🇹 Italiano

Recens tiene aggiornate le app del Mac. Le riconosce da sola, capisce da dove arrivano gli
aggiornamenti di ognuna (Mac App Store, Homebrew o Sparkle) e li mostra in un'unica lista. Nella
stessa finestra ci sono il catalogo di Homebrew, la disinstallazione e la pulizia del disco.

Gratuita, senza pubblicità, senza account e senza acquisti in-app.

### Funzioni

- **Un'unica lista**: gli aggiornamenti di tutte le fonti insieme, con **Aggiorna tutto** e la
  cronologia. Quelli del Mac App Store si aprono nello store, o si installano con `mas` se lo usi.
- **Firma controllata**: un aggiornamento Sparkle si installa solo se la firma corrisponde allo
  sviluppatore dell'app che hai già.
- **Versioni precedenti**: prima di aggiornare con Homebrew o Sparkle, Recens conserva una copia
  dell'app per i giorni che scegli, così puoi tornare indietro.
- **Catalogo di Homebrew**: migliaia di app per categoria, sviluppatore, raccolta e classifica, da
  installare con un clic.
- **App installate**: spazio, ultimo uso e provenienza, in elenco o a schede; si disinstallano,
  anche più di una alla volta, insieme ai file collegati.
- **Pulizia del Mac**: cache, registri e installer divisi per rischio, e i **file residui** delle
  app già tolte, con il motivo per cui sono in elenco.
- **Strumenti**: monitor del Mac, elementi di avvio, manutenzione e pacchetti Homebrew.
- **Aggiornamenti automatici**: Recens cerca da sola le proprie versioni nuove
  (**Recens → Controlla aggiornamenti di Recens…**).

<p align="center">
  <img src="images/04-discover.jpg" alt="Scopri: il catalogo di Homebrew" width="49%">
  <img src="images/06-cleanup.jpg" alt="Pulizia del Mac" width="49%">
  <img src="images/11-uninstall.jpg" alt="Disinstallare più app insieme" width="49%">
</p>

### Installazione

1. Scarica `Recens-<versione>.dmg` dall'[ultima release](https://github.com/dimpemekug/Recens-releases/releases/latest).
2. Apri il DMG e trascina **Recens** in **Applicazioni**.
3. Avvia l'app. Gli aggiornamenti successivi arrivano dall'app stessa.

Requisiti: Mac con chip Apple (Apple silicon) e macOS 15 Sequoia o successivo. Non funziona sui Mac
con processore Intel. [Homebrew](https://brew.sh) è facoltativo: serve per installare dal catalogo e
per aggiornare le app che arrivano da lì. Se manca, una guida nell'app aiuta a installarlo.

L'app è firmata con Developer ID e notarizzata da Apple. Nelle note di ogni release c'è lo SHA-256
del DMG, per controllarlo con `shasum -a 256 Recens-<versione>.dmg`.

### Privacy

Nessun account, nessuna statistica d'uso e nessun dato inviato allo sviluppatore. Per cercare gli
aggiornamenti Recens contatta Apple, Homebrew, GitHub e i siti degli sviluppatori: i dettagli sono
nell'[informativa](https://dimpemekug.com/progetti/recens/privacy/).

Guida e supporto sono sulla [pagina del progetto](https://dimpemekug.com/progetti/recens/).

---

## 🇬🇧 English

Recens keeps the apps on your Mac up to date. It finds them on its own, works out where each one
gets its updates (the Mac App Store, Homebrew, or Sparkle), and shows them in one list. The same
window has the Homebrew catalog, uninstalling, and disk cleanup.

Free, with no ads, no account, and no in-app purchases.

### Features

- **One list**: updates from every source together, with **Update All** and a history. Mac App Store
  updates open in the store, or install with `mas` if you use it.
- **Checked signatures**: a Sparkle update is installed only if its signature matches the developer
  of the app you already have.
- **Previous versions**: before updating with Homebrew or Sparkle, Recens keeps a copy of the app for
  the number of days you choose, so you can go back.
- **Homebrew catalog**: thousands of apps by category, developer, collection, and ranking, installed
  with one click.
- **Installed apps**: size, last use, and source, as a list or as cards; uninstall one or several
  at once, along with their related files.
- **Mac cleanup**: caches, logs, and installers sorted by risk, plus the **leftover files** of apps
  you already removed, with the reason each one is listed.
- **Tools**: Mac monitor, startup items, maintenance, and Homebrew packages.
- **Automatic updates**: Recens checks for its own new versions
  (**Recens → Check for Recens Updates…**).

<p align="center">
  <img src="images/07-leftovers.jpg" alt="Leftover files" width="49%">
  <img src="images/13-dark.jpg" alt="Installed apps, dark theme" width="49%">
</p>

### Installation

1. Download `Recens-<version>.dmg` from the [latest release](https://github.com/dimpemekug/Recens-releases/releases/latest).
2. Open the DMG and drag **Recens** to **Applications**.
3. Launch the app. Later updates arrive from within the app.

Requirements: a Mac with Apple silicon and macOS 15 Sequoia or later. It doesn't run on Intel Macs.
[Homebrew](https://brew.sh) is optional: you need it to install from the catalog and to update the
apps that come from it. If it's missing, a guide in the app helps you install it.

The app is signed with Developer ID and notarized by Apple. Each release's notes include the DMG's
SHA-256, so you can check it with `shasum -a 256 Recens-<version>.dmg`.

### Privacy

No account, no analytics, and no data sent to the developer. To look for updates, Recens contacts
Apple, Homebrew, GitHub, and developers' sites: see the
[privacy policy](https://dimpemekug.com/en/projects/recens/privacy/).

The guide and support are on the [project page](https://dimpemekug.com/en/projects/recens/).

---

<div align="center">

© 2026 dimpemekug · [dimpemekug.com](https://dimpemekug.com/progetti/)

<sub>Questo repository contiene solo i DMG delle release e il feed degli aggiornamenti
(<code>appcast.xml</code>). · This repository only holds the release DMGs and the update feed
(<code>appcast.xml</code>).</sub>

</div>
