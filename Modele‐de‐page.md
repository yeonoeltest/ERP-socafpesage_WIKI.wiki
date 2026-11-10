# Modèle de page

Copier ce plan pour toute nouvelle fonctionnalité. Une page = une fonctionnalité. Préférer les tableaux et les listes courtes aux longs paragraphes.

```markdown
# <Nom de la fonctionnalité>

> Statut : Livré / En cours / En attente · Dernière mise à jour : JJ/MM/AAAA

## Le besoin
Qui en a besoin, pour quoi faire (2 à 4 lignes). Maquettes de référence (identifiants).

## La tâche
Ce qui a été demandé, concrètement (liste courte).

## Comment on l'a fait
- Découpage (composants, store, service) et rôle de chacun
- Le parcours de l'utilisateur, étape par étape
- Les points techniques importants

## Pourquoi ces choix
| Choix | Raison |
| --- | --- |
| … | … |

## Écarts avec la maquette
| Maquette | Réalisation | Raison |
| --- | --- | --- |

## Contrats utilisés
| Route | Usage |
| --- | --- |

## Fichiers
`features/<…>/` : liste des fichiers principaux et leur rôle.

## Tests
Ce qui est couvert.

## Pièges rencontrés
| Symptôme | Cause | Solution |
| --- | --- | --- |

## Reste à faire
- …
```

**Règles d'écriture** : phrases courtes ; noms de fichiers, routes et codes entre accents graves ; toujours dire **pourquoi** quand un choix n'est pas évident ; ne jamais copier de secret, de jeton ni de donnée personnelle réelle.