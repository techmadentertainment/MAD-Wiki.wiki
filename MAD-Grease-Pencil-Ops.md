<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Utilities"><img src="https://img.shields.io/badge/MAD Utilities-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD Grease Pencil Ops</h1>

#### 🔹 Introduzione
MAD Grease Pencil Ops è un addon pensato per semplificare la conversione, gestione e riparazione dei materiali Grease Pencil. Consente di passare da GPencil a Mesh, applicare materiali corretti per stroke e fill, e risolvere problemi comuni con un solo clic.

---

#### 🧩 Moduli Principali

##### 1. 🔄 Conversion Ops
- **Path di libreria .blend:** permette di specificare un file `.blend` con nodi Geometry Nodes personalizzati (default da share di rete).
- **Object MAT:** assegna un materiale generico all’oggetto attivo.
- **Stroke MAT:** assegna un materiale per le linee.
- **Fill MAT:** assegna un materiale per le aree riempite.
- **Stroke & Fill MAT:** assegna entrambi i materiali (linea + riempimento) a un oggetto GP.

📌 *Nota:* I materiali vengono creati automaticamente se non esistono (`Stroke`, `Fill`).

---

##### 2. 🧠 GeoNodes Tools
- **Gp to Mesh:** converte l’oggetto GPencil selezionato in una mesh mantenendo i contorni, utilizzando un nodo GN.
- **GP Converter:** importazione e assegnazione automatica del modificatore GN preconfigurato (presente nel file `.blend` selezionato).

💡 *Suggerimento:* Ideale per effetti NPR dove si desidera simulare mesh con look 2D disegnato.

---

##### 3. 🧹 Fixes Ops
Strumenti rapidi per risolvere problemi con i materiali Grease Pencil.

- **Clean MAT:** rimuove materiali vuoti o slot inutilizzati.
- **Fix MAT:** assegna i materiali mancanti in modo coerente (`Stroke`, `Fill`).
- **Select Broken:** seleziona automaticamente tutti gli oggetti GP con problemi nei materiali (es. slot vuoti o materiali corrotti).

🔧 *Pro tip:* Usa `Fix MAT` dopo aver importato modelli o scene con GPencil da altre produzioni.

---

#### 🛠️ Note Finali
- Compatibile con Blender 4.3+
- Tutte le operazioni sono **non distruttive**
- Utilizza percorsi di rete (SMB) e locali per l’accesso a risorse condivise