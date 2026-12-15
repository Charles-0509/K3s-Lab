# K3s-Lab

## 删掉一个 Pod，网站还在吗？

在一台已安装 K3s 的闲置 Linux Server 上打开两个终端，进入 [web.yaml](web.yaml) 所在目录。需要 `sudo`、`curl` 和拉取 `nginx:alpine` 镜像的网络条件。单节点即可完成练习，无需开放公网端口。

先在清单里找三处 `app: web`。Deployment 用它匹配自己管理的 Pod，模板把它写到每个 Pod 上，Service 靠它找到后端。改动副本数时，Service 的配置保持不变。

## 1. 确认环境，再创建两个副本

```sh
sudo k3s kubectl get nodes -o wide
sudo k3s kubectl get namespace k8s-lab
```

确认节点属于自己的实验集群且状态为 `Ready`。第二条命令只有明确返回 `NotFound`，提示 `k8s-lab` 不存在时，才继续。若已有同名命名空间或遇到其他错误，请先停下，避免覆盖已有资源。

```sh
sudo k3s kubectl apply -f web.yaml
sudo k3s kubectl -n k8s-lab rollout status deployment/web --timeout=180s
sudo k3s kubectl -n k8s-lab get deploy,rs,pods,svc -o wide
sudo k3s kubectl -n k8s-lab get endpointslice -l kubernetes.io/service-name=web -o wide
```

预期看到 `web` 的 `READY` 为 `2/2`，一个 ReplicaSet 和两个 `1/1` 的 Pod。比较 Pod 的 IP 和 EndpointSlice 的 `ENDPOINTS` 列。等两个 Pod 都通过就绪探针后，这里应能找到这两个地址。记下 Service 的 `CLUSTER-IP`。

## 2. 用两条路径访问 Nginx

终端 A 启动临时转发，保持运行。

```sh
sudo k3s kubectl -n k8s-lab port-forward svc/web 8080:80 --address 127.0.0.1
```

在**同一台服务器**的终端 B 发出请求。

```sh
curl -i http://127.0.0.1:8080/
```

预期看到 `200 OK` 和 `Welcome to nginx!`。这次转发会选中一个 Pod，无法用它验证多副本负载均衡。回到终端 A，按 `Ctrl+C` 停止转发。

还可以在默认 IPv4 单节点 K3s 的 Server 上直接请求 Service，走一次集群内的转发路径。

```sh
service_ip=$(sudo k3s kubectl -n k8s-lab get svc web -o jsonpath='{.spec.clusterIP}')
curl --noproxy '*' --max-time 5 -i "http://${service_ip}:80/"
```

## 3. 删掉一个 Pod，观察谁来补位

在终端 A 持续观察 Pod 的名字和 IP。

```sh
sudo k3s kubectl -n k8s-lab get pods -l app=web -o wide --watch
```

终端 B 取出第一个匹配的 Pod 名字，只删除这一个。

```sh
pod=$(sudo k3s kubectl -n k8s-lab get pods -l app=web -o jsonpath='{.items[0].metadata.name}')
sudo k3s kubectl -n k8s-lab delete pod "$pod"
```

看终端 A。旧 Pod 开始终止，ReplicaSet 创建另一个名字不同的 Pod，让运行中的副本数恢复到 2。新 Pod 的 IP 可能变化。等它显示 `1/1`，按 `Ctrl+C` 退出观察，再在终端 B 检查后端和网站。

```sh
sudo k3s kubectl -n k8s-lab get endpointslice -l kubernetes.io/service-name=web -o wide
service_ip=$(sudo k3s kubectl -n k8s-lab get svc web -o jsonpath='{.spec.clusterIP}')
curl --noproxy '*' --max-time 5 -i "http://${service_ip}:80/"
```

原来的 Service 地址仍可使用。单节点上的两个副本能应对单个 Pod 被删除的情况，主机宕机时两个副本都会受影响。

## 4. 扩到三个副本，再恢复

```sh
sudo k3s kubectl -n k8s-lab scale deployment/web --replicas=3
sudo k3s kubectl -n k8s-lab rollout status deployment/web --timeout=180s
sudo k3s kubectl -n k8s-lab get deploy,pods,endpointslice -o wide
```

检查 Deployment 是否变为 `3/3`，后端数量是否同步增加。再把期望副本数调回清单里的 2。

```sh
sudo k3s kubectl -n k8s-lab scale deployment/web --replicas=2
sudo k3s kubectl -n k8s-lab rollout status deployment/web --timeout=180s
sudo k3s kubectl -n k8s-lab get deploy,pods,svc -o wide
```

## 遇到问题时

```sh
sudo k3s kubectl -n k8s-lab describe pods -l app=web
sudo k3s kubectl -n k8s-lab logs -l app=web --tail=10 --prefix
sudo k3s kubectl -n k8s-lab describe svc web
sudo k3s kubectl -n k8s-lab get pods --show-labels
```

- `Pending` 或 `ImagePullBackOff` 时，先看 Pod 描述末尾的 `Events`，检查调度、节点资源和镜像拉取错误。
- Pod 显示 `Running` 但仍为 `0/1` 时，检查就绪探针访问 `/` 的结果和 Nginx 日志。
- Service 没有可用后端时，对照 `Selector`、Pod 标签和 `READY`。端口转发提示 `address already in use` 时，把转发和请求中的 `8080` 同时改成 `18080`。

## 清理

**仅当 `k8s-lab` 由你为本次实验新建，且没有放入其他需要保留的资源时执行。** 删除命名空间会一并删除其中的所有资源。

```sh
sudo k3s kubectl delete namespace k8s-lab
```
