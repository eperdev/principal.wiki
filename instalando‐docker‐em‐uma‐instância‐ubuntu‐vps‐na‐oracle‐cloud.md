# Instalando Docker em uma instância Ubuntu VPS na Oracle Cloud

A instalação do Docker em uma instância Ubuntu VPS na Oracle Cloud envolve conectar-se à sua instância via SSH e seguir os passos padrão de instalação do Docker para Ubuntu.

## 1. Conectar à sua instância Ubuntu na Oracle Cloud:

- Obtenha o endereço IP público da sua instância Oracle Cloud no Console da Oracle Cloud.
- Abra um terminal ou PowerShell e conecte-se via SSH usando o nome de usuário (normalmente `ubuntu`) e sua chave SSH.

```bash
ssh -i /caminho/para/sua/chave_ssh.pem ubuntu@seu_ip_publico_da_instancia
```

## 2. Instalar o Docker Engine no Ubuntu:

- Atualize as listas de pacotes.

```bash
sudo apt update
```

- Instale os pacotes pré-requisitos.

```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```

- Adicione a chave GPG oficial do Docker.

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

- Adicione o repositório do Docker.

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

- Atualize as listas de pacotes novamente para incluir o repositório do Docker:

```bash
sudo apt update
```

- Instale o Docker Engine.

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

- Verifique a instalação do Docker.

```bash
sudo systemctl status docker
```

Este comando deve mostrar que o serviço Docker está ativo e em execução.

## 3. (Opcional) Adicione seu usuário ao grupo docker:

Para executar comandos Docker sem `sudo`, adicione seu usuário ao grupo `docker`.

```bash
sudo usermod -aG docker ${USER}
```

Após executar este comando, você precisará sair e fazer login novamente para que as alterações entrem em vigor.

## 4. (Opcional) Teste o Docker:

Execute a imagem `hello-world` para verificar se o Docker está funcionando corretamente:

```bash
docker run hello-world
```


