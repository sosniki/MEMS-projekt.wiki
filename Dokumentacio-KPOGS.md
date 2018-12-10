Az általunk választott feladat a **„Kő, papír, olló, gyík, Spock”** című játék leképezése volt Raspberry Pi 3 környezetben.
A megoldó algoritmus természetesen python nyelven lett megvalósítva.
Munkánk során foglalkoztunk még Sense HAT érzékelővel, azon belül a beépített accelometerrel (gyorsulásmérő).

**Kulcsszavak: kő, papír, olló, játék, python programozás, gyorsulásmérő, érzékelő**

Beadandónk során a játék grafikus kijelzőn való megvalósítása volt a cél, a beépített gyorsulásmérő használatával.
Ahhoz, hogy ne kelljen külön kijelző beszerzésével foglalkozni a Raspberry működéséhez, ezért VNC szerverrel a laptophoz kapcsoltuk. A kapcsolat létrejöttéhez a laptopról osztunk internetet a Raspberrynek és a kapott cím alapján, amit a gép oszt neki, az alapján lehet összekötni a két gépet, amit VNC Viewer használatával lehet megvalósítani.

A program bemenetének leírása, azon belül a menetszámok 1.1 alfejezetben látható, míg a játékosadatokat az 1.2-ben fejtettük ki. Maga a folyamat a 2. fejezetben, illetve az eredménykiírás a 3. fejezetben található meg leírva.

# 1.fejezet - Bemenet
### 1.1.alfejezet - Menetbeállítás
A program nagy része egyetlen egy ciklusban fut le. A „k” segédváltozóval beállítható, hogy egy játék hány menetből álljon. Jelenleg 3-ra állítottuk, de ez tetszőlegesen változtatható.
### 1.2.alfejezet - Játékosok
A programban még egy ciklus van „j” segédváltozóval, ami a játékosok számával egyenlő. Ez ebben az esetben fixen 2 ember.
A mintákkal kapcsolatban érdemes megjegyezni, hogy egyesével vannak megadva, ráadásul két különböző színnel, első játékos kék színnel, a második viszont pirossal azért, hogy könnyebben meg lehessen különböztetni őket egymástól a játék során.
# 2.fejezet - Folyamat
A mintákat számokhoz rendeltük, amiket az előre definiált random függvénnyel választunk ki, hogy ki milyen ábrát játszik majd meg a menet során. Ez a "random" a gyorsulásmérőhöz van kötve, tehát, amikor rázzák, akkor indul el a véletlenszám generálás.
# 3.fejezet - Eredmény
A fő cikluson kívül a legvégén kerül kiíratásra a végleges eredmény a ledek segítségével, valamint e-mailben is értesülünk az aktuális játék végkimeneteléről.

