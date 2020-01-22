Miért ezt a témát választottuk?
A családom(Kis István Gergő) egyik tagja szeret különleges növényeket termeszteni otthon. Panaszkodott, hogy nehéz neki folyamatosan figyelni atalajnedvességet, a szoba hőmérsékletét illetve a páratartalmat. Innen jött az ötlet, hogy csináljunk egy autómata öntözőrendszert ami figyeli a talajnedvességet, a hőmrésékletet és a páratartalmat.

Elöszőr is beszereztük a hozzávaló eszközöket.
Elsőnek a legfontosabbat magát a Raspberry-t. A választásunk egy Pi 4 B-re esett, mert találtunk egy jó áron beszerezhető modelt. Utána következett a különböző szenzorok és kábelek beszerzése. A szenzorokat Ebay-en, míg a kábeleket helyik elektornikai üzlekteben vásároltuk meg. A legutolsó lépésként megvásároltuk a szükséges vízpumpát, ezt a Vaterán keresztül szereztük be.

Következő lépés a pumpa elkészítése.
A pumpa alapból nem rendelkezett áramellátással csak 2 vezeték volt rajta. Mivel tudtuk, hogy a pumpának 5 volt feszültségre van szüksége ezért ennek ellátására egy régi, nem működő egeret használtunk, vagyis annak az USB csatlakozó részét. A pumpa pozitív kábelét összeforrasztottuk az USB pozitív végével. Majd mind két egység negatív részét bekötöttük a relébe.

Kevetkező lépés a szenzorok bekötése és a megfelelő szoftver megírása.
//Nedvesség-érzékelő
Elsőnek a talajnedvesség-érzékelő bekötését csináltuk meg 
//Hőmérésklet és páratartalom

//Adatbázis

//Twitter-bot
Ennek az elkészítéséhez regisztráltunk egy e-mail fiókot illetve egy Twitter fiókot ontozo_bot néven. Ezután létrehoztunk egy fejlesztői fiókot is Twitteren. Majd a Raspberrye telepítettük a tweepy Python csomagot. Ez biztosítja a kommunikációt a Twitterrel. 


