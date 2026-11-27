# net-lab · Diagnostic réseau Kubernetes

Lab de dépannage en conditions d'astreinte : une boutique déployée sur Kubernetes ne fonctionne pas, le socle réseau (Gateway API + NetworkPolicies) a été écrit par un collègue absent, et 6 tickets tombent.

**Résultat : 7/7 [OK]** — un commit par ticket.

## Environnement

- Cluster **k3d** (k3s) : 1 server + 2 agents
- Ingress : **Traefik** via la **Gateway API** (`Gateway` + `HTTPRoute`)
- Sécurité réseau : **NetworkPolicies** avec `default-deny-all`

```
Internet ──> Traefik ──> shop-gateway (shop-edge)
                           └─ HTTPRoute shop.local (shop)
                                ├─ /         -> frontend
                                └─ /catalog  -> catalog (shared)
frontend ──> api ──> db            (namespace shop)
prometheus (monitoring) ──> api /metrics, db
```

## Règles du lab

1. Pas de `kubectl edit` : on corrige les fichiers, puis `apply`
2. Pas de correction sans preuve
3. Validation par `make test`
4. Un commit par ticket

## Méthode : R · S · P · M (+ D)

On suit le trajet de la requête et on s'arrête à la première étape qui ne colle pas.

| Étape | Je vérifie | Commande |
|---|---|---|
| **D**NS (trafic interne) | le nom est-il traduit ? | `nslookup <svc>.<ns>.svc.cluster.local` |
| **R**oute | la Gateway accepte-t-elle la route ? | `kubectl describe httproute` → `Status` |
| **S**ervice | le Service trouve-t-il ses Pods ? | `kubectl describe svc` → `Endpoints` |
| **P**od | l'appli répond-elle de l'intérieur ? | `kubectl exec … -- wget localhost:<port>` |
| **M**ur | une NetworkPolicy bloque-t-elle ? | `kubectl describe netpol` + `--show-labels` |

Pour isoler une panne : changer **une seule chose** par test (même requête, autre point de départ).

## Tickets

| # | Symptôme | Couche | Cause | Correction |
|---|---|---|---|---|
| T1 | 404 | Route | Le namespace `shop` ne portait pas le label exigé par `allowedRoutes` de la Gateway (`NotAllowedByListeners`) | Label `gateway-access=true` sur le namespace |
| T2 | 502 | Mur | La NetworkPolicy attendait `app=traefik`, le pod Traefik porte `app.kubernetes.io/name=traefik` | Sélecteur corrigé (sans toucher aux pods de `kube-system`) |
| T3 | 500 puis 503 | Route + Service | Route cross-namespace sans `ReferenceGrant`, puis selector du Service `catalogue` ≠ `catalog` | `ReferenceGrant` dans `shared` + selector corrigé |
| T4 | `bad address 'api'` | DNS + Mur | La policy DNS visait `k8s-app=coredns`, le vrai label est `k8s-app=kube-dns` | Sélecteur corrigé (a aussi débloqué api → db) |
| T5 | Prometheus ne lit plus `/metrics` | Mur | La policy cherchait un namespace `name=monitoring` inexistant | Label sur le namespace `monitoring` |
| T6 | La base est lisible par n'importe quel pod | Mur | `namespaceSelector: {}` en **OU** = tout le cluster autorisé | Fusion en **ET** : namespace `monitoring` + `app=prometheus` |

## Ce que j'en retiens

- **Un sélecteur qui ne vise rien ne déclenche aucune erreur** (5 tickets sur 6). On le prouve avec `kubectl get … -l <le même sélecteur>`.
- Codes HTTP vus de Traefik : **404** pas de route · **500** route sans droit sur le Service · **503** Service sans Pod · **502** Pod injoignable.
- Lire le `Status` des objets Gateway API : `Status: True/False` avant le `Reason`.
- `from` d'une NetworkPolicy : 1 élément avec 2 sélecteurs = **ET**, 2 éléments = **OU**, `{}` = tout.
- Le port d'une NetworkPolicy est celui du **conteneur**, pas celui du Service.
- Les NetworkPolicies sont **stateful** : la réponse d'une connexion autorisée passe sans règle.
- CoreDNS garde le nom historique `kube-dns` pour son Service et son label.
- Les pannes s'empilent : en corriger une peut en révéler une autre.

## Lancer le lab

```bash
make up      # déploie
make test    # recette
make status  # vue d'ensemble
make down    # tout supprimer
```
