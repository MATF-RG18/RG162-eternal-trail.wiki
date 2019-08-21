## Novo u šestom commit-u:
* mehanizam kolizija je dorađen, sada se detektuju kolizije i sa sferama na stazi
* dodati su novi šabloni prepreka na stazi sa raznovrsnijim preprekama
* u igru je ubačen darkness_mode: kada igrač skupi crnu sferu ovaj mod se aktivira i otežava 
  igru tako što zamrači sliku na određeno vreme
* pored prethodnog moda dodat je i ghost_mode: kada igrač skupi plavu sferu dobija sposobnost prolaska
  kroz prepreke
* za oba pomenuta moda implementiran je tajmer u vidu bara koji predstavlja preostalo vreme do isteka moda
* u igru su uvedeni životi: igrač na početku dobija tri života i igra traje dokle god igrač ne izgubi sva
  tri života
* implementiran je mehanizam za računanje skora: skor predstavlja broj uspešno izbegnutih prepreka
* takođe, implementiran je i način za čuvanje najboljeg skora
* dodata je funkcija za ispis trenutnog skora na ekran, kao i funkcija za ispis preostalog broja života
* uvedeno je završno stanje igre u vidu funkcije koja se poziva kada igrač izgubi sve živote,
  tada se ispisuju obređene informacije na ekran i igra se završava
* uveden je taster za restart igre
* poboljšano je random generisanje brojeva tako da igra dobije na dinamici
* otklonjen je bag koji nastaje prilikom pritiska na taster "b", sada igra ne može da se nastavi nakon
  izgubljena sva tri života
* matrice koje se koriste za detekciju kolizija su sada čitkije
* napisan je Makefile

Ovim commit-om projekat je završen :slightly_smiling_face: 



![et6](https://github.com/MATF-RG18/RG162-eternal-trail/blob/master/Screenshots/et6.gif)