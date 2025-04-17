<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Utilities"><img src="https://img.shields.io/badge/MAD Utilities-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD GeoNodes</h1>

#### 🔹 Introduzione
MAD GeoNodes è un addon sviluppato per semplificare l’importazione e l’assegnazione di nodi Geometry Nodes (GN) preconfigurati, sia da librerie di progetto centralizzate (SAV, FW, CTM) che da percorsi personalizzati.

Offre un’interfaccia visiva con preview e pulsanti rapidi per importare o assegnare i nodi selezionati.

---

#### 🧩 Moduli Principali

##### 1. 🧠 GN-GPtoMesh
- Mostra una preview (immagine `GPtoMesh.png`) per identificare il nodo disponibile.
- **Import:** importa il modificatore Geometry Nodes direttamente sull’oggetto attivo.
- **Assign:** assegna il nodo come modificatore all’oggetto selezionato (senza duplicarlo).

📌 *Nota:* il nodo "GP to Mesh" è progettato per convertire curve o Grease Pencil in mesh tramite un setup GN.

---

##### 2. 🗂️ Custom GeoNodes
Permette la navigazione e l’importazione da librerie GN esterne o personalizzate.

- **SAV / FW / CTM:** tre bottoni per selezionare il file `.blend` corrispondente alla libreria di progetto:
  - `SAV`: per SonoAncoraVivo
  - `FW`: per Food Wizards
  - `CTM`: per Custom team/material
- **File browser:** seleziona manualmente un file `.blend` contenente nodi GN salvati come group.
- **Import:** importa il nodo selezionato dalla lista presente nel file.
- **Assign:** assegna il nodo importato come modificatore all’oggetto attivo.

🔍 *Tip:* la lista dei nodi viene generata dinamicamente leggendo i gruppi GN disponibili nel file `.blend` selezionato.

---

#### 🖼️ Anteprime Visive
Le immagini dei nodi GN sono caricate dalla cartella `MAD_imgnodes` e utilizzate per generare preview con icone personalizzate. Questo aiuta a riconoscere visivamente le configurazioni prima dell’uso.

---

#### 🛠️ Note Finali
- L’addon supporta percorsi SMB per share di rete (sia Linux che macOS).
- Le preview sono aggiornabili semplicemente aggiungendo nuove immagini `.png` alla cartella designata.
- Compatibile con Blender 4.3+.