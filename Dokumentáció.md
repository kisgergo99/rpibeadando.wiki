# Pár szó a projektről
Miért ezt a témát választottuk? A családom(Kis István Gergő) egyik tagja szeret különleges növényeket termeszteni otthon. Panaszkodott, hogy nehéz neki folyamatosan figyelni atalajnedvességet, a szoba hőmérsékletét illetve a páratartalmat. Innen jött az ötlet, hogy csináljunk egy autómata öntözőrendszert ami figyeli a talajnedvességet, a hőmrésékletet és a páratartalmat.

Elöszőr is beszereztük a hozzávaló eszközöket. Elsőnek a legfontosabbat magát a Raspberry-t. A választásunk egy Pi 4 B-re esett, mert találtunk egy jó áron beszerezhető modelt. Utána következett a különböző szenzorok és kábelek beszerzése. A szenzorokat Ebay-en, míg a kábeleket helyik elektornikai üzlekteben vásároltuk meg. A legutolsó lépésként megvásároltuk a szükséges vízpumpát, ezt a Vaterán keresztül szereztük be.

Következő lépés a pumpa elkészítése. A pumpa alapból nem rendelkezett áramellátással csak 2 vezeték volt rajta. Mivel tudtuk, hogy a pumpának 5 volt feszültségre van szüksége ezért ennek ellátására egy régi, nem működő egeret használtunk, vagyis annak az USB csatlakozó részét. A pumpa pozitív kábelét összeforrasztottuk az USB pozitív végével. Majd mind két egység negatív részét bekötöttük a relébe.

Kevetkező lépés a szenzorok bekötése és a megfelelő szoftver megírása. //Nedvesség-érzékelő 
Elsőnek a talajnedvesség-érzékelő bekötését csináltuk meg //Hőmérésklet és páratartalom

# Érzékelők csatlakoztatása
A GPIO elrendezését követve:

![GPIO_Abra](http://www.kepfeltoltes.eu/images/2020/01/22/666GPIO.jpg)

* Vízérzékelő - csatlakoztasd a pozitív vezetéket a vízérzékelőtől a 2. tűhöz, a negatív vezetéket pedig a 6. tűhöz. Csatlakoztasd a jelvezetéket (sárga) a 8. tűhöz.

* Relé - Csatlakoztasd a pozitív vezetéket a 7. érintkezőből az IN1-hez a relé táblán. Csatlakoztasd a 2. érintkezőt a VCC-hez és az 5. érintkezőt a GND-hez a relé táblán.

* Szivattyú - Csatlakoztassa a szivattyút egy áramforráshoz, vezesd a fekete földelő vezetéket az 1. relé modul B és C rései között (amikor az RPi 0v LOW jelet küld az 1. pólusra, ez bezárja a szivattyút bekapcsoló áramkört).

* Igény esetén Hőmérő és Páratartalomérzékelő - 5V, GND, Signal


# Python script letöltése és használata
A projekt 3 darab Python scriptből áll (web_plants.py, auto_water.py, water.py). Ehhez szükségeltetik a **Python3**, **pip**, **RPi.GPIO modul**, **flask webserver**, **psutil modul** <br>
Ezenkívül a "template/main.html" fájl írja le a webserver tartalmát.
<br><br>
`sudo apt install python3`<br>
`sudo apt install pip` vagy `sudo apt install pip3`<br>
`sudo python3 -m pip install RPi.GPIO`<br>
`python3.4 -m pip install flask $> python3.4 -m pip install psutil`<br>
<br>

<br>
### water.py

A water.py tartalmazza a hardverekkel (érzékelőkkel) összekötött algoritmusokat.
Az alábbi definíciókat tartalmazza:<br>
* `get_last_watered()`<br>
A "last_watered.txt" fájlból szerzi meg az adatokat, hogy mikor volt utoljára megöntözve a növény.<br>
* `get_status(pin)`<br>
A vízszenzor állapotát tudjuk lekérdezni.<br>
* `init_output(pin)`<br>
Egy adott pin-en lévő eszközt tudunk inicializálni (kimeneti)<br>
* `auto_water(delay, pumpa_pin, viz_szenzor_pin)`<br>
Az automatikus pumpálás algoritmusa<br>
* `pump_on(pumpa_pin, delay)`<br>
A pumpa megfelelő működtetése (1 másodpercnyi löketre van állítva)<br>

### auto_water.py

Flask-el meghívja az auto_watert

### web_plants.py

Itt zajlik le a webserver és a hardverek közti kommunikáció<br>
* `template()`<br>
Az alap template deklarálása (cím, idő, stb..).<br>
* `check_last_watered()`<br>
A "water.py" fájlból kérdezi le az utoljára meglocsolt állapotot, és adja vissza a webszervernek.<br>
* `action()`<br>
A vízérzékelő szenzor állapotát kérdezi le, és írja ki a webszerverre.<br>
* `action2()`<br>
A pumpára ad ki egy egyszeri jelet.<br>
* `auto_water(toggle)`<br>
Az "auto_water.py" process-t fogja végrehajtani, itt kezelődik a folyamat, és annak megszakítása (ki-, és bekapcsolása is)<br><br>
Az utolsó sorban pedig módosítsd át a webszerver címét, a Raspberry Pi IP címére (ha nem szeretnéd Lokálisan használni).<br>
`if __name__ == "__main__":
    app.run(host='0.0.0.0', port=80, debug=True)`

<br><br>

Ha ezeket a fájlokat megfelelően elhelyeztük, és a szenzorok is be vannak építve, akkor már csak indítani kell a scripteket.
<br>
`cd <ut_a_projekthez>` <br>
`sudo python3 web_plants.py`

<br><br>
![Flask-webserver](http://www.kepfeltoltes.eu/images/2020/01/22/696Screen_Shot_2020_01_22.png)

# Automatikus webszerver indulás, a rendszer indításakor

Végül ha szeretnéd, hogy a webhely automatikusan elinduljon: Ez megtehető egy cronjob nevű eszközzel, amely regisztrálja a webhelyt indítási parancsként.

`sudo crontab -e`

Ezzel megjelenik egy szövegszerkesztő. Adj hozzá egy sort, amely így szól (és ügyelj arra, hogy egy üres sort hagyj lent):

`@reboot cd <ut_a_projekthez>; sudo python3 web_plants.py`

Amikor újraindítod a Pi-t, automatikusan el kell indítania a szervert.

### Twitter-bot <br>
Ennek az elkészítéséhez regisztráltunk egy e-mail fiókot illetve egy Twitter fiókot ontozo_bot néven. Ezután létrehoztunk egy fejlesztői fiókot is Twitteren. Majd a Raspberrye telepítettük a **tweepy** Python csomagot. Ez biztosítja a kommunikációt a Twitterrel. (Ez a config megtalálható a "water.py" scriptben)<br>
Telepítsd a "tweety"-t:<br>
`sudo python3 -m pip install tweepy` <br>

És a "water.py" fájl elején található beállításokat állítsd át a sajátodéra:<br>
* apiKey: "XXXXXXXXXXXXXX"
* apiSecret: "XXXXXXXXXXXXXX"
* accessToken: "XXXXXXXXXXXXXX"
* accessTokenSecret: "XXXXXXXXXXXXXX"
