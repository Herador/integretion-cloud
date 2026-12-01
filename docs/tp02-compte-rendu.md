# TP 02 : produire et vérifier les preuves d'une image

Projet : catalog-service et order-service (Java 21, Spring Boot, Maven), images publiées sur Docker Hub (`herador/catalog-service`, `herador/order-service`).

Point de départ : `checkpoint/01-ci`. Branche de travail : `tp/02-supply-chain`.

## 0. Relevé des références

Relevé effectué sur `checkpoint/01-ci`.

| Référence | Emplacement | Type |
|---|---|---|
| `actions/checkout@v5` | 3 workflows | mutable (tag majeur) |
| `actions/setup-java@v5` | catalog-service, order-service | mutable |
| `actions/upload-artifact@v6` | 3 workflows | mutable |
| `docker/setup-buildx-action@v3` | catalog-service, order-service | mutable |
| `docker/login-action@v3` | catalog-service, order-service | mutable |
| `docker/build-push-action@v6` | catalog-service, order-service | mutable |
| `FROM maven:3.9-eclipse-temurin-21` | 2 Dockerfile (étape build) | mutable (tag d'image) |
| `FROM eclipse-temurin:21-jre-alpine` | 2 Dockerfile (étape exécution) | mutable |
| Gitleaks 8.30.1 | secret-detection.yml | immuable en pratique (version exacte, somme SHA-256 vérifiée) |

Bilan : 6 actions distinctes (22 lignes `uses:`) et 2 images de base, toutes mutables.

Hors périmètre du TP mais relevés : Maven 3.9.16 est téléchargé par `mvnw` sans somme de contrôle, et les manifestes Kubernetes déploient `herador/catalog-service:1`, qui est un tag.

## 1. Modélisation des risques

| Élément | Scénario de substitution | Impact | Contrôle qui réduit le risque |
|---|---|---|---|
| Action GitHub | Le tag majeur (`v3`) est déplacé vers un autre commit après compromission du compte d'un mainteneur (cas réel : `tj-actions/changed-files`, mars 2025). | Code étranger exécuté dans le job avec ses permissions et ses secrets ; dans le job image, accès à `DOCKERHUB_TOKEN` et publication possible d'une image piégée. | Épinglage par SHA complet ; Dependabot pour des mises à jour relues ; permissions minimales pour limiter l'impact. |
| Image de base | Le manifeste derrière le tag est remplacé (registre compromis ou republication par l'éditeur). | Code non relu embarqué dans l'image ; build non reproductible (le même commit produit deux images différentes). | Digest SHA-256 dans `FROM` ; Dependabot docker ; SBOM et scan Trivy de l'image finale. |
| Image produite | `latest` est redirigé vers une autre image après le scan (nouveau push, ou détenteur du token). | Déploiement d'un contenu différent de celui testé et analysé. | Utilisation de `image@digest` issu de Buildx ; signature Cosign et provenance liées au digest ; scan Trivy du même digest ; vérification avant déploiement. |

Risques résiduels : les dépendances Maven sont référencées par version, sans hash ; Kubernetes déploie par tag sans règle d'admission vérifiant la signature.

L'épinglage fige le contenu mais ne garantit pas qu'il est sûr : il doit être accompagné de mises à jour (Dependabot) et d'une analyse de vulnérabilités (Trivy).

## 2. Épinglage des références

Actions : chaque `uses:` pointe vers un commit complet, la version lisible est conservée en commentaire. Les SHA correspondent aux commits désignés par les tags majeurs au moment de l'épinglage : le code exécuté est inchangé, seule sa substitution devient impossible.

| Action | Version | Commit |
|---|---|---|
| actions/checkout | v5.1.0 | fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09 |
| actions/setup-java | v5.7.0 | b6effb05e454b25005698d916606bdc6ffcbf961 |
| actions/upload-artifact | v6.0.0 | b7c566a772e6b6bfb58ed0dc250532a479d7789f |
| docker/setup-buildx-action | v3.12.0 | 8d2750c68a42422c14e847fe6c8ac0403b4cbd6f |
| docker/login-action | v3.7.0 | c94ce9fb468520275223c153574b00df6fe4bcc9 |
| docker/build-push-action | v6.19.2 | 10e90e3645eae34f1e60eeb005ba3a3d33f178e8 |

Images de base : tag conservé, digest de l'index multi-architecture ajouté.

| Image | Digest |
|---|---|
| maven:3.9-eclipse-temurin-21 | sha256:99e61abcff91a9b1333463bd8451fb18495d6eba9250ac66a338b518f8278320 |
| eclipse-temurin:21-jre-alpine | sha256:5d7689f47d670aca766b9503a70bccc2d73b4eb9221ae8f714ae958313c4ce70 |

Dependabot (`.github/dependabot.yml`) : écosystèmes `github-actions`, `docker` et `maven`, fréquence hebdomadaire, mises à jour regroupées par écosystème. Les mises à jour arrivent en pull requests ordinaires, soumises aux 7 contrôles requis.

Observation : le tag `eclipse-temurin:21-jre-alpine` désignait `sha256:ac05c3c42b7c...` lors du premier build du projet (17 novembre) et `sha256:5d7689f47d67...` lors de l'épinglage (1er décembre). Le même tag a changé de contenu sans aucune modification du dépôt : c'est le risque que le digest supprime.

## 3. Politique locale

Commande `python scripts/course.py supply-chain-policy`, également exécutée en premier par `verify`.

Elle parcourt `.github/workflows/*.yml` et les Dockerfile des services, et refuse :

- une action distante dont la référence n'est pas un SHA de 40 caractères hexadécimaux (les actions locales `./` sont ignorées, une action `docker://` doit avoir un digest) ;
- une instruction `FROM` sans digest `@sha256:` de 64 caractères (une référence à une étape précédente du même Dockerfile, ou `scratch`, n'est pas une image distante).

Observation : avec `actions/checkout@v5` réintroduit temporairement, la commande affiche `REFUSÉ .github/workflows/order-service.yml:39 : action sans SHA complet : actions/checkout@v5` et retourne le code 1. Après restauration du SHA : `22 actions et 4 images de base épinglées`, code 0.

## 4. Revue des dépendances

Paramètres du dépôt (Settings, Advanced Security) : graphe de dépendances et alertes Dependabot activés.

Workflow `dependency-review`, job `Dependency review`, déclenché uniquement sur `pull_request`. Il compare le graphe de dépendances de la branche avec celui de `main` et échoue si une dépendance introduite présente une vulnérabilité de sévérité `high` ou `critical` (`fail-on-severity: high`). Permissions : `contents: read`.

Dependency review et Trivy ne répondent pas à la même question :

- Dependency review examine le changement : ce que la pull request ajoute ou modifie dans les manifestes (`pom.xml`, workflows). Il intervient avant la fusion, au moment où le changement est encore facile à refuser, et ne voit que les dépendances déclarées.
- Trivy examine le résultat : le contenu réel de l'image finale, y compris les paquets système hérités de l'image de base et les bibliothèques embarquées dans le jar. Il détecte aussi une vulnérabilité publiée après la fusion, sur une dépendance qui n'a pas changé.

Limite : pour Maven, le graphe de GitHub est construit à partir des `pom.xml` sans résolution complète ; les dépendances transitives gérées par le parent Spring Boot peuvent y manquer. Une action de soumission de dépendances Maven comblerait cette lacune ; elle n'est pas mise en place dans ce TP.

## 5. SBOM

Job `<Service> supply chain`, exécuté uniquement après publication sur `main` (`needs: image`).

- Le job image expose le digest renvoyé par Buildx (`steps.build.outputs.digest`) ; le job suivant construit la référence `docker.io/herador/<service>@sha256:...` à partir de cette sortie, sans passer par un tag.
- Syft (`anchore/sbom-action`) génère un SBOM au format `spdx-json` sur cette référence.
- Un fichier par service : `catalog-sbom.spdx.json` et `order-sbom.spdx.json`, publiés comme artefacts conservés 7 jours.

Sur `main`, la concurrence n'annule plus une exécution en cours : une publication interrompue entre le push de l'image et la production des preuves laisserait une image sans preuves.

Lecture d'un SBOM (à compléter après l'exécution sur `main`) :

| Type | Composant | Version |
|---|---|---|
| Paquet système (Alpine) | A_COMPLETER | A_COMPLETER |
| Bibliothèque applicative (Java) | A_COMPLETER | A_COMPLETER |

## 6. Signature et attestations

Le job `<Service> supply chain` s'exécute uniquement après publication sur `main`. Il reçoit seulement les permissions dont il a besoin :

| Permission | Usage |
|---|---|
| `contents: read` | lecture du dépôt |
| `id-token: write` | jeton OIDC du workflow, utilisé par Cosign et par les attestations |
| `attestations: write` | enregistrement des attestations auprès de GitHub |
| `security-events: write` | publication du rapport Trivy dans l'onglet Security |

Les jobs de tests, de qualité et d'image conservent `contents: read`.

1. Cosign est installé par `sigstore/cosign-installer`.
2. `cosign sign --yes image@digest` signe sans clé : Sigstore délivre un certificat éphémère lié à l'identité OIDC du workflow. Aucune clé privée persistante ni aucun secret de signature n'est stocké. La signature est enregistrée dans Docker Hub, à côté de l'image (d'où la connexion au registre).
3. `actions/attest` sans `sbom-path` produit une attestation de provenance SLSA (dépôt, commit, workflow).
4. `actions/attest` avec `sbom-path` produit une attestation SBOM qui associe le fichier SPDX au même digest.

Choix du registre : le TP utilise GHCR, le projet publie sur Docker Hub (exigence du projet d'intégration cloud). Cosign, les attestations GitHub et Trivy fonctionnent de la même façon. La contrepartie est un token Docker Hub permanent stocké dans les secrets du dépôt, alors que GHCR n'utiliserait que le jeton temporaire du workflow (`packages: write`).

## 7. Vérification avant le scan

Le workflow vérifie sa propre sortie avant de l'analyser :

- `cosign verify` avec `--certificate-identity` égal à l'URL du workflow (`https://github.com/<dépôt>/.github/workflows/<service>.yml@refs/heads/main`) et `--certificate-oidc-issuer https://token.actions.githubusercontent.com` ;
- `gh attestation verify oci://image@digest --repo <dépôt>` pour la provenance ;
- une seconde vérification limitée au prédicat SPDX (`--predicate-type https://spdx.dev/Document/v2.3`) pour l'attestation SBOM.

Trivy analyse ensuite `image@digest`, exactement la référence signée et vérifiée. Le rapport SARIF est publié dans l'onglet Security (catégorie `trivy-<service>`) et en artefact conservé 7 jours. Le scan ne bloque pas la publication : il documente les vulnérabilités de l'image livrée ; les rendre bloquantes demanderait une politique de seuil et de dérogations.

## 8. Lecture des preuves

Exécution analysée : A_COMPLETER (lien vers l'exécution du workflow sur `main`).

| Élément | catalog-service | order-service |
|---|---|---|
| Digest vérifié | A_COMPLETER | A_COMPLETER |
| Identité du certificat Cosign | A_COMPLETER | A_COMPLETER |
| Dépôt de la provenance | A_COMPLETER | A_COMPLETER |
| Commit de la provenance | A_COMPLETER | A_COMPLETER |
| Composant système (SBOM) | A_COMPLETER | A_COMPLETER |
| Bibliothèque applicative (SBOM) | A_COMPLETER | A_COMPLETER |
| Rapport Trivy | A_COMPLETER | A_COMPLETER |

Le digest, l'identité, le dépôt, le commit et les deux composants sont repris dans le résumé de chaque job `supply chain`. Le rapport Trivy est consultable dans Security, Code scanning.

