# REURB-Doc Flow — UemaBrisas

Aplicação para organização e edição de documentos de **Regularização Fundiária Urbana (REURB)**, com interface React e uma integração programada com a API do Google Gemini.

## Galeria do projeto

Capturas do protótipo com dados de demonstração.

![Painel de acompanhamento de processos](docs/images/painel.png)

![Editor de documentos com comandos de IA](docs/images/editor.png)

## Problema e objetivo

Apoiar o trabalho com documentos de REURB, reunindo telas de autenticação, painel, fluxos de edição e recursos de assistência por IA. É um projeto em desenvolvimento; a documentação não implica homologação jurídica ou implantação em produção.

## Tecnologias verificadas

| Camada | Tecnologias |
| --- | --- |
| Interface | React 18 (dependência declarada), TypeScript, React Router, Vite, Lucide React |
| IA | `@google/genai`, chamada ao modelo `gemini-3-flash-preview` |
| Backend presente no repositório | Python, Django, Django REST Framework, Simple JWT |
| Dados | Serviço de dados no frontend; configuração Django de banco via `DATABASE_URL`, com fallback SQLite |

> O README anterior mencionava React 19, mas o `package.json` declara React 18. Esta documentação usa a versão declarada.

## Funcionalidades observadas no código

- Rotas para login, cadastro, recuperação de senha e painel.
- Tela de edição de documentos e salvamento por serviço de dados.
- Serviço Gemini com funções de **análise de texto** e **edição de HTML mediante instrução**, sujeito à autenticação e a uma verificação de cota programada.
- Estrutura de backend Django com módulos de autenticação, processos, equipe e permissões.

Não foi executado um teste ponta a ponta. O comportamento depende da configuração local e de credenciais próprias.

## Estrutura principal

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

## Como iniciar o frontend

Requisitos: Node.js e npm.

```bash
git clone https://github.com/Isabel828/UemaBrisas.git
cd UemaBrisas
npm install
npm run dev
```

O Vite está configurado para a porta **5173** (`http://localhost:5173`). `npm run build` invoca TypeScript e Vite.

### Configuração da IA

O serviço atual lê `VITE_APP_API_KEY` ou `process.env.API_KEY`. **Não publique chaves em commits nem use uma chave privada de produção no frontend.** Variáveis `VITE_*` podem ser incorporadas ao bundle do navegador. A integração deveria ser migrada para um serviço backend antes de disponibilizar a aplicação publicamente.

### Backend

Há um projeto Django em `backend/`, mas a instalação e integração completa dependem de checagem das dependências e configurações do ambiente; sua execução não foi validada nesta revisão.

## Atenção à segurança e configuração

- O arquivo `backend/configuracao/settings.py` contém uma `SECRET_KEY` fixa e opções de desenvolvimento como `DEBUG=True` e `ALLOWED_HOSTS=['*']`.
- O arquivo `.gitignore` apresenta marcadores de conflito Git não resolvidos.
- O `vite.config.ts` referencia `process.env`; essa configuração requer análise antes de uma publicação.
- Não use credenciais de demonstração como mecanismo de segurança para um ambiente real.

Esses pontos **não foram alterados** nesta atualização documental, para preservar o comportamento existente. Recomenda-se corrigi-los em mudanças de código revisadas e autorizadas.

## Possíveis melhorias

Revisar o fluxo de autenticação, validar o build, configurar o backend com variáveis de ambiente seguras e criar testes automatizados das funções críticas.

## Créditos

Projeto desenvolvido em contexto de atividades tecnológicas. Preservar créditos dos colaboradores existentes ao evoluir a documentação e o código.
