Al codi podem trobar el següent:

La interfície **Ability** serveix per no haver d'instanciar directament un tipus d'habilitat concreta i poder abstraure el codi. Els dos mètodes que són obligatoris implementar són:
* **apply(Sloth target)** que serà per aplicar l'habilitat a un peresós, que pot ser amic o enemic, això ve donat per cada comportament concret.
* **apply()** que està pensat per a que en un futur li posem un target de tipus **terreny** que encara no hem implementat.


Les classes de software **HealingAbility, ProjectileAbility, TankAbility, UtilityAbility, MagicAbility** implementen aquestes dues  funcions i han de posar a dins el comportament propi de la seva habilitat.


Hi ha una interfície **Projectile** que té la funció **void applyLogic()** obligatòria d'implementar. Les classes que implementen aquesta interfície tipus **HealingProjectile, BulletProjectile, MagicProjectile** han d'implementar aquesta funció i posar la lògica que ha de seguir el projectil, id est, el moviment que ha de seguir, com ha d'intersecar. L'objectiu és que al final de la trajectòria del projectil obtinguem un TARGET.


Funcionament seqüencial de les habilitats:
1. L'usuari sel·lecciona una habilitat de la UI. Sabem quina habilitat és perquè les tenim guardades dins la classe SLOTH i cada peresós model que trobem al mapa té una variable tipus SLOTH associada.
2. Es crea una instància de Projectile utilitzant el ProjectileFactory. Li passem la id de l'ability i el factory retornarà el projectil que correspon.
3. El projectil recorre la seva trajectòria i acaba en un TARGET. El GameController o el LogicController ha de detectar això i cridar al mètode "apply" de l'habilitat amb el TARGET obtingut.
