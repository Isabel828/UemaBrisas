## REURB-Doc Flow — UemaBrisas

Aplicação para organização e edição de documentos de **Regularização Fundiária Urbana (REURB)**, com interface React e uma integração programada com a API do Google Gemini.

### Galeria do projeto

Capturas do protótipo com dados de demonstração.

![Painel de acompanhamento de processos](docs/images/painel.png)

![Editor de documentos com comandos de IA](docs/images/editor.png)

### Problema e objetivo

Apoiar o trabalho com documentos de REURB, reunindo telas de autenticação, painel, fluxos de edição e recursos de assistência por IA. É um projeto em desenvolvimento; a documentação não implica homologação jurídica ou implantação em produção.

### Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Interface | React 18, TypeScript, React Router, Vite, Lucide React |
| IA | `@google/genai`, chamada ao modelo `gemini-3-flash-preview` |
| Backend | Python, Django, Django REST Framework, Simple JWT |
| Dados | Serviço de dados no frontend; configuração Django de banco via `DATABASE_URL`, com fallback SQLite |

### Funcionalidades

- Rotas para login, cadastro, recuperação de senha e painel.
- Tela de edição de documentos e salvamento por serviço de dados.
- Serviço Gemini com funções de **análise de texto** e **edição de HTML mediante instrução**, sujeito à autenticação e a uma verificação de cota programada.
- Estrutura de backend Django com módulos de autenticação, processos, equipe e permissões.

O funcionamento completo depende da configuração local das variáveis de ambiente e da chave da API do Gemini.

### Estrutura principal

```text
UemaBrisas/
├── App.tsx
├── index.tsx
├── components/
├── services/
│   ├── geminiService.ts
│   └── databaseService.ts
├── backend/
│   ├── manage.py
│   └── configuracao/
├── package.json
├── vite.config.ts
└── README.md
```

### Como iniciar o frontend

Requisitos: Node.js e npm.

```bash
git clone https://github.com/Isabel828/UemaBrisas.git
cd UemaBrisas
npm install
npm run dev
```

O Vite está configurado para a porta **5173** (`http://localhost:5173`). `npm run build` invoca TypeScript e Vite.

### Configuração da IA

Crie um arquivo `.env` com `VITE_APP_API_KEY=sua_chave_do_gemini`. O arquivo `.env` está no `.gitignore` e não é versionado. Para produção, a chamada ao Gemini deve passar pelo backend, para que a chave não fique exposta no navegador.

### Backend

```bash
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Em produção, defina `DJANGO_SECRET_KEY`, `DJANGO_DEBUG=False` e `DJANGO_ALLOWED_HOSTS` como variáveis de ambiente.

### Minha contribuição

Integração das APIs no painel do administrador, conectando a interface aos serviços de dados do sistema.

### Próximos passos

Mover a chamada ao Gemini para o backend, centralizar a autenticação no Django com JWT e criar testes automatizados das funções críticas.

### Créditos

Projeto desenvolvido em equipe na residência em tecnologias avançadas BRISA/UEMA.

### Autora do fork

Isabel Conceição Sousa · [LinkedIn](https://www.linkedin.com/in/isabel-sousa-49b588197) · [GitHub](https://github.com/Isabel828)
