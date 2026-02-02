# Nextcloud e Samba com Docker

Este projeto utiliza Docker e Docker Compose para implantar uma instância do Nextcloud e um servidor de arquivos Samba, ambos compartilhando os mesmos dados e operando na mesma rede.

## Pré-requisitos

Antes de começar, certifique-se de ter os seguintes softwares instalados em seu sistema:

-   [Docker](https://docs.docker.com/get-docker/)
-   [Docker Compose](https://docs.docker.com/compose/install/)

## ⚙️ Configuração

Siga estes passos com atenção para configurar o ambiente antes de iniciar os serviços.

### 1. Estrutura de Pastas (Armazenamento Compartilhado)

O arquivo `compose.yaml` está configurado para montar diretórios do seu servidor (o "host") para dentro dos contêineres do Nextcloud e do Samba. É assim que os arquivos ficam disponíveis em ambos os serviços simultaneamente.

**Ação necessária:**
Você **precisa** editar o arquivo `compose.yaml` e alterar os caminhos de exemplo (`/path/to/data1`, `/path/to/data2`, etc.) para os caminhos corretos onde seus discos ou pastas de armazenamento estão no seu servidor.

**Importante:** Os caminhos devem ser os mesmos para os serviços `nextcloud-app` e `samba`.

Exemplo de alteração no `compose.yaml`:

```yaml
# ...
  nextcloud-app:
    volumes:
      # ...
      # Altere os caminhos da ESQUERDA para corresponder ao seu servidor
      - /seu/caminho/real/para/dados1:/mnt/data1
      - /seu/caminho/real/para/dados2:/mnt/data2
# ...
  samba:
    volumes:
      # Altere os caminhos da ESQUERDA para corresponder ao seu servidor
      - /seu/caminho/real/para/dados1:/share/data1
      - /seu/caminho/real/para/dados2:/share/data2
# ...
```

### 2. Segurança das Credenciais (Obrigatório)

Para evitar expor senhas e usuários diretamente no arquivo de configuração, usamos um arquivo de ambiente (`.env`).

**Ações necessárias:**

1.  **Crie um arquivo** na raiz do projeto chamado `.env`, caso ainda não tenha criado.
2.  **Copie o conteúdo abaixo** para dentro do arquivo `.env` e substitua os valores pelos seus dados seguros:

    ```env
    # Senhas para o banco de dados MariaDB
    MYSQL_ROOT_PASSWORD=sua_senha_root_super_segura
    MYSQL_PASSWORD=sua_senha_de_usuario_nextcloud_segura

    # Credenciais para o Samba
    SAMBA_USER=nome_de_usuario_samba
    SAMBA_PASSWORD=senha_para_o_samba
    ```

3.  Certifique-se de que seu `compose.yaml` está usando essas variáveis (com a sintaxe `${VARIAVEL}`). O arquivo gerado já está configurado para isso.

## 🚀 Como Usar

Com as configurações acima concluídas, você pode iniciar o ambiente.

1.  **Iniciar os serviços:**
    Abra um terminal na pasta do projeto e execute o comando para iniciar os contêineres em segundo plano.

    ```bash
    docker-compose up -d
    ```

2.  **Verificar o status:**
    Para ver se os contêineres estão rodando corretamente, use o comando:

    ```bash
    docker-compose ps
    ```

    Você deverá ver os três serviços (`nextcloud-db`, `nextcloud-app` e `samba`) com o status `Up` ou `running`.

### Acesso aos Serviços

#### Nextcloud
Abra seu navegador e acesse a interface do Nextcloud através do endereço do seu servidor na porta `8080`.

-   `http://<IP_DO_SEU_SERVIDOR>:8080`
-   (Se local) `http://localhost:8080`

Na primeira vez, você precisará criar uma conta de administrador para o Nextcloud.

#### Samba
Você pode acessar os compartilhamentos de rede do Samba a partir de qualquer computador na mesma rede (Windows, macOS, Linux).

-   No Windows, abra o Explorador de Arquivos e digite na barra de endereço: `\\<IP_DO_SEU_SERVIDOR>`
-   No macOS, abra o Finder e vá em "Ir" > "Conectar ao Servidor" e digite: `smb://<IP_DO_SEU_SERVIDOR>`

Você precisará usar o usuário e senha (`SAMBA_USER`, `SAMBA_PASSWORD`) que definiu no arquivo `.env`.

## 🛑 Parar o Ambiente

Para parar todos os contêineres, execute:

```bash
docker-compose down
```

Este comando irá parar e remover os contêineres, mas todos os seus dados serão mantidos.
