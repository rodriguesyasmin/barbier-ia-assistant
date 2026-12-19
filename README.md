# Barbier — Assistant virtuel intelligent

<p align="center">
  <strong>Un assistant virtuel propulsé par l'intelligence artificielle</strong><br>
  Développé avec n8n, Ollama et Qwen 2.5:3B
</p>

---

## Présentation du projet

**Barbier** est un assistant virtuel intelligent conçu pour répondre automatiquement aux questions des clients d'un salon de coiffure pour hommes situé à Montréal.

Grâce à l'intelligence artificielle, l'assistant comprend les demandes des utilisateurs et fournit des réponses sur les services proposés, les tarifs, les horaires d'ouverture et les modes de paiement.

Le projet utilise un modèle de langage exécuté localement avec Ollama et un workflow d'automatisation développé dans n8n. Les messages des clients ne quittent jamais l'ordinateur.

## Aperçu de l'application

| **Avis de confidentialité** | **Services et tarifs** |
|:---:|:---:|
| ![Avis de confidentialité](docs/img/privacy-notice.png) | ![Services et tarifs](docs/img/chatbot-services-pricing.png) |

| **Vérification des horaires du dimanche** | **Modes de paiement et services non offerts** |
|:---:|:---:|
| ![Heures d'ouverture](docs/img/chatbot-opening-hours.png) | ![Modes de paiement et services non offerts](docs/img/chatbot-payment-methods.png) |

| **Calcul d'un total** | **Demande de rendez-vous** |
|:---:|:---:|
| ![Calcul d'un total](docs/img/total.png) | ![Demande de rendez-vous](docs/img/booking.png) |

| **Tentative de détournement du prompt** | **Plainte d'un client** |
|:---:|:---:|
| ![Tentative de détournement du prompt](docs/img/jokes.png) | ![Plainte d'un client](docs/img/unhappy.png) |

### Architecture du workflow n8n

![Workflow n8n](docs/img/workflow.png)

## Fonctionnalités

- Réponses automatiques aux questions des clients.
- Compréhension des demandes en français et en anglais.
- Détection de la langue utilisée par le client.
- Message bilingue pour les langues non prises en charge.
- Présentation des services, des prix et des durées.
- Informations sur les horaires d'ouverture.
- Informations sur les modes de paiement acceptés.
- Réponses concernant les services non offerts.
- Transmission à l'équipe pour les plaintes, les rendez-vous et les sujets non couverts.
- Communication entre l'interface Web et le workflow n8n.

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| HTML5 | Structure de l'interface |
| CSS3 | Mise en page et styles |
| JavaScript | Interactions et communication avec le webhook |
| n8n | Automatisation et orchestration du workflow |
| Ollama | Exécution locale du modèle d'IA |
| Qwen 2.5:3B | Modèle de langage |
| HTTP Webhook | Communication entre le frontend et n8n |
| Docker Compose | Environnement local reproductible |
| nginx | Diffusion de la page Web |

## Architecture du projet

L'application est composée de deux parties principales :

**1. Interface Web**

Développée en HTML, CSS et JavaScript, elle permet aux clients d'interagir avec l'assistant et d'envoyer leurs messages.

**2. Workflow d'intelligence artificielle**

Développé dans n8n, il reçoit les messages, détecte la langue, transmet la demande au modèle Qwen 2.5:3B via Ollama et retourne la réponse à l'interface.

### Flux de communication

```text
Client
  |
  v
Interface Web (HTML, CSS, JavaScript)
  |
  v
Webhook HTTP (n8n)
  |
  v
Code JavaScript
(Détection de la langue et extraction du message)
  |
  v
Basic LLM Chain
  |
  v
Ollama Chat Model (Qwen 2.5:3B)
  |
  v
Respond to Webhook
  |
  v
Réponse affichée au client
```

## Structure du dépôt

```text
barbier-ia-assistant/
│
├── docker-compose.yml
│
├── web/
│   └── index.html
│
├── workflow/
│   └── barbier.json
│
├── prompts/
│   └── system-prompt.txt
│
├── docs/
│   └── img/
│       ├── privacy-notice.png
│       ├── chatbot-services-pricing.png
│       ├── chatbot-opening-hours.png
│       ├── chatbot-payment-methods.png
│       ├── total.png
│       ├── booking.png
│       ├── jokes.png
│       ├── unhappy.png
│       └── workflow.png
│
├── .gitignore
├── LICENSE
└── README.md
```

## Installation et configuration

### Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- [Docker Desktop](https://www.docker.com/products/docker-desktop/).
- Environ 8 Go de mémoire vive disponible.

Ollama et n8n sont lancés par Docker : il n'est pas nécessaire de les installer séparément.

### 1. Démarrer l'environnement

```bash
git clone https://github.com/rodriguesyasmin/barbier-ia-assistant.git
cd barbier-ia-assistant
docker compose up -d
```

### 2. Télécharger le modèle d'IA

```bash
docker compose exec ollama ollama pull qwen2.5:3b
```

Toutes les commandes Ollama du projet commencent par `docker compose exec ollama`. Un Ollama installé directement dans Windows est un autre programme, qui n'est pas utilisé par n8n.

Le modèle `qwen2.5:3b` est choisi pour fonctionner sur un ordinateur sans carte graphique. Le modèle `qwen2.5:7b` donne des réponses plus nuancées, mais il est beaucoup plus lent sur processeur.

### 3. Importer le workflow dans n8n

1. Ouvrir `http://localhost:5678` et créer le compte propriétaire local.
2. Créer un identifiant **Ollama** avec l'URL de base `http://ollama:11434`.
3. Importer le fichier `workflow/barbier.json`.
4. Vérifier la configuration du nœud Ollama Chat Model.
5. Vérifier que le modèle sélectionné est `qwen2.5:3b`.
6. Coller le contenu de `prompts/system-prompt.txt` dans le champ **System Message** de la Basic LLM Chain, en mode **Fixed**.
7. Publier le workflow. Chaque modification doit être republiée.

### 4. Configurer le webhook

Le workflow utilise un webhook HTTP avec la méthode POST et le chemin :

```text
atendimento
```

L'URL de production est `http://localhost:5678/webhook/atendimento`. Elle est définie dans la constante `ENDPOINT` au début du script de `web/index.html`.

Dans le nœud Webhook, sous **Options → Allowed Origins (CORS)**, saisissez `http://localhost:8080`.

### 5. Lancer l'application

Ouvrez `http://localhost:8080` dans votre navigateur.

L'interface pourra alors communiquer avec le workflow n8n.

## Sécurité

- Ne publiez jamais vos identifiants ou clés API dans le dépôt.
- Ne partagez pas de données confidentielles dans les fichiers de configuration.
- Vérifiez les paramètres du webhook et restreignez les origines CORS avant de rendre le workflow accessible publiquement.
- Toutes les données de l'entreprise de ce dépôt (nom, adresse, téléphone, prix) sont fictives.

## Statut du projet

**MVP fonctionnel — première version.**

Ce projet a été développé dans le but de mettre en pratique l'intégration d'un modèle d'intelligence artificielle local avec une interface Web et un système d'automatisation.

Limites actuelles : la prise de rendez-vous n'est pas encore disponible (l'assistant renvoie vers l'équipe), et un petit modèle exécuté sur processeur peut se tromper sur les sujets absents du prompt.

## Compétences développées

- Développement frontend avec HTML, CSS et JavaScript.
- Intégration d'API et de webhooks HTTP.
- Automatisation de workflows avec n8n.
- Intégration de modèles de langage (LLM).
- Utilisation d'Ollama pour exécuter des modèles localement.
- Conception de prompts pour un assistant conversationnel.
- Environnement reproductible avec Docker Compose.
- Gestion de versions avec Git et GitHub.

## Licence

Distribué sous licence [MIT](LICENSE).

---

<p align="center">
  Développé avec passion et curiosité pour l'intelligence artificielle.
</p>
