Miért ezt a témát választottuk? A családom(Kis István Gergő) egyik tagja szeret különleges növényeket termeszteni otthon. Panaszkodott, hogy nehéz neki folyamatosan figyelni atalajnedvességet, a szoba hőmérsékletét illetve a páratartalmat. Innen jött az ötlet, hogy csináljunk egy autómata öntözőrendszert ami figyeli a talajnedvességet, a hőmrésékletet és a páratartalmat.

Elöszőr is beszereztük a hozzávaló eszközöket. Elsőnek a legfontosabbat magát a Raspberry-t. A választásunk egy Pi 4 B-re esett, mert találtunk egy jó áron beszerezhető modelt. Utána következett a különböző szenzorok és kábelek beszerzése. A szenzorokat Ebay-en, míg a kábeleket helyik elektornikai üzlekteben vásároltuk meg. A legutolsó lépésként megvásároltuk a szükséges vízpumpát, ezt a Vaterán keresztül szereztük be.

Következő lépés a pumpa elkészítése. A pumpa alapból nem rendelkezett áramellátással csak 2 vezeték volt rajta. Mivel tudtuk, hogy a pumpának 5 volt feszültségre van szüksége ezért ennek ellátására egy régi, nem működő egeret használtunk, vagyis annak az USB csatlakozó részét. A pumpa pozitív kábelét összeforrasztottuk az USB pozitív végével. Majd mind két egység negatív részét bekötöttük a relébe.

Kevetkező lépés a szenzorok bekötése és a megfelelő szoftver megírása. //Nedvesség-érzékelő 
Elsőnek a talajnedvesség-érzékelő bekötését csináltuk meg //Hőmérésklet és páratartalom

# Python script letöltése és használata
A projekt 3 darab Python scriptből áll (web_plants.py, auto_water.py, water.py). Ehhez szükségeltetik a **Python3**, a **pip**, **RPi.GPIO modul**, **flank webserver**, **psutil modul**
Ezenkívül a "template/main.html" fájl írja le a webserver tartalmát.

`sudo apt install python3`
`sudo apt install pip` vagy `sudo apt install pip3`
`sudo python3 -m pip install RPi.GPIO`
`python3.4 -m pip install flask $> python3.4 -m pip install psutil`

### water.py

A water.py tartalmazza a hardverekkel (érzékelőkkel) összekötött algoritmusokat.
Az alábbi definíciókat tartalmazza:
* get_last_watered()
A "last_watered.txt" fájlból szerzi meg az adatokat, hogy mikor volt utoljára megöntözve a növény.
* get_status(pin)
A vízszenzor állapotát tudjuk lekérdezni.
* init_output(pin)
Egy adott pin-en lévő eszközt tudunk inicializálni (kimeneti)
* auto_water(delay, pumpa_pin, viz_szenzor_pin)
Az automatikus pumpálás algoritmusa
* pump_on(pumpa_pin, delay)
A pumpa megfelelő működtetése (1 másodpercnyi löketre van állítva)

### auto_water.py

Flank-el meghívja az auto_watert

### web_plants.py

Itt zajlik le a webserver és a hardverek közti kommunikáció
* template()
Az alap template deklarálása (cím, idő, stb..).
* check_last_watered()
A "water.py" fájlból kérdezi le az utoljára meglocsolt állapotot, és adja vissza a webszervernek.
* action()
A vízérzékelő szenzor állapotát kérdezi le, és írja ki a webszerverre.
* action2()
A pumpára ad ki egy egyszeri jelet.
* auto_water(toggle)
Az "auto_water.py" process-t fogja végrehajtani, itt kezelődik a folyamat, és annak megszakítása (ki-, és bekapcsolása is)

//Twitter-bot Ennek az elkészítéséhez regisztráltunk egy e-mail fiókot illetve egy Twitter fiókot ontozo_bot néven. Ezután létrehoztunk egy fejlesztői fiókot is Twitteren. Majd a Raspberrye telepítettük a **tweepy** Python csomagot. Ez biztosítja a kommunikációt a Twitterrel.
`sudo python3 -m pip install tweepy`