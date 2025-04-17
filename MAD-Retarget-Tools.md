<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Mocap"><img src="https://img.shields.io/badge/MAD Mocap-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD Retarget Tools</h1>

#### 🔹 Introduzione
MAD Retarget Tools è un addon specializzato per il **retargeting automatico** da rig mocap (Mixamo, Rokoko) a rig personalizzati o Rigify. Fornisce strumenti modulari per retargetare **spalle**, **dita**, e in futuro il **corpo completo**, oltre a importare e pulire FBX con azioni di motion capture.

---

### 🧩 Pannelli Principali

---

#### 🔗 Rig Setup
Seleziona i tre rig coinvolti nel processo di retargeting:

- **Mixamo Rig:** rig di partenza per shoulder retarget.
- **Rokoko Rig:** rig di partenza per il retarget delle dita.
- **Rigify Rig:** rig di destinazione.

💡 *Tutti i campi supportano drag & drop direttamente dall’Outliner.*

---

#### 💀 Body Retarget
🚧 **In fase di sviluppo** — sarà dedicato al retarget del corpo intero tra rig completi.

- **Clear Retarget Constraints:** rimuove tutti i constraint generati dal retarget (utile per ripartire da zero).

---

#### 🤸 Shoulder Retarget
⚙️ Funziona solo con **Mixamo Rig**.

- **Shoulder Side:** seleziona `LEFT` e/o `RIGHT` per determinare le spalle da retargetare.
- **Shoulder Retarget:** applica i constraint necessari per copiare il movimento delle spalle da Mixamo a Rigify.

📌 *Esegui prima del retarget delle dita se il file parte da un Mixamo FBX.*

---

#### ✋ Finger Retarget
⚙️ Compatibile con **Rokoko Rig**.

- **Fingers Side:** seleziona `LEFT` e/o `RIGHT` per indicare le mani da riggare.
- **Fingers Retarget:** applica i constraint per le dita, mappando il movimento sulle ossa del rig di destinazione.

💡 *Supporta la ricostruzione precisa di mani Rokoko con struttura finger standard.*

---

#### 🎬 Mocap Action – FBX Importer

Importazione rapida di file `.fbx` per animazioni mocap:

- **Fbx Path:** campo di selezione file (usa l’icona cartella).
- **Clean on Import:** se attivo, rimuove curve vuote e dati superflui all’importazione.
- **Import FBX:** carica il file e assegna automaticamente l’azione.
- **Clean FBX:** utility per rimuovere oggetti helper, nulls, curve inutili e ottimizzare il file importato.

---

#### 🛠️ Note Finali
- Compatibile con Blender 4.3+
- Operazioni non distruttive: tutti i constraint sono rimovibili
- Prefissi e nomi ossei standardizzati sono consigliati per massimo supporto