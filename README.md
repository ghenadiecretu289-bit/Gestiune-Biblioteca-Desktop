# Gestiune-Biblioteca-Desktop

## 1. Descrierea proiectului

**Gestiune-Biblioteca-Desktop** este o aplicație desktop destinată gestionării fondului de carte și a împrumuturilor dintr-o bibliotecă.

Aplicația permite bibliotecarului să gestioneze catalogul de cărți, să caute și să filtreze cărți, să adauge sau să modifice informații despre cărți și să înregistreze operațiunile de împrumut și retur.

Proiectul include prototipul interfeței grafice realizat în Figma, diagrama UML de cazuri de utilizare și schema arhitecturii modulare a aplicației.

---

## 2. Funcționalități principale

- Vizualizarea catalogului de cărți
- Căutarea unei cărți
- Filtrarea cărților
- Adăugarea unei cărți noi
- Modificarea informațiilor despre o carte
- Ștergerea unei cărți
- Înregistrarea unui împrumut
- Înregistrarea unui retur
- Vizualizarea împrumuturilor

---

## 3. Structura proiectului

```text
Gestiune-Biblioteca-Desktop/
│
├── docs/
│   └── .gitkeep
│
├── diagrams/
│   ├── use-case.png
│   └── arhitectura.png
│
├── prototype/
│   └── prototip.png
│
└── README.md
```

### Descrierea directoarelor

- **docs/** – documentația tehnică a proiectului.
- **diagrams/** – diagramele UML și schema arhitecturii aplicației.
- **prototype/** – prototipul interfeței grafice realizat în Figma.
- **README.md** – documentația principală și prezentarea proiectului.

---

## 4. Arhitectura modulară

Aplicația este organizată pe trei straturi principale:

```text
┌────────────────────────────────────────────┐
│       INTERFAȚA GRAFICĂ (GUI)              │
│  Catalog | Adăugare/Editare | Împrumut/Retur│
└──────────────────────┬─────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────┐
│          LOGICA APLICAȚIEI                 │
│ Gestionare cărți | Împrumuturi | Utilizatori│
└──────────────────────┬─────────────────────┘
                       │
                       ▼
┌────────────────────────────────────────────┐
│             STRATUL DE DATE                │
│      Bază de date | Configurări | Rapoarte │
└────────────────────────────────────────────┘
```

### Stratul de prezentare

Conține interfața grafică a aplicației și permite utilizatorului să interacționeze cu sistemul prin intermediul ferestrelor și controalelor grafice.

### Stratul de logică

Gestionează operațiile aplicației, inclusiv administrarea cărților, împrumuturilor și utilizatorilor.

### Stratul de date

Asigură stocarea și accesarea datelor aplicației, inclusiv informațiile despre cărți și împrumuturi.

---

## 5. Diagrama UML – Use Case

Diagrama de cazuri de utilizare prezintă interacțiunea bibliotecarului cu principalele funcționalități ale aplicației.

![Diagrama UML Use Case](diagrams/use-case.png)

Actorul principal este **Bibliotecarul**, care poate gestiona catalogul de cărți și operațiunile de împrumut și retur.

---

## 6. Schema arhitecturii modulare

![Arhitectura modulară](diagrams/arhitectura.png)

Arhitectura separă interfața grafică de logica aplicației și de stratul de date, facilitând organizarea și dezvoltarea independentă a componentelor.

---

## 7. Prototipul interfeței grafice

Prototipul interactiv al aplicației a fost realizat în **Figma**.

Prototipul conține principalele ecrane ale aplicației:

- Catalogul principal al cărților, cu funcții de căutare și filtrare;
- Fereastra pentru înregistrarea unei cărți noi;
- Fereastra pentru înregistrarea unui împrumut sau retur.

**Acces prototip Figma:** LINK_FIGMA

### Exportul prototipului

Versiunea exportată a prototipului este disponibilă în:

`prototype/prototip.png`

---

## 8. Controlul versiunilor

Proiectul utilizează **Git** pentru controlul versiunilor și **GitHub** pentru găzduirea repository-ului.

Structura de lucru include:

- `main` – ramura principală a proiectului;
- `prototype-uml` – ramură utilizată pentru adăugarea prototipului și a diagramelor UML.

Modificările realizate pe ramura `prototype-uml` sunt integrate în `main` prin intermediul unui **Pull Request**.

---

## 9. Repository GitHub

Proiectul este găzduit pe GitHub în repository-ul:

**Gestiune-Biblioteca-Desktop**

---

## 10. Autor

Proiect realizat pentru activitatea practică privind proiectarea interfeței grafice, documentarea tehnică și utilizarea sistemului de control al versiunilor Git/GitHub.