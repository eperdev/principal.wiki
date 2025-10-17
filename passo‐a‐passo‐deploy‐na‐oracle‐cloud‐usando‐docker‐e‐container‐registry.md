# 📋 Passo-a-Passo para Deploy na Oracle Cloud usando Docker e Container Registry

Um passo-a-passo completo para fazer o deploy da sua aplicação Java/Spring/MongoDB na Oracle Cloud usando o Container Registry:


### **Pré-requisitos Verificados**
- ✅ Máquina Oracle Cloud com Docker instalado
- ✅ Dockerfile funcionando no projeto
- ✅ Aplicação Java/Spring/MongoDB

### **Fase 1: Preparação do Ambiente**

#### **1.1 Obter Token de Autenticação**

```bash
# Na Console da Oracle Cloud:
# 1. Menu Perfil → Configurações do usuário
# 2. Tokens de Autenticação → Gerar Token
# 3. Copiar token imediatamente (não será exibido novamente)
```

#### **1.2 Descobrir Namespace da Tenancy**

```bash
# Na Console da Oracle Cloud:
# Menu Perfil → Tenancy → Campo "Namespace do Serviço Object Storage"
```

### **Fase 2: Build da Imagem Docker**

#### **2.1 Fazer build da imagem localmente**

```bash
# No diretório do seu projeto (onde está o Dockerfile)
docker build -t minha-app-java:latest .
```

#### **2.2 Testar a imagem localmente**
```bash
docker run -d -p 8080:8080 --name minha-app-test minha-app-java:latest
```

### **Fase 3: Preparação para o Container Registry**

#### **3.1 Login no Container Registry**

```bash
# Formato: docker login <registry-domain>
docker login phx.ocir.io
# ou
docker login ocir.us-phoenix-1.oci.oraclecloud.com

# Credenciais:
# Username: <tenancy-namespace>/<seu-email>
# Password: <token-de-autenticação>
```

**Exemplo:**

```bash
docker login phx.ocir.io
# Username: ansh81vru1zp/joao.silva@empresa.com
# Password: [cole o token aqui]
```

### **Fase 4: Tag e Push da Imagem**

#### **4.1 Criar tag para o Container Registry**
```bash
# Formato: docker tag <imagem-local> <registry-domain>/<tenancy-namespace>/<repo-name>:<version>
docker tag minha-app-java:latest phx.ocir.io/ansh81vru1zp/minha-app-java:1.0.0
```

#### **4.2 Fazer push da imagem**

```bash
docker push phx.ocir.io/ansh81vru1zp/minha-app-java:1.0.0
```

### **Fase 5: Deploy na Máquina Oracle Cloud**

#### **5.1 Na máquina Oracle Cloud, fazer login no registry**

```bash
docker login phx.ocir.io
# Mesmas credenciais do passo 3.1
```

#### **5.2 Pull da imagem**

```bash
docker pull phx.ocir.io/ansh81vru1zp/minha-app-java:1.0.0
```

#### **5.3 Executar a aplicação**

```bash
# Opção 1: Apenas a aplicação (se MongoDB estiver em serviço separado)
docker run -d \
  --name minha-app-prod \
  -p 8080:8080 \
  -e SPRING_DATA_MONGODB_URI=mongodb://mongodb-server:27017/minhadb \
  phx.ocir.io/ansh81vru1zp/minha-app-java:1.0.0

# Opção 2: Com MongoDB no mesmo container (se usar Dockerfile multi-stage)
docker run -d \
  --name minha-app-completa \
  -p 8080:8080 \
  -p 27017:27017 \
  phx.ocir.io/ansh81vru1zp/minha-app-java:1.0.0
```

#### **5.4 Usar Docker Compose (recomendado)**

Crie um arquivo `docker-compose.yml`:
```yaml
version: '3.8'
services:
  mongodb:
    image: mongo:latest
    container_name: mongodb
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=senha123

  app:
    image: phx.ocir.io/ansh81vru1zp/minha-app-java:1.0.0
    container_name: minha-app
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATA_MONGODB_URI=mongodb://admin:senha123@mongodb:27017/minhadb?authSource=admin
    depends_on:
      - mongodb

volumes:
  mongodb_data:
```

Execute:
```bash
docker-compose up -d
```

### **Fase 6: Verificação e Monitoramento**

#### **6.1 Verificar se containers estão rodando**

```bash
docker ps
```

#### **6.2 Verificar logs da aplicação**

```bash
docker logs minha-app-prod -f
```

#### **6.3 Testar a aplicação**

```bash
curl http://localhost:8080/actuator/health
```

### **Fase 7: Configurações de Rede (Opcional)**

#### **7.1 Abrir portas no firewall da Oracle Cloud**

```bash
# No painel da Oracle Cloud:
# Rede → Redes Virtuais na Nuvem → Sua VCN → Listas de Segurança
# Adicionar regras para as portas 8080 (app) e 27017 (MongoDB se necessário)
```

### **Comandos Úteis para Manutenção**

#### **Atualizar aplicação**

```bash
# 1. Fazer novo build e push
docker build -t minha-app-java:1.0.1 .
docker tag minha-app-java:1.0.1 phx.ocir.io/ansh81vru1zp/minha-app-java:1.0.1
docker push phx.ocir.io/ansh81vru1zp/minha-app-java:1.0.1

# 2. Na máquina de produção
docker pull phx.ocir.io/ansh81vru1zp/minha-app-java:1.0.1
docker stop minha-app-prod
docker rm minha-app-prod
docker run -d --name minha-app-prod -p 8080:8080 phx.ocir.io/ansh81vru1zp/minha-app-java:1.0.1
```

#### **Backup do MongoDB**

```bash
docker exec mongodb mongodump --uri="mongodb://admin:senha123@localhost:27017" --out=/backup
```

---

### **📝 Exemplo de Dockerfile (para referência)**

```dockerfile
FROM openjdk:11-jre-slim
WORKDIR /app
COPY target/minha-app-*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### **⚠️ Considerações Importantes**

1. **Segurança**: Use variáveis de ambiente para senhas e não as hardcode
2. **Logs**: Configure logging adequado para monitoramento
3. **Backups**: Implemente estratégia de backup para o MongoDB
4. **SSL**: Configure SSL para produção
5. **Monitoramento**: Use health checks e métricas do Spring Boot Actuator

Este passo-a-passo cobre todo o processo desde o build local até o deploy em produção na Oracle Cloud! 🚀