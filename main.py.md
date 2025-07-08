# Beschreibung

Die Datei `main.py` ist der zentrale Einstiegspunkt Ihres Vokabeltrainer-Programms. Sie ist verantwortlich für die **Initialisierung und Orchestrierung der Hauptkomponenten** der Anwendung, die dem **Model-View-Controller (MVC)** Architekturmuster folgen [6, Konversationsverlauf].

Im Detail führt `main.py` die folgenden Schritte aus:

*   **Import der benötigten Klassen**: Es werden Klassen aus verschiedenen Modulen importiert, darunter `config` (für Konfigurationseinstellungen), `EventManager` (für die ereignisgesteuerte Kommunikation), `Lernuhr` (für das Zeitmanagement), `ProgrammLoop` (die Hauptschleife des Programms), `TaskManager`, `VokabeltrainerController`, `VokabeltrainerModell`, sowie `Beobachter` und `ObserverManagerFactory` (für das Observer-Muster). Des Weiteren werden `KommandoInterpreter`, verschiedene Repository-Implementierungen wie `InMemoryVokabelkartenRepository` und `JSONDateiformatVokabelkarte`, die View-Klassen `ConsoleView` und `FlaskView`, und Klassen für das Zustandsmanagement wie `ZustandsMediator`, `ZustandsFactory` und `WorkflowManager` importiert.
*   **Definition des `view_to_mediator_mapping`**: Ein Dictionary `view_to_mediator_mapping` wird definiert, das jeder View-Klasse (aktuell `FlaskView` und `ConsoleView`) die entsprechende Konverterfunktion aus dem `ZustandsMediator` zuweist. Dies ist entscheidend für das **Mediator-Muster** und das **Observer-Muster**, da es festlegt, wie Zustandsdaten für die jeweilige View aufbereitet werden sollen [3, 4, Konversationsverlauf].
*   **Initialisierung des Modells (`VokabeltrainerModell`)**:
    *   Das Modell wird erstellt und erhält Instanzen von `InMemoryVokabelkartenRepository` und `InMemeoryVokabelboxRepository`.
    *   Diese Repositories werden mit Dateinamen und Speicher-Methoden (hier `JSONDateiformatVokabelkarte` und `JSONDateiformatVokabelbox`) konfiguriert, die aus dem `config` Objekt gelesen werden. Dies implementiert das **Repository-Muster** für die Datenpersistenz [Konversationsverlauf].
*   **Initialisierung der Lernuhr (`Lernuhr`)**: Die `Lernuhr` wird durch Laden ihrer Konfiguration aus einer JSON-Datei mittels `u_io.lese_aus_jsondatei` initialisiert.
*   **Initialisierung des Event-Managers (`EventManager`)**: Eine Instanz des `EventManager` wird erzeugt, die für die ereignisgesteuerte Kommunikation zwischen den Komponenten zuständig ist.
*   **Initialisierung der Views**:
    *   Eine `FlaskView` Instanz (`flask_html_view`) wird erstellt und ihr Server in einem separaten Thread gestartet (`flask_html_view.start_server()`).
    *   Eine `ConsoleView` Instanz wird ebenfalls erstellt.
    *   Beide Views werden in der `liste_der_views` gesammelt.
*   **Einrichtung des View-Beobachters (`ObserverManager`)**: Der `view_observer` wird über die `ObserverManagerFactory.factory_from_liste` Methode erstellt. Dieser Manager registriert die verschiedenen Views und ihre jeweiligen Konverterfunktionen vom `ZustandsMediator`, um bei Zustandsänderungen die Views korrekt zu aktualisieren [6, 88, Konversationsverlauf]. Dies ist eine konkrete Anwendung des **Factory-Musters** und des **Observer-Musters** [6, Konversationsverlauf].
*   **Initialisierung des Controllers (`VokabeltrainerController`)**: Der Controller wird mit dem Modell, der Lernuhr und dem View-Beobachter instanziiert.
*   **Start der Programmschleife (`ProgrammLoop`)**:
    *   Die `ProgrammLoop` wird initialisiert, indem der `controller`, der `event_manager`, ein `KommandoInterpreter` und ein `WorkflowManager` übergeben werden.
    *   Der `WorkflowManager` wird mit dem Startzustand (`ZustandsFactory.start_zustand().__class__`) und den definierten Zustandsübergängen (`ZustandsFactory.transitions()`) initialisiert. Dies ist die Grundlage für das **State-Muster** und das **Workflow-Management** [Konversationsverlauf].
    *   Schließlich wird die Hauptprogrammschleife durch Aufruf von `programm_loop.start()` gestartet.

Zusammenfassend ist `main.py` der **Bootstrapping-Punkt** der Anwendung, der alle notwendigen Abhängigkeiten auflöst, die Kernkomponenten initialisiert und die Anwendung in einen betriebsbereiten Zustand versetzt, bevor die Hauptinteraktionsschleife beginnt.