<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/Food-Wizards"><img src="https://img.shields.io/badge/Food Wizards-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 FW VFX Ops</h1>

#### 🔹 Introduzione
FW VFX Ops è un addon sviluppato per facilitare il lavoro dei reparti *8bit* e *VFX* nella pipeline di Food Wizards. Permette di importare rapidamente asset preconfigurati (come teste 8bit in stile pixel art) e setup FX 2D con un solo click.

L'interfaccia è composta da due pannelli distinti, ciascuno con preview visive per una selezione più rapida degli asset.

---

#### 🧩 Moduli Principali

##### 1. 🕹️ FW 8Bit v. 2.1.1

Modulo pensato per gestire l’importazione di oggetti 8bit (teste, UI console, TV, ecc.).

- **File Selection:** campo in cui selezionare un file `.blend` con informazioni sulla durata o sul tipo di asset da importare.
- **Set up Timeline:** analizza il file selezionato e imposta automaticamente il numero di frame nella timeline attuale.
- **8Bit File Importer:** visualizza un’anteprima con immagini rappresentative.
  - Le immagini vengono caricate dalla cartella `8bit_type_images`.
  - La selezione permette di scegliere il tipo di asset da importare (testa fullscreen, console, TV, ecc.).
- **Import 8bit File:** importa in scena il file `.blend` corrispondente alla selezione.

🔧 *Suggerimento:* utile per impostare la grafica 8bit in fase di previsualizzazione o montaggio.

---

##### 2. ✨ FW VFX v. 2.1.1

Modulo dedicato al setup FX 2D (motion graphics, overlay, effetti particellari stilizzati, ecc.).

- **Set Up VFX Scene:** crea una scena preconfigurata per gli effetti visivi, completa di view layer e impostazioni standard.
- **VFX Importer:** consente di selezionare visivamente un effetto 2D tramite immagine.
  - Le anteprime provengono dalla cartella `FX_images`.
  - Include effetti come: smoke, sparks, aura, explosion, blur, slashes, interface FX.
- **Import FX:** importa in scena il file VFX corrispondente all’immagine selezionata.

📌 *Nota:* gli effetti sono ottimizzati per integrarsi con setup NPR e render FX flat 2D.

---

#### 🛠️ Note Finali
- Le immagini di anteprima sono caricate dinamicamente e rendono la selezione più rapida.
- I file `.blend` associati sono già configurati con nodi, oggetti e animazioni FX.
- Il tool è ideale per lavori rapidi in storyboard animati, animatic o animazioni in stile *pixel art*.