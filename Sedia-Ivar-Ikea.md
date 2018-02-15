##  **MODELLAZIONE SEDIA IVAR - IKEA**
##  **Modellazione fianco**
* **Creare un parallelepipedo di partenza**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/1Creare%20Parallelepipedo.png!
* **Aggiungere i loop necessari per creare i fori circolari**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/2AggiuntaLoopPerForo.png!
* **Selezionare il quadrato ottenuto e applicare il comando Inset**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/3ComandoInset.png!
* **Eliminare la superficie ottenuta, selezionare il bordo e dal pannello Loop Tools selezionare Circle**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/4TrasformazioneLoopInCircle.png!
* **Con il comando Bridge creare il collegamento tra il foro di entrata e quello di uscita**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/5Canc%2BBridge.png!
* **Lateralmente creare i due fori per i pezzi orizzontali della sedia**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/6ForiPerPezziOrizzontali.png!
* **Con il comando Clone creare una copia dell'oggetto**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/7Copia.png!
* **Con il comando Bridge unire le due parti**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/8Bridge.png!
* **Con Shif+Move allungare la parte superiore di un lato per creare lo schienale e inclinarla leggermente**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/9AllungoEInclino.png!
* **Aggiungere Loop e con il movimento dei vetrici creare la forma per i fori di incastro nel lato interno**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/10LoopEMovimentoVertici.png!
* **Con il comando Extrude estrudere i le superfici create verso l'interno (valore -2,0)**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/11EstrudoIFori.png!
* **Creare il foro circolare all'interno del foro più alto con il metodo precedentemente illustrato**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/12CreoForoCircolare.png!
* **Nel pezzo orizzontale precedentemente realizzato creare due fori circolare rispettivamente alle sue estremità**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/13ForiPezzoOrizzontale.png!
* **All'interno dei due fori circolari creare dei binari per la vite nella parte rivolta verso il basso aggiungendo due Loop ed estrudendo (comando Extrude) le superfici ottenute verso l'interno**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/14BinarioPerVite.png!
* **Applicare quindi Mirror sul pezzo ottenuto lungo l'asse Y e copiarlo per ottenere i due elementi portanti della sedia**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/15Specchio.png!
## **Modellare supporti della base e schienale**
* **Creare un parallelepipedo orizzontale tra i due elementi della sedia**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/16Parallelepipedo.png!
* **Selezionare il bordo più piccolo del parallelepipedo e con il comando Inset creare un offset come base per la realizzazione dell'elemento di incastro e modificare con spostamento e aggiunta di Vertex quindi con il comando Extrude estrudere verso l'esterno (valore 2,0), aggiungere Loop di supporto e creare il foro circolare**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/17ComandoInset.png!
* **Applicare Mirror all'elemento sporgente lungo l'asse Y e copiarlo della parte opposta**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/19ComandoSpecchio.png!
* **Con il comando Clone copiare l'elemento appena ottenuto**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/20Copia.png!
* **Copiare nuovamente l'elemento e aggiungere Loop centrali per ottenere la curvatura dello schienale attraverso il comando Move**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/21CopiaInserimentoLoopEMove.png!
* **Copiare l'elemento ottenuto**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/22Copia.png!
## **Creare Vite 104321**
* **Creare una Helix con 23 Turns**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/23Helix.png!
* **Con il comando Extrude (valore 3,00) estrudere la spirale creata**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/24Extrude.png!
* **Selezionare i due Edge alle estremità e collegarli con il comando Bridge**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/25BridgeEstremi.png!
* **Selezionare i due bordi alle estremità e tramite il comando Align allinearli all'asse Z**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/26Align.png!
* **Selezionare le superfici della parte di spirale interessata**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/27SelezioneSpirale.png!
* **Con il comando Bevel estrudere la parte selezionata (Local normal - valore 1,0 - valore -1,0**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/28ComandoBevel.png!
* **Allungare l'estremità superiore selezionando il bordo con Shift+Move**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/29AllungoConShift%2BMove.png!
* **Una volta allungata la parte finale modificarla con il comando Scale**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/30ModificoCimaConScale.png!
* **Selezionando il bordo con Shift+Scale inizio a chiudere la superficie**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/31Chiudo.png!
* **Nella parte centrale, per creare il foro, modificare la quantità e posizione dei Loop per ottenere la forma desiderata**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/32ModificoFormaTogliendoLoopECollegandoIVertici.png!
* **Nella struttura di Edges interna applicare il comando Crease (valore 1,0) per mantenere la squadratura**
!https://github.com/deboramandala19/labmod17_ex2/blob/master/img/tutorial/33EstrudoLaFormaEUsoCreaseA1negliEdge.png!