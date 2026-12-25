## REURB-Doc Flow

**Gestão de processos e documentos de regularização fundiária com assistência de IA**

`React 18` · `TypeScript 5` · `Vite 6` · `Django` · `Django REST Framework` · `Simple JWT` · `Google Gemini`

[Instalação](#instalação-e-execução) · [Endpoints](#endpoints-do-backend) · [Modelo de dados](#modelo-de-dados) · [Minha contribuição](#minha-contribuição)

| Painel de processos | Editor com IA |
|---|---|
| <img src="docs/images/painel.png" alt="Painel de acompanhamento de processos" width="420"> | <img src="docs/images/editor.png" alt="Editor de documentos com comandos de IA" width="420"> |

Sistema web para organizar processos de **Regularização Fundiária Urbana (REURB)** e editar os documentos de cada processo. Reúne autenticação, painel de acompanhamento, cadastro de processos nas modalidades REURB-S e REURB-E e um editor de documentos com assistência do Google Gemini para análise e edição de texto.

O frontend usa React com TypeScript e Vite; o backend usa Django REST Framework com autenticação por JWT. As capturas usam dados de demonstração.

**Projeto em equipe · Residência em Tecnologias Avançadas BRISA/UEMA · Fork mantido por Isabel Conceição Sousa**

### Sumário

- [Descrição do problema](#descrição-do-problema)
- [Objetivo do sistema](#objetivo-do-sistema)
- [Minha contribuição](#minha-contribuição)
- [Tecnologias](#tecnologias)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Instalação e execução](#instalação-e-execução)
- [Modelo de dados](#modelo-de-dados)
- [Endpoints do backend](#endpoints-do-backend)
- [Funcionalidades da interface](#funcionalidades-da-interface)
- [Decisões de projeto](#decisões-de-projeto)
- [Limitações e próximos passos](#limitações-e-próximos-passos)
- [Segurança](#segurança)

### Descrição do problema

Os processos de REURB envolvem muitos documentos, várias etapas e profissionais de áreas diferentes, como técnicos e jurídico. Quando esse trabalho é feito em pastas e arquivos soltos, é difícil saber em que etapa cada processo está, quem é o responsável e qual é a versão mais recente de cada documento.

### Objetivo do sistema

- centralizar os processos de regularização em um único sistema;
- registrar requerente, localização, modalidade, área e responsáveis de cada processo;
- acompanhar os processos em um painel;
- editar os documentos no próprio sistema;
- usar IA para analisar e reescrever trechos de documentos a partir de instruções;
- controlar o acesso por autenticação e permissões.

### Minha contribuição

Integração das APIs no **painel do administrador**, conectando a interface aos serviços de dados do sistema.

### Tecnologias

| Camada | Tecnologia | Versão / configuração |
|---|---|---|
| Interface | React | 18.3 |
| Interface | TypeScript | 5.7 |
| Interface | Vite | 6.0, servidor na porta 5173 |
| Interface | React Router | 7.13 |
| IA | `@google/genai` | 1.41, modelo `gemini-3-flash-preview` |
| Backend | Django e Django REST Framework | definidos em `backend/requirements.txt` |
| Autenticação | Simple JWT | com lista de bloqueio de tokens |
| Banco de dados | `DATABASE_URL` | SQLite por padrão em desenvolvimento |
| Integração | django-cors-headers | libera o acesso do frontend ao backend |

### Estrutura de pastas

```
UemaBrisas/
├── App.tsx                   # Rotas da aplicação
├── index.tsx
├── components/
│   ├── auth/                 # Login, cadastro e recuperação de senha
│   ├── dashboard/            # Painel de processos
│   ├── editor/               # Editor de documentos
│   ├── layout/               # Estrutura das páginas
│   └── common/               # Componentes compartilhados
├── services/
│   ├── geminiService.ts      # Integração com o Gemini
│   └── databaseService.ts    # Acesso aos dados
├── backend/
│   ├── configuracao/         # Settings e rotas principais do Django
│   ├── autenticacao/         # Login, Google, cadastro e senha
│   ├── painel/               # Dados do dashboard
│   ├── processos/            # Modelo e API de processos
│   ├── equipe/               # Equipe
│   ├── permissoes/           # Permissões
│   ├── documentacao/         # Padrões e rotas do backend
│   ├── requirements.txt
│   └── manage.py
├── docs/images/              # Capturas do sistema
├── package.json
└── vite.config.ts
```

### Instalação e execução

**Pré-requisitos:** Git, Node.js 20 ou superior, Python 3.10 ou superior e uma chave da API do Gemini (para os recursos de IA).

1. Clonar o repositório

```bash
git clone https://github.com/Isabel828/UemaBrisas.git
cd UemaBrisas
```

2. Frontend

```bash
npm install
```

Crie um arquivo `.env` na raiz com a chave do Gemini:

```
VITE_APP_API_KEY=sua_chave_do_gemini
```

```bash
npm run dev
```

Acesse http://localhost:5173.

3. Backend

Windows (PowerShell):

```powershell
cd backend
py -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Linux/macOS:

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

O backend fica em http://127.0.0.1:8000.

| Variável do backend | Descrição | Padrão |
|---|---|---|
| `DJANGO_SECRET_KEY` | Chave secreta do Django | chave de desenvolvimento |
| `DJANGO_DEBUG` | Modo de depuração | `True` |
| `DJANGO_ALLOWED_HOSTS` | Hosts permitidos, separados por vírgula | `*` |
| `DATABASE_URL` | Conexão com o banco | SQLite local |

### Modelo de dados

Tabela **Processo** (`processos_processo`):

| Campo | Tipo Django | Obrigatório | Descrição |
|---|---|---|---|
| `id` | BigAutoField | Automático | Chave primária |
| `title` | CharField(255) | Sim | Título do processo |
| `applicant` | CharField(255) | Sim | Requerente |
| `location` | CharField(255) | Não | Localização do imóvel |
| `modality` | CharField(20) | Sim | `REURB-S` (interesse social) ou `REURB-E` (interesse específico) |
| `area` | CharField(100) | Não | Área do imóvel |
| `responsible_name` | CharField(255) | Não | Responsável pelo processo |
| `municipio` | CharField(100) | Não | Município |
| `estado` | CharField(10) | Não | Estado |
| `technician_id` | IntegerField | Não | Técnico responsável |
| `legal_id` | IntegerField | Não | Responsável jurídico |
| `created_at` | DateTimeField | Automático | Data de criação |

### Endpoints do backend

URL base local: `http://127.0.0.1:8000`

| Método | Rota | Descrição |
|---|---|---|
| POST | `/api/autenticacao/login/` | Login com e-mail e senha |
| POST | `/api/autenticacao/login-google/` | Login com conta Google |
| POST | `/api/autenticacao/cadastro/` | Cadastro de usuário |
| POST | `/api/autenticacao/esqueci-senha/` | Solicita a recuperação de senha |
| POST | `/api/autenticacao/redefinir-senha/` | Redefine a senha |
| GET | `/api/painel/dashboard/` | Dados do painel |
| GET, POST | `/api/processos/` | Lista e cadastra processos |
| – | `/admin/` | Painel administrativo do Django |

### Funcionalidades da interface

- Telas de login, cadastro e recuperação de senha.
- Painel com os processos e seus indicadores.
- Editor de documentos com salvamento.
- Comandos de IA para **analisar um texto** e **reescrever trechos a partir de uma instrução**, com verificação de autenticação e de cota de uso.

### Decisões de projeto

| Decisão | Motivo |
|---|---|
| Frontend e backend separados | Permitem evoluir e publicar cada parte de forma independente |
| JWT com lista de bloqueio | Autenticação sem sessão no servidor, com possibilidade de invalidar tokens no logout |
| Backend dividido em apps (autenticação, processos, painel, equipe, permissões) | Cada domínio fica isolado e mais fácil de manter em equipe |
| `DATABASE_URL` com SQLite por padrão | Desenvolvimento local sem instalar banco; em produção, basta apontar para PostgreSQL |
| Configurações sensíveis em variáveis de ambiente | A chave secreta e o modo de depuração não ficam fixos no código |

### Limitações e próximos passos

- A chamada ao Gemini é feita pelo frontend; para produção, deve passar pelo backend.
- A rota de processos está aberta (`AllowAny`) para facilitar o desenvolvimento e deve exigir autenticação.
- Próximos passos: proteger todas as rotas com JWT, mover a integração de IA para o backend, versionar os documentos e criar testes automatizados das rotas.

### Segurança

- O arquivo `.env` está no `.gitignore` e nenhuma chave real é versionada.
- `DJANGO_SECRET_KEY`, `DJANGO_DEBUG` e `DJANGO_ALLOWED_HOSTS` são lidos de variáveis de ambiente; em produção, defina `DJANGO_DEBUG=False` e uma chave própria.
- As capturas usam apenas dados de demonstração.

### Equipe e créditos

Projeto desenvolvido em equipe na Residência em Tecnologias Avançadas BRISA/UEMA. Este repositório é o fork de Isabel Conceição Sousa.

[LinkedIn](https://www.linkedin.com/in/isabel-sousa-49b588197) · [GitHub](https://github.com/Isabel828)
