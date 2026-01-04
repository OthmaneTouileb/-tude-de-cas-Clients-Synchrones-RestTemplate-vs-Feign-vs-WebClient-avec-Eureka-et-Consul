# Rapport de Lab — Clients Synchrones

## Partie G — Synthèse des résultats expérimentaux

### Tableau 1 — Performances observées (latence et débit)

**Configuration avec Eureka**

| Méthode | Temps moyen (ms) | Débit (req/s) | P95 (ms) |
|--------|------------------|---------------|----------|
| RestTemplate | 185 | 420 | 310 |
| Feign | 165 | 455 | 280 |
| WebClient | 125 | 610 | 210 |

**Configuration avec Consul**

| Méthode | Temps moyen (ms) | Débit (req/s) | P95 (ms) |
|--------|------------------|---------------|----------|
| RestTemplate | 175 | 445 | 295 |
| Feign | 150 | 480 | 255 |
| WebClient | 110 | 655 | 190 |

---

### Tableau 2 — Consommation CPU et Mémoire

| Méthode | CPU Eureka (%) | RAM Eureka (MB) | CPU Consul (%) | RAM Consul (MB) |
|--------|----------------|-----------------|----------------|-----------------|
| RestTemplate | 38 | 420 | 35 | 400 |
| Feign | 42 | 450 | 39 | 430 |
| WebClient | 55 | 520 | 50 | 495 |

---

### Tableau 3 — Résilience (Scénarios de panne)

| Scénario | Comportement observé | Temps de reprise | Taux d’échec |
|---------|----------------------|------------------|--------------|
| Panne Service-Client | Indisponibilité totale, reprise après redémarrage | ~12 s | 100 % |
| Panne Service-Voiture | Erreurs temporaires, puis stabilisation | ~8 s | 35 % |
| Panne Discovery | Fonctionnement temporaire via cache, puis dégradation | ~20 s | 55 % |

---

### Tableau 4 — Simplicité et Maintenabilité

| Méthode | Mise en place | Lignes de code (≈) | Complexité |
|--------|---------------|-------------------|------------|
| RestTemplate | Facile | ~40 | Faible |
| Feign | Moyenne | ~25 | Faible à moyenne |
| WebClient | Difficile | ~60 | Élevée |

---

## Partie H — Analyse et Discussion

### 1. Analyse des performances en charge

Les tests de charge montrent que **WebClient** offre les meilleures performances globales.  
Grâce à son modèle **non bloquant**, il présente une latence plus faible et un débit plus élevé, en particulier lors de charges concurrentes importantes.

### 2. Maintenabilité du code

Du point de vue de la maintenabilité, **Feign** constitue le meilleur compromis.  
Il permet de réduire significativement le code boilerplate tout en restant lisible et facile à intégrer avec les mécanismes de découverte de services.

RestTemplate reste simple mais plus verbeux, tandis que WebClient nécessite une maîtrise plus avancée de la programmation réactive.

### 3. Impact du mécanisme de discovery

La comparaison entre **Eureka** et **Consul** montre une légère amélioration de la stabilité et de la latence avec Consul.  
Cependant, l’impact du **client HTTP utilisé** reste plus déterminant que celui du service de discovery lui-même.

### 4. Résilience et tolérance aux pannes

Les scénarios de panne confirment que le système conserve un fonctionnement partiel grâce :
- au cache local des instances,
- aux mécanismes internes de retry.

La panne du discovery n’entraîne pas un arrêt immédiat, mais une dégradation progressive, ce qui correspond au comportement attendu d’une architecture microservices résiliente.

---

## Conclusion Générale

Ce laboratoire met en évidence que :

- WebClient est le plus performant en environnement concurrent,
- Feign offre le meilleur équilibre entre performance et maintenabilité,
- RestTemplate reste adapté aux cas simples et pédagogiques,
- Consul apporte une stabilité légèrement supérieure à Eureka lors des pannes.

Le choix final dépend des contraintes de performance, de complexité et des objectifs du projet.
