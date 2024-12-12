### 1. Launch NodeClaim

- execute the command to create a NodeClaim: `kubectl apply -f examples/v1-nodeclaim-gpu.yaml`

<img width="810" alt="image" src="https://github.com/user-attachments/assets/af7f03b4-a390-4ecb-90d6-5ec465a64534" />

- NodeClaim Lifecycle controller: https://github.com/Azure/gpu-provisioner/blob/main/vendor/sigs.k8s.io/karpenter/pkg/controllers/nodeclaim/lifecycle/controller.go

- If gpu-provisioner component restarted during node launch, the process will be resumed after gpu-provisioner started.
https://github.com/rambohe-ch/gpu-provisioner/blob/c33136c46447449449f98d00b0ca15e73dacea28/pkg/providers/instance/instance.go#L105

### 2. Remove NodeClaim

- execute the command to delete specified NodeClaim: `kubectl delete -f examples/v1-nodeclaim-gpu.yaml`

<img width="878" alt="image" src="https://github.com/user-attachments/assets/aefe01f1-fdb9-4f82-9840-8c67a99c1443" />

- If there is no related node for the NodeClaim, the NodeClaim finalizer will be removed directly instead of blocking util node is ready.
- If NodeClaim is deleted during node launch, cloudprovider instance and node will be leaked. we add a new controller named `instance garbage collection controller` to cleanup leaked resource.

### 3. Remove Node

- execute the command to delete specified Node: `kubectl delete node {Node-Name}`

<img width="879" alt="image" src="https://github.com/user-attachments/assets/df91de8d-53a3-44ed-80cc-b25ab287a694" />


### 4. Remove NodePool

- Delete the specified NodePool on the AKS portal.

- Our expectation is that NodeClaim will be leaked. [nodeclaim.garbagecollection controller](https://github.com/kubernetes-sigs/karpenter/blob/v1.0.4/pkg/controllers/nodeclaim/garbagecollection/controller.go) should garbage collect it. but in AKS this controller will not take effect.
- When the backend agent pool is removed, The node in AKS will be deleted, so [node termination controller] will be triggered, which in turn triggers the [nodeclaim termination controller]. As a result, no NodeClaims will be leaked when backend agent pools are removed.

- Combine these three workflows, resource removal sequence in gpu-provisioner is: CloudProvider Instance --> Node --> NodeClaim

### 5. CloudProvider Instances Garbage Collect

- execute the command to create a NodeClaim: `kubectl apply -f examples/v1-nodeclaim-gpu.yaml`
- then execute the command to delete the NodeClaim in 1min: `kubectl delete -f examples/v1-nodeclaim-gpu.yaml`

<img width="874" alt="image" src="https://github.com/user-attachments/assets/664d3b93-ff8b-421e-8183-a9ba3d7a0b5c" />

- If NodeClaim is deleted during node launch, cloudprovider instance and node will be leaked.
- Instance Garbage Collect Controller will iterate all cloud provider instances in every 2min, and cleanup all leaked instances and nodes.
- code link: https://github.com/Azure/gpu-provisioner/blob/main/pkg/controllers/instance/garbagecollection/controller.go


### 6. Node NotReady

- delete the specified node on the AKS portal. when node becomes not ready, NodeClaim status will also become not ready.
- if node not ready status exceeds 10min, NodeClaim garbage collect controller will delete the related NodeClaim. But it seems that RP has deleted node in AKS cluster before NodeClaim garbage collect controller takes affect.

<img width="586" alt="image" src="https://github.com/user-attachments/assets/b3a9f613-9632-436f-b80a-f0ca0116958a" />

- set ready condition false: https://github.com/Azure/gpu-provisioner/blob/6899cbac6138e4c9480bad7ea880104e5d584525/vendor/sigs.k8s.io/karpenter/pkg/controllers/nodeclaim/lifecycle/nodeready.go#L58
- garbage collect NodeClaim when not ready exceeds 10min: https://github.com/Azure/gpu-provisioner/blob/6899cbac6138e4c9480bad7ea880104e5d584525/vendor/sigs.k8s.io/karpenter/pkg/controllers/nodeclaim/garbagecollection/controller.go#L102
