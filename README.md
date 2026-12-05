# Sécurisation d'un environnement Active Directory

Lab réalisé sur **Windows Server 2025** (domaine de test `nexus360.lab`, données fictives) : identités, moindre privilège et habilitations.

## Objectif

Partir d'un annuaire qui a accumulé de la dette (comptes trop privilégiés, droits mal posés), construire un modèle d'habilitations propre, puis prouver par un audit que la situation s'est améliorée.

## Ce que j'ai mis en place

**Modèle AGDLP** : utilisateurs, puis groupes de rôle `GG_`, puis groupes de ressource `DL_`, puis droits NTFS. Aucun utilisateur nommé dans une ACL.

**Modèle en tiers** : comptes d'administration séparés (T0, T1, T2), compte T0 placé dans *Protected Users*, délégation limitée pour le support.

**Partages** : Commun, RH, Finance et Commercial, avec les droits portés par NTFS via les groupes `DL_`.

## Matrice des droits

| Groupe | Commun | RH | Finance | Commercial |
|---|---|---|---|---|
| GG_Direction | RW | R | R | R |
| GG_RH | RW | RW | - | - |
| GG_Finance | R | - | RW | - |
| GG_Commercial | R | - | - | RW |
| GG_IT | R | - | - | - |

R : lecture. RW : modification. - : aucun accès.

## Vérification des droits

Des tests avec `runas` sur des comptes Finance, RH et Direction ont donné les résultats attendus (accès autorisés et refusés). La délégation aussi : le support réinitialise le mot de passe d'un salarié, mais pas celui d'un administrateur.

## Audit avant et après

| Contrôle | Avant | Après |
|---|---|---|
| Comptes inactifs | 6 | 6 (normal dans le lab) |
| Mots de passe sans expiration | 3 | 2 |
| Mots de passe facultatifs | 2 | 1 |
| Pré-authentification Kerberos désactivée | 1 | 0 |
| Comptes avec SPN | 1 | 1 (service SQL) |
| Membres de groupes privilégiés | 12 | 7 |
| **Total** | **25** | **17** |

## Principales corrections

**Privilèges** : retrait de comptes en trop dans *Admins du domaine* (dont un compte de service) et dans *Opérateurs de compte*, nettoyage de `adminCount` et rétablissement de l'héritage des ACL.

**Comptes** : pré-authentification Kerberos rétablie (risque AS-REP roasting), mot de passe rendu obligatoire et expiration réactivée sur les comptes concernés.

**Délégations** : suppression d'une délégation non contrainte et de droits de création inutiles sur une ancienne OU.

## Limites et pistes d'amélioration

Le compte de service garde un SPN et un mot de passe sans expiration : il faudrait le remplacer par un gMSA pour réduire le risque de Kerberoasting. Un compte avec mot de passe facultatif reste à traiter. Faute de ressources, le serveur de fichiers est hébergé sur le contrôleur de domaine.

Un administrateur peut s'approprier un dossier, les droits NTFS ne suffisent donc pas : il faut limiter le nombre d'administrateurs, auditer les changements de droits (événements 4663 et 4670), chiffrer les données sensibles et revoir régulièrement les accès.
