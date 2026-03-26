# Guia de Configuração de Ambiente: Web Scraping de Alta Performance

Este guia documenta o processo de provisionamento de um ambiente de desenvolvimento profissional em **Windows 11 (WSL2/Ubuntu) Nodriver PostgreSQL e RabbitMQ**.

---

## 1. Preparação do Sistema (WSL2/Ubuntu)

Instalação das bibliotecas base:

```bash
$ sudo apt update && sudo apt upgrade -y
$ sudo apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev git jq unzip
```
## 2. Gestão de Versões com pyenv

Configuração do ~/.bashrc:
```bash
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
```
Instalação da Versão:

```bash
$ pyenv install 3.12
$ pyenv global 3.12
```

## 3. Isolamento e Atalho (Alias)
```bash
$ python -m venv .venv
```
Crie um atalho Personalizado. Ex: 'scraper'. Basta digitar 'scraper' no terminal.

```bash
alias scraper='source ~/projetos/<DIRETORIO DO PROJETO>/.venv/bin/activate'
```
## 4: Automação do Navegador (Script e Mapeamento)

O projeto utiliza a biblioteca **Nodriver**. Para garantir a compatibilidade, crie e execute um script de automação (`run-install-chrome.sh`).

### Conteúdo do Script de Instalação:
```bash
#!/usr/bin/bash
echo "Buscando metadados das versões estáveis no Google Labs..."
meta_data=$(curl -s 'https://googlechromelabs.github.io')

echo "Baixando e instalando Chrome for Testing..."
wget $(echo "$meta_data" | jq -r '.channels.Stable.downloads.chrome.url')
unzip -o chrome-linux64.zip

echo "Baixando e instalando Chromedriver..."
wget $(echo "$meta_data" | jq -r '.channels.Stable.downloads.chromedriver.url')
unzip -o chromedriver-linux64.zip

rm chrome-linux64.zip chromedriver-linux64.zip
```
### Mapeamento do Executável:
Configure o link simbólico para que o bot encontre o binário no caminho esperado pelo .env:
```bash
mkdir -p ~/chrome-linux64
ln -sf ~/chrome-linux64/chrome ~/chrome-linux64/chrome
```
## 5. Certificados Digitais (Acesso GOV.BR)

Para scrapers que realizam login em portais governamentais, configure a base de certificados NSS e a política de seleção automática do Chrome.

```bash
# Importação dos certificados NSS
mkdir -p ~/.pki/nssdb
cp certificate/cert9.db ~/.pki/nssdb/
cp certificate/key4.db ~/.pki/nssdb/

# Configuração de política de certificados do Chrome
sudo mkdir -p /etc/opt/chrome/policies/managed/
sudo cp certificate/auto_select_certificate.json /etc/opt/chrome/policies/managed/
```
## 6. Conectividade e Infraestrutura

Configurar o arquivo `.env` para apontar para o banco de dados **PostgreSQL** e fila **RabbitMQ** externos da contratada.

### Validação de Conexão Segura:

Crie um script `test_conn.py` para validar o acesso ao banco de produção sem afetar os dados reais:
```bash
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

```
## 7. Troubleshooting (Resolução de Problemas)

Erros que podem ocorrer durante o processo de configuração do ambiente

| Erro / Mensagem do Terminal | Causa Raiz | Solução Aplicada |
| :--- | :--- | :--- |
| `fatal: repository not found` | Bug de DNS no WSL2 ou URL corrompida. | Reset do `/etc/resolv.conf` (nameserver 8.8.8.8). |
| `Permission denied (publickey)` | Chave SSH não vinculada ao Git. | Geração de chave Ed25519 e upload no GitLab/GitHub. |
| `Permission denied` em pastas | Pasta criada como `root` e usuário sem permissão. | Ajuste de propriedade com `sudo chown -R neimar:neimar`. |
| `ImportError: create_url` | Função obsoleta no SQLAlchemy 2.0. | Atualização do script para `create_engine` e `text`. |
| `gzip: not in gzip format` | Download de HTML em vez de binário via wget. | Uso de script dinâmico com `jq` para buscar links válidos. |
| `empty ident name` | Git global (user/email) não configurado. | Definição de `user.name` e `user.email` globais. |
| `src refspec main does not match` | Conflito entre nomes de branch (master vs main). | Renomeação da branch local com `git branch -M main`. |

---

## 8. Como Executar

Para iniciar a rotina de trabalho:

1. **Instale as dependências:** `pip install -r requirements.txt`
2. **Ative o ambiente:** `scraper`


