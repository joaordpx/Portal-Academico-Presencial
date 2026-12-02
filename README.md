# Portal Acadêmico — Unimontes

> Informações da vida acadêmica da Unimontes reunidas num só lugar.

Portal que centraliza informações da vida acadêmica da **Universidade Estadual de Montes Claros**:
cursos, calendário, matrícula, documentos, editais, eventos, assistência estudantil, localização no
campus e telefones dos setores.

Hoje essas informações existem, mas estão espalhadas e são difíceis de encontrar. O portal reúne o
que é próprio da universidade e **redireciona para as fontes oficiais** onde elas já são mantidas,
para não duplicar conteúdo que ficaria desatualizado.

**Público:** estudantes da modalidade presencial de todos os campi.

![React](https://img.shields.io/badge/React%2018-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite%206-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind%204-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel%2012-FF2D20?style=flat&logo=laravel&logoColor=white)
![Filament](https://img.shields.io/badge/Filament%205-FDAE4B?style=flat&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP%208.2+-777BB4?style=flat&logo=php&logoColor=white)
[![CI](https://github.com/joaordpx/Portal-Academico-Presencial/actions/workflows/ci.yml/badge.svg)](https://github.com/joaordpx/Portal-Academico-Presencial/actions/workflows/ci.yml)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow?style=flat)

O repositório tem duas partes: o portal público em React (`frontend/`) e a API com o painel
administrativo em Laravel + Filament (`backend/`).

<img src="docs/screenshots/home.jpg" alt="Página inicial do portal">

## Screenshots

Telas capturadas do portal rodando localmente, com os dados da carga inicial do backend.

| Busca global (Ctrl/⌘ + K) | Cursos |
|:---:|:---:|
| <img src="docs/screenshots/busca.jpg" width="420"> | <img src="docs/screenshots/cursos.jpg" width="420"> |
| **Detalhe do curso** | **Eventos** |
| <img src="docs/screenshots/curso-detalhe.jpg" width="420"> | <img src="docs/screenshots/eventos.jpg" width="420"> |
| **Unidades e localização** | **Catálogo telefônico** |
| <img src="docs/screenshots/unidades.jpg" width="420"> | <img src="docs/screenshots/contatos.jpg" width="420"> |

| No celular | | Painel administrativo |
|:---:|:---:|:---:|
| <img src="docs/screenshots/home-celular.jpg" width="200"> | <img src="docs/screenshots/cursos-celular.jpg" width="200"> | <img src="docs/screenshots/painel-estatisticas.jpg" width="420"><br><br><img src="docs/screenshots/painel-cursos.jpg" width="420"> |

## Funcionalidades

### Portal público

- **Seções da vida acadêmica:** Vida Acadêmica, Serviços e Documentos, Editais e Oportunidades,
  Assistência Estudantil, Movimento Estudantil e Lazer, Ajuda e Suporte. Cada seção organiza os
  links e documentos oficiais, passo a passo e perguntas frequentes.
- **Cursos:** 41 cursos de graduação presenciais, com busca por nome ou área, filtros, ordenação e
  visualização em grade ou lista. O detalhe do curso mostra turno, duração e grau, com abas para
  sobre o curso, matriz e PPC, estágio e TCC, documentos, coordenação e atlética.
- **Eventos:** lista com filtros e ordenação por data, mais a página de detalhe de cada evento.
- **Editais e oportunidades:** editais com prazo e público. Os editais abertos e os eventos com
  inscrição aberta aparecem também na página inicial, pela data mais próxima.
- **Unidades e localização:** prédios, setores, bibliotecas e laboratórios por campus, com busca e
  filtro por tipo, e as demais unidades da universidade.
- **Catálogo telefônico:** 468 telefones de 58 setores, com busca por setor ou número, filtro por
  categoria, link para ligar e botão para copiar o número.
- **Busca global** (Ctrl/⌘ + K): procura ao mesmo tempo em seções, links, documentos, perguntas
  frequentes, siglas, telefones, cursos, locais, editais e eventos. Cada resultado leva direto ao
  conteúdo ou à fonte oficial.
- **Feito para o celular:** cabeçalho, menu, filtros, listas e páginas de detalhe adaptados para
  telas pequenas.

### Painel administrativo (`/admin`)

- Cadastro de **campi, centros de ensino, cursos** (com as ofertas por campus), **locais, editais e
  eventos**, cada um com a opção de publicar ou esconder do portal.
- **Estatísticas da busca**, visíveis só para o papel `administrador`: total de buscas, buscas sem
  resultado, termos mais buscados e termos que não encontraram nada, cliques por tipo de resultado e
  posição do clique, com comparação com o período anterior (7, 30 ou 90 dias).
- **Papéis** com spatie/laravel-permission: `administrador` e `editor`. Usuários sem papel não
  entram no painel. O portal público não tem login.

### O que fica fixo no código

Nem tudo vem da API. Hoje ficam no frontend, em `frontend/src/app/pages/conteudo/` e nos serviços:

- o conteúdo das seções (links, passo a passo, perguntas frequentes e siglas);
- o catálogo telefônico, copiado do [catálogo oficial](https://unimontes.br/catalogo-telefonico/)
  na versão de 14/08/2026;
- os comunicados e as notícias da página inicial.

## Arquitetura

```mermaid
flowchart LR
    estudante([Estudante]) --> spa["Portal<br/>React + Vite"]
    spa -- "GET /api/..." --> api["API pública<br/>Laravel 12"]
    spa -- "POST /api/buscas<br/>(anônimo)" --> api
    spa -. links .-> oficiais["Fontes oficiais<br/>unimontes.br, sistemas"]
    equipe([Equipe do portal]) --> painel["Painel /admin<br/>Filament 5"]
    api --> db[("SQLite (dev)<br/>MySQL (produção)")]
    painel --> db
```

- **A API é só leitura para o conteúdo.** Toda escrita acontece pelo painel, e a API expõe apenas
  registros marcados como publicados. Os endpoints de leitura têm limite de 120 requisições por
  minuto.
- **A busca roda no navegador.** O volume é pequeno (algumas centenas de itens), então o índice é
  montado uma vez por visita juntando o conteúdo das seções com os dados da API, sem depender de um
  serviço de busca no servidor.
- **Estatísticas sem dados pessoais.** O `POST /api/buscas` guarda só o termo normalizado, a
  quantidade de resultados e o que foi clicado. Não guarda IP nem identifica quem buscou, descarta
  termos que parecem e-mail ou sequência longa de números (CPF, telefone, matrícula) e apaga os
  registros com mais de 90 dias
  (`model:prune`, agendado diariamente).
- **Dados em dois níveis no frontend.** Os tipos crus espelham as tabelas do backend (`Curso`,
  `Evento`, `Local`) e os serviços derivam as versões de apresentação (`CursoDetalheView`). O banco
  guarda dados crus, e a formatação fica no frontend.
- **Páginas carregadas sob demanda.** A página inicial vem junto com a aplicação, e as demais são
  baixadas só quando a rota é acessada, o que deixa o primeiro carregamento mais leve em conexões
  móveis.

### Modelo de dados

| Tabela | O que guarda |
|---|---|
| `centros` | Centros de ensino (sigla e nome) |
| `campi` | Campi e unidades: cidade, endereço, contatos, mapa |
| `cursos` · `curso_ofertas` | Cursos e em quais campi cada um é oferecido, com vagas e periodicidade |
| `locais` | Prédios, setores e serviços de cada campus |
| `editais` | Editais com tipo, público, campus, prazo e link oficial |
| `eventos` | Eventos com data, horário, local e origem (`manual` ou `sigex`) |
| `buscas` | Registros anônimos da busca global |

A carga inicial (`php artisan migrate --seed`) traz os dados reais publicados em unimontes.br em
outubro de 2026.

## API

Base: `http://localhost:8000/api`. Todas as respostas são JSON e não exigem autenticação.

| Método | Rota | Descrição |
|---|---|---|
| GET | `/status` | Verificação de saúde |
| GET | `/cursos` | Lista de cursos publicados |
| GET | `/cursos/{slug}` | Detalhe do curso |
| GET | `/campi` | Campi e unidades |
| GET | `/locais` | Locais (filtro opcional `?campus={slug}`) |
| GET | `/locais/{slug}` | Detalhe do local |
| GET | `/editais` | Editais publicados |
| GET | `/eventos` | Eventos publicados |
| GET | `/eventos/{slug}` | Detalhe do evento |
| POST | `/buscas` | Registro anônimo de uma busca (responde 204, limite de 30 por minuto) |

## Rotas do portal

| Rota | Página |
|---|---|
| `/` | Início |
| `/cursos` · `/cursos/:slug` | Cursos e detalhe do curso |
| `/vida-academica` | Calendário, matrícula, biblioteca, normas, tutoriais |
| `/servicos-documentos` | Sistemas, documentos, requerimentos |
| `/editais-oportunidades` | Editais, estágios, bolsas, pesquisa e extensão |
| `/eventos` · `/eventos/:slug` | Eventos e detalhe do evento |
| `/assistencia-estudantil` | Auxílios, RU, saúde, acessibilidade, direitos |
| `/movimento-estudantil-lazer` | DCE, centros acadêmicos, esporte, reservas |
| `/unidades-localizacao` | Campus, demais unidades, organograma |
| `/contatos` | Catálogo telefônico |
| `/ajuda-suporte` | Como usar, FAQ, problemas de acesso, glossário, contato |

## Stack

| Camada | Tecnologia |
|---|---|
| Portal | React 18, React Router 7, TypeScript, Vite 6 |
| Estilo e componentes | TailwindCSS 4, Radix UI + shadcn/ui, Motion, Lucide |
| Testes do portal | Vitest, ESLint, Prettier |
| API e painel | Laravel 12, Filament 5, spatie/laravel-permission |
| Banco | SQLite no desenvolvimento, MySQL em produção |
| CI | GitHub Actions |

## Estrutura do repositório

```
frontend/                 # portal público (React + Vite)
└── src/
    ├── app/
    │   ├── routes.tsx    # definição das rotas
    │   ├── pages/        # uma página por rota; conteudo/ guarda o texto das seções
    │   └── components/   # layout (Header, Footer, SectionLayout), shared e ui
    ├── services/         # acesso à API e busca global
    ├── types/            # tipos compartilhados
    └── utils/            # datas, telefones, texto
backend/                  # API e painel administrativo (Laravel + Filament)
docs/screenshots/         # imagens deste README
```

## Como rodar

### Requisitos

- Node.js 20+
- PHP 8.2+ com a extensão `intl` (o [Laravel Herd](https://herd.laravel.com) já traz tudo) e
  Composer

### Backend

Dentro de `backend/`:

```bash
composer install
```

```bash
cp .env.example .env
```

```bash
php artisan key:generate
```

```bash
php artisan migrate --seed
```

```bash
php artisan serve
```

- API: `http://localhost:8000/api/status`
- Painel: `http://localhost:8000/admin`. Em desenvolvimento, o seed cria o usuário
  `admin@portal.test` com a senha `password`, com o papel `administrador`. Esse usuário nunca é
  criado em produção.

Mais detalhes em [`backend/README.md`](backend/README.md).

### Portal

Dentro de `frontend/`:

```bash
npm install
```

```bash
npm run dev
```

O portal sobe em `http://localhost:5173`. Para apontar para outra API, crie `frontend/.env`:

```
VITE_API_URL=http://localhost:8000/api
```

Sem a variável, o padrão é `http://localhost:8000/api`. Para gerar o build de produção, use
`npm run build`.

### Testes e qualidade

```bash
cd frontend && npm run typecheck && npm run lint && npm run format:check && npm test
```

```bash
cd backend && vendor/bin/pint --test && php artisan test
```

O portal tem 102 testes (Vitest) cobrindo os serviços, a busca, datas e telefones. O backend tem 64
testes (PHPUnit) cobrindo a API pública, o registro das buscas, as estatísticas e o acesso ao
painel. O [CI](.github/workflows/ci.yml) roda tudo isso a cada push na `main` e em todo pull
request, além do `composer audit` e do build de produção.

## Design system

**Roxo `#6E3AFF`** é a cor estrutural: navegação, filtros, botões e estados ativos. As demais cores
são acentos semânticos:

| Cor | Uso |
|---|---|
| 🟢 `#00B894` | disponível, aberto, acessibilidade presente |
| 🔴 `#FF4D2E` | urgência (prazo próximo), eventos culturais |
| 🟡 `#FFB800` | destaque, biblioteca |
| 🔵 `#2563EB` | links de texto |

As seções reutilizam os componentes de
[`SectionLayout.tsx`](frontend/src/app/components/layout/SectionLayout.tsx): `PanelLinks`,
`PanelSteps`, `PanelAccordion`, `PanelRedirect`, `PanelRelated`, `PanelNote`, `PanelInfo` e
`PanelCardGrid`.

## Status do projeto

| Parte | Situação |
|---|---|
| Portal público, todas as seções | ✅ Pronto |
| Cursos, eventos, editais e locais vindos da API | ✅ Pronto |
| Busca global com estatísticas anônimas | ✅ Pronto |
| Catálogo telefônico | ✅ Pronto (lista fixa no código) |
| Painel administrativo e papéis | ✅ Pronto |
| Testes e CI | ✅ Pronto |
| Comunicados e notícias da página inicial | 🟡 Fixos no código, ainda sem cadastro no painel |
| Mapa interativo do campus | 🟡 Em desenvolvimento; hoje a página abre o mapa externo |
| Gestão de usuários pelo painel | 🟡 Ainda não há tela de usuários; papéis são atribuídos fora do painel |
| Escopo do editor por centro ou setor | 🟡 A definir; hoje o editor vê todo o conteúdo |
