In der Regel gab es am Anfang jeder Stunde ein paar Fragen und die passenden Antworten. Diese sind nicht immer allgemein gültig, voll umfassend und abschließend beantwortet. Sie beziehen sich in der Regel auf die vergangene Stunde. 

### Wie lauten die drei wichtigsten HTML Elemente?
    1. <html>
    2. <head>
    3. <body>
*Statistische Quelle: https://www.advancedwebranking.com/html/*

### Welche HTML Elemente haben keinen Inhalt (no content) bzw. werden leere Elemente genannt (empty elements)?
Vier Beispiele:

    <br>
    <img>
    <meta>
    <input>
*Siehe auch: https://www.w3.org/TR/html4/index/elements.html*

### Wieviel padding (Innenabstand) hat ein Bild?

Null.

*Siehe auch: https://wiki.selfhtml.org/wiki/Box-Modell*

### Wie verhalten sich zwei Elemente untereinander mit margin 10px?

Der Abstand zwischen den Elementen ist auch 10px weil sich margin nicht addiert. Hat ein Element einen größeren margin (Außenabstand), wird dieser genutzt. Nutzt man jedoch display: inline-block; werden die Außenabstände der Elemente addiert.

    <!DOCTYPE html>
    <html>
    <head>
    <title>margin test</title>
  
      <style>
        .box { 
          border: 1px solid red;
          margin: 10px;
        }
        
        .box20 {
          border: 1px solid blue;
          margin: 20px
        }
      </style>
      
    </head>
    <body>

    <div class="box">Element margin: 10px</div>
    <div class="box20">Element margin: 20px</div>
    <div class="box">Element margin: 10px</div>
    <div class="box">Element margin: 10px</div>
    
    </body>
    </html>


### Was passiert wenn man zwei inline-block Elemente (margin: 0;) mit je width: 50% nebeneinander positioniert?

Die Annahme, sie sind untereinander, weil es ein Abstand zwischen den Elementen gibt, denn sie werden wie Text interpretiert ist falsch. Sie sind nebeneinander.

    <!DOCTYPE html>
    <html>
    <head>
    <title>margin test</title>
      
      <style>
        .box {
          display: inline-block;
          background-color: #808080;
          margin: 0;
          width: 50%;
         }
        
      </style>
      
    </head>
    <body>
    
    <div class="box">Element 1</div><div class="box">Element 2</div>
    
    </body>
    </html>

Sie sind erst untereinander, wenn die Elemente durch einen Umbruch oder ein Leerzeichen getrennt werden.
Zum Beispiel:

     <div class="box">Element 1</div> <div class="box">Element 2</div>

     <div class="box">Element 1</div>
     <div class="box">Element 2</div>

### Weche Arten kennst du, um CSS Elemente zu selektieren?

Mit dem id-Selektor.

     #warnung {
      color: red;
     }

     <div id="warnung">Hier nicht parken!</div>

Mit dem class-Selektor.

    .warnung {
     color: red;
    }

    p.warnung {
     border: 1px solid red;
    }

    <div class="warnung">Hier nicht parken!</div>
    <p class="warnung">Hier nicht halten!</p>

Mit Typselektoren, um Elemente eines bestimmten Typs anzusprechen (auch Elementselektoren genannt).

    h1 { 
       color: yellowgreen; 
     }
     
    h1, h2 { 
      background-color: gray;
      border-radius: 10px; 
    }

Mit Pseudoklassen, wenn ein Element nicht aufgrund seiner semantischen Bedeutung, sondern aufgrund seiner Position innerhalb der Webseite besonders formatiert werden soll.

    tr:nth-child(odd) {
       background-color: gray;
    }

*Siehe auch: https://wiki.selfhtml.org/wiki/CSS/Tutorials/Einstieg/Selektoren*

Selektor mit +
Attribusselektor []

[type=“text”] {
 border: 5px solid red;
}

attribute img tag?
src
alt
height
width

Wie muss ein Attribut benannt sein welches nicht von einem Valitator gewertet wird.

data-

Wie heißt das attribut vom a tag wo der link drin ist?

href (Hyperlink reference)

Wleche input types kennst du?

text & submit
radio, checkbox
textarea (nicht ganz korrekt)

welche elemente sind blockelemente (unterbricht den fluss und beginnt eine neue Ebene)

div
h1, h2, hn
ul
<p>
https://www.w3schools.com/html/html_blocks.asp
http://html5-webdesign.de/Liste_der_HTML_5_Block-Elemente.html
https://www.w3resource.com/html/HTML-block-level-and-inline-elements.php

img ist inline / block element

Was ist bootstrap?
Eine Bibliothek/Framework für Designs & Komponenten.

Welche Input-Types kennst du?
text, submit, radio, checkbox, select, textarea, hidden

Wozu ist das action-Attribut im form tag?
Dahin werden die Daten übergeben werden.

Welche Attribute hat ein "sauberes" a tag.
href, aria-label, target, titel

Warum wird css als extra datei gespeichert und nicht ins html gepackt?
Performance, Ladezeiten, Caching, Übersichtlichkeit, nur einmal ändern

wozu ist das Name Attribut bei input feldern?
Als Referenz um sie bei der Übergabe zu erkennen, also der Name der get-Parameter.

Wie definiert man üblicherweise eine Navigation?
Mit <nav> Tags und beispielsweise <div>, <ul> und <li> Tags.

Was sind die drei Hauptelemente einer HTML Struktur?
<html> <head> <body>

Was ist ein Framework?
Ein Rahmenwerk, aus dem man sie bedienen kann.

Ist HTML ein Framework?
Nein, HTML ist ein XML Standard. Eine Seitenbeschreibungssprache.

Unterschied zwischen Responsive & Adaptiven Design?
Fließend vs. gerastert.

fluid vs. container bei bootstrap

Wann brauchen wir den Input-Type hidden?
Um z.B. bei gleichen Formularfeldern unterscheiden zu können.
Um Bots zu erkennen die in honeycombs (Honigwabe) ihre Daten eintragen.

Wofür ist das name-Attribut der input-Felder wichtig?
Name der get-parameter

Was sind GET-Parameter?
Die Daten die übergeben werden. Felder & Werte.

Wie setzt sich das Box-Model zusammen?
margin (outer-width), boarder, padding, content (ohne content, ein strich)

Größe ist boarder, padding und content.

Was ist http?
Ein Protokoll zum übertragen von Daten.

Welche Wege gibt es um Daten auf den Server zu übertragen (und zurück)?
get & post, cookies, url, ajax

Welches Element ist weder ein Block noch ein Inline Element.
<img>

Was sagt die bootstrap Klasse colum md-6 aus?
Auf einem Pad (ab 768 Pixel) wird die halbe Breite verwendet. Achtung ab xs ist 6 die volle Größe nicht 12 (wie ab md)

Wie verhält sich die Container & die Container fluid Klasse?
Adaptiv & Responsiv (fließend)

Welche Zeichentabelle kennst du?
ASCII

Was ist Ajax?

Asynchronous JavaScript and XML, ist ein Konzept der asynchronen Datenübertragung zwischen einem Browser und dem Server. Dieses ermöglicht es, HTTP-Anfragen durchzuführen, während eine HTML-Seite angezeigt wird, und die Seite zu verändern, ohne sie komplett neu zu laden.

https://de.wikipedia.org/wiki/Ajax_(Programmierung)

Wie selektiert man ein Element mit CSS?

#id (eher für Java Script) oder class (eher für CSS)

Was bedeuten die -- bei Klassennamen?

Die Variante. (Namenskonvention BEM)

Ist das bootstrap Grid adaptiv oder responsive?

Beides. Container -> adaptiv bei xs responsive, fluid -> responsive

Welche Nachteile hat eine Tabelle als Layout einer Seite?
Starr, man muss im Zweifel Scrollen, große Displays werden nicht ausgenutzt. Keine Umschaltung Horizontal / vertikal bei Mobilgeräten.

Was ist der Unterschied zwischen padding und margin?
Padding ist der Abstand Inhalt zum Rand (Border), Margin ist der Abstand vom Rand (Border) zum nächsten Bereich.

New Button.

Hausaufgabe: Seite mit Pop-up (800x600px) darüber, mobil aber noch sichtbar.

Welche 5 Möglichkeiten haben wir um ein Element horizontal zu zentrieren?

<center></center> text-align
über margin (Außenabstand)
über padding (den Innenabstand)
absolut
flex

Was macht position absolut mit einem Element?

Mit position:absolute kann man Elemente losgelöst vom Textfluss positionieren, an eine Stelle, die per left, right, top und bottom festgelegt wird. Eine Lücke bleibt dabei nicht bestehen. Größenangaben, wie width und height, oder Abstände, wie margin und padding, sind ebenfalls möglich. (https://wiki.selfhtml.org/wiki/CSS/Eigenschaften/Positionierung/position)

Worauf bezieht sich die absolute Positionierung?
Sie ist absolut zum Parent-Element, wenn das Parent-Element Relative ist, sonst auf die Seite.

Unterschied zwischen em und rem?

Wieviel Prozent entspricht 2em?
200% vom Parent.

Hausaufgabe: 
* Schließen-Kreuz im Popup und Popup verschwindet ohne die Seit neu zu laden wenn man auf Hintergrund klickt.
* Box mit Box shadow Generator einen Schatten verpassen

Was bedeutet position:absolute?
Das Element wird aus dem DOM-tree genommen und orientiert sich an dem übergeordneten Element wenn es position:relative gesetzt hat.

Was bedeutet position:fixed?
Ein Block mit position: fixed ist im Viewport fixiert – dem sichtbaren Ausschnitts des Dokuments im Browserfenster.
https://www.mediaevent.de/css/position-fixed.html

Was bedeutet der selector :target?
Hier wird definiert was passiert wenn man einen Link klickt, der auf das Element zeigt was vor dem Doppelpunkt steht.

Wie zentriere ich ein Element mit Hilfe von margin?
margin=auto

Was macht die klasse md-6?
Auf Geräten unter oder gleich 768px fullscreen, darüber ein halber Screen.

wie ist das Box-Model aufgebaut?
margin (outer-width), boarder, padding, content (ohne content, ein strich)

Welche Möglichkeiten gibt es um Elemente zu selektieren?

#id, Klasse, Tag name, Pseudoselektor

Was bedeuten Wertigkeiten in css?
Wann werden welche Eigenschaften übernommen? Es wird die höhere Wertigkeit angezeigt.
https://css-tricks.com/specifics-on-css-specificity/#article-header-id-1

Was macht important? Und kann man es überschreiben? 

Wenn zwei Selektoren dieselbe Wertigkeit haben, was entscheidet?
Die Positionierung im Quellcode. Der letzte gewinnt.

Was ist flex?
https://blog.kulturbanause.de/2013/07/einfuhrung-in-das-flexbox-modell-von-css/
display: flex; bzw. Flexbox modell, Art Dinge zu positionieren, nach außen ähnlich einem Block Element.
(block, inline, inline-block, flex)
Wichtig: man muss es auf das Parent-Element setzen nicht auf das was positioniert werden muss.

Welche drei Styles muss ich setzen um ein Element mit flex horizontal und vertikal zu zentrieren?

display: flex;
align-items: center;
justify-content: center;
https://demos.scotch.io/visual-guide-to-css3-flexbox-flexbox-playground/demos/

Was ist der Z-Index?
Die Position in der 3. Dimension (der Tiefe). Je größer die Zahl, desto weiter vorn im viewport ist die Schicht.

Ohne Z-Index die Tiefe bestimmen?
Reihenfolge im Code und aus dem DOM rausnehmen.

Hausaufgabe Untermenü
 * hover, hintergrundfarbe ändern
 * Abstand, padding, hover, schatten 

Was bedeutet vh.
Viewport height in Prozent.

Container, hat zwei Elemente und align-items: stretch; was passsiert?
Dehnt sich auf die maximale Höhe des Parent aus.

Was ist der Unterschied zwischen Margin & Padding und wie verhalten sie sich untereinander?
Margin ist der Abstand vom Viewport bzw. anderen Elementen zum Rahmen (border). Padding ist der Abstand vom Inhalt zum Rahmen.

Bei Inline-Block addieren sich margin
Bei Block verschmelzen sie im sinne von, der größere bleibt bestehen. Bei 10 und 5 bleibt 10.

Padding addiert sich immer.

Wann kann top, left, right, bottom zur Positionierung genutzt werden?
position: absolute oder position: fixed muss das element haben

Welche Pseudo-Selektoren kennst du?

:link	
:visited
:active	
:hover	
:focus
:target
:nth-child 

Es gibt noch viele weitere ... .

Was bedeuten zwei __ im Klassennamen.

Es handet sich um einen BEM - Block Element modifier.

Was sagen zwei Bindestriche im Klassennamen aus?

Es definiert die Variante.

btn--disabled
btn--fat

Was ist ein Pseudoelement?

Wie auch Pseudo-klassen können Pseudoelemente einem Selektor hinzugefügt werden, aber statt einzelne Zustände ermöglichen sie das gestalten eines einzelnen Teils von einem Element.

Info zwischendurch: https://graphemica.com/

Welche drei Parameter benötigt eine Transition?

property 
duratuion
timing-function 

Was macht der CSS Selector +?
Selektiert Elemente die direkt danach kommen.

Wie definiere ich ein Element in html bez. auf die Syntax?

<element>

Wie setze ich ein Attribut?

attributname="attributwert"

<img src=bild.jpg width=300 height=220 alt="Bild eines Elefanten" />

Grunstrucktur einer html Seite?

<!DOCTYPE html>
html
head
body

Html elemente?

img, hr, a, h1 bis hx, span, div, data, i, body, anker, br, table, input

Unterschied zwischen inline und block elementen?

Block erzeugt immer einen Umbruch.
https://blog.kulturbanause.de/2009/10/block-inline-elemente-in-html/

Welche Informationen sind im HTML header integriert?
meta, viewport, links (css, libs, fonts), titel

Warum benutzen wir BEM?

BEM is a design methodology that helps you to create reusable components and code sharing in front-end development.

Wichtig: dass sich das CSS nicht in die "Quere" kommt. CSS soll spezifischer gemacht werden.

was bedeutet before / after (CSS Pseudoselektoren)

Die Pseudoelemente ::before und ::after erzeugen ein beliebig formatierbares Element, das innerhalb des angesprochenen Elements vor bzw. nach dem tatsächlich vorhandenen Inhalt eingefügt wird.

Was muss mindesten gesetzt sein, damit ein Pseudoelement in den Dev Tools angezeigt wird.

Es muss Inhalt haben (aber auch wenn er leer ist).

Was ist SCSS?

Sass (Syntactically Awesome Stylesheets) ist eine Stylesheet-Sprache, die als CSS-Präprozessor mit Variablen, Schleifen und vielen anderen Funktionen, die Cascading Style Sheets (CSS) nicht mitbringen, die Erstellung von CSS vereinfacht und die Pflege großer Stylesheets erleichtert. 

https://de.wikipedia.org/wiki/Sass_(Stylesheet-Sprache)

Was kann ich allesmit den Devtools in  Chrome machen?
https://developers.google.com/web/tools/chrome-devtools/
