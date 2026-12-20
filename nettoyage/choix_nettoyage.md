# Choix de nettoyage — données Festival de Cannes

Fichier brut : 7128 films (1946-2026). Fichier propre : 7128 films, toutes les lignes conservées.
Périmètre de l'analyse principale (longs métrages, première présentation) : 5141 films.

## 1. Nationalité
- Constat : la nationalité du réalisateur n'est pas toujours renseignée, et certains réalisateurs ont plusieurs pays.
- Chiffres : 77 films dont le premier réalisateur a plusieurs pays ; 33 premiers réalisateurs d'origine inconnue (« ? ») ; 85 films sans réalisateur.
- Décision : on retient le premier pays du premier réalisateur crédité. 1032 films (14 %) sont classés « Inconnue ».

## 2. Sélections et format
- Constat : certains noms de sélection sont écrits de deux façons (« Longs Métrages » / « Longs métrages »…).
- Chiffres : 4 variantes corrigées, sur 1590 films ; 25 sections après uniformisation.
- Décision : le site ne donne pas la durée de façon fiable, le format est déduit de la section. 1784 films (25 %) sont des courts métrages (compétition courts métrages, Cinéfondation, La Cinef). Limite : un court présenté dans une autre section est compté comme long.

## 3. Doublons
- Constat : des films reviennent en version restaurée, avec une url différente (ex. Gilda, 1946 puis 2024).
- Chiffres : 186 films présentés plusieurs fois (390 lignes), soit 204 re-présentations ; 6924 films uniques.
- Décision : toutes les lignes sont gardées ; la plus ancienne est marquée « première présentation ». Les films sont reconnus par titre + premier réalisateur, sans accents ni ponctuation.

## 4. Synopsis
- Constat : 58 % des films ont un synopsis sur le site, mais seulement 18 % avant 1990 (après récupération).
- Chiffres : 4152 synopsis d'origine ; 93 récupérés sur une autre présentation du même film ; 2883 films sans synopsis.
- Décision : colonnes `a_synopsis` et `synopsis_source`. Les analyses fondées sur le synopsis portent surtout sur les films récents.

## 5. Palme d'or
- Constat : la « Palme d'or du court métrage » et la « Palme d'or spéciale » sont d'autres prix ; avant 1955 et de 1964 à 1974, la récompense suprême s'appelait « Grand Prix ».
- Chiffres : 66 Palmes d'or ; 97 récompenses suprêmes en incluant le Grand Prix historique.
- Décision : deux colonnes, `palme_or` et `recompense_supreme` (à valider avec Yecin).
