# devops-web-docker-kubernetes

## 🐳 Despliegue y Orquestación de Sitio Web con Docker y Kubernetes 
Implementación integral de un entorno de infraestructura sobre Oracle Linux 9, contenedorización optimizada de una aplicación web corporativa mediante Docker, publicación de imagen en Docker Hub y orquestación de alta disponibilidad con Kubernetes (Minikube).

## 🏗️ Arquitectura y Flujo de Despliegue
1. Servidor Base (Oracle Linux 9): Configuración de máquina virtual, administración mediante usuario con privilegios sudo, aseguramiento de red con firewalld y acceso remoto vía SSH.
2. Contenerización Optimizada (Docker): Creación de una imagen personalizada (webcorporativa:v1) basada en nginx:alpine, estructurando las capas del Dockerfile para aprovechar la caché en actualizaciones frecuentes.
3. Registro Remoto (Docker Hub): Publicación de la imagen en repositorio público (oedeno/webcorporativa:v1) para distribución hacia el clúster.
4. Orquestación y Alta Disponibilidad (Kubernetes): Despliegue de clúster local con Minikube, creación de Pods etiquetados (app: web-corporativa, ambiente: produccion) y escalamiento mediante Deployment a 2 réplicas activas con autorrecuperación.

## 🛠️ Tecnologías Utilizadas
• Sistema Operativo: Oracle Linux 9 (VirtualBox, SSH, Firewalld, DNF)
• Contenedores: Docker Engine, Dockerfile (nginx:alpine), Docker Hub
• Orquestación: Kubernetes (kubectl), Minikube (driver Docker), Manifiestos YAML

## 🚀 Comandos Clave de Ejecución
### 1. Construcción y prueba local en Docker
```bash
docker build -t webcorporativa:v1 .
docker run -d --name webcorporativa -p 8080:80 webcorporativa:v1
```

### 2. Publicación en Docker Hub
```bash
docker tag webcorporativa:v1 oedeno/webcorporativa:v1
docker push oedeno/webcorporativa:v1
```

### 3. Despliegue de alta disponibilidad en Kubernetes
```bash
minikube start --driver=docker
kubectl apply -f kubernetes/deployment-web-corporativa.yaml
kubectl get deployments
kubectl get pods --show-labels
```

## 📸 Evidencias del Despliegue
• Sitio Web Corporativo en Contenedor Nginx

• Imagen Publicada en Docker Hub

<<<<<<< Updated upstream
• Clúster Kubernetes con 2 Réplicas Activas
=======
• Clúster Kubernetes con 2 Réplicas Activas
>>>>>>> Stashed changes
