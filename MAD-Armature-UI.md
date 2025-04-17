<a href="https://github.com/techmadentertainment/MAD-Wiki/wiki/MAD-Rigging"><img src="https://img.shields.io/badge/MAD Rigging-darkgreen?style=for-the-badge"></a>

<h1 align="center">📘 MAD Armature UI</h1>

#### 🔹 Introduzione
MAD Armature UI è un pannello interattivo per Blender progettato per offrire una gestione avanzata e visiva delle **bone collections** all'interno di un rig. Consente di accendere/spegnere rapidamente le collezioni, rinominarle al volo, e attivare la modalità *Solo* per isolare sezioni specifiche del rig.

Ideale per rigger, animator e TD che vogliono avere il massimo controllo visivo e ordinato sul proprio armature layout.

---

#### 🧩 Pannello Principale: Bone Collections

Ogni riga rappresenta una bone collection, e mostra 3 elementi principali:

- 🔵 **Nome della Collezione:** con toggle per attivare/disattivare la visibilità (`is_visible`).
- ✏️ **Rename (icona TT):** apre un popup per rinominare rapidamente la collezione.
- ⭐ **Solo:** abilita la visualizzazione esclusiva di quella collezione (`is_solo`), utile per lavorare in dettaglio.

---

#### 🔁 Gerarchia
- Le collezioni **nidificate** vengono mostrate con indentazione e supporto per espansione automatica (se contengono figli).
- Le collezioni **attive** sono evidenziate con l’icona `DOT`.

---

#### ⚙️ Comportamento Dinamico
- Il pannello mostra solo le collezioni relative all'armatura attiva.
- Se non è selezionato un oggetto `Armature`, il pannello rimane nascosto.
- È possibile aprire/chiudere la lista delle collezioni tramite il toggle a triangolo (`Bone Collections ▾`).

---

#### 🛠️ Note Finali
- Tutto è non distruttivo: il sistema agisce solo sulla visibilità e i nomi, non modifica strutture o pose.
- Compatibile con Blender 4.3+.
- Utilizzabile in combinazione con gli altri addon della suite MAD per rigging avanzato.

🌐 *Documentazione ufficiale:* [MAD Wiki – Armature UI](https://github.com/techmadentertainment/MAD-Wiki/wiki/Rigging#mad-armature-ui)