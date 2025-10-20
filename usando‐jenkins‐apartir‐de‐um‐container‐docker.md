# Usando o jenkins apartir de um container docker 

Para usar o Jenkins em um container Docker para criar pipelines de CI/CD, é preciso seguir um processo que envolve a configuração do ambiente Docker, a instalação do Jenkins em um contêiner, a integração com um sistema de controle de versão (como o Git) e a criação de um pipeline que utilize o Docker para construir, testar e implantar seu projeto. 

### 1. Pré-requisitos

Certifique-se de que o Docker esteja instalado e em execução em sua máquina. 

### 2. Executar o Jenkins em um container Docker

A maneira mais recomendada de executar o Jenkins é usando uma imagem Docker oficial, que já vem pré-configurada. 

##### 2.1 Baixar e executar a imagem LTS (Long-Term Support):

```sh
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```

- --name jenkins: Define um nome para o seu container.
- -p 8080:8080: Mapeia a porta 8080 do contêiner para a porta 8080 da sua máquina, onde a interface web do Jenkins será acessada.
- -p 50000:50000: Mapeia a porta 50000 para a comunicação com agentes de build do Jenkins, se necessário.
- -v jenkins_home:/var/jenkins_home: Cria um volume persistente para armazenar os dados do Jenkins, garantindo que suas configurações e projetos não sejam perdidos ao reiniciar o contêiner.

##### 2.2 Obter a senha inicial:

Acesse os logs do contêiner para encontrar a senha de administrador inicial.

```sh
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

##### 2.3 Acessar o Jenkins:
Abra seu navegador e vá para http://localhost:8080. Insira a senha inicial obtida no passo anterior para desbloquear a instalação.

##### 2.4 Concluir a configuração:
Siga as instruções para instalar os plugins sugeridos e criar seu primeiro usuário administrador. 

### 3. Configurar a integração com o Docker
Para que o Jenkins possa construir imagens Docker e executar contêineres, ele precisa de acesso ao daemon do Docker na sua máquina. Uma maneira segura é mapear o socket do Docker.

- _Instale o plugin Docker_: No painel do Jenkins, vá em **Gerenciar Jenkins > Plugins** e instale o plugin **Docker Pipeline**.
- _Configure o Docker_: Adicione suas credenciais do Docker Hub (se necessário) em **Gerenciar Jenkins > Credenciais > Sistema > Credenciais globais**. 

##### 3.1 Pare o container do Jenkins:
```sh
docker stop jenkins
```

##### 3.2 Inicie o container novamente, mas com o mapeamento do socket:
```sh
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts
```
- -v /var/run/docker.sock:/var/run/docker.sock: Compartilha o socket do Docker da máquina hospedeira com o contêiner do Jenkins, permitindo que ele execute comandos do Docker. 

### 4. Crie o projeto de pipeline 
- Crie um novo item: No painel do Jenkins, clique em Novo Item.
- Escolha Pipeline: Selecione Pipeline como o tipo de trabalho e dê um nome ao projeto.
- Configure o Pipeline: Na seção "Pipeline", selecione "Definição: Script de pipeline do SCM" e configure o "SCM" para Git.
- Adicione o Jenkinsfile: Seu projeto deve ter um arquivo chamado Jenkinsfile na raiz, que define os passos do seu pipeline. 

### 5. Defina o Jenkinsfile
Um exemplo básico de Jenkinsfile para CI/CD com Docker:
```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                // Constrói a imagem Docker
                script {
                    docker.build("minha-imagem-app:latest")
                }
            }
        }
        stage('Test') {
            steps {
                // Executa os testes (pode ser um script ou outro comando)
                script {
                    docker.image("minha-imagem-app:latest").inside {
                        sh 'echo "Executando testes..."'
                    }
                }
            }
        }
        stage('Deploy') {
            steps {
                // Implanta a nova imagem em produção (usando scripts ou outros plugins)
                script {
                    docker.image("minha-imagem-app:latest").push() // Exemplo: empurrando para o Docker Hub
                    sh 'docker stop meu-container-prod || true'
                    sh 'docker rm meu-container-prod || true'
                    sh 'docker run -d --name meu-container-prod -p 80:80 minha-imagem-app:latest'
                }
            }
        }
    }
}
```
### 5. Conecte o repositório e acione o pipeline
- Configure webhooks: No seu repositório Git (ex: GitHub), configure um webhook para enviar notificações para o seu Jenkins quando houver um push no código.
- Disparo automático: Com o webhook configurado, o Jenkins será acionado automaticamente a cada push, executando o pipeline que você definiu no Jenkinsfile. 
