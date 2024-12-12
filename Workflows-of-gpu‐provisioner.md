### 1. Launch NodeClaim

- execute the command to create a NodeClaim: `kubectl apply -f examples/v1-nodeclaim-gpu.yaml`

<img width="810" alt="image" src="https://github.com/user-attachments/assets/af7f03b4-a390-4ecb-90d6-5ec465a64534" />

- NodeClaim Lifecycle controller: https://github.com/Azure/gpu-provisioner/blob/main/vendor/sigs.k8s.io/karpenter/pkg/controllers/nodeclaim/lifecycle/controller.go

- If gpu-provisioner component restarted during node launch, the process will be resumed after gpu-provisioner started.
https://github.com/rambohe-ch/gpu-provisioner/blob/c33136c46447449449f98d00b0ca15e73dacea28/pkg/providers/instance/instance.go#L105

### 2. Remove NodeClaim

<img width="878" alt="image" src="https://github.com/user-attachments/assets/aefe01f1-fdb9-4f82-9840-8c67a99c1443" />

- If there is no related node for the NodeClaim, the NodeClaim finalizer will be removed directly instead of blocking util node is ready.
- If NodeClaim is deleted during node launch, cloudprovider instance and node will be leaked. we add a new controller named `instance garbage collection controller` to cleanup leaked resource.

### 3. Remove Node

<img width="879" alt="image" src="https://github.com/user-attachments/assets/df91de8d-53a3-44ed-80cc-b25ab287a694" />

- Combine these two workflows, resource removal sequence is: CloudProvider Instance --> Node --> NodeClaim

### 4. CloudProvider Instances Garbage Collect

<img width="874" alt="image" src="https://github.com/user-attachments/assets/664d3b93-ff8b-421e-8183-a9ba3d7a0b5c" />

- If NodeClaim is deleted during node launch, cloudprovider instance and node will be leaked.
- Instance Garbage Collect Controller will iterate all cloud provider instances in every 2min, and cleanup all leaked instances and nodes.
- code link: https://github.com/Azure/gpu-provisioner/blob/main/pkg/controllers/instance/garbagecollection/controller.go


### 5. Node NotReady

<img width="586" alt="image" src="https://github.com/user-attachments/assets/b3a9f613-9632-436f-b80a-f0ca0116958a" />

- set ready condition false: https://github.com/Azure/gpu-provisioner/blob/6899cbac6138e4c9480bad7ea880104e5d584525/vendor/sigs.k8s.io/karpenter/pkg/controllers/nodeclaim/lifecycle/nodeready.go#L58
- garbage collect NodeClaim when not ready exceeds 10min: https://github.com/Azure/gpu-provisioner/blob/6899cbac6138e4c9480bad7ea880104e5d584525/vendor/sigs.k8s.io/karpenter/pkg/controllers/nodeclaim/garbagecollection/controller.go#L102
