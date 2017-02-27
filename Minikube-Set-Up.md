1. Follow https://kubernetes.io/docs/getting-started-guides/minikube/#installation

2. Get access to https://github.com/egovernments/k8s-aws

3. Clone https://github.com/egovernments/k8s-aws
   * `git clone https://github.com/egovernments/k8s-aws`

4. Start minikube
   * `minikube start`
   By default, it starts the virtualbox/kvm node with 2G RAM and one CPU core. This should be enough, unless your machine can afford to give more share to the node.
   In case, you can give more share, you can start the minkube with the following command, with more CPU cores and RAM - 
   * `minikube start --cpus 2 --memory 4096`

5. Make sure minikube context is set
   * `kubectl config use-context minikube`

6. Go to folder where k8s-aws is cloned
   `cd k8s-aws`

7. Run the following command to apply all namespaces to the cluster
   `kubectl apply -f definitions/cluster/egov-namespaces.yml`

8. Run the following command to apply zookeeper, kafka and postgres(Yes, you have to run postgres within the cluster for now) to the cluster
   * `kubectl apply -f definitions/cluster/app/backbone/zookeeper.yml`
   * `kubectl apply -f definitions/cluster/app/backbone/kafka.yml`
   * `kubectl apply -f definitions/cluster/app/backbone/postgres.yml`

9. Pick the services that you want to run inside the cluster. Minikube its CPU cycles and memory after running 8 services. So, be aware that you cant run all services in cluster at once.

   To run pgr-rest in the cluster,
    * `kubectl apply -f definitions/cluster/app/pgr/pgr-rest.yml`
