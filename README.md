# Voluntários do Conhecimento (Projeto Raízes)

Plataforma web que conecta professores voluntários a ONGs educacionais, com front-end em React e API REST em Node.js com MySQL.

**Acesse:** https://proj-raizes.netlify.app (front-end publicado)

## Sobre o projeto

A ideia é aproximar dois lados: profissionais que querem dar aulas ou compartilhar o que sabem como voluntários, e ONGs que precisam desse apoio. A plataforma tem um caminho para cada um ("Quero ser voluntário" e "Quero encontrar um voluntário"), páginas que explicam a proposta e cadastros separados para voluntário e para ONG, gravados em banco de dados por uma API própria.

O repositório é um monorepo com duas partes:

- **Front-End/**: aplicação React + TypeScript (Vite, Tailwind CSS, shadcn/ui).
- **Back-End/**: API REST em Express com Sequelize e MySQL.

## Funcionalidades

**Front-end**

- Página inicial com os dois caminhos (voluntário e instituição).
- Páginas institucionais: Sobre o Projeto, Como Funciona e ONGs Parceiras.
- Cadastro de voluntário (nome, área de atuação, e-mail e senha), com confirmação de senha e mensagens de erro vindas da API.
- Cadastro de ONG com validação do CNPJ na BrasilAPI antes de enviar os dados para a API.
- Telas de login e de recuperação de senha (por enquanto apenas interface, sem integração com a API). Para testar a recuperação, use o código de exemplo `123456`.

**Back-end (API)**

- Cadastro de usuários e de ONGs com senha criptografada (bcrypt).
- Bloqueio de e-mail e de CNPJ duplicados.
- Login de usuário e de ONG com emissão de token JWT (validade de 1 hora).
- Middleware que valida o token nas rotas protegidas.
- Listagem, edição e exclusão de usuários (rotas protegidas), sem expor o campo de senha.

### Endpoints

| Método | Rota | Acesso | Descrição |
| --- | --- | --- | --- |
| POST | `/users` | público | Cadastra um voluntário |
| POST | `/login` | público | Login de voluntário, retorna JWT |
| GET | `/users` | token | Lista voluntários |
| PUT | `/users/:id` | token | Atualiza nome, área ou e-mail |
| DELETE | `/users/:id` | token | Remove um voluntário |
| POST | `/ongs` | público | Cadastra uma ONG |
| POST | `/ongs/login` | público | Login de ONG, retorna JWT |

## Tecnologias

**Front-end:** React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix UI), React Router, Axios, lucide-react.

**Back-end:** Node.js, Express 5, Sequelize, MySQL (mysql2), bcrypt, jsonwebtoken, CORS.

**Integrações e CI:** BrasilAPI (consulta de CNPJ) e GitHub Actions com análise de segurança do Horusec a cada push.

## Como rodar localmente

Pré-requisitos: Node.js 18 ou superior e um MySQL rodando localmente.

### 1. Banco de dados

Crie um banco chamado `db_raizes`. As tabelas `users` e `ongs` são criadas automaticamente pelo Sequelize na primeira execução. A conexão está configurada em `Back-End/src/config/database.js` (host `localhost`, usuário `root`); ajuste ali se o seu MySQL usar outro usuário ou senha.

### 2. API

```bash
cd Back-End
npm install
node src/server.js   # sobe em http://localhost:3001
```

Variáveis de ambiente opcionais:

- `JWT_SECRET`: chave de assinatura dos tokens.
- `CORS_ORIGIN`: endereços do front-end que podem chamar a API, separados por vírgula (padrão: `http://localhost:5173`).

### 3. Front-end

```bash
cd Front-End
npm install
npm run dev          # http://localhost:8080
```

O front-end chama a API em `http://localhost:3001`.

Outros comandos do front-end: `npm run build`, `npm run preview` e `npm run lint`.

## Estrutura de pastas

```
├── Back-End/
│   └── src/
│       ├── config/        # conexão com o MySQL (Sequelize)
│       ├── models/        # modelos User e Ong
│       ├── controllers/   # regras de cadastro, login e CRUD
│       ├── API/           # camada entre rotas e controllers (inclui validação do token)
│       ├── routes/        # rotas de usuários e de ONGs
│       └── server.js      # inicialização do Express
├── Front-End/
│   └── src/
│       ├── pages/         # Home, Login, Cadastro, CadastroOng, SobreOProjeto, ComoFunciona, OngsParceiras...
│       ├── components/ui/ # header, footer, auth-card e componentes shadcn/ui
│       └── assets/        # logo e imagens
└── .github/workflows/     # pipeline de segurança (Horusec)
```

## Próximos passos

- Ligar as telas de login e recuperação de senha à API.
- Levar a configuração do banco para variáveis de ambiente.
- Listar no front-end as ONGs cadastradas na API.

## Autor

**Jhonathan Henrique** · [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br) · [LinkedIn](https://www.linkedin.com/in/jhonathannhenrique/)

Projeto com colaboração no front-end (veja o histórico de commits).
