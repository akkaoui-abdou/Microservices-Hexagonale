**Microservices** et **architecture hexagonale** sont liés, mais ce ne sont pas la même chose.

* **Microservices** = une façon de découper un système.
* **Architecture hexagonale** = une façon de structurer l’intérieur d’un service.

On peut utiliser l’hexagonale **dans** un microservice.

---

# 1. Microservices

Un système est découpé en petits services indépendants.

Chaque service :

* a une responsabilité métier précise
* possède souvent sa propre base de données
* peut être déployé indépendamment
* communique avec les autres (HTTP, gRPC, messages…)

Exemple e-commerce :

* Service commandes
* Service paiements
* Service stock
* Service notifications

Au lieu d’un gros monolithe.

### Exemple simplifié

```text
Frontend
   |
API Gateway
   |
+----------------------+
| Order Service        |
| Payment Service      |
| Inventory Service    |
+----------------------+
```

---

## Avantages

* Scalabilité
* Déploiement indépendant
* Isolation des pannes
* Équipes autonomes

## Inconvénients

* Complexité distribuée
* Réseau = nouvelles pannes
* Consistance des données plus difficile
* Observabilité plus compliquée

Patterns fréquents :

* API Gateway
* Saga
* Event-driven
* Circuit Breaker

---

# 2. Architecture Hexagonale (Ports & Adapters)

Proposée par Alistair Cockburn.

Idée principale :

**Le métier ne dépend ni de la base, ni du web, ni des frameworks.**

Le cœur métier est au centre.

Autour :

* **Ports** → interfaces
* **Adapters** → implémentations concrètes

```text
         REST API
            |
      [Adapter HTTP]

             |
      ---- Port ----

       Domaine Métier

      ---- Port ----
             |

   [Adapter Database]
```

---

## Structure typique

```text
domain/
application/
ports/
adapters/
```

---

### Exemple Python

## Domaine

```python id="6d1kzq"
class Order:
    def __init__(self, total):
        self.total = total
```

---

## Port (abstraction)

```python id="gbtm8l"
from abc import ABC, abstractmethod

class OrderRepository(ABC):

    @abstractmethod
    def save(self, order):
        pass
```

---

## Cas d’usage

```python id="i08wyz"
class CreateOrder:

    def __init__(self, repository):
        self.repository = repository

    def execute(self, total):
        order = Order(total)
        self.repository.save(order)
```

---

## Adapter infrastructure

```python id="nm7qj7"
class PostgresOrderRepository:

    def save(self, order):
        print("saved in postgres")
```

On peut remplacer Postgres par Mongo sans toucher le métier.

---

# 3. Comment ça se combine avec les microservices ?

Chaque microservice peut être conçu en hexagonal.

Exemple :

## Service Paiement

```text
Paiement Microservice

Domain:
- Payment
- Rules

Ports:
- PaymentRepository
- BankProvider

Adapters:
- PostgreSQL
- Stripe
- REST Controller
```

Stripe n’est qu’un adapter.

Si demain vous passez à Adyen :

* le domaine ne change pas.

C’est le but.

---

# 4. Différence simple

| Sujet         | Rôle                      |
| ------------- | ------------------------- |
| Microservices | Découpage du système      |
| Hexagonale    | Structure interne du code |
| SOLID         | Principes de conception   |
| DDD           | Modélisation du métier    |

Ils se complètent.

---

# 5. Souvent ensemble avec DDD

Très fréquent :

* DDD pour modéliser le métier
* Hexagonale pour isoler le domaine
* Microservices pour découper le système

Stack classique :

```text
Microservice
 └── Hexagonal Architecture
      └── DDD
           └── SOLID
```

---

## Quand utiliser quoi ?

### Monolithe simple

Pas forcément besoin de microservices.

Un **monolithe modulaire + hexagonal** est souvent meilleur.

### Gros système distribué

Microservices + hexagonal peuvent être pertinents.

---

## Erreur fréquente

Découper trop tôt en microservices.

Martin Fowler (Martin Fowler) recommande souvent de commencer par un monolithe propre.

---

## Règle pratique

* Besoin de séparer les équipes → microservices
* Besoin d’isoler le métier → hexagonale
* Besoin des deux → microservices hexagonaux

---

Si vous voulez, je peux montrer comment ça se traduit avec FastAPI + Docker + Kafka.
