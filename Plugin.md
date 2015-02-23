
### Plugin now

* Pentru a creea un plugin pentru Sketchup trebuie sa punem un fisier ruby `.rb` in folderul de plugins care la mine se gaseste aici: `C:\Users\User2\AppData\Roaming\SketchUp\SketchUp 2014\SketchUp\Plugins`

* In acest folder am creeat un fisier `hello.rb` cu urmatorul continut : `UI.messagebox('Hello Maxwell!')`

* Cand se deschide Sketchup se incarca automat si da un alert.  

### Plugin Maxwell

* Pluginul de la Maxwell se instaleaza automat aici: `C:\ProgramData\SketchUp\SketchUp 2014\SketchUp\Plugins`

#### Modulul de export
* In folderul `\maxwell\` gasim un fisier `init.rb`. Acesta contine datele de initializare a aplicatiei si mai important importa toate librariile necesare.

* Libraria care ne intereseaza pe noi e `Sketchup.require "#{MX.export_dir}/export"`

* In folderul `\maxwell\lib\export\` gasim modulele necesare pentru exportul scenei dar sunt in format `.rbs` (` scrambled ruby`) ceea ce inseamna ca nu avem acces la codul sursa. Eu cred ca totusi le-am putea accesa daca am avea o descriere a metodelor disponibile.

#### Toolbar

