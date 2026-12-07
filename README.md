# Saúde Info: Front-end

Interface web do **Saúde Info**, feita com React. Tem duas áreas:

- **Portal do Cidadão:** consulta pública das unidades de saúde, com situação, horário, fila, profissionais e medicamentos em falta.
- **Painel da unidade:** área com login para a unidade atualizar os próprios dados.

A API fica em outro repositório: [Saude-Info-Backend](https://github.com/gustavo-bento-teles/Saude-Info-Backend).

## Tecnologias

| Tecnologia | Uso |
|---|---|
| React 19 | Interface |
| React Router 7 | Navegação entre páginas |
| Vite 6 | Servidor de desenvolvimento e build |
| Tailwind CSS 4 | Estilos |

## Como rodar

Requer Node.js 20 ou superior.

**1. Inicie o back-end** em `http://127.0.0.1:8000`, seguindo as instruções do repositório dele.

**2. Em outro terminal, inicie o front-end:**

```bash
git clone https://github.com/gustavo-bento-teles/Saude-Info-Frontend.git
cd Saude-Info-Frontend
npm install
npm run dev
```

**3. Acesse** `http://localhost:5173`.

Para entrar no painel, use o `nome_login` e a senha gerada quando a unidade foi cadastrada na API.

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento, com recarga automática |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Serve localmente o que está em `dist/` |

## Estrutura

```
src/
├── main.jsx              Ponto de entrada (monta o React e o roteador)
├── App.jsx               Rotas e controle de sessão
├── index.css             Importa o Tailwind
├── pages/
│   ├── Home.jsx          Portal do Cidadão
│   ├── Login.jsx         Login da unidade
│   └── Painel.jsx        Painel administrativo
├── components/
│   ├── Header.jsx        Cabeçalho do portal
│   ├── SearchBar.jsx     Campo de busca
│   ├── UnidadeCard.jsx   Cartão de cada unidade
│   ├── DetalhesModal.jsx Detalhes de uma unidade
│   └── Modal.jsx         Janela genérica usada no painel
└── services/
    └── api.js            Funções que conversam com a API
```

## Rotas

| Caminho | Página | Acesso |
|---|---|---|
| `/` | Portal do Cidadão | Público |
| `/login` | Login | Se já houver sessão, vai para `/admin` |
| `/admin` | Painel | Sem sessão, vai para `/login` |
| Qualquer outro | | Volta para `/` |

Ao abrir o site, o `App.jsx` chama `/auth/me` para descobrir se existe uma sessão. O resultado fica no estado `unidadeId`:

- `null`: ninguém logado;
- um número: o `id` da unidade logada.

## Comunicação com a API

### Proxy do Vite

As funções de `services/api.js` chamam endereços que começam com `/api`. O Vite repassa essas chamadas ao back-end e remove o prefixo:

```
/api/auth/login  →  http://127.0.0.1:8000/auth/login
```

Assim, para o navegador, o site e a API têm a mesma origem, e os cookies funcionam sem depender de CORS. A configuração está em `vite.config.js`.

A exceção é a `Home.jsx`, que chama `http://127.0.0.1:8000` diretamente.

### Sessão e CSRF

No login, a API cria os cookies `session` (invisível ao JavaScript) e `csrf_token`. A função `requisicao`, em `api.js`, lê o `csrf_token` e o envia no cabeçalho `X-CSRF-Token`. Ela também transforma respostas de erro em exceções com a propriedade `status`.

### Funções disponíveis

| Função | Requisição |
|---|---|
| `login({ login, senha })` | `POST /auth/login` |
| `me()` | `GET /auth/me` |
| `logout()` | `POST /auth/logout` |
| `buscarUnidade(id)` | `GET /unidade-saude/{id}` |
| `atualizarUnidade(campos)` | `PATCH /unidade-saude/` |
| `criarMedico(dados)` | `POST /medico/` |
| `atualizarMedico(id, status)` | `PATCH /medico/{id}` |
| `deletarMedico(id)` | `DELETE /medico/{id}` |
| `criarMedicamento(dados)` | `POST /medicamento/` |
| `deletarMedicamento(id)` | `DELETE /medicamento/{id}` |

## Funcionamento das telas

### Portal do Cidadão

- Carrega a lista de unidades ao abrir a página.
- A busca filtra por nome ou localização.
- A unidade **aberta** com menos pessoas na fila recebe o selo "Menor fila".
- "Ver detalhes" busca os dados completos e abre o `DetalhesModal`.

### Login

Valida os campos antes de enviar: o login precisa ter ao menos 3 caracteres e não pode ter espaços; a senha é obrigatória.

### Painel

| Ação | Efeito |
|---|---|
| Abrir ou fechar a unidade | Muda a situação e **zera** os dois contadores |
| Adicionar à fila | Fila +1 |
| Iniciar atendimento | Fila −1 e `pessoas_atendidas` +1 |
| Finalizar atendimento | `pessoas_atendidas` −1 |
| Gerenciar profissionais | Adiciona, remove e alterna entre ativo e inativo |
| Gerenciar medicamentos | Adiciona e remove medicamentos em falta |

Os botões de fila só funcionam com a unidade aberta.

As mudanças de fila e situação usam **atualização otimista**: a tela muda imediatamente e a requisição é enviada em seguida. Se ela falhar, os dados são recarregados do servidor.

## Publicação

O proxy `/api` existe apenas no servidor do Vite. Em produção, o servidor que hospedar a pasta `dist/` precisa:

1. repassar `/api/*` para o back-end, removendo o prefixo `/api`;
2. responder com `index.html` nas rotas do site, como `/login` e `/admin`;
3. ter o endereço fixo da `Home.jsx` substituído por `/api`.

## Limitações conhecidas

- O campo `pessoas_atendidas` aparece como "Em Atendimento" no painel e como "atendidos hoje" no portal.
- Se a sessão expirar com o painel aberto, as alterações falham sem avisar o usuário.
- Os erros do painel e do portal aparecem apenas no console do navegador.
- O repositório ainda não tem testes automatizados.
