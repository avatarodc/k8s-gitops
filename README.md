# GitOps avec Kubernetes, Helm et Argo CD

Mise en pratique du GitOps : l'état du cluster est décrit dans ce dépôt, et Argo CD l'applique automatiquement à chaque commit.

*GitOps practice project: Argo CD keeps a Kubernetes cluster in sync with this repository.*

## Fonctionnement

```mermaid
flowchart LR
    D[Commit sur main] --> R[Dépôt Git]
    R --> A[Argo CD]
    A -->|rendu du chart Helm| K[Cluster Kubernetes]
    K -->|écart détecté| A
```

- **Synchronisation automatique :** un commit sur `main` suffit pour déployer.
- **`selfHeal` :** une modification faite à la main dans le cluster est annulée.
- **`prune` :** une ressource retirée de Git est retirée du cluster.
- **Retour arrière :** un `git revert` restaure l'état précédent, comme le montre l'historique du dépôt.

## Contenu

| Chemin | Rôle |
|---|---|
| `application.yaml` | Application Argo CD `monapp-dev` |
| `charts/monapp` | Chart Helm (Deployment, Service, Ingress, HTTPRoute, HPA) |
| `charts/monapp/values-dev.yaml` | Développement : 1 réplica |
| `charts/monapp/values-prod.yaml` | Production : 3 réplicas et ressources réservées |

L'application déployée est une image `nginx` de démonstration.

## Essayer

Il faut un cluster Kubernetes où Argo CD est installé dans l'espace de noms `argocd`.

```bash
kubectl apply -f application.yaml
kubectl get pods -n monapp-dev
```

Pour voir les manifestes sans rien déployer :

```bash
helm template monapp charts/monapp -f charts/monapp/values-dev.yaml
```
