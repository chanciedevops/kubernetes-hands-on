kind setup guide line

## Everything kubernatees either manifest file / yml file

Take one ec2 install ubantu os ,Install the docker
on linux:
# For AMD64 / x86_64
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
# For ARM64
[ $(uname -m) = aarch64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-arm64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

To check the version
ubuntu@ip-172-31-27-1:~$ sudo mv ./kind /usr/local/bin/kind
Why iam moving this-> sudo mv ./kind /usr/local/bin/kind (if we move this to bin then no need ./kind for use kind )
ubuntu@ip-172-31-27-1:~$ kind version
kind v0.33.0 go1.26.7 linux/amd64
ubuntu@ip-172-31-27-1:~$

what Kind will do -> It help us to create cluster

now we want install cubectl for manage cluster

Install kubectl binary with curl on Linux
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

   ubuntu@ip-172-31-27-1:~$ curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
100     64 100     64   0      0   5004      0                              0
ubuntu@ip-172-31-27-1:~$ echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
kubectl: OK
ubuntu@ip-172-31-27-1:~$ 
ubuntu@ip-172-31-27-1:~$ chmod +x ./kubectl
ubuntu@ip-172-31-27-1:~$ ls -l
total 59408
-rwxrwxr-x 1 ubuntu docker 60825760 Dec 22 07:31 kubectl
-rw-rw-r-- 1 ubuntu docker       64 Dec 22 07:31 kubectl.sha256
ubuntu@ip-172-31-27-1:~$ 

buntu@ip-172-31-27-1:~$ ./kubectl version
Client Version: v1.38.0
Kustomize Version: v5.8.3
The connection to the server localhost:8080 was refused - did you specify the right host or port?
ubuntu@ip-172-31-27-1:~$ 

ubuntu@ip-172-31-27-1:~$ sudo mv ./kubectl /usr/local/bin/kubectl
ubuntu@ip-172-31-27-1:~$ ls -l
total 4
-rw-rw-r-- 1 ubuntu docker 64 Dec 22 07:31 kubectl.sha256
ubuntu@ip-172-31-27-1:~$ kubectl version
Client Version: v1.38.0
Kustomize Version: v5.8.3
The connection to the server localhost:8080 was refused - did you specify the right host or port?
ubuntu@ip-172-31-27-1:~$ 


3. Crete a cluster we need a configuration file (yml/manifest)
create yml file
ubuntu@ip-172-31-27-1:~/kubernates_practice$ cat cluster.yml 

kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    image: kindest/node:v1.31.2
  - role: worker
    image: kindest/node:v1.31.2
  - role: worker
    image: kindest/node:v1.31.2
cluster.yml
ubuntu@ip-172-31-27-1:~/kubernates_practice$ ls
cluster.yml
ubuntu@ip-172-31-27-1:~/kubernates_practice$ kind create cluster --config cluster.yml --name chancie-cluster

ubuntu@ip-172-31-27-1:~/kubernates_practice$ kubectl get nodes
NAME                            STATUS   ROLES           AGE     VERSION
chancie-cluster-control-plane   Ready    control-plane   3m15s   v1.31.2
chancie-cluster-worker          Ready    <none>          3m2s    v1.31.2
chancie-cluster-worker2         Ready    <none>          3m2s    v1.31.2


4. create a name space

vim namespace.yml
kind: Namespace

ubuntu@ip-172-31-27-1:~/kubernates_practice$ kubectl apply -f namespace.yml
namespace/nginx-ns created
ubuntu@ip-172-31-27-1:~/kubernates_practice$ kubectl get namespace
NAME                 STATUS   AGE
default              Active   21h
kube-node-lease      Active   21h
kube-public          Active   21h
kube-system          Active   21h
local-path-storage   Active   21h
nginx-ns             Active   4m38s
ubuntu@ip-172-31-27-1:~/kubernates_practice$ cat namespace.yml 
apiVersion: v1
kind: Namespace
metadata:
  name: nginx-ns
ubuntu@ip-172-31-27-1:~/kubernates_practice$ 

5. Create Pod

ubuntu@ip-172-31-27-1:~/kubernates_practice$ kubectl get pods -n nginx-ns
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   0          2m14s
ubuntu@ip-172-31-27-1:~/kubernates_practice$ cat pod.yml 
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  namespace: nginx-ns
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80

ubuntu@ip-172-31-27-1:~/kubernates_practice$ 
