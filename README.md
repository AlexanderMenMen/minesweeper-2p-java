\# Two-Player Minesweeper (Java)



A Java implementation of a \*\*two-player Minesweeper\*\* variant with a 16×16 board and 51 mines. Players take turns revealing cells and scoring points when they find mines. The first player to reach \*\*26 mines\*\* wins. The project includes user accounts (Players and an Administrator), ranking/stats, match export, and binary persistence.



---



\## Features ✨



\- \*\*Game Rules\*\*

&nbsp; - Board: \*\*16 × 16\*\* with \*\*51 mines\*\* per game.

&nbsp; - Three cell types: \*\*Mine\*\* (`\*`), \*\*Number\*\* (adjacent mine count), \*\*Blank\*\* (auto-expansion).

&nbsp; - Turn logic:

&nbsp;   - If a player hits a \*\*Mine\*\*, they score +1 and \*\*play again\*\*.

&nbsp;   - If a \*\*Number\*\* or \*\*Blank\*\* is revealed, the \*\*turn passes\*\*.

&nbsp; - \*\*Win condition\*\*: first to 26 mines (majority).

&nbsp; - \*\*Live scoreboard\*\* during the match.



\- \*\*Users \& Admin\*\*

&nbsp; - \*\*Players\*\*: login with username/password (no self-registration).

&nbsp; - \*\*Administrator\*\* (cannot play): create/remove players, \*\*bulk import\*\* from text file, inspect all matches, and export match logs (initial discovered board + full move list).



\- \*\*Ranking \& Stats\*\*

&nbsp; - Player statistics (played / won / lost, mines found, mines conceded).

&nbsp; - Sortable ranking (by wins or alphabetically).



\- \*\*Persistence\*\*

&nbsp; - \*\*Java serialization\*\* to save/load the entire application state (users, matches, ranking).



---



\## Tech Stack 🖥️



\- \*\*Java\*\* (NetBeans / Ant project; Swing UI)

\- Binary persistence via \*\*Java Serialization\*\*



---



\## Demo 🎞️



\*\*Login Screen\*\*  

!\[Login Screen](media/login.png)



\*\*Add Player (Admin)\*\*  

!\[Add Player](media/addUser.png)



\*\*Remove Player (Admin)\*\*  

!\[Remove Player](media/deleteUser.png)



\*\*View Last Game from TXT (Admin)\*\*  

!\[Last Game](media/LastGame.png)



\*\*Match in Progress / Finished Game\*\*  

!\[Finished Game](media/finishGame.png)



\*\*Player Statistics and Ranking\*\*  

!\[Player Stats](media/User.png)



---



\## How to Run 🚀



\### Option A — NetBeans/Ant

1\. Open the project in \*\*NetBeans\*\*.

2\. Run the `Main` class.



\### Option B — From terminal (Ant)

```bash

ant clean jar

java -jar dist/PracticaBuscaMinas.jar

````



> If your build creates data files (`\*.dat`, `infopartida.txt`), they are generated at runtime and not tracked in Git.



---



\## 🧪 Admin: Bulk User Import



Provide a text file with:



```

<number\_of\_users>

username#password

username#password

...

```



The admin view allows importing these users and managing the player base.



---



\## 📤 Match Export



You can export:



1\. The \*\*initial discovered board\*\* at match start.

2\. The \*\*full move sequence\*\*, e.g.:



```

J1 0 0

J1 0 1

J2 0 4

...

```



---



\## 🗂 Project Structure



```

PracticaBuscaMinas/

├─ README.md

├─ src/practicabuscaminas/

│  ├─ Main.java

│  ├─ (model) Usuario.java, Jugador.java, Administrador.java, Estadisticas.java, Marcador.java

│  ├─ (ranking) CompararPorNombre.java, CompararPorVictoria.java

│  ├─ (game) Casilla.java, Tablero.java, Movimiento.java, Partida.java, Cara\_a\_cara.java

│  ├─ (persistence) Almacen\_Usuario.java, Almacen\_partidas.java

│  └─ (ui Swing) VentanaLogin.\*, VentanaUser.\*, VentanaAdmin.\*, VentanaJugar.\*

├─ build.xml

├─ nbproject/

└─ docs/

&nbsp;  └─ README.TXT



```



---



\## License 📜

Distributed under the MIT License. See \[`LICENSE`](LICENSE) for details.



---



\## Contact 🧑🏽‍💻



\* \*\*GitHub:\*\* \[AlexanderMenMen](https://github.com/AlexanderMenMen)

\* \*\*LinkedIn:\*\* \[Alexander Mendoza Mendoza](https://www.linkedin.com/in/alexander-mendoza-mendoza-876255214/)

