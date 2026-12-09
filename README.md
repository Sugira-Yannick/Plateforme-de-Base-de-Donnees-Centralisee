![Plateforme de bases de données centralisée](https://repository-images.githubusercontent.com/1159552407/1286b545-f63c-4f2c-a453-5843cd329aab)

# Base de données centralisée

Serveur MariaDB unique pour les applications de la refonte Ouzbek Global : messagerie, Nextcloud, GLPI et webmail, avec un compte dédié par application et un accès réseau réduit au strict nécessaire.

**Rapport en ligne :** https://sugira-yannick.github.io/Plateforme-de-Base-de-Donnees-Centralisee/

## Position dans le réseau

```text
ZONE SRV  172.16.11.0/27
  └── SRV-SQL  172.16.11.5   MariaDB
        ▲  SSH uniquement (nftables), les applications passent par tunnel
        │
DMZ   Postfix / Dovecot    SRV   Nextcloud · GLPI · Roundcube
```

![Architecture](Images/ARCHITECTURE_RESEAU_SIMPLIFIE.png)

## Bases et comptes

| Base | Application | Compte |
|---|---|---|
| `mailserver` | Postfix, Dovecot | `mailuser`, droits limités à cette base |
| `nextcloud` | Nextcloud | compte dédié |
| `glpi` | GLPI | compte dédié, liaison annuaire AD |
| `roundcubemail` | Roundcube | compte dédié |

Aucune application n'utilise `root`. Les mots de passe des boîtes mail sont stockés en SHA-512.

## Exploitation et sécurité

| Sujet | Mise en œuvre |
|---|---|
| Réseau | nftables `policy drop`, seul SSH entre |
| Comptes | un utilisateur SQL par application, privilèges minimaux |
| Annuaire | intégration Active Directory |
| Sauvegarde | dump quotidien, rétention 30 jours |
| Contrôle | Lynis 96/100 |

## Validation

| | |
|---|---|
| ![Bases](Images/sql_01_bases_donnees.png) | ![nftables](Images/sql_01_nftable_rules.png) |
| Bases créées | Règles nftables |
| ![AD](Images/sql_05_ad_integration.png) | ![Lynis](Images/sql_08_lynis_audit.png) |
| Intégration AD | Audit Lynis |

## Contenu du dépôt

```text
index.html   rapport d'architecture et de sécurisation
Images/      captures de configuration et de validation
```

Fait partie de la [refonte du SI Ouzbek Global](https://github.com/Sugira-Yannick/REFONTE-ET-SECURISATION-DU-SYSTEME-D-INFORMATION).

## Licence

Documentation sous licence [CC BY-NC-SA 4.0](LICENSE).
