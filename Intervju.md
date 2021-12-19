# 🌫️Aplikacija za popisivanje plina 📝
Aplikacija će se sastojati iz Admin panela i User panela. 
***

Admin bi trebao biti Sarajevo-gas koji će moći vidjeti sve rute u Kantonu Sarajevo za popisivanje i sva brojila potrošača plina. Također će imati pristup bazi podataka kako bi mogli vidjeti prethodno očitano stanje potrošača. Tako će znati koji potrošači imaju duga i koliki je dug, poslati im obavijest o tome, a također će od Usera odnosno potrošača dobijati mjesečna očitanja sa njihovih brojila.

***

User panel funkcioniše na način da svaki user predstavlja jedno brojilo, a svaki mjesec user šalje očitanje sa svoj brojila, to jeste pročita i pošalje cifre na brojilu. Također bi bilo dobro da se omogući da u tu formu koju budu slali za očitavanje plina, dodaju i sliku kao dokaz. Nakon toga Admin odobrava ta očitanja, računa razliku između prethodnog i tekućeg mjeseca (te podatke za prethodni mjesec povlači iz baze), pravi račun, te ga šalje korisniku/potrošaču. Useri mogu vidjeti prethodna očitanja za samo svoje brojilo, tako da mogu pratiti svoju potrošnju. Postojat će i opcija print file koja će nakon što user dobije račun od Sarajevo-gasa pretvoriti ga u pdf, odnosno samo taj broj koji predstavlja račun za tekući mjesec i možda postojeći dug pretvara u pdf file koji korisnik može isprintati i uplatiti u pošti.
***

Ukoliko se desi da neka od brojila ostanu neočitana, to jeste neki od usera ne pošalju podatke za tekući mjesec, na teren trebaju izaći popisivači plina i popisati nedostajuća brojila, odnosno unjeti u aplikaciju te podatke umjesto njih. Tako da nisam sigurna koju ulogu trebaju imati popisivači, oni nisu admini ali nisu ni obični useri jer će imati uvid u više brojila ali samo u ona brojila koja su prazna odnosno koja treba očitati. 