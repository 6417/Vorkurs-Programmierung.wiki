## **Session 1**
### **GitHub:**

Auf Github können wir unser Code speichern und verwalten. All unser Code befindet sich unter https://github.com/6417. Einzelne Projekte, wie z.B. dieser Vorkurs werden in einzelne Repositories unterteilt. Jedes dieser Repositories wird mit Git verwaltet. Dazu aber am 3ten Tag noch mehr dazu. Wichitg ist: ihr könnt den Code als .zip auf dieser Homepage herunterladen um damit zu arbeiten.

<br/>

### **Processing:**

[Processing](https://processing.org/) ist eine Programmierumgebung und eine Programmiersprache. Die Sprache basiert auf Java und eignet durch seine Simplifizierung sich gut, um Java er- und kennenzulernen.
Ein Vorteil von Processing ist, dass es eine Vielzahl von Libraries im Hintergrund mitinstalliert hat und so man sich weniger Gedanken machen muss beim Programmieren.
Processing ist ebenfalls supernützlich, wenn man was zeichnen möchte, denn es ist primär dafür aufgebaut.
Es ist jedoch nicht exakt wie Java. Man muss zum bespiel eine Datei nicht gleich aufbauen.

<br/>

### **Java:**

Um ein Programm zu schreiben wird eine Sprache benötigt, welcher der Computer verstehen kann. Einige haben möglicherweise in der Schule bereits ymit Python gearbeitet oder im Arduino Vorkurs C++ kennengelernt. Um die Fridolins Robotik Robter zu Programmieren verwenden wir Java. Dies ist eine Objektorientierte Sprache welche sehr gut geeignet ist um für externe Systeme zu programmieren. Doch was bedeutet Objektorientiert? Wir machen am 2ten Tag eine kurze Einführung.

Verschiedene Sprachen verwenden unterschiedlichen Syntax. Um den Java Syntax zu lernen gibt es gute Ressourcen im Internet: https://www.w3schools.com/java/default.asp

Für den Start wichtig sind:

**Kommentare:**

```java
// Dies ist ein Java Kommentar
```
**If statement:**

``` java
if(Bedingung) {
    // bliblablub
} else if(Bedingung) {
    // bliblablub
} else {
    //bliblablub
}
```

**Funktionen:**

``` java
void func(int param) {
    // Funktionscode
}
```

<br/>

### **Projektarbeit Processing: TicTacToe**

#### **Code Erklärung**

Schauen wir uns zuerst das TicTacToe.pde an. 

```java
int sizeField = 600;
GameHandler Game;

void settings() {
    size(sizeField, sizeField);
}

void setup() {
    Game = new GameHandler(sizeField);
}
```

Diese Zeilen werden nur einmal ausgeführt. Denn sie setzten unsere Variablen und erstellen das Spielfeldfenster.

```java
void draw() {
    Game.update();
}
```

Hingegen diese Funktion ist eine Dauerschlaufe. Alles, was in dieser Funktion steht, wird immer wieder aufgerufen, bis das Programm geschlossen wird.

Als nächstes schauen wir uns die GameHandler.pde Datei an.

```java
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

Zum Anfang erkennt, man das die hier erstellte Klasse gleich heisst wie die Datei. Das ist in Processing kein Zwang, aber in Java schon. Am Anfang werden Variablen deklariert, die direkt etwas mit dem Spiel zu tun haben. Als nächstes kommen Variablen, die dafür sorgen, dass man weitere Runden spielen kann. Zum Schluss kommen Variablen, die das Spielerlebniss verbessern. 
Man sieht, ein sogenannter Schönheitsabstand hilft sehr beim Lesen vom Code.


```java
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
Hier findet man die einzige Funktion in der Klasse die gross geschrieben wird. Es ist der Konstruktor, deshalb heisst dieser genau gleich wie die Klasse. Mit diesem wird der Spielhandhaber erstellt und initialisiert alles, was er für seine Funktion braucht.

```java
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

Diese zwei Funktionen zeichnen je ein Kreis und ein Kreuz in der Farbe Weiss. Dies in das Feld welches durch den Parameter _int[] pos_, welches ein Array mit 2 Inhalten ist. Der erste Inhalt ist die X-Position und der zweite ist die Y-Position in welchem Feld man geklickt hat und somit diese Zeichen gezeichnet werden sollen.

```java
public class GameHandler {
    ...

    private int checkWinner() {
        /*
        Gibt -1 zurück, wenn man noch weiter spielen kann
        Gibt 0 zurück, wenn Kreis gewonnen hat
        Gibt 1 zurück, wenn Kreuz gewonnen hat
        Gibt 2 zurück, wenn es Unentschieden ist
        */
        int arraySum;

        for (int i = 0; i < 3; i++) {
            arraySum = sumOfArray(...);
            if (arraySum == 12) {
                return 1;
            } else if (arraySum == 3) {
                return 0;
            }
            arraySum = sumOfArray(new int[] {...});
            if (arraySum == 12) {
                return 1;
            } else if (arraySum == 3) {
                return 0;
            }
        }

        for (int i = 0; i < 2; i++) {
            arraySum = sumOfArray(new int[] {...});
            if (arraySum == 12) {
                return 1;
            } else if (arraySum == 3) {
                return 0;
            }
        }

        if (this.counter >= 9) {
            return 2;
        }

        return -1;
    }

    ...

    private int sumOfArray(int[] array) {
        int sum = 0; 
        for(int i: array) {
            sum += i;
        } 
        return sum;
    }
}
```

Die erste Funktion _checkWinner()_ schaut, ob ein Spieler schon gewonnen hat oder ob es Unentschieden ist. Falls jemand gewonnen hat, gibt die Funktion 1 zurück, wenn der Spieler, welcher Kreuz spielt, gewonnen hat und 0, wenn der Spieler, welcher Kreis spielt, gewonnen hat.
Falls es Unentschieden ist, gibt die Funktion -2 zurück. Und wenn man noch weiterspielen kann, gibt die Funktion -1 zurück.

Die erste For-Loop sorgt dafür, dass alle Spalten und Reihen gecheckt werden, ob in einer alle Zeichen gleich sind. Da im _this.field_ 0 für kein Eintrag, 1 für Kreis und 4 für Kreuz steht, kann man einfach schauen, ob die einte Summe 12 oder 3 ist.
Die zweite macht das gleiche einfach bei den Diagonalen.

Die Funktion _sumOfArray(int[] array)_ berechnet die Summe von allen Elementen der Liste.

```java
public class GameHandler {
    ...

    private void finishGame(String message) {
        stroke(0);
        fill(0);
        rect(...);
        stroke(255);
        rect(...);
        textAlign(CENTER);
        textSize(this.replaySize * 2);
        fill(255);
        text(message, (float)(this.sizeField/2), (float)(this.sizeField/2));
        textSize(this.replaySize);
        text("Play again", (float)(this.sizeField/2), (float)(3*this.sizeField/4));
        this.gameOver = true;
    }

    ...
}
```
Diese Funktion überzeichnet das Spielfeld und zeigt an was das Resultat des Spieles war. Dies anhand der Nachricht, die als Parameter übergeben wird. 
Darunter wird eine Box gezeichnet, in der _Replay_ steht.

```java
public class GameHandler {
    ...

    public void initialField() {
        this.field = new int[][]{{0, 0, 0}, {0, 0, 0}, {0, 0, 0}};
        fill(0);
        stroke(0);
        rect(0, 0, this.sizeField, this.sizeField);
        stroke(255);
        for(int i = 1; i < 3; i++) {
            line(sizeField/3 * i, 0, sizeField/3 * i, sizeField);
            line(0, sizeField/3 * i, sizeField, sizeField/3 * i);
        }
    }

    ...
}
```

In dieser Funktion wird das Spielfeld gezeichnet und auf null gestellt.

Als nächstes schauen wir uns die EventHandler.pde Datei an.

```java
public class EventHandler {
    int sizeField;
    float[] sizesOfReplay;
    
    public EventHandler(int sizeField, float[] sizesOfReplay) {
        this.sizeField = sizeField;
        this.sizesOfReplay = sizesOfReplay;
    }
    
    ...
}
```

Hier wird eine Klasse welche Inputs handhaben wird erstellt. Dafür werden zwei Variablen vom GameHandler übergeben.

```java
public class EventHandler {
    ...
    
    public int[] checkGameEvents() {
        int[] returnList;
        
        if (mousePressed) {
            returnList = new int[]{(int)Math.floor(mouseX/(this.sizeField/3)), 
                                    (int)Math.floor(mouseY/(this.sizeField/3))};
            return returnList;
        } else {
            returnList = new int[]{-1, -1};
            return returnList;
        }
    }
    
    ...
}
```

In dieser Funktion wird währen dem Spiel die Position der Maus, wenn sie gedrückt ist, auf die Positionen des Spielfeldes projeziert. Diese Position wird zurückgegeben. 
Die Möglichkeiten, was zurückgegeben werden kann, wenn die Maus gedrückt wird, sind:
- {0, 0}
- {0, 1}
- {0, 2}
- {1, 0}
- {1, 1}
- {1, 2}
- {2, 0}
- {2, 1}
- {2, 2}

Die erste Zahl ist die Spalte des Feldes und die zweite ist die Zeile.

Wenn die Maus nicht gedrückt wird, wird diese Liste zurückgegeben:
- {-1, -1}

```java
public class EventHandler {
    ...
    
    public boolean checkFinishEvents() {
        if (mousePressed) {
            if (...) {
                return true;
            }
        }
        return false;
    }
}
```

Diese Funktion schaut wenn das Spiel vorbei ist, ob der Replay Knopf gedrückt ist. Im If-Statment wird zuerst geschaut, ob die Maustaste gedrückt wird und danach ob sich die Maus innerhalb des Feldes befindet.
Wenn das der Fall ist, wird _True_ zurückgegeben und sonst wird _False_ zurückgegeben.

#### **Aufgabe**

**1. Schritt**

Fügt bei der Zeile 25 im GameHandler.pde die Funktion _update()_ hinzu.

Diese Funktion schaut welcher Stand, dass Spiel hat und führt Aktionen der Spieler aus.

Im ersten Schritt hat man das zur Verfügung:
- ```void drawCircle(int[] pos)```
- ```void drawCross(int[] pos)```
- ```int[] events.checkGameEvents()```
- ```int checkWinner()```
- ```void finishGame(String message)```
- ```int[][] field```
- ```int counter```

Zu beachten ist das diese Funktion in TicTacToe.pde in der draw-Funktion aufgerufen wird und somit die ganze Zeit ausgeführt wird.
Wie man beim Aufruf sieht, soll diese Funktion nichts zurückgeben.
In dieser Funktion wird, wenn mit der Maus geklickt wird, in abwechselnder Reihenfolge Kreis und Kreuz in das entsprechende Feld gezeichnet werden. Es darf jedoch kein Feld überzeichnet werden.
Wenn gezeichnet wird soll auch gerade geschaut werden, kann man diesem Feld den Wert 4 geben, wenn Kreuz am Zug war und 1, wenn Kreis am Zug war. Gleichzeitig kann man gerade überprüfen, ob das Spiel vorbei ist.
Falls jemand gewinnt, soll dies Aufgezeichnet werden.

**2. Schritt**

Der zweite Schritt ist das Spiel so zu erweitern, dass man mehrere Runden spielen kann.

Man hat dafür zusätzlich dies alles zur Verfügung:
- ```boolean events.checkFinishEvents()```
- ```void initialField()```
- ```boolean gameOver```

Es soll nun das Spielfeld wieder zurückgesetzt werden, wenn man auf Replay klickt.

>WICHTIG!: Man muss nun unterscheiden, ob man am Spielen ist oder ob das Spiel fertig ist.

**3. Schritt**

Als letzter Schritt wird das Warten hinzugefügt.

Hier hat man diese zwei Variablen zur Verfügung:
- ```boolean waitForPlay```
- ```int waitCounter```

Das Warten muss als erstes gecheckt werden. Solange gewartet wird, darf nicht anderes gemacht werden. Es wird 30-Mal gewartet.

Man muss nachdem das Spiel fertig ist warten und wenn man es Anfängt.

**\*4. Schritt\***

Falls man schon fertig ist, kann man das noch machen.

Man kann nun der Code fürs sich Optimieren. Jedoch würde ich Vorschlagen, _checkWinner()_ löschen und neu selbst versuchen schreiben.

Für diese Funktion hat man diese zwei Sachen zur Verfügung:
- ```int sumOfArray()```
- ```int[][] field```

Die Funktion soll -1 zurückgeben, wenn man weiterspielen kann, 0, wenn Kreis gewonnen hat, 1, wenn Kreuz gewonnen hat und 2, wenn es Unentschieden ist.

<br/>

 ## **Session 2**

 ### **Objektorientiertes Programmieren**

Ein Roboter kann bis zu 16 Motoren verwenden. Die Motoren sind in der Anwendung zwar verschieden, jedoch jeder Motor ist selber gleich aufgebaut. Beim Objektorientierten Programmieren machen wir uns genau dies zunutzte. Der Code wie ein Motor angesteuert wird müssen wir nur einmal schreiben. Schliesslich sind ja alle Motoren gleich. Und anschliessend erstellen wir jedes mal wenn wir einen Motor im Code benötigen ein Objekt von diesem Motor. Alles was ein Objet machen kann, definieren wir in einer Klasse. Diese hat folgende Struktur:
```java
public class Motor {
    public Motor() {
        // Dies ist der Konstruktor
    }

    void func() {
        // Dies ist eine Funktion welche jedes Objekt dieser Klasse ausführen können soll.
    }
}
```
Im obigen Code seht ihr einen Konstruktor. Dieser wird immer aufgerufen, genau dann wenn ein Objekt der Klasse erstellt wird. Er gibt und die Möglichkeit einige Parameter, welche Objketabhängig der Klasse zu überreichen. So wird z.B. bei einem Motor jeweils die Anschlussnummer benötigt. Ein Beispiel für eine Funktion unserer Motorenklasse wäre das Ein- und Ausschalten. Nun seht ihr weshalb Objekte so praktisch sind. Der Code zum Ein- und Ausschalten wird nur einmal geschrieben. Jeder Motor brauch den Code aber individuell. Wir möchten nicht jedes mal alle Motoren zusammen Ein- oder Ausschalten. Deshalb machen wir **unabhängige** Objekte für jeden unserer Motoren aus derselben Klasse, mit demselben Code. Es gibt noch sehr viel mehr über Objekte zu lernen, dies sind jedoch die Grundlagen welche wir benötigen.

 <br/>

### **API:**

Ein application programming interface (API) ist eine Schnittstelle damit Computerprogramme untereinander kommunizieren können. Dahinter liegt code welche uns unter anderem mithilfe von Klassen und Funktionen bereitgestellt wird damit gewisse Schritte vereinfacht für den Anwender. Diese Schnittstellen sind meist gut Dokumentieret, so dass der Anwender kein Verständniss für den zugrundeliegenden Programmcode benötigt. Es ist demnacht nicht relevant zu wissen wie der bereitgestellte Code funktioniert, sondern nur was er macht und was er zum funktionieren benötigt.

<br/>

### **WPILib:**

Wir schreiben den Code für den Roboter nicht von Grund auf selbst und vor allem auch nicht jedes Jahr komplett neu. Denn uns wird von FIRST und all den Partnern eine grosse API bereitgestellt, so dass wir uns auf die Saison konzentrieren können und nicht viel Zeit damit verbringen müssen um Code für grundlegende Funktionen wie Motoren zu schreiben. Wir können demnach mit sehr wenig Code einen Motor zum Drehen bringen. Ihr könnt die WPILib API von FIRST [hier](https://first.wpi.edu/wpilib/allwpilib/docs/release/java/index.html) öffnen und euch einen Überblick über alle bereitgestellten Funktionen verschaffen. Es ist überwältigend. Demnach ist es wichtig zu lernen wie man mit einer API arbeiten kann um effizienter zu Programmieren.

Die WPILib API bietet uns zudem eine Datei ```Robot.java```, in der sich ein Robot init und ein Robot Periodic befindet. Wir kennen dies nun aus dem Arudino Vorkurs als Setup und Loop Funktionen oder von der Session 1 als Setup und Draw Funktionen. Robot init wir einmal aufgerufen, sobald wir den Roboter einschalten. Anschiessend wird Robot periodic in einer Endlosschleife aufgerufen bis der Roboter abstürtzt oder der Strom gezogen wird.

<br/>

### **Projektarbeit WPILib: Motoren ansteuern**

1. Versucht in der WPILib API informationen über unseren verwendeten Motor zu finden. 
2. Erstellt ein Objekt des Motors
3. Verwendet das Objekt um den Motor anzusteuern

4. Versucht ebenfalls mit der API etwas über die Ansteuerung mit einem Joystick zu erfahren
5. Steuert den Motor mit dem Joystick

<br/>

### **Command-Based Robot:**

Mit nur wenig Funktionalität wird das Programm bereits sehr unübersichtlich. Dies passiert immer dann, wenn wir Spaghetticode schreiben. Es gibt nun verschiedene Möglichkeiten das ganze etwas übersichtlicher zu gestalten. Kontraintuitiv muss ich gestehen - wird das ganze erst komplizierter um dann einfacher zu sein. Wir verwenden im Robotics den Command-Based Robot Ansatz. Jede Aufgabe des Roboters wird in ein Subsystem aufgeteilt. Kletter, Fahren, Werfen, Sammen, usw. Jedes mal wenn wir nun etwas in einem Subsystem ausführen möchten - als beispiel einen Ball sammeln - führen wir ein Kommando aus. Daher kommt auch der Name. Jeglich Interaktion mit dem Roboter löst Kommandos aus, welche wiederum eine Funktion des Subsystems aktivieren.

<br/>

### **Optionale Projektarbeit WPILib: Commands und Subsysteme**

Für die schnellen kann in dieser Projektarbeit das Programmieren mit Commands und Subsystemen geübt werden. Dabei steht im Vordergrund die Konzept idee der Klassen nochmals zu repetieren und die Vorteile des Command-Based-Robot Ansatz zu verstehen.

1. Erstellt ein Subsystem für das Testbrett / den Drive des Roboters
2. Versucht einen Command zu erstellen um eine Funktion im Subsystem bei Knopfdruck auszulösen

<br/>

<!-- ## **Session 3**

### **Git:**

### **Projektarbeit WPILib: Ideen**

- Encoder
- Follow
- ... -->