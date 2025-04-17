<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Rigging"><img src="https://img.shields.io/badge/MAD Rigging-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD Armature Collection</h1>

#### 🔹 Introduzione
MAD Armature Collection è un addon pensato per aiutare i rigger a organizzare in modo efficiente le collezioni di ossa in un'armatura. Offre strumenti per selezionare gruppi di ossa, creare collezioni divise per lato, strutturare in modo nidificato, e rinominare gruppi tramite una funzione di ricerca e sostituzione.

---

#### 🧩 Moduli Principali

##### 1. 🦴 Collection Bones
Modulo per gestire le ossa già presenti in una collezione dell’armatura attiva.

- **Dropdown Collezione:** consente di scegliere la bone collection da esplorare (es. `Face (primary)`).
- **Select Children Bones:** seleziona tutte le ossa figlie appartenenti alla collezione scelta.
- **Delete Col:** rimuove la collezione selezionata.
- **Keep Bones (checkbox):** se attivo, le ossa contenute nella collezione non verranno eliminate, solo dissociate.

🔧 *Suggerimento:* Utilissimo per fare pulizia rapida su rig complessi mantenendo le ossa integre.

---

##### 2. 📦 Armature Collections
Modulo per creare nuove collezioni strutturate per il rigging.

- **Collection Name:** campo di testo per definire il nome base della nuova collezione.
- **SIDED:** crea due collezioni separate per sinistra e destra (es. `Arms L`, `Arms R`).
- **COMPLEX:** crea collezioni con suffisso, utile per collezioni di controllo o helper.
- **NESTED:** genera collezioni come sottogruppi all’interno di una collezione principale.
- **Create Collection:** esegue la creazione in base alle opzioni selezionate.

📌 *Nota:* Il sistema verifica la presenza di collezioni già esistenti per evitare duplicati.

---

##### 3. 🔍 Search & Replace
Modulo per rinominare rapidamente collezioni o nomi di ossa.

- **Search / Replace:** inserisci la stringa da cercare e quella da sostituire.
- **Replace (pulsante):** esegue la sostituzione su tutti i nomi che contengono la stringa.

💡 *Pro tip:* Ottimo per correggere velocemente convenzioni errate o aggiornare naming vecchi.

---

#### 🛠️ Note Finali
- Compatibile con Blender 4.3+
- Lavora esclusivamente su oggetti `Armature` attivi
- Tutte le operazioni sono **non distruttive** per le ossa

🌐 *Documentazione ufficiale:* [MAD Wiki – Armature Collection](https://github.com/techmadentertainment/MAD-Wiki/wiki/Rigging#mad-armature-collection)