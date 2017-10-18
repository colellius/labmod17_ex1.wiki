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

* per realizzare le sporgenze laterali ho utilizzato **faces select** 

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/6.JPG)

* con il comando **extrude** ho realizzato le sporgenze

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/7.JPG)

* sono passata alla modellazione dei vertici tramite **vertices select** e con il comando **connect** 

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/8.JPG)

* ho utilizzato il comando **select edges** sulla porzione laterale della sporgenza e li ho rimossi con **remove**

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/9.JPG)

* per rendere meno "morbide" le sporgenze ho utilizzato **vertices select** e **connect** per ricreare diversi edges che ridefinissero la sporgenza laterale

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/10.JPG)

* infine per realizzare l'interrutore ho selezionato la faccia con **select faces** e applicato **inset** e, sulla piccola porzione creata, **extrude**

### Secondo componente

* per la realizzazione del secondo componente, ovvero la parte superiore della torcia, ho iniziato con **create cylinder**, ho creato quindi un cilindro che avesse la stessa dimensione della parte superiore del componente precedentemente realizzato e utilizzando il comando **snaps toggle** e **move** l'ho posizionato in alto. 

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/11.JPG)
![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/12.JPG)

* **right clic**, **convert to editable poly** e ho selezionato il cilindro con **polygon select** e con il comando **extrude** ho creato uno spessore 
* con **faces select** ho selezionato la faccia superiore e quella inferiore e le ho eliminate con **remove**

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/13.JPG)

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/14.JPG)

![](https://github.com/colellius/labmod17_ex1/blob/79b2d1209dc02ab8cb2a92bd09dd9be10b6c6382/img/tutorial/15.JPG)














