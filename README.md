# Déploiement d'Asterisk sur Kubernetes

Ce projet contient les manifestes Kubernetes pour déployer un serveur VoIP Asterisk.

Le déploiement est décomposé en plusieurs étapes, chacune correspondant à un commit Git.

## 🚀 Comment Déployer

### Prérequis
1.  Un cluster Kubernetes fonctionnel (ex: Minikube, Docker Desktop, k3s).
2.  `kubectl` configuré pour communiquer avec votre cluster.

### Étapes de Déploiement

1.  **Clonez ce dépôt :**
    ```bash
    git clone <URL_DU_REPO>
    cd asterisk-k8s-project
    ```

2.  **(CRUCIAL) Configurez votre IP externe :**
    -   Trouvez l'adresse IP du nœud sur lequel Asterisk va tourner. Pour Minikube : `minikube ip`. Pour d'autres : `kubectl get nodes -o wide`.
    -   Modifiez le fichier `k8s/configmap.yaml` et remplacez la valeur de `externip` par cette adresse IP.

3.  **Appliquez les manifestes avec Kustomize :**
    La commande suivante appliquera tous les fichiers listés dans `kustomization.yaml` dans le bon ordre.
    ```bash
    kubectl apply -k .
    ```

4.  **Vérifiez le déploiement :**
    ```bash
    # Vérifiez que le pod Asterisk est bien en cours d'exécution
    kubectl get pods -l app=asterisk

    # Affichez les logs pour voir le démarrage d'Asterisk
    kubectl logs -f -l app=asterisk
    ```

### 🧪 Comment Tester

1.  **Accédez au CLI d'Asterisk :**
    ```bash
    kubectl exec -it deployment/asterisk-deployment -- asterisk -rvvv
    ```
    Dans la console Asterisk, tapez `sip show peers` pour voir si vos clients sont enregistrés.

2.  **Configurez un client SIP (Softphone) :**
    -   **Serveur/Domaine :** L'adresse IP que vous avez configurée dans `externip`.
    -   **Utilisateur :** `6001`
    -   **Mot de passe :** `pass123`
    -   Faites de même pour un second client avec l'utilisateur `6002`.

3.  **Passez un appel :** Appelez `6002` depuis le client `6001`. L'audio doit fonctionner dans les deux sens !