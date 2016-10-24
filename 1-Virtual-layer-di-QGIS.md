#prima soluzione:

utilizzando i virtual layer di QGIS

**ragionamento**: i punti non hanno dimensione e quindi non è semplice spezzare una linea secondo dei punti (anche se si trovassero perfettamente sopra la linea), occorre necessariamente un'altra linea o segmento; partendo da questo ragionamento determinerò i punti sulla linea in corrispondenza dei punti di partenza (utilizzando la funzione ClosestPoint) e successivamente genererò un piccolo segmento centrato nel punto appena generato. Fatto ciò, abbiamo la polilinea iniziale e dei piccoli segmenti con cui effettuere lo split.

## # primo step: closestpoint

![vl_closestpoint](https://github.com/pigreco/split_line_to_points/blob/master/Immagine%201.jpg)

```sql
select p.id, ClosestPoint (l.geometry, p.geometry)
from line as l , points as p
```

## # secondo step: segmenti
![segmenti](https://github.com/pigreco/split_line_to_points/blob/master/Immagine%202.jpg)

``` sql
select p.id, make_line( make_point( x(ClosestPoint (l.geometry, p.geometry)),y(ClosestPoint (l.geometry, p.geometry))+100), make_point( x(ClosestPoint (l.geometry, p.geometry)),y(ClosestPoint (l.geometry, p.geometry))-100))
from line as l , points as p
```

## # terzo step: processing - esplodi segmenti

![processing_esplodi](https://github.com/pigreco/split_line_to_points/blob/master/Immagine%203.jpg)

questa fase è propedeutico per la successiva altrimenti lo 'split' non avverrà correttamente.

## # quarto step: processing - divide linea

![processsing split lines with lines](https://github.com/pigreco/split_line_to_points/blob/master/Immagine%204.jpg)

![risultato finale](https://github.com/pigreco/split_line_to_points/blob/master/Immagine%205.jpg)

##risultato finale!!!