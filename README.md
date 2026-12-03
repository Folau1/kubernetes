
# Домашнее задание. "Установка Kubernetes кластера"

## Задание 1. Установить кластер k8s с 1 мастер ноду

### Выбор способа установки

Для развёртывания кластера Kubernetes, я выбрал kubeadm, как указано в лонгриде. Данный инструмент позволяет самостоятельно выполнить настройку компонентов кластера и лучше разобраться в процессе его установки.

В качестве среды виртуализации используется Hyper-V.

### Используемые технологии

| Компонент | Версия или название |
|---|---|
| Операционная система | Ubuntu Server 24.04.4 LTS |
| Kubernetes | v1.33.13 |
| Способ установки | kubeadm |
| Container Runtime | containerd 2.2.1 |
| Сетевой плагин | Flannel |
| Хранилище состояния кластера | etcd |

### Подготовка серверов

На всех подготовленных нодах были выполнены следующие действия:

- Проверена сетевая связность между серверами.
- Проверены уникальные имена серверов.
- Отключён swap.
- Подключены модули ядра overlay и br_netfilter.
- Включена маршрутизация IPv4.
- Настроен containerd с использованием SystemdCgroup.
- Установлены kubeadm, kubelet и kubectl.

### Инициализация управляющей ноды

Сервер node2 я выбрал в качестве основного. На нем инициализировал Control plane с помощью kubeadm

IP-адрес управляющей ноды: 192.168.1.151

В качестве сети подов выбран диапазон: 10.244.0.0/16.

Хранилище etcd запущено непосредственно на управляющей ноде.

### Настройка сетевого взаимодействия

Для организации сетевого взаимодействия между подами установил плагин "Flannel".

Flannel развёрнут в виде DaemonSet, благодаря чему сетевой компонент автоматически запускается на каждой ноде кластера.

### Подключение рабочих нод

Подключение рабочих нод производится с помощью команды kubeadm join.

Текущее состояние инфраструктуры:

| Имя ноды | IP-адрес | Роль |
|---|---|---|
| node2 | 192.168.1.151 | Control Plane |
| node1 | 192.168.1.150 | Worker |

Оставшиеся три рабочие ноды будут добавлены на следующем этапе.

### Проверка работоспособности кластера

Для проверки кластера сделал:

```
root@node2:~# kubectl get nodes -o wide
NAME    STATUS   ROLES           AGE   VERSION    INTERNAL-IP     EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION      CONTAINER-RUNTIME
node1   Ready    <none>          41m   v1.33.13   192.168.1.150   <none>        Ubuntu 24.04.4 LTS   6.8.0-151-generic   containerd://2.2.1
node2   Ready    control-plane   53m   v1.33.13   192.168.1.151   <none>        Ubuntu 24.04.4 LTS   6.8.0-151-generic   containerd://2.2.1
root@node2:~# kubectl get pods -A -o wide
NAMESPACE      NAME                            READY   STATUS    RESTARTS   AGE   IP              NODE    NOMINATED NODE   READINESS GATES
kube-flannel   kube-flannel-ds-gb7rr           1/1     Running   0          34m   192.168.1.151   node2   <none>           <none>
kube-flannel   kube-flannel-ds-zswb9           1/1     Running   0          34m   192.168.1.150   node1   <none>           <none>
kube-system    coredns-674b8bbfcf-g22nm        0/1     Running   0          53m   10.244.0.3      node2   <none>           <none>
kube-system    coredns-674b8bbfcf-zp9kb        0/1     Running   0          53m   10.244.0.2      node2   <none>           <none>
kube-system    etcd-node2                      1/1     Running   0          53m   192.168.1.151   node2   <none>           <none>
kube-system    kube-apiserver-node2            1/1     Running   0          53m   192.168.1.151   node2   <none>           <none>
kube-system    kube-controller-manager-node2   1/1     Running   0          53m   192.168.1.151   node2   <none>           <none>
kube-system    kube-proxy-cssz8                1/1     Running   0          53m   192.168.1.151   node2   <none>           <none>
kube-system    kube-proxy-dqvtn                1/1     Running   0          41m   192.168.1.150   node1   <none>           <none>
kube-system    kube-scheduler-node2            1/1     Running   0          53m   192.168.1.151   node2   <none>           <none>
root@node2:~# kubectl get nodes -o custom-columns=NAME:.metadata.name,POD-CIDR:.spec.podCIDR
NAME    POD-CIDR
node1   10.244.1.0/24
node2   10.244.0.0/24
root@node2:~#
```

На текущем этапе обе подключённые ноды находятся в состоянии Ready. Основные компоненты Control Plane и сетевой плагин Flannel успешно запущены.

### Добавляем ещё 3 ноды.

Теперь создаем ещё 3 вирт машины и добавляем ноды:

![alt text](image.png)

Примерно так выглядит инфраструктура.
![alt text](image-1.png)

Присутствует 5 нод.

### Итоговая конфигурация кластера

В итоге получаем 5 нод:

| Нода | IP-адрес | Роль |
|---|---|---|
| node2 | 192.168.1.151 | Master |
| node1 | 192.168.1.150 | Worker |
| masterts | 192.168.1.149 | Worker |
| node3 | 192.168.1.33 | Worker |
| olesya | 192.168.1.152 | Worker |

На всех нодах используется Kubernetes v1.33.13
и контейнерный runtime containerd 2.2.1.

Все пять нод успешно подключены к кластеру
и находятся в состоянии Ready.

### Проверка размещения etcd

Хранилище etcd размещено на управляющей ноде node2.
Компонент находится в состоянии Running.

![alt text](image-2.png)

### Проверка сетевого плагина

В качестве CNI используется Flannel, развёрнутый
в виде DaemonSet.

На каждой ноде кластера запущен экземпляр
сетевого компонента Flannel.

![alt text](image-3.png)

## Общий вывод

В ходе выполнения домашнего задания был развёрнут
кластер Kubernetes с помощью kubeadm, состоящий
из одной управляющей и четырёх рабочих нод.

В качестве контейнерного runtime используется containerd,
а сетевое взаимодействие обеспечивается плагином Flannel.

Хранилище etcd размещено на управляющей ноде.
Все пять нод успешно подключены к кластеру
и находятся в состоянии Ready.