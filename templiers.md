### Caser des anecdotes basées là dessus :  

label evtRien_Templiers_1:
    scene bg repas
    "Aujourd'hui c'est jour maigre. Soupe et pain."
    jump fin_cycle

label evtRien_Templiers_2:
    scene bg repas
    "Trois jours par semaine vous avez droit à de la viande au repas."
    jump fin_cycle

label evtRien_Templiers_3:
    scene bg priere
    "Vous assistez à l'office de nuit à 2 heures du matin chaque jour."
    jump fin_cycle

label evtRien_Templiers_4:
    scene bg univ_templiers
    "Vous n'avez pas pu assister au troisième office de la journée. Il ne faudra pas le rater demain."
    jump fin_cycle

label evtRien_Templiers_5:
    scene bg repas
    "Un frère vous lit des versets saints durant le repas." # ajouter des versets et poèmes réels comme "la conscience" de Victor Hugo
    jump fin_cycle

label evtRien_Templiers_6:
    scene bg interieur_basilique
    "« Car de notre vie vous ne voyez que l'écorce qui est par dehors... mais vous ne savez pas les forts commandement qui sont dedans. » (Extrait de la Règle de l'Ordre du Temple)."
    jump fin_cycle

label evtRien_Templiers_7:
    scene bg repas
    "Selon la règle antique de Saint-Benoît vous recevez votre hémine de vin quotidienne."
    jump fin_cycle

label evtRien_Templiers_8:
    scene bg interieur_basilique
    "« Trop parler incite le pêché.» (Extrait de la Règle de l'Ordre du Temple)"
    jump fin_cycle

label evtRien_Templiers_9:
    scene bg interieur_basilique
    "« Il est interdit d'embrasser une femme, quelle qu'elle soit, même sœur ou tante, afin de demeurer perpétuellement devant Dieu avec pure conscience et une vie sûre.» (articles 53 et 6) de la Règle de l'Ordre du Temple)"
    jump fin_cycle

label evtRien_Templiers_10:
    scene bg priere
    "Vous rendez grâce à Dieu pour le jour qui se lève par les psaumes de louanges du Laudes. \nSeigneur, ouvre mes lèvres, et ma bouche publiera ta louange."
    jump fin_cycle

label evtRien_Templiers_11:
    scene bg interieur_basilique
    "Horis peractis undecim\nruit dies in vesperum ;\nsolvamus omnes debitum\nmentis libenter canticum."
    "Labor diurnus transiit\nquo, Christe, nos conduxeras ;\nda iam colonis vineae\npromissa dona gloriae."
    jump fin_cycle

label evtRien_Templiers_12:
    scene bg interieur_basilique
    "Notre Père, qui êtes aux cieux,\nque ton nom soit sanctifié,que ton règne vienne,"
    "que ta volonté soit faite sur la terre comme au ciel.\nDonne-nous aujourd’hui notre pain de ce jour."
    "Pardonne-nous nos offenses, comme nous pardonnons aussi à ceux qui nous ont offensés."
    "Et ne nous laisse pas entrer en tentation mais délivre-nous du Mal. Amen."
    jump fin_cycle

label templiersDonEpeeSacree:
    # Don d'une épée sacrée
    play music saladinbesiegejerusalem noloop
    "Pour votre dévotion chrétienne fervente et en signe que vos compétences au combat sont reconnues suffisantes, l'ordre vous affecte une épée sacrée bénie par un évèque. Nul doute qu'elle facilitera grandement vos miracles."
    $ situation_.SetValCarac(templiers.Templiers.C_EPEE_SACREE, 1)
    $ AjouterACarac(religion.Religion.C_MIRACLE, 1)
    jump fin_cycle

label templiersGrandeCeremonie:
    play music tedonimum noloop
    # "Grande cérémonie => A FAIRE transférer ça dans un fichier d'événements chrétiens
    "Vous assistez aux offices de pâques. La cérémonie est si parfaite que vous en êtes très affecté, comme si vous étiez purifié de vos péchés."
    if random.uniform(0, 1.0) < 0.2:
        $ AjouterACarac(trait.Altruisme.NOM, 1)
    if random.uniform(0, 1.0) < 0.2:
        $ AjouterACarac(trait.Franchise.NOM, 1)
    if random.uniform(0, 1.0) < 0.2:
        $ AjouterACarac(trait.Sincerite.NOM, 1)
    if random.uniform(0, 1.0) < 0.2:
        $ RetirerACarac(trait.Ascetisme.NOM, 1)
    if random.uniform(0, 1.0) < 0.2:
        $ RetirerACarac(trait.Cupidite.NOM, 1)
    if random.uniform(0, 1.0) < 0.2:
        $ RetirerACarac(trait.Sexualite.NOM, 1)
    jump fin_cycle