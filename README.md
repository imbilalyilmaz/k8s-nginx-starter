# ☸️ Kubernetes Nginx Starter

Bu proje, özel olarak oluşturulmuş (custom) bir Docker imajının Kubernetes ortamında orkestre edilmesini sağlayan temel manifest dosyalarını içerir. 

**Amaç:** Docker ile paketlenen "Hello DevOps" uygulamasının, Kubernetes Deployment ve Service objeleri kullanılarak yönetilmesi ve dış dünyaya açılmasıdır.

---

## 📂 Proje Yapısı

| Dosya | Açıklama |
|-------|----------|
| `deployment.yaml` | Uygulamanın **2 replica** (kopya) olarak çalışmasını ve hangi imajı kullanacağını belirler. |
| `service.yaml` | Pod'lara sabit bir giriş kapısı (NodePort) sağlar. |
| `README.md` | Proje dokümantasyonu. |

---

## 🛠 Ön Gereksinimler

* **Docker:** İmajı build etmek için.
* **Minikube** veya **Kind:** Yerel Kubernetes cluster'ı için.
* **kubectl:** Cluster ile iletişim kurmak için.
* **Önceki Adım:** `simple-docker-nginx` imajının build edilmiş olması gerekir.

---

## 🚀 Kurulum Adımları

### 1. İmajın Hazırlanması (Kritik Adım!)
Kubernetes varsayılan olarak imajları Docker Hub'da arar. Yerel imajımızı kullanabilmesi için onu cluster'ın "içine" yüklemeliyiz.

**Minikube Kullanıcıları için:**
```bash
# 1. İmajı Minikube ortamına yükleyin
minikube image load simple-docker-nginx:latest

# Alternatif Yöntem (Build etmeden önce):
# eval $(minikube docker-env)
# docker build -t simple-docker-nginx:latest .
```

**Kind Kullanıcıları için:**
```bash
kind load docker-image simple-docker-nginx:latest
```

### 2. Deployment ve Service'in Uygulanması
Manifest dosyalarını cluster'a gönderin:
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### 3. Durum Kontrolü
Pod'ların `Running` durumunda olduğunu teyit edin:
```bash
kubectl get pods
```

## 🌐 Uygulamaya Erişim
Servis başarıyla oluşturulduktan sonra tarayıcıda görüntülemek için:

**Yöntem A (Minikube Otomatik):**
```bash
minikube service nginx-service
```

**Yöntem B (Port Forwarding - Evrensel):**
```bash
kubectl port-forward service/nginx-service 8080:80
```
Tarayıcıda: http://localhost:8080

## ❓ Sorun Giderme (Troubleshooting)

Hata: `ErrImageNeverPull` veya `ImagePullBackOff`

- Sebep: Kubernetes, belirttiğiniz simple-docker-nginx:latest imajını kendi deposunda bulamadı.

- Çözüm: deployment.yaml dosyasında imagePullPolicy: Never olduğundan emin olun ve 1. Adımdaki imaj yükleme komutunu tekrar çalıştırın.

## 🗑 Temizlik (Clean Up)
Kaynakları silmek için:
```bash
kubectl delete -f deployment.yaml
kubectl delete -f service.yaml
```
