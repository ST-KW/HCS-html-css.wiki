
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

Branches
git branch

...\HamburgCodingSchool\github>git branch
* master

...\HamburgCodingSchool\github>git checkout -b Branch-01
Switched to a new branch 'Branch-01'

..\HamburgCodingSchool\github>

git checkout -b Branch-01 legt einen neuen Branch an und wechselt in den Branch Branch-01

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git branch
* master

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git checkout -b Branch-01
Switched to a new branch 'Branch-01'

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git branch
* Branch-01
  master

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git checkout -b Branch-02
Switched to a new branch 'Branch-02'

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git branch
  Branch-01
* Branch-02
  master

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git checkout Branch-01
Switched to branch 'Branch-01'

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git branch
* Branch-01
  Branch-02
  master

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git branch -d Branch-02
Deleted branch Branch-02 (was 8c5b7a9).

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git branch
* Branch-01
  master

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git branch -d Branch-01
error: Cannot delete branch 'Branch-01' checked out at 'C:/Users/st/Documents/storage/HamburgCodingSchool/github'

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git checkout master
Switched to branch 'master'

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git branch -d Branch-01
Deleted branch Branch-01 (was 8c5b7a9).

C:\Users\st\Documents\storage\HamburgCodingSchool\github>git branch
* master

git log zeigt alles an
git revert COMMITID setzt den Zustand auf den Zustand vor dem commit mit der COMMITID zurück.

Diffs von Binärdateien kann GIT nicht anzeigen.

Mergen

git branch / git checkout master
In den "Master" wechseln und den gewünschten Branch mergen
git merge index 

Updating 8c5b7a9..df9d8d9
Fast-forward
 Katze-01.jpg | Bin 0 -> 7453 bytes
 index.html   |  26 ++++++++++++++++++++++++++
 2 files changed, 26 insertions(+)
 create mode 100644 Katze-01.jpg
 create mode 100644 index.html

Hübsches git log (Windows)

git log --graph --pretty=format:"%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset" --abbrev-commit

Hübsches git log (Linux / MacOS)

git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit

Alias (gitlog) unter Windows
doskey gitlog=git log --graph --pretty=format:"%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset" --abbrev-commit

Alias (gitlog) Linux / MacOS

Alias: git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

Versionen

git tag 1.0

setzt ein tag 1.0 z.B. als Version

https://nvie.com/posts/a-successful-git-branching-model/

https://git-scm.com/book/de/v2
https://pages.github.com/

Commit Message Format: (angular) https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit