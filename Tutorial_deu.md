Loginvorgang
============
Um sich bei Seed-Test anzumelden benötigen Sie entweder einen Seed-Test Account, oder Sie können sich mit ihrem Github Account anmelden. 


[[images/Login.png]]

Um einen Seed-Test Account anzulegen, klicken Sie auf "Register here".
Als Alternative können Sie unter "Try Our Demo" ebenfalls eine Demoversion ohne Anmeldung nutzen.

Auswahl des Repositorys/Projekts
======================

Sobald Sie sich erfolgreich angemeldet haben, können Sie Ihr zu verwendendes
Repository/Projekt aus der erscheinenden Liste auswählen.

[[images/Login_Project.png]]

Sie können ebenfalls jederzeit die Projektauswahl auf der oberen linken Leiste nochmals unter „Projects“ ändern.

[[images/Projects.png]]

Accountmanagement
=====================

Über das Accountmanagement können sie auch im Nachhinein ihren Seed-Test Account mit einem Github oder Jira Account verbinden. Somit können sie auch die dort erstellten Projekte einsehen und benutzen.
Alternativ können sie auch ein Custom Project anlegen, hier benötigen Sie keinen Github oder Jira Account. Sie haben ebenfalls die Möglichkeit ihren Seed-Test Account wieder zu löschen.

[[images/Accountmanagement.png]]

Erstellen einer Story
=====================

Bevor Sie mit Seed-Test arbeiten können, müssen Sie ein Issue in Ihrem
Repository erstellen und diesem das Label „story“ zuteilen, welches Sie – falls
nicht bereits erstellt – zuvor erstellen müssen. 
In Jira ist dieser Vorgang analog, hier muss das Label "Seed-Test" gesetzt sein.

![Imgur](https://i.imgur.com/puyTZXu.png)

![Imgur](https://i.imgur.com/IdJRFaU.png)

![Imgur](https://i.imgur.com/yFplqSs.png)

Erstellen/Bearbeiten/Löschen von Szenarios
==========================================

Sobald Sie Ihre Issues vollständig konfiguriert haben, können mehrere Szenarien in Seed-Test erstellt werden.
Hierfür können Sie in der Seitenleiste für jede Story eine Liste an Szenarios ausklappen. 
Falls noch kein Szenario existiert, können Sie mit dem „+“-Button in der Szenarioansicht ein neues Szenario erstellen. 

Sie können den Titel des Szenarios bearbeiten („Pen“-Button neben dem
Szenarionamen), den Background des Szenarios festlegen (-\> Erklärung in Kapitel
„Advanced“) und die Given/When/Then-Elemente ausfüllen bzw. bearbeiten. Für
jedes der Given/When/Then-Elemente haben Sie unterschiedliche Möglichkeiten
diese zu konfigurieren. Diese Möglichkeiten können Sie aufrufen und einfügen,
indem sie auf den „+“-Button an der rechten Seite des jeweiligen Elementes
drücken. Sobald Sie darauf klicken öffnet sich ein kleines Fenster unter dem
Button, in welchem Sie verschiedene Auswahlmöglichkeiten haben. Zudem können Sie auf der Actionbar
die einzelnen Schritte manuell oder im Ganzen selektieren und diese in die Zwischenablage kopieren, 
deaktivieren oder als einen Block speichern (-\> Erklärung in Kapitel „Advanced“).


Im Folgenden finden Sie Erklärungen zu den einzelnen Elementen, außerdem eine
Auflistung und einzelne Beispiele zu deren Auswahlmöglichkeiten:

-  Given:

    -  Bezeichnet eine Annahme / Voraussetzung

    -  Möglichkeiten: Role/Website

    -  Beispiele: “As a XY”, “I am on the website: XY”

-  When:

    -  Bezeichnet eine Kondition / Ablauf

    -  Möglichkeiten:
        Website/Button/Field/Radio/Dropdown/HoverOverAndSelect/Checkbox

    -  Beispiele: “I go to the Website: XY”, “I click the button: XY”

-  Then:

    -  Bezeichnet eine Folge / Überprüfung

    -  Möglichkeiten: Website/Text

    -  Beispiele: “So I will be navigated to the website: XY”, “So I can see
        the text XY in the textbox: XY”

[[images/Scenario.png]]

Sobald Sie alle Elemente erstellt und korrekt ausgefüllt haben, können Sie die Änderungen Speichern, indem Sie auf das Disketten Icon klicken.

Durchführen von Test und Abspeichern der Testdaten
==================================================

Da Sie nun ein Test-Szenario konfiguriert haben, können Sie dieses nun ausführen. Dazu können Sie den „Run Scenario“-Button für das Ausführen dieses Ausgewählten Szenarios drücken. Sobald Sie diesen drücken, werden Tests mit Ihren zuvor festgelegten Vorgaben (given/when/then) durchgeführt. Sind alle Testsschritte beendet, werden Ihnen die Ergebnisse in einer Übersicht dargestellt.

[[images/Seed-Test Report.png]]

Außerdem haben Sie die Möglichkeit sämtliche Metadata und Screenshots anzusehen und sich
unter „Features“ alle auftretenden Fehler zusammen mit deren Fehlermeldungen
durchzulesen.

[[images/Seed-Test Report 2.png]]

Neben dem „Run Scenario“-Button wurden nun zwei weitere Buttons freigeschaltet, der
„Pfeil“-Button, welchen Sie verwenden können, um das Testergebnis-Feld
einzuklappen und auch wieder auszuklappen, und der „Download“-Button, über
welchen Sie Ihre Testergebnisse herunterladen können.

Sie haben außerdem die Möglichkeit Test für alle von Ihnen erstellte Szenarios
auszuführen. Hierfür können Sie den „Run Story“-Button verwenden. Der Ablauf der
Tests erfolgt exakt so wie der Test eines einzelnen Szenarios. Sie können nun in
der Anzeige der Testergebnisse unter „Feature“ eine Auflistung aller getesteter
Szenarios mit ihren jeweiligen Screenshots finden und diese auf mögliche Fehlermeldungen untersuchen. Auch diese
Ergebnisse können Sie unter Verwendung des „Download“-Buttons herunterladen.

Advanced
========

In diesem Kapitel finden Sie nützliche Aktionen, die Sie neben den Hauptaktionen
verwenden können.

-  Background:

    -  Den Background können Sie verwenden, um alle Aktionen festzulegen, die
       vor dem Test der gesamten Story oder eines Szenarios durchgeführt werden
       sollen. Zudem ist es auch hier möglich Step-Blocks zu erstellen und einzusetzen.
       Der Background wird vor der Durchführung der einzelnen Given/When/Then-Steps
       ausgeführt und kann szenarioübergreifend verwendet werden. Er ermöglicht
       also eine Festlegung von Given-Steps, die für alle Szenarios gelten.

    -  Beispiel:

       [[images/Background.png]]

-  Examples:

    -  Zur Verwendung von Examples können Sie in ihren
        Given/When/Then-Statements Platzhalter erstellen. Diesen können Sie in
        einer Tabelle Werte zuweisen, welche an Stelle des Platzhalters
        verwendet werden. Einem Platzhalter können mehrere Werte zugewiesen
        werden. Ist dies der Fall, werden alle Werte nacheinander in diesen
        Platzhalter eingesetzt und Tests mit ihnen durchgeführt. Jeder dadurch
        erstellte Testfall wird individuell und unabhängig voneinander
        durchgeführt.

    -  Beispiel:

       [[images/Advanced.png]]

-  Actionbar:
    - Die Actionbar ermöglicht Schritte zu selektieren, deaktivieren, in die Zwischenablage zu kopieren und als Block zusammenzufassen.
       Für die Speicherung der Schritte zu einem Block öffnet sich eine Maske, bei der Sie den Block benennen können.
       Dieser ist dann für alle, die dem jeweiligen Projekt zugeordnet sind, sichtbar und verwendbar. 
       Anschließend können Sie den Block oder die Schritte in der Zwischenablage beliebig bei anderen Storys einsetzen.

   -  Beispiel:

      [[images/Block.png]]

Nützliche Links
===============

In diesem Kapitel finden Sie eine Auflistung nützlicher Links, welche bei
Problemen helfen sollen.

[Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)

[Introduction to BDD](https://cucumber.io/docs/bdd/) 

[Cucumber Dokucumentation](https://cucumber.io/docs/cucumber/)

