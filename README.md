# Two-Player Minesweeper (Java)

A Java implementation of a **two-player Minesweeper** variant with a 16×16 board and 51 mines. Players take turns revealing cells and scoring points when they find mines. The first player to reach **26 mines** wins. The project includes user accounts (Players and an Administrator), ranking/stats, match export, and binary persistence.

---

## Features ✨

- **Game Rules**
  - Board: **16 × 16** with **51 mines** per game.
  - Three cell types: **Mine** (`*`), **Number** (adjacent mine count), **Blank** (auto-expansion).
  - Turn logic:
    - If a player hits a **Mine**, they score +1 and **play again**.
    - If a **Number** or **Blank** is revealed, the **turn passes**.
  - **Win condition**: first to 26 mines (majority).
  - **Live scoreboard** during the match.

- **Users & Admin**
  - **Players**: login with username/password (no self-registration).
  - **Administrator** (cannot play): create/remove players, **bulk import** from text file, inspect all matches, and export match logs (initial discovered board + full move list).

- **Ranking & Stats**
  - Player statistics (played / won / lost, mines found, mines conceded).
  - Sortable ranking (by wins or alphabetically).

- **Persistence**
  - **Java serialization** to save/load the entire application state (users, matches, ranking).

---

## Tech Stack 🖥️

- **Java** (NetBeans / Ant project; Swing UI)
- Binary persistence via **Java Serialization**

---

## Demo 🎞️

<p align="center">
  <b>Login Screen</b><br>
  <img src="media/login.png" alt="Login Screen">
</p>

<p align="center">
  <b>Add Player (Admin)</b><br>
  <img src="media/addUser.png" alt="Add Player">
</p>

<p align="center">
  <b>Remove Player (Admin)</b><br>
  <img src="media/deleteUser.png" alt="Remove Player">
</p>

<p align="center">
  <b>View Last Game from TXT (Admin)</b><br>
  <img src="media/LastGame.png" alt="Last Game">
</p>

<p align="center">
  <b>Match in Progress / Finished Game</b><br>
  <img src="media/finishGame.png" alt="Finished Game">
</p>

<p align="center">
  <b>Player Statistics and Ranking</b><br>
  <img src="media/User.png" alt="Player Stats">
</p>

---

## How to Run 🚀

### Option A — NetBeans/Ant
1. Open the project in **NetBeans**.
2. Run the `Main` class.

### Option B — From terminal (Ant)
```bash
ant clean jar
java -jar dist/PracticaBuscaMinas.jar
````

> If your build creates data files (`*.dat`, `infopartida.txt`), they are generated at runtime and not tracked in Git.

---

## Admin: Bulk User Import 🧪

Provide a text file with:

```
<number_of_users>
username#password
username#password
...
```

The admin view allows importing these users and managing the player base.

---

## Match Export 📤

You can export:

1. The **initial discovered board** at match start.
2. The **full move sequence**, e.g.:

```
J1 0 0
J1 0 1
J2 0 4
...
```

---

## Project Structure 🗂

```
PracticaBuscaMinas/
├─ README.md
├─ src/practicabuscaminas/
│  ├─ Main.java
│  ├─ (model) Usuario.java, Jugador.java, Administrador.java, Estadisticas.java, Marcador.java
│  ├─ (ranking) CompararPorNombre.java, CompararPorVictoria.java
│  ├─ (game) Casilla.java, Tablero.java, Movimiento.java, Partida.java, Cara_a_cara.java
│  ├─ (persistence) Almacen_Usuario.java, Almacen_partidas.java
│  └─ (ui Swing) VentanaLogin.*, VentanaUser.*, VentanaAdmin.*, VentanaJugar.*
├─ build.xml
├─ nbproject/
└─ docs/
   └─ README.TXT

```

---

## License 📜
Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

---

## Contact 🧑🏽‍💻

* **GitHub:** [AlexanderMenMen](https://github.com/AlexanderMenMen)
* **LinkedIn:** [Alexander Mendoza Mendoza](https://www.linkedin.com/in/alexander-mendoza-mendoza-876255214/)
