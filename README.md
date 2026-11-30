# Checklist de remédiation identité : AD, Entra ID, hybride

Par Timothé HUGOT. Licence CC BY 4.0. Version 0.1, novembre 2026.

Cette checklist sert pendant et après un incident qui touche l'identité. Elle part d'une idée simple : le dernier rapport d'audit d'identité dit déjà où l'attaquant est passé, et ce qui survivra à un simple changement de mots de passe.

Elle ne remplace ni une méthodologie DFIR ni les guides officiels (voir les références en bas). Adaptez-la à votre contexte, à vos licences et à vos outils.

---

## 0. Avant de toucher à quoi que ce soit

- [ ] Récupérer le dernier rapport d'audit d'identité (AD, Entra ID, hybride) et lister ses constats critiques.
- [ ] Repérer dans ce rapport les chemins d'attaque déjà identifiés : ce sont vos premières hypothèses.
- [ ] Prévoir un canal de communication hors bande : l'attaquant lit peut-être la messagerie.
- [ ] Préparer des comptes d'administration propres (cloud-only pour Entra ID, postes d'administration sains pour l'AD).

## 1. La première heure

- [ ] Lister les comptes Tier 0, côté AD et côté cloud, y compris les comptes synchronisés.
- [ ] Exporter et mettre à l'abri les journaux Entra ID (connexions, audit, connexions des principaux de service) avant leur expiration : 7 jours sans licence Premium, 30 jours avec.
- [ ] Exporter et mettre à l'abri les journaux des contrôleurs de domaine et de la PKI.
- [ ] Inventorier les applications Entra à privilèges, et les identifiants (secrets, certificats) ajoutés récemment.
- [ ] Contrôler la PKI : modèles de certificats vulnérables, certificats émis récemment.
- [ ] Vérifier les domaines fédérés et les fournisseurs d'identité externes du tenant : un ajout récent est un signal fort.

## 2. Active Directory

- [ ] Réinitialiser le mot de passe du compte krbtgt **deux fois**. Deux stratégies :
  - attendre entre les deux resets au moins la durée de vie maximale d'un TGT (10 heures par défaut) et la réplication : impact faible, mais un golden ticket reste utilisable jusqu'au second reset ;
  - enchaîner les deux resets : le plus sûr, mais tous les TGT tombent et tous les comptes (utilisateurs, services, ordinateurs, gMSA) doivent se réauthentifier. À planifier comme une coupure.
- [ ] Ne pas oublier les comptes krbtgt propres à chaque RODC (krbtgt_xxxxx).
- [ ] Réinitialiser les mots de passe des comptes à privilèges et des comptes de service à privilèges ; ne pas oublier ceux "que personne n'ose toucher".
- [ ] Rechercher les persistances dans les droits : ACL sur l'objet domaine (droits de réplication, donc DCSync), AdminSDHolder, délégations, groupes à privilèges.
- [ ] Rechercher les clés ajoutées sur les comptes (attribut msDS-KeyCredentialLink, "shadow credentials").
- [ ] Rechercher l'historique de SID (sIDHistory) inattendu, et vérifier le filtrage des SID sur les approbations.
- [ ] Vérifier les objets de stratégie de groupe modifiés récemment.
- [ ] Faire tourner les mots de passe administrateur local (LAPS), ou les déployer s'ils n'existent pas.

## 3. PKI (ADCS)

- [ ] Lister les certificats émis pendant la fenêtre de l'incident, en particulier pour des comptes à privilèges.
- [ ] Révoquer les certificats suspects et publier la liste de révocation.
- [ ] Corriger les modèles vulnérables (sujet fourni par le demandeur, droits d'inscription ou d'écriture trop larges).
- [ ] Activer l'audit de l'autorité de certification si ce n'est pas fait.

## 4. La couche hybride (Entra Connect)

- [ ] Traiter le serveur Entra Connect comme du Tier 0 : il fait partie du périmètre de l'incident.
- [ ] Réinitialiser le compte de synchronisation côté AD et les identifiants de synchronisation côté Entra ID.
- [ ] Vérifier qui administre ce serveur, et s'il dispose d'un EDR.
- [ ] Lister les administrateurs Entra ID issus de l'AD : les remplacer par des comptes cloud-only dédiés.

## 5. Entra ID

- [ ] Révoquer les sessions et jetons de rafraîchissement des comptes touchés, pas seulement changer leur mot de passe.
- [ ] Vérifier les méthodes MFA enregistrées récemment sur ces comptes, et supprimer celles qui sont inconnues.
- [ ] Faire tourner les secrets et certificats de toutes les applications à privilèges ; supprimer les identifiants ajoutés pendant l'incident.
- [ ] Revoir les consentements accordés aux applications pendant la fenêtre de l'incident.
- [ ] Revoir les attributions de rôles à privilèges, surtout les attributions permanentes et les nouveaux Global Admins.
- [ ] Revoir les politiques d'accès conditionnel et leurs exclusions : ont-elles été modifiées ?
- [ ] Vérifier les domaines fédérés et les paramètres d'accès inter-tenants.

## 6. Ce qui survit au "on a changé tous les mots de passe"

| Persistance | Survit au reset ? | Que faire |
|---|---|---|
| Certificat ADCS émis ou forgé | Oui | Révoquer, corriger les modèles, surveiller les émissions |
| Secret ou certificat ajouté sur une application Entra | Oui | Faire tourner les identifiants de toutes les applications à privilèges |
| Jetons de rafraîchissement et sessions | Oui, jusqu'à révocation | Révoquer sessions, appareils et jetons des comptes touchés |
| Golden ticket | Oui, si krbtgt n'est changé qu'une fois | Deux réinitialisations espacées |
| Shadow credentials | Oui | Nettoyer msDS-KeyCredentialLink sur les comptes concernés |
| ACL, AdminSDHolder, délégations | Oui | Comparer aux droits attendus, purger les écarts |
| Domaine fédéré ou IdP ajouté | Oui | Supprimer, puis vérifier les connexions passées par ce domaine |
| Méthode MFA ajoutée par l'attaquant | Oui | Supprimer, réenregistrer avec une vérification d'identité |
| Compte de synchronisation Entra Connect | Selon le cas | Réinitialiser, traiter le serveur comme du Tier 0 |

## 7. Avant de clôturer

- [ ] Relire le rapport d'audit : chaque constat critique est-il traité, ou au moins accepté par écrit ?
- [ ] Vérifier que les journaux couvrent toute la fenêtre de l'incident, sinon le dire clairement dans le rapport.
- [ ] Planifier un nouvel audit d'identité quelques semaines après la remédiation.

---

## Références

- Microsoft Threat Intelligence, [Storm-0501's evolving techniques lead to cloud-based ransomware](https://www.microsoft.com/en-us/security/blog/2025/08/27/storm-0501s-evolving-techniques-lead-to-cloud-based-ransomware/), 27/08/2025.
- Todyl, [Stolen App Credentials, Real Access](https://www.todyl.com/blog/stolen-app-credentials-real-access-an-actor-is-signing-into-entra-id-and-azure-devops-as-your-workloads) (campagne Key Eater), 03/11/2026, mis à jour le 25/11/2026.
- Palo Alto Networks Unit 42, [Inside AD CS Escalation](https://unit42.paloaltonetworks.com/active-directory-certificate-services-exploitation/), 11/05/2026.
- CISA / FBI, [avis AA23-320A sur Scattered Spider](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a), et sa [mise à jour de juillet 2025](https://www.cisa.gov/news-events/alerts/2025/07/29/cisa-and-partners-release-updated-advisory-scattered-spider-group).
- Jorge de Almeida Pinto, [What happens under the hood when resetting the password of a krbtgt account](https://jorgequestforknowledge.wordpress.com/2026/11/12/what-happens-under-the-hood-when-resetting-the-password-of-a-krbtgt-account/), 12/11/2026.
- ASD / CISA, [Detecting and mitigating Active Directory compromises](https://www.cyber.gov.au/sites/default/files/2026-09/Detecting%20and%20mitigating%20Active%20Directory%20compromises%20(September%202026).pdf).
- Microsoft Learn, [Microsoft Entra data retention](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention) : durées de conservation des journaux selon la licence.
