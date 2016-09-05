# Tvorba webstránok Subweb Academy

* Naučíme sa od základov html, css
* Pozrieme sa na javaScrip
* Nejaké to jQuery
* A nakoniec sa pustíme do PHP, Laravel

[Subweb Academy](http://www.subweb.sk) je projekt ktorým chceme bežným ľuďom ukázať ako sa začať venovať tvorbe webstránok.
Budeme postupovať pekne od základov, začneme s jazykom HTML,CSS. Postupne naše stránky oživíme 
o javaScript a jQuery.

## Začíname s HTML a CSS

Na začiatok trochu pokecu a hneď ideme makať

HTML - je hypertextový značkový jazyk určený na vytváranie webových stránok a iných informácií zobraziteľných vo webovom prehliadači. HTML kladie dôraz skôr na prezentáciu informácií (odseky, fonty, váha písma, tabuľky atď.) ako na sémantiku (význam slov). Možno si poviete že html a css sú dva rozdielne celky no nie je tomu vôbec tak. Každý kto sa venuje tvorbe webstránok musí vedieť oba tieto jazyky. Programovanie sa delí na také dva celky a to na frond-end časť webovej stránky a back-end časť. Frond-end má na starosti samotný výzor webovej stranky / aplikacie. Určuje kde sa na stránke budu nachádzať jednotlivé informácie (rozloženie textu). Back-end je jazyk bežiaci na strane servera ktorý vykonáva určité príkazy ktoré mu dáme. Malí príklad back-endu nájdeme práve v pozadí odosielacieho formulára ktorý slúžy na posielanie správ medzi používatelmi. 

# Textový editor
Na začiatok si potrebujeme povedať v čom budeme písať a editovať súbory html a iné... Mne osobne sa najlepšie pracuje  s [Sublime Text ](https://www.sublimetext.com/) najčastejšie ho používam na také menšie menej náročne projekty. Do výberu textového editoru Vám ale nijak nebudem zasahovať je to vaša voľba takže pracujte s tým ktorý vám najviac vyhovuje. Tým že ja budem pracovať so Sublime Textom 3 možno by bolo dobre ak ste ešte v nijakom inom nepracovali si nainštalovali práve tento textoví editor. Ak máte lepší a viete sním pracovať tak sním aj pracujete. Dobre ideme nato takže nainštalujeme si sublime text, pre lepšiu prácu a hlavne pre rýchlejšie písanie kódu si budeme musieť to neho posťahovať nejaké package ktoré nám funkcionalitu samotného textového editora ešte rozšíria. Pre možnosť pridávanie týchto pakagov je potrebne ešte nainštalovať nechutným spôsobom aj [Package Control](https://packagecontrol.io/installation) po ktorom úspešnom nainštalovaný budeme schopný si pridávať všeliaké nové rozšírenia.

Popis nainštalovania Package Controlu:

1. Po úspešnom nainštalovaný si jednoducho skopírujte tento kus žvastu :)

`import urllib.request,os,hashlib; h = '2915d1851351e5ee549c20394736b442' + '8bc59f460fa1548d1514676163dafc88'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)`

2. Spustíme si sublime text kde v jeho hornom menu klikneme na View ďalej na Show Console, následne vám zobrazí konzolu do ktorej nakopírujeme ten žvast. Po nainštalovaní ho jednoducho vypnite a znova zapnite. 

3. Skontrolujeme či bol správne nainštalovaný a to tak že opäť v hornom menu klikneme na Tools a potom na Command Palette.
Zobrazí sa vám male pole na písanie a ak keď doň napíšete Package Control mal by ich vám pozobrazovať. A ak sa vám to nepodarilo urobte to všetko od znova.

4. Teraz si môšte pridať nové package. Znova si klikneme na Tools -> Command Pallette -> napíšeš ( install package ). Po chvíľke sa načítajú všetky môžme package ktoré sa dajú nainštalovať.

Package Control.sublime-settings
CTRL + SHIFT + P, "Package Control Settings - User"
(CMD + SHIFT + P na Macu)

Tento kus kódu tam nakopčím a nainštalujú sa nám všetky potrebne package ktoré si myslím že budeme potrebovať

`{
	"auto_upgrade_last_run": null,
	"installed_packages":
	[
		"AutoFileName",
		"Autoprefixer",
		"ColorHighlighter",
		"CSS Color Converter",
		"DocBlockr",
		"Emmet",
		"Highlight",
		"HTML5",
		"Inc-Dec-Value",
		"JavaScript and jQuery API Completions",
		"LiveStyle",
		"Package Control",
		"PxToEm",
		"SideBarEnhancements",
		"W3CValidators"
	],
	"repositories":
	[
		"https://github.com/Kronuz/ColorHighlighter"
	]
}` 
Doplnkové nastavenia:

Preferences.sublime-settings
CTRL + SHIFT + P, "Settings - User"
(CMD + SHIFT + P na Macu)

`{
	"bold_folder_labels": true,
	"detect_slow_plugins": true,
	"fade_fold_buttons": true,
	"font_size": 14.0,
	"highlight_line": true,
	"highlight_modified_tabs": true,
	"ignored_packages":
	[
		"Vintage"
	],
	"itg_small_tabs": true,
	"line_numbers": true,
	"margin": 2,
	"results_in_dialog": true,
	"sublimelinter_disable":
	[
		"css"
	],
	"word_wrap": true
}`

# Základná štruktúra html dokumentu:
Tak na začiatku je si potrebné povedať že každá naša vytváraná webstránka by mala mať vyčlenení priečinok do ktorého si budeme ukladať jednotlivé html dokumenty. Postupne si v tomto priečinku budeme vytvárať aj súbory s označením css. Každá webstránka by mala obsahovať html súbor z názvom **index.html** Tento súboj je vždy spúšťaný, zobrazovaný ako prvý. Väčšinou súbor index.html slúži ako domovská stránka.

          <!DOCTYPE html>
          <html>
            <head>
	      <title></title>
            </head>
          <body>

          </body>
          </html>

