# EX_1
## Modellazione di una torcia elettrica
### Primo componente

* Per cominciare ho impostato le immagini di riferimento

* Ho creato un cilindro con **create cylinder** e cliccando con il tasto destro ho utilizzato il comando **convert to editable poly**

![](https://github.com/colellius/labmod17_ex1/blob/master/img/tutorial/2.JPG)

* con il comando **select edges** ho selezionato la parte superiore, ho spostato con il comando **move** gli edges superiori lungo l'**asse z** verso l'alto

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/3.JPG)

* ho utilizzato il comando **uniform scale** sugli edges superiori precedentemente spostati per modificare la geometria della parte alta del cilindro per renderla più simile all'oggetto di riferimento

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/4.JPG)

* sempre attraverso il comando **select edges** ho selezionato gli edges inferiori e li ho rimpiccioliti con **uniform scale** 

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/5.JPG)

* per realizzare le sporgenze laterali ho agito sulla geometria spostando edges e vertici per rendere la geometria più simile alle immagini di riferimento

### Parte superiore
* per realizzare la parte superiore della torcia ho selezionato la faccia superiore del cilindro, **inset** selezionato le facce piccole appena create e **extrude**, infine per svasare il cilindro ho selezionato i due bordi delle facce appena estruse e le ho ingrandite con il comando **uniform scale**

* infine per realizzare l'interrutore ho selezionato la faccia con **select faces** e applicato **inset** e, sulla piccola porzione creata, **extrude**


### Secondo componente
* Per realizzare l'interruttore ho creato una **box** con abbastanza loop da permettermi di modificarla adeguatamente, ho lavorato sugli edges con il comando **move** in modo da creare l'effetto raffigurato nelle immagini di riferimento.

* Ho unito l'interruttore al corpo della torcia, aiutandomi con lo **snap toggle**















