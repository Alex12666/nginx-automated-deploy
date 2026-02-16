# Automação de Web Server Nginx (AWS)

Projeto focado em automação de infraestrutura (DevOps) para provisionamento rápido de servidores Web em instâncias Ubuntu na AWS.

##  Funcionalidades
* Atualização automática de repositórios do sistema.
* Instalação do servidor Nginx.
* Configuração de página index.html personalizada com data de deploy.
* Gerenciamento de inicialização do serviço via Systemd.

##  Tecnologias Utilizadas
* **Bash Script**: Lógica de automação.
* **Nginx**: Servidor Web.
* **AWS EC2**: Infraestrutura em nuvem.
* **SSH**: Comunicação segura e deploy via Git.

##  Como utilizar
1. Conecte-se à sua instância AWS via SSH.
2. Clone este repositório:
   ```bash
   git clone git@github.com:Alex12666/NOME-DO-SEU-REPO.git
