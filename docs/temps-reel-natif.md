# Temps réel natif et limites du hard real-time

## 1. Objet

Embewi sépare explicitement deux domaines d’exécution :

* le **control-plane**, responsable du réseau, du provisioning, du TLS, des API, des logs, du stockage, du déploiement et de l’OTA ;
* le **workload natif**, responsable des fonctions métier proches du matériel.

Le workload natif peut accéder directement aux périphériques et exécuter des traitements temps réel sans passer par une abstraction de l’agent.

Cette architecture permet d’obtenir des cadences élevées tout en conservant le control-plane actif.

Elle ne constitue cependant pas une garantie de **hard real-time**.

Les essais réalisés sur ESP32-C3 montrent qu’une boucle native à 10 kHz est soutenable, mais qu’une deadline stricte de 100 µs ne peut pas être garantie lorsque le control-plane et les mécanismes système restent actifs.

---

## 2. Architecture testée

Le chemin temps réel testé est :

```text
TIMG1
  │
  ▼
IRQ Priority2
  │
  ▼
workload natif indépendant
  │
  ├── code XIP depuis flash
  ├── RAM dédiée
  └── accès registres matériels directs
```

Le workload est un binaire indépendamment lié et exécuté directement depuis une zone flash dédiée.

L'agent reste actif simultanément :

```text
Wi-Fi
HTTPS
TLS
heartbeat
log streaming
NVS
HTTP API
OTA
monitoring
```

Le workload ne possède ni second executor Embassy, ni instance séparée de `esp-rtos`.

---

## 3. Validation à 1 kHz

Le premier objectif était de déterminer si le workload natif pouvait conserver une cadence de 1 kHz en présence de l'agent.

Les premières mesures présentaient environ 30 retards supérieurs à 100 µs toutes les cinq secondes.

Deux causes dominantes ont été identifiées.

### 3.1 Lectures NVS

La reconstruction répétée de l'objet NVS provoquait des scans complets de la partition :

```text
24 lectures × 4096 octets
≈ 806 µs par lecture
```

Pendant ces opérations, les interruptions étaient masquées par les sections critiques utilisées par la pile de stockage.

Une contre-expérience utilisant un NVS conservé en mémoire a produit :

```text
lectures flash :
28 → 4 petites lectures

retards associés aux lectures flash :
≈17 par fenêtre → 0
```

La relation causale entre les rescans NVS et cette classe de jitter est donc établie.

### 3.2 Prints série

Les appels `esp-println` utilisaient également une section critique globale.

Certains prints duraient environ :

```text
1 à 3 ms
```

Après suppression des prints périodiques, ces retards ont également disparu.

### 3.3 Résultat 1 kHz

Avec :

```text
NVS persistant
+
suppression des prints périodiques
```

le système ne présentait plus de retard ≥100 µs attribuable au fonctionnement normal de l'agent.

La seule perturbation restante provenait de la ligne de synthèse de l'instrumentation elle-même.

Le fonctionnement natif à 1 kHz est donc validé.

---

## 4. Validation à 10 kHz

La période a ensuite été réduite à :

```text
T = 100 µs
f ≈ 10 kHz
```

Deux runs d'environ 60 secondes ont représenté chacun environ :

```text
600 000 interruptions
```

### 4.1 Sans charge réseau importante

Les résultats obtenus étaient :

```text
latence <10 µs :
≈99,4 %

deadline overruns >=100 µs :
1 à 2 par minute

latence maximale :
≈106 µs

durée ISR moyenne :
≈0,83 µs

durée ISR maximale :
20–23 µs

reset/watchdog :
0
```

Le budget CPU réel de l'ISR s'est donc révélé très inférieur à l'extrapolation initiale basée sur son maximum.

Une boucle native à 10 kHz est ainsi parfaitement soutenable en régime peu chargé.

---

## 5. Charge HTTPS réelle

Le workload a ensuite été conservé à 10 kHz pendant une charge HTTPS réelle d'environ une requête par seconde, chaque requête établissant une nouvelle connexion TLS.

L'appareil est resté fonctionnel :

```text
HTTPS : 200 OK
Wi-Fi : stable
reset : 0
watchdog : 0
```

Mais des dépassements de deadline sont apparus.

Une première anomalie venait encore du cache NVS : un chemin OTA utilisant `raw_flash()` détruisait le NVS conservé en mémoire, ce qui déclenchait de nouveaux scans de 6 × 4 KiB.

Après correction :

```text
lectures 4096 B :
≈130/run → 0

retards >=500 µs :
≈208/run → ≈30/run

latence max :
≈800 µs → ≈600 µs
```

Cette contre-expérience confirme que les rescans NVS étaient responsables de la classe de retards autour de 800 µs.

---

## 6. Résultat final sous charge

Après correction du stockage, les runs sous charge HTTPS présentent encore environ :

```text
≈254 deadline overruns / minute
```

pour environ :

```text
600 000 ticks / minute
```

soit :

```text
≈0,042 %
```

des ticks.

Le pire retard observé est d'environ :

```text
600 µs
```

soit environ six périodes d'une boucle à 10 kHz.

Une population importante de retards de 100 à 200 µs subsiste également.

Leur origine exacte n'a pas été déterminée.

Les candidats possibles incluent notamment :

* traitement réseau/Wi-Fi ;
* cryptographie TLS ;
* accélérateurs matériels ;
* allocations mémoire ;
* autres sections critiques internes.

Cette origine n'est pas nécessaire pour prendre la décision architecturale.

---

## 7. Priorité IRQ

Le workload a été testé en Priority1 puis Priority2.

Le passage en Priority2 n'a pas supprimé le jitter.

Cela est attendu lorsqu'une section critique désactive globalement les interruptions :

```text
MIE = 0
```

Dans cet état :

```text
Priority1
Priority2
...
Priority15
```

sont toutes masquées.

La priorité IRQ reste utile pour arbitrer entre interruptions normalement actives, mais elle ne constitue pas une protection contre les sections critiques globales.

Elle ne doit donc pas être présentée comme un mécanisme garantissant une deadline hard-RT.

---

## 8. Flash et XIP

Le workload actuel s'exécute directement depuis la flash via le cache XIP.

Les écritures flash constituent donc un problème distinct des simples lectures.

Une écriture NVS mesurée lors du provisioning d'un certificat a duré environ :

```text
1,6 ms
```

et a provoqué un retard comparable :

```text
≈1617 µs
```

soit environ :

```text
16 périodes à 10 kHz
```

Les effacements de secteur n'ont pas été caractérisés, mais ne peuvent pas être supposés compatibles avec une deadline de 100 µs.

En conséquence, les opérations suivantes ne doivent pas être considérées compatibles avec du hard-RT XIP :

```text
NVS write
NVS erase
OTA write
flash erase
```

sans mécanisme supplémentaire.

---

## 9. Statut du temps réel Embewi

Les essais permettent de distinguer clairement deux catégories.

### Temps réel natif rapide

```text
10 kHz sustained execution       : PASS
Wi-Fi simultané                  : PASS
HTTPS/TLS simultané              : PASS
agent vivant                     : PASS
charge CPU ISR                   : PASS
```

Un workload natif peut donc exécuter des boucles rapides tout en cohabitant avec le control-plane.

Cette capacité convient aux traitements acceptant une gigue occasionnelle.

### Hard real-time strict

```text
deadline <100 µs garantie        : FAIL
absence absolue de jitter        : FAIL
flash write pendant RT           : FAIL
```

Embewi ne doit donc pas promettre une garantie hard-RT stricte pour un workload exécuté sur le même MCU que le control-plane.

---

## 10. Règle d'architecture

La séparation retenue devient :

```text
                         EMBEWI
                            │
          ┌─────────────────┴─────────────────┐
          │                                   │
          ▼                                   ▼
   Control-plane                       Workload natif
 Wi-Fi / TLS / API                   RT souple / rapide
 logs / NVS / OTA                    100 Hz → plusieurs kHz
          │                                   │
          └─────────────────┬─────────────────┘
                            │
                     même MCU possible
```

mais :

```text
             HARD REAL-TIME STRICT
                     │
                     ▼
             domaine dédié
```

Le hard-RT doit être confié à un composant dont l'exécution n'est pas perturbable par le control-plane.

Selon le système, cela peut être :

```text
ESC
MCU secondaire
contrôleur moteur
FPGA
coprocesseur temps réel
périphérique matériel autonome
```

---

## 11. Exemple robotique

Pour un système moteur, la séparation recommandée est :

```text
Embewi Agent
    │
    ├── réseau
    ├── configuration
    ├── déploiement
    ├── télémétrie
    └── commandes haut niveau
            │
            ▼
Workload local
    │
    ├── cinématique
    ├── régulation modérée
    ├── capteurs
    └── consignes
            │
            ▼
Contrôleur hard-RT dédié
    │
    ├── commutation
    ├── FOC
    ├── protection courant
    └── boucle électrique
```

Le control-plane ne doit jamais se trouver dans la chaîne indispensable à une échéance électrique dure.

---

## 12. Principe retenu

La règle Embewi est donc :

> Un workload natif peut exécuter des fonctions temps réel directement sur le MCU de l'agent lorsque l'application tolère une gigue bornée mais non garantie. Toute fonction exigeant une deadline stricte et systématiquement respectée doit être exécutée dans un domaine temps réel dédié, indépendant du control-plane.

En particulier :

```text
soft / firm RT :
    autorisé sur le MCU Embewi

hard RT :
    dédié
```

Cette séparation est une propriété d'architecture et non une optimisation optionnelle.

---

## 13. Périmètre des essais

Les verdicts du §9 sont des résultats de **caractérisation** : aucun critère de réussite chiffré n'avait été fixé avant les mesures. Ils s'appliquent aux conditions suivantes, qui ne sont pas toutes celles d'un déploiement réel :

* **Configuration mesurée** : NVS conservé en mémoire (voir §3.1 et §5), aucun print local pendant les fenêtres de mesure (les lignes de log continuaient d'être transmises au flux de logs sortant), instrumentation passive côté agent.
* **Charge HTTPS** : environ une requête par seconde, en lecture seule (`GET /v1alpha1/info` et `/v1alpha1/config`), chacune avec un handshake TLS complet **côté serveur** (l'agent est le serveur). Aucun essai à cadence plus élevée.
* **TLS sortant non exercé** : le heartbeat et le streaming de logs (§5 du contrat) échouaient avant le handshake (« no CA configured »). Le coût d'un handshake TLS **client** sortant n'a pas été mesuré.
* **Écritures flash** : une seule observation (le provisioning d'un certificat, §8) ; aucun effacement de secteur, aucune écriture OTA sous workload actif.
* **Volume** : quelques runs de 60 s par condition, sur une seule carte ESP32-C3.
* **Estimation** : le nombre de lectures de 4096 B par run avant correction (≈130, §5) est déduit du temps de lecture flash cumulé, non compté directement.
