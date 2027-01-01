# Sécurité

Ce dépôt est contrôlé automatiquement à chaque push sur `main` et à chaque pull request vers `main`, par [`securite.yml`](.github/workflows/securite.yml).

| Contrôle | Outil | Échoue quand |
| --- | --- | --- |
| Recherche de secrets | Gitleaks | une clé, un jeton ou un mot de passe est trouvé dans les commits analysés (tout l'historique si le workflow est lancé à la main) |
| Analyse du Terraform | Checkov (version fixe) | une mauvaise configuration n'est pas dans la liste acceptée ci-dessous |

Checkov n'analyse ici que le Terraform. Les scripts PowerShell et Bash ne sont pas couverts.

## Corrigé grâce à Checkov

| Règle | Problème | Correction |
| --- | --- | --- |
| `CKV_AWS_79` | IMDSv2 n'était pas obligatoire sur FW01, alors que la documentation l'annonçait pour toutes les machines | `http_tokens = "required"` sur FW01 |
| `CKV2_AWS_12` | Le groupe de sécurité par défaut du VPC laissait ses membres communiquer entre eux | Groupe par défaut sans aucune règle : il bloque tout |

## Accepté pour ce lab

Ces alertes sont enregistrées dans [`.checkov.baseline`](tp1-infrastructure/terraform/.checkov.baseline). L'environnement est un lab, sans données réelles.

| Règle | Alerte | Pourquoi c'est accepté | En production |
| --- | --- | --- | --- |
| `CKV_AWS_135` | `ebs_optimized` n'est pas activé | Les instances t3 sont déjà optimisées pour EBS par défaut, et changer cet attribut ferait recréer les machines par Terraform | L'activer dès la création |
| `CKV_AWS_126` | Pas de supervision détaillée | Option payante, peu utile pour un lab | L'activer sur les serveurs critiques |
| `CKV2_AWS_41` | Pas de rôle IAM sur les machines | Aucun script n'appelle un service AWS : sans rôle, il n'y a pas de droits à voler | Un rôle minimal, seulement si une machine en a besoin |
| `CKV_AWS_189` | Disques de données chiffrés sans clé KMS gérée par le client | Les disques sont chiffrés, avec la clé par défaut du compte ; une clé dédiée est payante | Clé KMS dédiée, avec rotation |
| `CKV_AWS_382` | Sortie ouverte dans les groupes de sécurité | La sortie passe par FW01, qui limite les postes et la DMZ au web. Les serveurs, eux, peuvent encore sortir partout | Limiter aussi la sortie des serveurs |
| `CKV2_AWS_11` | Pas de journaux de flux du VPC | Stockage payant ; FW01 journalise déjà le trafic qu'il bloque | Les activer et les conserver |
| `CKV2_AWS_19` | IP publique non reliée à une instance | Faux positif : elle est reliée à FW01 par son interface réseau WAN | Rien à faire |

## Accepter une nouvelle alerte

Corriger le Terraform d'abord. Si l'alerte doit vraiment être acceptée, ajouter la raison dans le tableau ci-dessus, puis régénérer la liste :

```bash
pip install checkov==3.3.30
checkov -d tp1-infrastructure/terraform --framework terraform --create-baseline
```
