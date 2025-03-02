Welcome to the docker-basic-web-app wiki!

İlk olarak minikube ile docker arasında bağlantı kurulur
`eval $(minikube docker-env)`

```yaml

# 1️⃣ Geliştirme aşaması - Go uygulamasını derle
FROM golang:1.20 AS builder
WORKDIR /app

# Gerekli dosyaları kopyala
COPY . .

# Go uygulamasını statik olarak derle (küçük ve bağımsız çalışabilmesi için)
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o helloWorld helloWorld.go

# 2️⃣ Son aşama - Küçük ve hafif bir container ile çalıştır
FROM alpine:latest
WORKDIR /root/

# Küçük sistemde çalışması için gerekli dosyaları kopyala
COPY --from=builder /app/helloWorld .

# Uygulamanın çalıştığı portu aç
EXPOSE 8080

# Container başlatıldığında çalıştırılacak komut
CMD ["./helloWorld"]

```

Dockerfile'ım bu şekilde ve build et.

`docker build -t hello-world:latest .`

`deployment.yaml`, Kubernetes ortamında bir uygulamanın nasıl çalışacağını tanımlayan bir manifest dosyasıdır. 

## 1. apiVersion
Deployment için hangi API sürümünü kullanacağınızı belirtir. Genellikle:
`apiVersion: apps/v1`
kullanılır.

## 2. kind
Bu YAML dosyasının ne tür bir Kubernetes objesi olduğunu belirtir. Deployment için:
`kind: Deployment`
## 3. metadata
Deployment hakkında temel bilgileri içerir:
```yaml
metadata:
  name: my-app
  labels:
    app: my-app
```
`name`: Deployment ismi

`labels`: Bu objeye ait etiketler

## 4. spec (Specifikasyon)
Deployment’ın detaylarını içerir.

**a) Replicas (Kaç pod çalışacak?)**
```yaml
spec:
  replicas: 3
```
3 pod çalıştırılacak.

**b) Selector (Podları nasıl seçecek?)**
```yaml
  selector:
    matchLabels:
      app: my-app
```
Bu etiketlere sahip pod'lar yönetilecek.

c) Template (Pod tanımı)
**Pod'un nasıl çalışacağını belirler.**
```yaml
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app-container
        image: my-docker-image:latest
        ports:
        - containerPort: 8080
```
`metadata.labels`: Bu pod'un etiketleri.
`spec.containers`: Çalıştırılacak container'lar.
`name`: Container ismi.
`image`: Kullanılacak Docker imajı (Minikube ile build edilen image'ı kullanmak için eval $(minikube docker-env) komutunu çalıştırmalısınız).
`ports`: Container'ın dinlediği port.
## 5. Güncelleme Stratejileri
Kubernetes’in pod'ları nasıl güncelleyeceğini belirler.
```yaml
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
```
`RollingUpdate`: Kesintisiz güncellemeyi sağlar.

`maxSurge`: Kaç tane yeni pod eklenebilir?

`maxUnavailable`: Güncelleme sırasında kaç pod devre dışı olabilir?

## 6. Kaynak Yönetimi (Opsiyonel)
Pod için CPU ve bellek sınırlarını belirler:
```yaml
        resources:
          limits:
            memory: "512Mi"
            cpu: "500m"
          requests:
            memory: "256Mi"
            cpu: "250m"

```
`deployment.yaml` dosyam

```yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-world-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hello-world
  template:
    metadata:
      labels:
        app: hello-world
    spec:
      containers:
        - name: hello-world
          image: hello-world:latest
          imagePullPolicy: Never  # Lokal image kullanmasını sağla
          ports:
            - containerPort: 8080

```

`kubectl apply -f deployment.yaml` ile Deployment, Podları oluşturulur.

`kubectl get pods` podların çalışıp çalışmadığı kontrol edilir.

`kubectl port-forward deployment/hello-world-app 8080:8080` ile de 8080 portunda çalışan uygulama dışarıya yine 8080 portu ile açılır, yani localhost:8080 ile browserdan uygulamaya ulaşılabilir.

Bu işlemleri daha dinamik hala getirmek içinde `service.yaml` kullanılır.

`service.yaml`, Kubernetes’te Pod'lara erişimi sağlamak ve yük dengeleme yapmak için kullanılır. Pod'lar, dinamik olarak oluşturulup silinebilir ve IP adresleri değişebilir. Service, Pod'lara sabit bir erişim noktası sağlayarak bu sorunu çözer.

## # Service'in Görevi Nedir?
### Pod'ların dinamik IP değişimlerini yönetir:

* Kubernetes'te Pod'lar ölçeklendirme veya yeniden başlatma sırasında farklı IP adresleri alır.
* Service, Pod’ların değişen IP’lerini takip eder ve dış dünyadan sabit bir erişim noktası sağlar.
### Yük dengeleme (Load Balancing) yapar:

* Service birden fazla Pod’a trafik yönlendirebilir.
* Örneğin, 3 tane "my-app" Pod’unuz varsa, Service gelen trafiği bu 3 Pod arasında dengeler.
### Pod'lar arasındaki iletişimi sağlar:

* Service, birden fazla mikroservisin birbiriyle iletişim kurmasına olanak tanır.
* Örneğin, backend Pod’unun database Pod’u ile iletişim kurması gerektiğinde Service kullanılır.

Örnek service yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service  # Servisin adı
spec:
  selector:
    app: my-app  # Bu label’a sahip Pod’lara trafik yönlendir
  ports:
    - protocol: TCP
      port: 80         # Service’in açtığı port
      targetPort: 3000  # Pod'un içinde çalışan uygulamanın portu
  type: ClusterIP
```

**Açıklamalar**
* `metadata.name`: my-service → Service’in adıdır.
* `selector.app`: my-app → app: my-app label’ına sahip Pod'ları bulur ve yönlendirme yapar.
* `ports.port`: 80 → Service’in dışarıdan hangi portu açacağını belirler.
* `ports.targetPort`: 3000 → Pod içindeki uygulamanın çalıştığı port.
* `type`: ClusterIP → Servisin türünü belirler.
  * `ClusterIP` (default): Sadece Kubernetes içinden erişim sağlar.
  * `dePort`: Dış dünyadan erişim sağlar.
  * `LoadBalancer`: Bulut servis sağlayıcıları için otomatik yük dengeleme sağlar.

Benim uygulamamın service yaml'ı

```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-world-service
spec:
  selector:
    app: hello-world  # Deployment ile eşleşmeli
  type: NodePort  # Servisi dış dünyaya açar
  ports:
    - protocol: TCP
      port: 8080      # Servisin Kubernetes içindeki portu
      targetPort: 8080 # Pod'un içinde dinlenen port
      nodePort: 30007  # Dış dünyadan erişilecek port (30000-32767 arası olmalı)
```

`kubectl apply -f service.yaml` service'i kubernetes'e tanıtmak için kullanılır.

`kubectl get services` service'sin başarılı şekilde oluştuğu kontrol edilir.

`minikube service hello-world-service` Bu komut, Minikube’un servis URL’sini otomatik olarak açacaktır.
http://192.168.49.2:30007

http://127.0.0.1:51321
