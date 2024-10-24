Welcome to the digital_tacticboard wiki!

HTML-Struktur:

Canvas-Element: Das zentrale Element ist das <canvas>-Element, das die Zeichenfläche bereitstellt. Es wird mit einem Fußballfeld-Hintergrundbild versehen.
Buttons: Drei Buttons ermöglichen dem Benutzer das Hinzufügen von Spielern (blaue Kreise), Gegnern (rote Kreise) und das Speichern der Szene als PDF.
Skript-Element: Hier befindet sich der eigentliche JavaScript-Code, der die Funktionalität der Anwendung steuert.
JavaScript-Code:

Variablen und Konfiguration:
Es werden Variablen für das Canvas-Element, den 2D-Rendering-Kontext, Farben, Kreisradius und ein Array für alle Kreise definiert.
Circle-Klasse:
Diese Klasse repräsentiert einen Kreis mit Eigenschaften wie Position, Farbe und einem Flag, das angibt, ob der Kreis gerade verschoben wird.
Zeichnen-Funktion:
Die draw()-Funktion löscht den Canvas und zeichnet alle Kreise neu.
Hinzufügen von Spielern und Gegnern:
Die Funktionen addPlayer() und addOpponent() erstellen neue Kreisobjekte und fügen sie dem Array hinzu.
Speichern als PDF:
Die saveAsPDF()-Funktion nutzt html2canvas, um den Canvas-Inhalt in ein Bild umzuwandeln. Dieses Bild wird dann mit jsPDF in eine PDF-Datei umgewandelt und gespeichert.
Mausinteraktion:
Event-Listener lauschen auf Mausereignisse (mousedown, mousemove, mouseup) und ermöglichen es dem Benutzer, Kreise durch Klicken und Ziehen zu verschieben.
Prüfen, ob Mauszeiger im Kreis:
Die Funktion isInsideCircle() überprüft, ob der Mauszeiger sich innerhalb eines Kreises befindet.
