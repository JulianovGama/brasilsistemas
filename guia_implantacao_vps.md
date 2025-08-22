# Guia Completo: Implantação da Evolution API em um Servidor VPS

## Introdução

Este guia detalhado tem como objetivo fornecer um passo a passo completo para a implantação da Evolution API em um Servidor Virtual Privado (VPS). Utilizar um VPS para hospedar sua instância da Evolution API oferece maior controle, escalabilidade e desempenho em comparação com ambientes de desenvolvimento locais. Abordaremos desde a configuração inicial do servidor até a exposição segura da API com um domínio personalizado e certificado SSL, garantindo que sua aplicação esteja pronta para uso em produção.

Um VPS é uma máquina virtual que reside em um servidor físico, mas opera como um servidor dedicado. Ele oferece recursos garantidos (CPU, RAM, armazenamento) e um ambiente isolado, o que é ideal para aplicações que exigem estabilidade e segurança. A Evolution API, sendo uma solução robusta para integração com o WhatsApp, se beneficia enormemente de um ambiente de hospedagem dedicado como um VPS, permitindo que você gerencie suas instâncias do WhatsApp de forma eficiente e confiável.

## Pré-requisitos

Antes de iniciar o processo de implantação, certifique-se de que você possui os seguintes pré-requisitos:

1.  **Servidor VPS:** Um servidor VPS com acesso root ou sudo. Recomenda-se uma distribuição Linux baseada em Debian/Ubuntu (como Ubuntu Server 22.04 LTS) devido à sua popularidade, vasta documentação e facilidade de uso. Certifique-se de que o VPS tenha recursos suficientes para a sua demanda (mínimo de 2GB de RAM e 2 vCPUs para começar, mas pode variar dependendo do volume de mensagens e instâncias do WhatsApp).
2.  **Acesso SSH:** Capacidade de acessar seu servidor via SSH. Você precisará de um cliente SSH (como o Terminal no macOS/Linux ou PuTTY/WSL no Windows).
3.  **Domínio Registrado:** Um nome de domínio registrado (ex: `api.seusite.com.br`) que você possa configurar para apontar para o endereço IP do seu VPS. Isso é essencial para acessar sua API de forma amigável e para a configuração de certificados SSL.
4.  **Conhecimento Básico de Linux:** Familiaridade com comandos básicos do terminal Linux.
5.  **Docker e Docker Compose:** Embora instalaremos no VPS, é útil ter uma compreensão básica de como o Docker e o Docker Compose funcionam, especialmente o arquivo `docker-compose.yml` que você já preparou.
6.  **Evolution API `docker-compose.yml` e `.env`:** Os arquivos `docker-compose.yml` e `.env` da sua configuração local da Evolution API, que você já testou e confirmou que funcionam.

## 1. Configuração Inicial do Servidor VPS

Esta seção aborda as etapas iniciais de configuração do seu servidor VPS para garantir segurança e um ambiente de trabalho adequado.

### 1.1. Conectando-se ao Servidor via SSH

O primeiro passo é conectar-se ao seu servidor VPS usando SSH. Você precisará do endereço IP do seu VPS e das credenciais de acesso (geralmente `root` e sua senha, ou um usuário com privilégios sudo).

```bash
ssh root@SEU_ENDERECO_IP_DO_VPS
```

Se esta for a primeira vez que você se conecta, o sistema pode perguntar se você deseja aceitar a chave de host. Digite `yes` e pressione Enter.

### 1.2. Atualizando o Sistema

É crucial garantir que seu sistema operacional esteja atualizado com os pacotes de segurança mais recentes. Execute os seguintes comandos:

```bash
sudo apt update
sudo apt upgrade -y
```

O comando `sudo apt update` atualiza a lista de pacotes disponíveis, e `sudo apt upgrade -y` instala todas as atualizações pendentes, com `-y` para confirmar automaticamente.

### 1.3. Criando um Novo Usuário com Privilégios Sudo (Recomendado)

Operar como usuário `root` diretamente não é uma boa prática de segurança. É altamente recomendável criar um novo usuário com privilégios `sudo` e usá-lo para a maioria das suas tarefas.

```bash
adduser SEU_USUARIO
usermod -aG sudo SEU_USUARIO
```

Substitua `SEU_USUARIO` pelo nome de usuário que você deseja criar. Você será solicitado a definir uma senha para este novo usuário e preencher algumas informações opcionais. Após criar o usuário, você pode sair da sessão `root` e logar com o novo usuário:

```bash
exit
ssh SEU_USUARIO@SEU_ENDERECO_IP_DO_VPS
```

### 1.4. Configurando o Firewall (UFW)

Um firewall é essencial para proteger seu servidor, permitindo apenas o tráfego necessário. O UFW (Uncomplicated Firewall) é uma ferramenta fácil de usar para gerenciar regras de firewall no Ubuntu.

Primeiro, permita o tráfego SSH para que você não perca o acesso ao servidor:

```bash
sudo ufw allow OpenSSH
```

Em seguida, habilite o UFW:

```bash
sudo ufw enable
```

Você será avisado de que o comando pode interromper as conexões SSH existentes. Digite `y` e pressione Enter. Agora, seu firewall está ativo. Posteriormente, adicionaremos regras para as portas da Evolution API e do Nginx.

## 2. Instalação do Docker e Docker Compose

Nesta seção, instalaremos o Docker Engine e o Docker Compose no seu servidor VPS, que são os pilares para rodar a Evolution API em contêineres.

### 2.1. Instalando o Docker Engine

O Docker Engine é o serviço principal que executa e gerencia contêineres Docker. Vamos instalá-lo usando o repositório oficial do Docker para garantir a versão mais recente e estável.

Primeiro, instale alguns pacotes necessários que permitem ao `apt` usar pacotes via HTTPS:

```bash
sudo apt install ca-certificates curl gnupg lsb-release -y
```

Em seguida, adicione a chave GPG oficial do Docker:

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

Agora, configure o repositório do Docker:

```bash
echo \
  


  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Atualize novamente a lista de pacotes e instale o Docker Engine, containerd e Docker Compose (plugin):

```bash
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

Verifique se o Docker está funcionando corretamente:

```bash
sudo systemctl status docker
```

Você deve ver um status `active (running)`.

### 2.2. Adicionando Seu Usuário ao Grupo Docker

Para evitar ter que usar `sudo` toda vez que executar um comando Docker, adicione seu usuário ao grupo `docker`:

```bash
sudo usermod -aG docker SEU_USUARIO
```

Substitua `SEU_USUARIO` pelo nome do usuário que você criou anteriormente. Para que as alterações tenham efeito, você precisará sair e entrar novamente na sua sessão SSH:

```bash
exit
ssh SEU_USUARIO@SEU_ENDERECO_IP_DO_VPS
```

Após reconectar, você pode testar o Docker sem `sudo`:

```bash
docker run hello-world
```

Isso deve baixar e executar uma imagem de teste, confirmando que o Docker está configurado corretamente para o seu usuário.

## 3. Preparando os Arquivos da Evolution API

Agora que o Docker está instalado, é hora de transferir os arquivos `docker-compose.yml` e `.env` para o seu servidor VPS.

### 3.1. Criando o Diretório do Projeto

Crie um diretório para o seu projeto da Evolution API no seu servidor. É uma boa prática criar um diretório dedicado para cada aplicação.

```bash
mkdir ~/evolution-api
cd ~/evolution-api
```

### 3.2. Transferindo os Arquivos `docker-compose.yml` e `.env`

Você pode transferir os arquivos do seu computador local para o VPS usando `scp` (Secure Copy Protocol). Abra um **novo terminal no seu computador local** (não no VPS) e execute os seguintes comandos:

```bash
scp /caminho/para/seus/arquivos/docker-compose.yml SEU_USUARIO@SEU_ENDERECO_IP_DO_VPS:~/evolution-api/
scp /caminho/para/seus/arquivos/.env SEU_USUARIO@SEU_ENDERECO_IP_DO_VPS:~/evolution-api/
```

Substitua `/caminho/para/seus/arquivos/` pelo caminho real onde seus arquivos `docker-compose.yml` e `.env` estão salvos no seu computador local. Certifique-se de que o arquivo `.env` contenha a `AUTHENTICATION_API_KEY` que você definiu.

**Importante:** Se você ainda não tem os arquivos `docker-compose.yml` e `.env` prontos, consulte a seção 

"Guia de Implementação da Evolution API com Docker" na resposta anterior para criá-los.

## 4. Executando a Evolution API com Docker Compose

Com os arquivos transferidos para o seu VPS, você pode iniciar a Evolution API.

### 4.1. Iniciando os Contêineres

No terminal do seu VPS, certifique-se de estar no diretório `~/evolution-api` e execute o seguinte comando:

```bash
docker compose up -d
```

Este comando fará o download das imagens Docker necessárias (se ainda não estiverem em cache), criará os contêineres e os iniciará em segundo plano. O `-d` significa 


"detached" mode, o que significa que os contêineres rodarão em segundo plano e você poderá continuar usando o terminal.

### 4.2. Verificando o Status dos Contêineres

Para verificar se todos os serviços estão rodando corretamente, execute:

```bash
docker compose ps
```

Você deverá ver o status `running` para `evolution-api`, `postgres` e `redis`.

### 4.3. Acessando o Manager da Evolution API

Por padrão, a Evolution API estará acessível na porta `8080` do seu VPS. Para verificar se ela está funcionando, você pode tentar acessá-la diretamente pelo IP do seu VPS:

```
http://SEU_ENDERECO_IP_DO_VPS:8080/manager
```

Neste ponto, você já tem a Evolution API rodando no seu VPS. No entanto, acessá-la diretamente pelo IP e porta não é o ideal para produção, especialmente por questões de segurança e usabilidade. As próximas seções abordarão como configurar um domínio, SSL e um proxy reverso para uma implantação mais robusta.

## 5. Configuração de Domínio e DNS

Para que sua Evolution API seja acessível através de um nome de domínio amigável (ex: `api.seusite.com.br`) e para que você possa configurar um certificado SSL, é necessário configurar seu domínio.

### 5.1. Apontando o Domínio para o VPS

Você precisará acessar o painel de controle do seu provedor de domínio (onde você registrou `seusite.com.br`) e criar um registro `A` ou `CNAME` que aponte para o endereço IP do seu VPS.

*   **Registro A:** Se você deseja que um subdomínio (ex: `api.seusite.com.br`) aponte diretamente para o IP do seu VPS, crie um registro `A` com o nome `api` e o valor sendo o `SEU_ENDERECO_IP_DO_VPS`.
*   **Registro CNAME:** Se você já tem um registro `A` para o seu domínio principal e quer que o subdomínio seja um alias, você pode usar um `CNAME`. No entanto, para este caso, um registro `A` é geralmente mais direto.

**Exemplo de Configuração DNS (no painel do seu provedor de domínio):**

| Tipo de Registro | Nome/Host | Valor/Aponta para | TTL (Tempo de Vida) |
| :--------------- | :-------- | :---------------- | :------------------ |
| `A`              | `api`     | `SEU_ENDERECO_IP_DO_VPS` | `3600` (ou padrão)  |

Após configurar o DNS, pode levar algumas horas (até 48 horas, embora geralmente seja mais rápido) para que as alterações se propaguem pela internet. Você pode verificar a propagação usando ferramentas online como `dnschecker.org`.

## 6. Configuração de Proxy Reverso (Nginx) e SSL (Certbot)

Um proxy reverso (Nginx) é essencial para:

*   **Segurança:** Oculta a porta `8080` da Evolution API do acesso direto da internet.
*   **SSL/HTTPS:** Permite a instalação de certificados SSL (Let's Encrypt via Certbot) para criptografar o tráfego.
*   **Gerenciamento de Tráfego:** Encaminha as requisições do seu domínio para a porta correta do contêiner Docker.

### 6.1. Instalando Nginx

```bash
sudo apt install nginx -y
```

Após a instalação, o Nginx deve iniciar automaticamente. Você pode verificar seu status:

```bash
sudo systemctl status nginx
```

Você deve ver `active (running)`.

### 6.2. Configurando o Firewall para Nginx

Permita o tráfego HTTP (porta 80) e HTTPS (porta 443) através do UFW:

```bash
sudo ufw allow 'Nginx Full'
sudo ufw reload
```

### 6.3. Criando o Arquivo de Configuração do Nginx para a Evolution API

Crie um novo arquivo de configuração para o seu domínio:

```bash
sudo nano /etc/nginx/sites-available/evolution-api.conf
```

Cole o seguinte conteúdo, substituindo `api.seusite.com.br` pelo seu domínio:

```nginx
server {
    listen 80;
    server_name api.seusite.com.br;

    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Salve e feche o arquivo (Ctrl+X, Y, Enter).

### 6.4. Ativando a Configuração do Nginx

Crie um link simbólico para ativar a configuração e remova a configuração padrão do Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/evolution-api.conf /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
```

Teste a sintaxe do Nginx para garantir que não há erros:

```bash
sudo nginx -t
```

Se tudo estiver `ok`, reinicie o Nginx para aplicar as alterações:

```bash
sudo systemctl restart nginx
```

Agora, se você acessar `http://api.seusite.com.br/manager` (substituindo pelo seu domínio), você deverá ver a interface do Manager da Evolution API. Se não funcionar, verifique a propagação do DNS e a configuração do Nginx.

### 6.5. Instalando Certbot e Configurando SSL (HTTPS)

O Certbot é uma ferramenta que automatiza a obtenção e renovação de certificados SSL gratuitos do Let's Encrypt.

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Agora, execute o Certbot para obter e instalar o certificado SSL para o seu domínio:

```bash
sudo certbot --nginx -d api.seusite.com.br
```

Siga as instruções na tela. O Certbot irá perguntar seu e-mail, aceitar os termos de serviço e se você deseja redirecionar todo o tráfego HTTP para HTTPS (recomendado). Escolha a opção de redirecionamento. O Certbot irá automaticamente modificar seu arquivo de configuração do Nginx para incluir as configurações SSL.

Após a conclusão, sua Evolution API estará acessível via HTTPS em `https://api.seusite.com.br/manager`.

### 6.6. Verificando a Renovação Automática do Certificado

Os certificados do Let's Encrypt são válidos por 90 dias. O Certbot instala um cron job ou um timer do systemd para renová-los automaticamente. Você pode testar o processo de renovação:

```bash
sudo certbot renew --dry-run
```

Se o teste for bem-sucedido, a renovação automática está configurada corretamente.

## 7. Configuração do Webhook para Produção

Na seção anterior, você aprendeu a configurar o webhook localmente. Para produção, a lógica é a mesma, mas a URL do seu webhook deve ser publicamente acessível.

### 7.1. Exemplo de Configuração de Webhook

Seu site ou aplicação que receberá os eventos do webhook deve estar hospedado em um servidor com um domínio e SSL configurados (ex: `https://seusite.com.br/webhook-receiver`).

Você pode configurar o webhook de duas maneiras:

1.  **Via Variável de Ambiente (Global no `.env`):**

    Edite seu arquivo `.env` no VPS (no diretório `~/evolution-api`):

    ```bash
nano ~/evolution-api/.env
    ```

    Adicione ou modifique as linhas:

    ```
WEBHOOK_GLOBAL_URL=https://seusite.com.br/webhook-receiver
WEBHOOK_GLOBAL_ENABLED=true
    ```

    Após salvar as alterações, reinicie os contêineres Docker para que as novas variáveis de ambiente sejam carregadas:

    ```bash
docker compose down
docker compose up -d
    ```

2.  **Via Chamada de API (Específico por Instância):**

    Para configurar um webhook para uma instância específica, faça uma requisição `POST` para o endpoint `webhook/set` da sua Evolution API, usando o seu domínio público:

    ```bash
curl --location --request POST 'https://api.seusite.com.br/webhook/set/NOME_DA_INSTANCIA' \
--header 'apikey: SUA_CHAVE_SECRETA_AQUI' \
--header 'Content-Type: application/json' \
--data '{
    "url": "https://seusite.com.br/webhook-receiver",
    "enabled": true,
    "events": [
        "messages.upsert",
        "qrcode.updated",
        "connection.update"
    ]
}'
    ```

    Substitua `NOME_DA_INSTANCIA` pelo nome da sua instância e `SUA_CHAVE_SECRETA_AQUI` pela sua chave de API.

### 7.2. Criando o Receptor de Webhook no Seu Site

No seu site (`https://seusite.com.br/webhook-receiver`), você precisará ter um script ou uma rota que escute requisições `POST`. Este script receberá o JSON enviado pela Evolution API e poderá processá-lo (ex: salvar no banco de dados, enviar notificações, etc.).

**Exemplo Simplificado (Node.js com Express):**

```javascript
const express = require('express');
const bodyParser = require('body-parser');
const app = express();
const port = 3000;

app.use(bodyParser.json());

app.post('/webhook-receiver', (req, res) => {
    console.log('Webhook recebido:', req.body);
    // Aqui você processaria os dados do webhook
    // Por exemplo, verificar o tipo de evento e agir de acordo
    if (req.body.event === 'messages.upsert') {
        console.log('Nova mensagem:', req.body.data.message.text);
        // Lógica para lidar com a nova mensagem
    }
    res.status(200).send('Webhook recebido com sucesso!');
});

app.listen(port, () => {
    console.log(`Servidor de webhook rodando em http://localhost:${port}`);
});
```

**Exemplo Simplificado (Python com Flask):**

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/webhook-receiver', methods=['POST'])
def webhook_receiver():
    data = request.json
    print('Webhook recebido:', data)
    # Aqui você processaria os dados do webhook
    # Por exemplo, verificar o tipo de evento e agir de acordo
    if data.get('event') == 'messages.upsert':
        print('Nova mensagem:', data['data']['message']['text'])
        # Lógica para lidar com a nova mensagem
    return jsonify({'status': 'success', 'message': 'Webhook recebido com sucesso!'}), 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Lembre-se de que, para que esses exemplos funcionem, você precisaria ter o Node.js ou Python instalados no seu servidor web e configurar um proxy reverso (como Nginx) para encaminhar as requisições do seu domínio para a porta onde seu receptor de webhook está rodando.

## 8. Interagindo com a API via Chamadas HTTP

Com a Evolution API implantada e acessível via HTTPS, você pode interagir com ela usando qualquer cliente HTTP (como `curl`, Postman, ou bibliotecas HTTP em suas linguagens de programação).

### 8.1. Autenticação

Todas as requisições para a Evolution API exigem a chave de API (token) que você configurou no arquivo `.env`. Esta chave deve ser enviada no cabeçalho `apikey`.

### 8.2. Exemplos de Chamadas

Substitua `https://api.seusite.com.br` pelo seu domínio, `NOME_DA_INSTANCIA` pelo nome da sua instância e `SUA_CHAVE_SECRETA_AQUI` pela sua chave de API.

**Enviar Mensagem de Texto:**

```bash
curl --location 'https://api.seusite.com.br/message/sendText/NOME_DA_INSTANCIA' \
--header 'apikey: SUA_CHAVE_SECRETA_AQUI' \
--header 'Content-Type: application/json' \
--data '{
    "number": "5511999999999",
    "options": {
        "delay": 1200,
        "presence": "composing"
    },
    "textMessage": {
        "text": "Olá do meu VPS!"
    }
}'
```

**Obter Status da Instância:**

```bash
curl --location 'https://api.seusite.com.br/instance/connectionState/NOME_DA_INSTANCIA' \
--header 'apikey: SUA_CHAVE_SECRETA_AQUI'
```

**Obter QR Code (se a instância não estiver conectada):**

```bash
curl --location 'https://api.seusite.com.br/instance/qrcode/NOME_DA_INSTANCIA' \
--header 'apikey: SUA_CHAVE_SECRETA_AQUI'
```

## 9. Boas Práticas de Segurança e Manutenção

Manter sua Evolution API segura e funcionando sem problemas é crucial. Aqui estão algumas boas práticas:

*   **Mantenha o Sistema Atualizado:** Regularmente execute `sudo apt update && sudo apt upgrade -y` no seu VPS para manter o sistema operacional e os pacotes de segurança atualizados.
*   **Mantenha o Docker Atualizado:** Fique atento às atualizações das imagens Docker da Evolution API e do Docker Engine. Periodicamente, você pode puxar as novas imagens e recriar seus contêineres.
*   **Chave de API Segura:** Nunca compartilhe sua `AUTHENTICATION_API_KEY`. Use senhas fortes e considere usar variáveis de ambiente ou um sistema de gerenciamento de segredos em ambientes de produção.
*   **Firewall Restritivo:** Mantenha seu UFW configurado para permitir apenas as portas essenciais (SSH, HTTP, HTTPS). Não abra portas desnecessárias.
*   **Backups:** Implemente uma rotina de backup para os volumes Docker (`evolution_instances`, `evolution_store`, `pg_data`) para evitar perda de dados em caso de falha do VPS.
*   **Monitoramento:** Monitore o uso de recursos (CPU, RAM, disco) do seu VPS para garantir que ele está lidando bem com a carga e para identificar possíveis gargalos.
*   **Logs:** Verifique os logs dos contêineres Docker (`docker compose logs -f evolution-api`) para depurar problemas e monitorar a atividade da API.
*   **HTTPS Obrigatório:** Sempre use HTTPS para todas as comunicações com sua API. O Nginx com Certbot já garante isso.
*   **Limitar Acesso ao Manager:** Se você não usa o Manager frequentemente, considere protegê-lo com autenticação básica do Nginx ou limitar o acesso a IPs específicos.

## 10. Solução de Problemas Comuns

*   **


**Contêineres Docker não iniciam:**
    *   Verifique os logs: `docker compose logs`
    *   Verifique se as portas necessárias (8080) não estão sendo usadas por outro processo no VPS: `sudo netstat -tulnp | grep 8080`
    *   Verifique se há erros no seu `docker-compose.yml` ou `.env`.
*   **Não consigo acessar a API pelo domínio:**
    *   Verifique a propagação do DNS (`dnschecker.org`).
    *   Verifique a configuração do Nginx: `sudo nginx -t` e `sudo systemctl status nginx`.
    *   Verifique as regras do UFW: `sudo ufw status`.
    *   Certifique-se de que o Nginx está apontando para a porta correta do contêiner Docker (8080).
*   **API não envia/recebe mensagens:**
    *   Verifique o status da instância no Manager da Evolution API. O QR Code foi escaneado e a instância está conectada?
    *   Verifique os logs da Evolution API: `docker compose logs evolution-api`.
    *   Certifique-se de que sua chave de API está correta no cabeçalho `apikey`.
    *   Verifique a conectividade de rede do seu VPS (se ele pode acessar os servidores do WhatsApp).
*   **Webhook não está funcionando:**
    *   Verifique se a URL do webhook está correta e é publicamente acessível.
    *   Verifique os logs da Evolution API para ver se há erros ao tentar enviar o webhook.
    *   Verifique os logs do seu servidor de webhook para ver se ele está recebendo as requisições.
    *   Certifique-se de que o firewall do seu servidor de webhook permite o tráfego de entrada na porta configurada.

## Conclusão

Parabéns! Você concluiu a implantação da Evolution API em seu servidor VPS. Seguindo este guia, você estabeleceu uma infraestrutura robusta e segura para gerenciar suas integrações com o WhatsApp. Lembre-se de que a manutenção contínua, o monitoramento e a aplicação de boas práticas de segurança são essenciais para garantir a estabilidade e o desempenho da sua aplicação em produção.

Com sua Evolution API rodando em um ambiente dedicado, você tem o controle total sobre seus dados e operações, permitindo que você construa soluções escaláveis e confiáveis para suas necessidades de comunicação via WhatsApp.

## Referências

[1] Documentação Oficial da Evolution API: [https://doc.evolution-api.com/v1/pt/install/docker](https://doc.evolution-api.com/v1/pt/install/docker)
[2] Documentação Oficial do Docker: [https://docs.docker.com/](https://docs.docker.com/)
[3] Documentação Oficial do Nginx: [https://nginx.org/en/docs/](https://nginx.org/en/docs/)
[4] Documentação Oficial do Certbot (Let's Encrypt): [https://certbot.eff.org/](https://certbot.eff.org/)
[5] Ferramenta de Verificação de Propagação DNS: [https://dnschecker.org/](https://dnschecker.org/)


