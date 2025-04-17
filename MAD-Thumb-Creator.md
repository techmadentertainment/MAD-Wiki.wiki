<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Render"><img src="https://img.shields.io/badge/MAD Render-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD Thumb Creator</h1>

#### 🔹 Introduzione
MAD Thumbnail Tools è un addon composto da due pannelli principali pensati per la generazione automatica di **thumbnail** e **schede visive** dei personaggi o asset nella pipeline. Include un sistema completo per il rendering in batch da più camere e pose, e una struttura di compositing flessibile.

---

## 🖼️ MAD Thumb Creator

### 1. Select Render Cameras
Seleziona una o più camere della scena da usare per il rendering dei thumbnail.

- Almeno una camera è obbligatoria.
- Le camere devono contenere `_FRONT` o `_SIDE` nel nome per una corretta associazione con le pose.

---

### 2. Select Armature
Seleziona l'armatura da cui prelevare le pose.

- Le pose possono essere standard (`NEUTRAL`, `JOY_OPEN`, ecc.) o custom (azioni contenenti `_SIDE`).
- Le azioni vengono associate dinamicamente alle camere con corrispondente suffisso.

---

### 3. Choose Folder Path
Specifica la cartella di output dei render:

- Può essere definita manualmente o tramite il browser.
- Pulsanti rapidi per setting predefiniti:
  - `Studio`, `MatCap`, `Flat` (influenza gli shader/materiali della scena).

---

### 4. Choose Render Settings
Configura tutti i parametri del rendering:

- **Render Engine:** EEVEE o altri disponibili.
- **Device:** CPU o GPU.
- **Sampling:** min/max per viewport e render finale.
- **Resolution:** risoluzione fissa (es. 1920x1080).
- **Format:** PNG con RGBA, bit-depth 8.
- **Compression:** livello di compressione in percentuale.

🧠 *Nota:* i render vengono eseguiti in modalità OpenGL per massima velocità.

---

## 🧩 MAD Thumb Compositor

### 🔄 Reload Thumbnails
Sistema di aggiornamento delle preview da disco.

- **Auto:** aggiornamento automatico se le immagini cambiano.
- **Chr Prefix:** imposta un prefisso per filtrare i file da ricaricare.

---

### 🎛️ Compositor Setup
Sistema di layout per gestire schede personaggio composte.

- **Create Compositor:** crea automaticamente un node tree con layout predefinito per la composizione.
- **Load Layout 1/2:** carica diversi setup nodali già pronti.

---

### 📊 Render Charts
Sistema per esportare schede complete:

- Seleziona se vuoi renderizzare `Layout 1`, `Layout 2` o **Both**.
- **Export Charts:** genera le schede composte pronte per stampa o archiviazione.

---

#### 🛠️ Note Finali
- Compatibile con Blender 4.3+
- Richiede che le azioni siano già presenti nel file
- Supporta naming convention `POSE`, `POSE_SIDE`, `NEUTRAL`, ecc.