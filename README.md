Guia de Configuração de Ambiente: Web Scraping de Alta Performance
Stack: Windows 11 + WSL2 (Ubuntu) + Python 3.12 + Nodriver + PostgreSQL/RabbitMQ Remotos.
Este guia documenta o processo de provisionamento de um ambiente de desenvolvimento profissional, as barreiras técnicas encontradas e as soluções aplicadas (Troubleshooting).

1. Preparação do Sistema (WSL2)
Antes de instalar o Python, o Ubuntu precisa de bibliotecas base para compilar pacotes e gerenciar dependências de rede.
bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev \
libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev git jq
Use o código com cuidado.

2. Gestão de Versões Python com pyenv
Utilizamos o pyenv para garantir que o projeto rode na versão exata 3.12, evitando conflitos com o Python do sistema.
Instalação:
bash
git clone https://github.com ~/.pyenv
Use o código com cuidado.

Configuração do Shell (~/.bashrc):
Adicione ao final do arquivo:
bash
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
Use o código com cuidado.

Instalação do Python 3.12:
bash
pyenv install 3.12
pyenv global 3.12
Use o código com cuidado.

3. Isolamento do Projeto (Virtualenv & Alias)
Criamos um ambiente virtual (.venv) nativo para garantir estabilidade no WSL2.
bash
cd ~/projetos/develop-platform-scraper
python -m venv .venv
Use o código com cuidado.

Produtividade com Alias:
Para ativar o ambiente rapidamente, adicionamos um apelido ao ~/.bashrc:
bash
alias scraper='source ~/projetos/develop-platform-scraper/.venv/bin/activate'
Use o código com cuidado.

Uso: Basta digitar scraper em qualquer terminal.

4. Automação do Navegador (Chrome for Testing)
O projeto utiliza o Nodriver, que exige uma versão específica do Chrome para desenvolvedores. Para garantir a compatibilidade, utilizamos o script abaixo que busca automaticamente as versões mais recentes do Google Labs.
Criando o script de instalação:
Crie o arquivo run-install-chrome.sh e cole o conteúdo:
bash
#!/usr/bin/bash
# Script de automação para instalação do Chrome for Testing e Chromedriver

echo "1. Buscando metadados das versões estáveis no Google Labs..."
meta_data=$(curl -s 'https://googlechromelabs.github.io')

echo "2. Baixando binário do Chrome..."
wget $(echo "$meta_data" | jq -r '.channels.Stable.downloads.chrome[0].url')

echo "3. Instalando dependências de sistema (libs do Linux)..."
sudo apt update && sudo apt install -y ca-certificates fonts-liberation \
    libappindicator3-1 libasound2t64 libatk-bridge2.0-0 libatk1.0-0 libc6 \
    libcairo2 libcups2 libdbus-1-3 libexpat1 libfontconfig1 libgbm1 \
    libgcc1 libglib2.0-0 libgtk-3-0 libnspr4 libnss3 libpango-1.0-0 \
    libpangocairo-1.0-0 libstdc++6 libx11-6 libx11-xcb1 libxcb1 \
    libxcomposite1 libxcursor1 libxdamage1 libxext6 libxfixes3 libxi6 \
    libxrandr2 libxrender1 libxss1 libxtst6 lsb-release wget xdg-utils unzip

echo "4. Descompactando binários..."
unzip -o chrome-linux64.zip
unzip -o chromedriver-linux64.zip

echo "5. Limpando arquivos temporários..."
rm chrome-linux64.zip chromedriver-linux64.zip

echo "6. Versões instaladas:"
./chrome-linux64/chrome --version
Use o código com cuidado.

5. Certificados e Segurança (Acesso Governamental)
Para scrapers que acessam portais GOV.BR, é obrigatório configurar a base de certificados NSS:
bash
# Criar banco de chaves
mkdir -p ~/.pki/nssdb
cp certificate/cert9.db ~/.pki/nssdb/
cp certificate/key4.db ~/.pki/nssdb/

# Política de Auto-Seleção de Certificado (Chrome Managed Policies)
sudo mkdir -p /etc/opt/chrome/policies/managed/
sudo cp certificate/auto_select_certificate.json /etc/opt/chrome/policies/managed/
Use o código com cuidado.

6. Configuração de Variáveis de Ambiente (.env)
O arquivo .env deve ser criado na raiz do projeto com as credenciais reais.
Nota: Nunca comite este arquivo.
env
HEADLESS=true
BROWSER_DOWNLOAD_PATH=/home/neimar/downloads_scraper
DATABASE_URL=postgresql://user:pass@host:port/dbname
RABBITMQ_HOST=host_remoto
# ... (demais chaves de AntiCaptcha e Gov.br)
Use o código com cuidado.

7. Troubleshooting (Resolução de Problemas Identificados)
Esta seção documenta todos os erros reais enfrentados durante o provisionamento deste ambiente e as soluções aplicadas para superá-los.
Erro / Mensagem do Terminal	Causa Raiz	Solução Aplicada
ls: cannot access '/home/neimar/.ssh': No such file or directory	A pasta de chaves SSH ainda não havia sido criada no usuário.	Executado ssh-keygen -t ed25519 para gerar a identidade digital.
Permission denied ao clonar em /home/neimar/projetos/	A pasta foi criada como root e o usuário neimar não tinha permissão de escrita.	Corrigido o dono da pasta com: sudo chown -R neimar:neimar /home/neimar/projetos.
fatal: repository 'https://github.com' not found	Bug de DNS no WSL2 ou regra de insteadOf no Git que corrompeu a URL.	Reset do DNS no /etc/resolv.conf e limpeza de config do Git com git config --global --unset-all url....
pyenv: no such command 'virtualenv' ou 'virtualenv-init'	O plugin pyenv-virtualenv não estava carregado no Shell ou o clone falhou.	Substituição pelo módulo nativo do Python: python -m venv .venv (mais estável para ambientes profissionais).
gzip: stdin: not in gzip format / tar: Child died	O wget/curl baixou uma página HTML (erro 400/403) em vez do arquivo binário real.	Instalação do Google Chrome via repositório oficial (apt install) ou pacote .deb direto.
curl: (23) Failed writing received data to disk	Falha de escrita no disco ou permissão negada durante o download via curl.	Uso do comando sudo apt install -y google-chrome-stable (repositório nativo do Ubuntu).
gpg: no valid OpenPGP data found	Bloqueio de rede ao tentar baixar a chave de segurança do repositório Google.	Download direto do pacote oficial .deb e instalação via dpkg/apt.
ImportError: cannot import name 'create_url' from 'sqlalchemy'	Tentativa de usar função inexistente no SQLAlchemy 2.0 no script de teste.	Ajuste do script test_conn.py para utilizar create_engine e text do SQLAlchemy moderno.
unzip: cannot find or open chrome-linux64.zip	O download do binário falhou anteriormente, deixando o script sem arquivo para extrair.	Implementação do script run-install-chrome.sh que usa jq para buscar links dinâmicos e válidos.
popd: directory stack empty	O comando pushd falhou ou o script foi encerrado prematuramente.	Garantia de permissão de execução com chmod +x e execução dentro do diretório correto.
Como ler esta tabela no seu Portfólio:
A Coluna de Erro: Mostra que você sabe ler logs e mensagens de sistema.
A Coluna de Causa: Demonstra seu conhecimento de infraestrutura (DNS, Permissões Linux, Protocolos).
A Coluna de Solução: Prova que você é um desenvolvedor resolutivo, que não trava diante de problemas técnicos e sabe buscar alternativas (como trocar um plugin instável por um recurso nativo).

8. Validação de Conectividade
Antes de iniciar a produção, validamos a conexão com o banco externo sem afetar os dados:
python
# test_conn.py
import os
from sqlalchemy import create_engine, text
from dotenv import load_dotenv

# Carrega as variáveis do seu arquivo .env
load_dotenv()

db_url = os.getenv("DATABASE_URL")

print(f"--- Testando Conexão ---")
try:
    # Tenta criar a conexão
    engine = create_engine(db_url)
    with engine.connect() as conn:
        # Executa um comando que não altera nada (apenas pede a versão do banco)
        result = conn.execute(text("SELECT version();"))
        print(f"✅ Conexão com o Banco: SUCESSO!")
        print(f"📡 Versão do Servidor: {result.fetchone()[0][:30]}...")
except Exception as e:
    print(f"❌ Erro de Conexão: {e}")
Use o código com cuidado.
