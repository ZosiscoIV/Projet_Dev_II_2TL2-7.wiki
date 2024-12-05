Les tests réalisés couvrent les principales fonctionnalités de la classe Commande :

[Lien du Excel](https://github.com/ZosiscoIV/Projet_Dev_II_2TL2-7/blob/main/test/valid_A.xlsx)

[Lien des tests](https://github.com/ZosiscoIV/Projet_Dev_II_2TL2-7/blob/main/test/valid_A.py)

[Lien de la Class](https://github.com/ZosiscoIV/Projet_Dev_II_2TL2-7/blob/main/src/commande.py)

## Création d’une commande

Confirme que l’état initial de la commande est correctement défini ("C" pour Commandée ou "P" pour Prête`).
## Incrément du compteur

Vérifie que chaque commande a un numéro unique grâce au compteur.
Le compteur est réinitialisé au début des tests pour éviter des valeurs incohérentes.
## Changement d’état de la commande

Vérifie que les transitions d’état sont bien contrôlées (uniquement entre "C" et "P").
Gère les erreurs lorsque des états invalides sont définis (comme des nombres, des caractères spéciaux ou des valeurs vides).
## Ajout de plats à une commande

Teste que seuls des objets de type Plat peuvent être ajoutés à une commande.
Vérifie que les plats ajoutés sont correctement enregistrés dans la liste.
## Retrait de plats par index

Vérifie que les plats peuvent être retirés à partir d’un index valide.
Gère les erreurs pour des indices en dehors des limites ou des indices invalides (comme un nombre négatif).


L'éxécution de ces tests me donne un code coverage de 100% dans ma classe commande :

![image](https://github.com/user-attachments/assets/6d3781cb-e7bb-4e06-8a39-3296bd294058)

Cela permet d'avoir une idée de si tout les cas sont prit en compte ou si certaines partie ne sont pas testée mais 100% ne signifie pas que tout les cas ont été envisagés pour autant.
