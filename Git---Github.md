
Git Repository vom Kurs https://github.com/hamburgcodingschool/git-and-github

Ziel: Versionskontrolle

Version (commit)
V1 -> V2 -> V3 -> 

Man kann zwischen den Versionen hin und her springen und Unterschiede sichtbar machen.


(Master) V1 -> V2 -> V3 -> 

    Branch 1 -> Entwicklung Dev 1
V3  
    Branch 2 -> Entwicklung Dev 2

Die Branches werden später in den Master gemerged.

Verzeichnis anlegen und in dem neuen Verzeichnis: "git init" eingeben und das Verzeichnis wird initialisiert, ein neues Repository wird geöffnet.

Ablauf
------
Änderung am Code
git add -> stage
commit + Nachricht (git commit)

git add DATEINAME -> bringt die genannte Datei auf die Stage
git add . -> bringt alle geänderten Dateien im Repository auf Stage.
git commit -m "Nachricht" bringt committed die Änderung mit Nachricht (commit message).
git commit --ament -m "neue Nachricht" ändert die commit message.