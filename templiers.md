## Histoire principale

* le problème législatif qui nécessite le soutien des autres coteries est que les templiers veulent faire interdire la numérisation des âmes que les achéronnais sont en train de mettre au point

## Idées diverses

### Demande d'aide pour la demi journée pour un chantier

Un templier en pénitence demande de l'aide pour un chantier manuel épuisant. 
* refuser (car boulot à faire) : il insiste. Il parle au joueur d'expier sa négligence lors de la catastrophe de l'hopital.
* accepter : bonus de réputation templier et pour la coterie où l'on bosse (laquelle?) mais 4 heures perdues + fatigué et éventuellement blessé

* refuser deux fois = toute petite perte de réputation templiers => c'est justifié vu la mission à remplir

=> événement répétable

### Rencontre d'un faux templier

Rencontre d'un homme qui a la croix rouge des templiers sur l'épaule mais se comporte de manière louche => essayer ou pas de le démasquer ?

### Traque d'un déchu

Des frères templiers nous prennent à parti et nous poussent à les aider à chatier un ancien templier qui a renié ses voeux pour devenir un hédoniste. On appelle les traîtres des "déchus". Note : mettre en avant la manière dont les frères se reconnaissent par leur croix et une formule de politesse particulière.

Peut arriver n'importe où. Mais mieux vaut choisir un quartier spécifique pour faciliter la narration. Par exemple celui des hédonistes pour marquer la différence entre les voeux initiaux du déchu et sa nouvelle vie.

Le joueur peut les suivre ou refuser mais si il refuse sa réputation chez les templiers baissera. 

Si il accepte il pourra chosir de : 
* juste monter la garde
* tabasser le déchu
* mutiler le déchu
* tuer le déchu

Si il ne le tue pas un des tepliers s'apprêtera à le faire le joueur pourra alors : 
* ne rien faire
* exiger de l'épargner
* proposer de juste le mutiler
* proposer de le tuer lui-même
* tenter une ruse pour lui permettre de s'enfuir

===> selon le niveau d'altruisme du joueur certaines otpions lui seront fermées.

### Caser des anecdotes basées là dessus :  

    scene bg repas
    "Aujourd'hui c'est jour maigre. Soupe et pain."

    scene bg repas
    "Trois jours par semaine vous avez droit à de la viande au repas."

    scene bg priere
    "Vous assistez à l'office de nuit à 2 heures du matin chaque jour."

    scene bg univ_templiers
    "Vous n'avez pas pu assister au troisième office de la journée. Il ne faudra pas le rater demain."

    scene bg repas
    "Un frère vous lit des versets saints durant le repas." # ajouter des versets et poèmes réels comme "la conscience" de Victor Hugo

    scene bg interieur_basilique
    "« Car de notre vie vous ne voyez que l'écorce qui est par dehors... mais vous ne savez pas les forts commandement qui sont dedans. » (Extrait de la Règle de l'Ordre du Temple)."

    scene bg repas
    "Selon la règle antique de Saint-Benoît vous recevez votre hémine de vin quotidienne."

    scene bg interieur_basilique
    "« Trop parler incite le pêché.» (Extrait de la Règle de l'Ordre du Temple)"

    scene bg interieur_basilique
    "« Il est interdit d'embrasser une femme, quelle qu'elle soit, même sœur ou tante, afin de demeurer perpétuellement devant Dieu avec pure conscience et une vie sûre.» (articles 53 et 6) de la Règle de l'Ordre du Temple)"

    scene bg priere
    "Vous rendez grâce à Dieu pour le jour qui se lève par les psaumes de louanges du Laudes. \nSeigneur, ouvre mes lèvres, et ma bouche publiera ta louange."

    scene bg interieur_basilique
    "Horis peractis undecim\nruit dies in vesperum ;\nsolvamus omnes debitum\nmentis libenter canticum."
    "Labor diurnus transiit\nquo, Christe, nos conduxeras ;\nda iam colonis vineae\npromissa dona gloriae."

    scene bg interieur_basilique
    "Notre Père, qui êtes aux cieux,\nque ton nom soit sanctifié,que ton règne vienne,"
    "que ta volonté soit faite sur la terre comme au ciel.\nDonne-nous aujourd’hui notre pain de ce jour."
    "Pardonne-nous nos offenses, comme nous pardonnons aussi à ceux qui nous ont offensés."
    "Et ne nous laisse pas entrer en tentation mais délivre-nous du Mal. Amen."

## Autres événements typiques (à caser ?)

    # Don d'une épée sacrée
    play music saladinbesiegejerusalem noloop
    "Pour votre dévotion chrétienne fervente et en signe que vos compétences au combat sont reconnues suffisantes, l'ordre vous affecte une épée sacrée bénie par un évèque. Nul doute qu'elle facilitera grandement vos miracles."
    $ situation_.SetValCarac(templiers.Templiers.C_EPEE_SACREE, 1)
    $ AjouterACarac(religion.Religion.C_MIRACLE, 1)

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