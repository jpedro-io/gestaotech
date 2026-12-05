# 🎓 Gestão Tech — Portal de Emissão e Validação de Certificados

<p align="center">
  <a href="https://gestao-tech.fly.dev/">
    <img src="https://img.shields.io/badge/Acessar%20Portal-gestao--tech.fly.dev-7C3AED?style=for-the-badge&logo=flydotio&logoColor=white" alt="Portal Online" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Django-5.2%20LTS-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django 5.2" />
  <img src="https://img.shields.io/badge/PostgreSQL-Neon-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/LibreOffice-PDF%20Engine-18A303?style=for-the-badge&logo=libreoffice&logoColor=white" alt="LibreOffice" />
  <img src="https://img.shields.io/badge/Docker-Container-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Fly.io-Deploy-9470E8?style=for-the-badge" alt="Fly.io" />
  <img src="https://img.shields.io/badge/Privacidade-SHA--256%20CPF%20(LGPD)-10B981?style=for-the-badge" alt="LGPD" />
</p>

> Plataforma web para **emissão instantânea em PDF** e **validação pública por QR Code** dos certificados das oficinas do projeto **Gestão Tech**, do Bacharelado em Sistemas de Informação do **IFBA — Campus Vitória da Conquista**.

---

## 🎯 O Problema e a Solução

Ao final de cada ciclo de oficinas universitárias, preencher manualmente modelos de certificados, exportar um a um em PDF e responder pedidos de segunda via consome horas da equipe organizadora — além de dificultar a verificação de autenticidade por coordenadores e empresas.

No **Gestão Tech**, o participante informa **nome, CPF e oficina** (sem precisar criar conta ou senha) e baixa na hora seu certificado em **A4 paisagem** para cada papel exercido (*Ouvinte*, *Ministrante* ou *Organizador*). Qualquer instituição pode confirmar a veracidade lendo o **QR Code** ou digitando o código `OFC-XXXX-XXXX-XXXX`.

---

## 🔄 Como Funciona por Dentro (Arquitetura & Privacidade)

```mermaid
flowchart TD
    P[Participante informa Nome + CPF] -->|Rate Limit Anti-Varredura| B[Django 5.2 calcula SHA-256 + Pepper]
    B --> DB[(PostgreSQL Neon<br/>Sem CPF em texto puro!)]
    DB -->|Encontra Participações| C[Gera Token Assinado<br/>Validade: 10 minutos]
    C -->|GET /baixar/token/| D[Preenche Modelo .DOCX<br/>python-docx + QR Code PIL]
    D --> E[Conversão Headless<br/>LibreOffice + Recorte 1ª pág pypdf]
    E --> F[Entrega PDF A4 na hora<br/>Zero armazenamento em disco]
```

### 🔒 Destaques de Segurança e LGPD
- **CPF nunca é salvo completo no banco:** o sistema armazena apenas um **hash `SHA-256` temperado com `CPF_PEPPER` secreto** (para busca exata) e os **6 dígitos centrais** para exibir `***.123.456-**` no documento.
- **Links de download efêmeros e assinados:** cada link `/baixar/<token>/` é assinado criptograficamente com `SECRET_KEY` e expira em **10 minutos**.
- **Geração de PDF sob demanda (*stateless*):** o PDF é montado em diretório temporário no ato do clique e descartado imediatamente após a resposta HTTP.
- **Importação CSV idempotente:** rodar `seed_participantes` duas vezes com a mesma planilha apenas atualiza registros existentes sem criar duplicatas.
- **Conferência pública sem exposição:** a rota `/validar/<CODIGO>/` informa se o documento é **Válido**, **Cancelado** ou **Não encontrado**, sem listar nomes de terceiros nem expor CPF.

---

## 🛠️ Linguagens, Ferramentas e Tecnologias Utilizadas

Cada linguagem, biblioteca e ferramenta cumpre uma função bem definida no pipeline de emissão e validação:

| Linguagem / Ferramenta | Categoria | Para que foi usada no projeto |
| :--- | :--- | :--- |
| **Python (`3.10+`)** | Linguagem Principal | Lógica de negócios, criptografia de CPF (`hashlib` + *pepper*), geração dinâmica de documentos, comandos administrativos de carga em lote (`manage.py`) e suíte de testes. |
| **Django (`5.2 LTS`)** | Framework Web | Arquitetura MVT dos apps `certificados` e `emissao`, assinatura temporária de tokens (`django.core.signing`), proteção CSRF, ORM e painel administrativo restrito (`/admin/`). |
| **PostgreSQL (Neon) & SQLite** | Bancos de Dados | `PostgreSQL` via `psycopg[binary]` e `dj-database-url` para persistência em produção; `SQLite` automático quando `DATABASE_URL` está vazio para facilitar o desenvolvimento local. |
| **`python-docx`** | Manipulação de Documentos | Preenchimento dinâmico dos templates institucionais `.docx` (distintos para Ouvinte, Ministrante e Organizador), substituindo tags como `((NOME))`, `((CPF))`, `((OFICINA))` e `((CODIGO))`. |
| **`qrcode` + `Pillow (PIL)`** | Código de Autenticidade | Geração em memória da imagem PNG do QR Code apontando direto para a URL pública de validação daquele certificado específico e inserção no `.docx`. |
| **LibreOffice (`soffice --headless`)** | Motor de Renderização PDF | Conversão fiel do `.docx` preenchido para `.pdf` respeitando as fontes institucionais embutidas (`Inter`, `Montserrat` e `JetBrains Mono`). |
| **`pypdf`** | Pós-processamento PDF | Garantia estrita de que o arquivo entregue ao usuário contenha exatamente a **1ª página A4 paisagem**, eliminando eventuais quebras residuais. |
| **`django-ratelimit`** | Segurança de Borda | Limitação de requisições na busca e validação para impedir ataques automatizados de enumeração/varredura de CPFs. |
| **HTML5, CSS3 & JS Vanilla** | Front-end | Templates responsivos (`emitir.html`, `resultado.html`, `validar.html`), máscara de CPF em tempo real (`app.js`) e fontes auto-hospedadas sem dependência de CDNs externas. |
| **Gunicorn & WhiteNoise** | Servidor WSGI & Estáticos | Execução robusta da aplicação Python em produção e entrega comprimida/cacheada de CSS, JS, fontes e brasões direto pelo container. |
| **Docker, GitHub Actions & Fly.io** | DevOps & Cloud | Imagem `Dockerfile` reproduzível contendo Python + LibreOffice + fontes tipográficas, pipeline de deploy automatizado (`.github/workflows/fly-deploy.yml`) e hospedagem no **Fly.io**. |

---

## 🧭 Principais Rotas da Aplicação

| Rota | Método | Papel no Sistema |
| :--- | :---: | :--- |
| `/` | `GET` | Página inicial para consulta e emissão de certificados (Nome, CPF e Oficina). |
| `/buscar/` | `POST` | Valida a entrada, consulta o hash do CPF e exibe um cartão para cada certificado localizado. |
| `/baixar/<token>/` | `GET` | Valida o token assinado (10 min), renderiza o modelo `.docx` → `.pdf` na hora e inicia o download. |
| `/validar/` e `/validar/<CODIGO>/` | `GET` | Conferência pública imediata de autenticidade via código digitado ou leitura do QR Code. |
| `/admin/` | `GET/POST` | Gestão restrita de oficinas, participações e eventual revogação de certificados. |

---

## 🚀 Como Rodar Localmente

### Pré-requisitos
- **Python 3.10+** (compatível até Python 3.14);
- **LibreOffice** instalado na máquina (`soffice` no `PATH` ou apontado em `SOFFICE_BIN` no `.env`).

### Passo a passo

1. **Clone o repositório e crie o ambiente virtual:**
   ```bash
   git clone https://github.com/jpedro-io/gestaotech.git
   cd gestaotech
   python -m venv .venv
   source .venv/bin/activate  # No Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. **Configure o arquivo `.env`:**
   ```bash
   cp .env.example .env
   ```
   Preencha `SECRET_KEY` e `CPF_PEPPER` (deixe `DATABASE_URL` em branco se quiser rodar localmente com SQLite).

3. **Execute as migrações e popule os dados iniciais:**
   ```bash
   python manage.py migrate
   python manage.py seed_oficinas
   python manage.py check_certificado   # Verifica LibreOffice, templates DOCX e fontes
   ```

4. **Inicie o servidor local:**
   ```bash
   python manage.py runserver
   ```
   Acesse **`http://localhost:8000`**.

### Comandos Administrativos Úteis (`manage.py`)
```bash
python manage.py seed_participantes --csv importacao/participantes.csv  # Importa/atualiza lote CSV
python manage.py add_participante --nome "..." --cpf ... --oficina notion
python manage.py exportar_participacoes                                 # Audita registros do banco
python manage.py test                                                   # Executa os testes automatizados
```

---

## 📂 Estrutura do Projeto

```text
gestaotech/
├── config/                     # Configurações globais do Django 5.2, URLs raiz e WSGI
├── certificados/               # Modelos (Oficina, Participacao), Admin, Migrations e comandos de carga CSV
├── emissao/                    # Motor de busca por hash, geração DOCX -> PDF, QR Code, templates e CSS/JS
├── Dockerfile & fly.toml       # Containerização com LibreOffice + fontes e manifesto de deploy Fly.io
├── .github/workflows/          # Pipeline CI/CD de publicação automática (fly-deploy.yml)
├── requirements.txt            # Dependências Python fixadas por faixa segura
└── .env.example                # Guia comentado de todas as variáveis de ambiente
```

---

## 👤 Autor

Desenvolvido por **João Pedro Campos Rocha** ([`@jpedro-io`](https://github.com/jpedro-io)) · Bacharelado em Sistemas de Informação — **IFBA Campus Vitória da Conquista**.
