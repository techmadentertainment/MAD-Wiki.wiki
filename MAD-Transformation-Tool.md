<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Utilities"><img src="https://img.shields.io/badge/MAD Utilities-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD Transformation Tool</h1>

#### 🔹 Introduzione
MAD Transformation Tool è un addon sviluppato per ispezionare e azzerare rapidamente le **trasformazioni** (Location, Rotation, Scale) su oggetti nella scena. Supporta diversi tipi di dati (mesh, curve, grease pencil, armature, empty) e mostra in modo chiaro quali elementi hanno trasformazioni attive.

Pensato per pipeline dove è importante iniziare da uno stato neutro o verificare rapidamente errori di scala o rotazione.

---

### 🧩 Interfaccia Principale

---

#### 🔘 Toggle Filtri
In cima al pannello sono presenti tre toggle che controllano quali trasformazioni vuoi monitorare:

- **Location**
- **Rotation**
- **Scale**

Attivando/disattivando questi pulsanti, si filtrano le trasformazioni da correggere o applicare.

---

#### 🧱 Categorie Oggetti
Il tool è diviso per tipologia di oggetto:

- **Objects**: mesh, camera, light, ecc.
- **Armatures**
- **Empty**
- **Grease Pencil**
- **Curve**

Per ogni categoria:
- Il numero mostra quanti oggetti con trasformazioni attive esistono.
- Puoi espandere l'elenco per vedere i singoli oggetti coinvolti.
- Ogni oggetto mostra:
  - Icona delle trasformazioni attive
  - Pulsante **Apply** per azzerare o applicare le trasformazioni selezionate (in base ai toggle attivi).

---

### 🔧 Azione: Apply
Premendo il pulsante **Apply** su un oggetto:
- Se Location è attiva → viene azzerata o applicata
- Se Rotation è attiva → idem
- Se Scale è attiva → idem

🧠 *Può essere usato per “bakeare” l’aspetto attuale come stato di default dell’oggetto.*

---

#### 🛠️ Note Finali
- Compatibile con Blender 4.3+
- Nessuna modifica distruttiva viene fatta senza azione esplicita
- Si integra perfettamente nella scheda **MAD Utilities**
