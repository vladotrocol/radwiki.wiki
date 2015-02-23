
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

* In fisierul `\maxwell\lib\ui\toolbar.rb` gasim definitia toolbarului folosit de Sketchup.

* Obiectul toolbar este initializat : `@tb = nil`

* Metoda `create_button` primeste ca parametrii obiectul `@tb`, titlul, o imagine, o conditie de executare si codul ce trebuie executat can buutonul a apasat.

* Metoda `create_toolbar` initializeaza toolbarul si adauga pe rand toate butoanele.

* Pe noi ne intereseaza doar butonul de export iar pe celelalte le putem sterge sau comenta.

* Vom schimba numai titlus si imaginea:
 
    create_button(@tb,
          "Sefaira",               
          "s", 
          lambda { MX.is_suite? }) do
          Export.export('msx') 
    end

* Imaginile sunt salvate in folderul `\maxwell\img\` sub numele de `s_16.png` si `s_24.png`. Nu trebuie decat sa trimitem ca parametru `s` deoarece functia `create_button` stie automat sa faca restul.