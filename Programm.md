## **Session 1**
**GitHub:**

All unser Code befindet sich unter ```https://github.com/6417```

<br/>

**Processing:**

[Processing](https://processing.org/) ist eine Programmierumgebung und eine Programmiersprache. Die Sprache basiert auf Java und eignet durch seine simplifizierung sich gut um Java er- und kennenzulernen.
Ein Vorteil von Processing ist, dass es eine Vielzahl von Libraries im Hintergrund mitinstalliert hat und so man sich weniger gedanken machen muss wärend dem Programmieren.
Processing ist ebenfalls super nützlich wenn man was zeichnen möchte, denn es ist primär dafür aufgebaut.
Es ist jedoch nicht exakt wie Java. Man muss zum bespiel eine Datei nicht gleich aufbauen.

<br/>

**Java:**

<br/>

**Projektarbeit Processing: TicTacToe**

Schauen wir uns zuerst das TicTacToe.pde an. 

```processing
int sizeField = 600;
GameHandler Game;

void settings() {
    size(sizeField, sizeField);
}

void setup() {
    Game = new GameHandler(sizeField);
}
```

Diese Zeilen werden nur einmal ausgeführt. Denn sie setzten unsere Variabeln und erstellen das Spielfeldfenster.

```processing
void draw() {
    Game.update();
}
```

Hingegen diese Funktion ist eine Dauerschlaufe. Alles was in dieser Funktion steht wird immer wieder aufgerufen, bis das Programm geschlossen wird.

Als nächstes schauen wir uns die GameHandler.pde Datei an.

```processing
public class GameHandler {
  //Spiel-Variabeln
  private int sizeField;
  private int counter = 0;
  private int[][] field;
  private EventHandler event;
  private boolean gameOver = false;

  //Weiterspielen Variabeln
  private float[] sizesOfReplay; //Standort und Dimensionen des Knopfes "Replay"
  private float replaySize; //Grösse der Schrift "Replay"
  
  //Spielerlebniss verbesserer Variabeln
  private boolean waitForPlay = false;
  private int waitCounter = 0;

  ...
}
```

Zum Anfang erkennt man das die hier ersstellte Klasse gleich heisst wie die Datei. Das ist in Processing kein Zwang, aber in Java schon. Am Anfang werden Variabeln deklariert die direkt etwas mit dem Spiel zu tun haben. Als nächstes Variabeln die dafür sorgen, dass man weitere Runden spielen kann. Zum Schluss kommen Variabeln die das Spielerlebniss verbessern. 
Man sieht, ein sogenanter Schönheitsabstand hilft sehr beim Lesen vom Code.

```processing
public class GameHandler {
  ...

  public GameHandler(int sizeField) {
    this.sizeField = sizeField;
    this.initialField();
    this.replaySize = 11*this.sizeField/120;
    this.sizesOfReplay = new float[] {...};
    this.event = new EventHandler(this.sizeField, this.sizesOfReplay);
  }

  ...
}
```
Hier findet man die einzige Funktion in der Klasse die Gross geschrieben wird. Es ist der Konstruktor, deshalb heisst dieser genau gleich wie die Klasse. Mit diesem wird der Spielhandhaber erstellt und initiallisiert alles was er für seine Funktion braucht.

```processing
public class GameHandler {
  ...

  private void drawCircle(int[] pos) {
    fill(255);
    circle(...);
  }
  
  private void drawCross(int[] pos) {
    strokeWeight(sqrt(2) * this.sizeField/24);
    strokeCap(ROUND);
    line(...);
    line(...);
    strokeWeight(1);
    strokeCap(SQUARE);
  }

  ...
}
```

<br/>

<!-- ## **Session 2**

**WPILib:**

**API:**

**Command-Based Robot:**

**Projektarbeit WPILib: Motoren ansteuern**

<br/>

## **Session 3**

**Git:**

**Projektarbeit WPILib: Ideen**

- Encoder
- Follow
- ... -->