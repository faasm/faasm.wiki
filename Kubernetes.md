Faasm can be deployed to Kubernetes to create a distributed set-up. The configuration files are found in the `k8s`
directory. This has the following components:

- A load balancer handling incoming calls
- A single `edge` pod which parses the calls and input data
- A `redis` pod which holds the function calls in a queue
- Multiple `worker` pods which pull calls off the queue, execute them (and any chained calls), then put the results into another Redis queue.

## Using a Kubernetes deployment

The quickest way to play with a Kubernetes deployment is to SSH onto the master node and get the URL for the Faasm edge service:

```
kubectl get service edge --namespace=faasm
```

You can then hit one of the dummy functions with:

```
curl -X POST http://<endpoint_ip>:8080/f/simon/echo/ -d "hello world"
```

## Deploying to Kubernetes

Deployment to Kubernetes is handled via the make target:

```
make setup-k8
```

## Function storage

Clearly all worker pods need access to the WASM function files. For now these are held on an NFS share hosted on the master Kubernetes node. This could be replaced by an object store in future.

