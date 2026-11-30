<p align="right">
  <strong>Português</strong> · <a href="README.en.md">English</a>
</p>

# Kaike Tinoco (`kaikdev`)

**Desenvolvedor Backend & IA Local · Engenharia Web na Cloudflare Edge**

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-kaikdev.pages.dev-111827?style=flat-square&logo=cloudflarepages&logoColor=white)](https://kaikdev.pages.dev)
![Localização](https://img.shields.io/badge/Campo%20Grande%2C%20MS-Remoto-1f2937?style=flat-square)
![Idiomas](https://img.shields.io/badge/Idiomas-PT--BR%20%7C%20EN%20Fluente-1f2937?style=flat-square)

---

## Sobre

Estudante de **Análise e Desenvolvimento de Sistemas (ADS)** na **Faculdade Insted** e desenvolvedor autodidata com base em **Java/Spring Boot**, **Python/FastAPI**, **PostgreSQL** e **IA local (Ollama/RAG)**.

Aplico mentalidade de engenharia backend — modelagem de dados limpa, segurança, testes automatizados e custo operacional enxuto — tanto em APIs e automações quanto em produtos web sob medida rodando na edge da Cloudflare.

---

## Projetos em Destaque

### Grillby (`MyJarvis`) — Assistente Pessoal de IA Local Modular
> `Repositório privado` · `Em desenvolvimento ativo` · **FastAPI · Python · Ollama · SQLModel · React 19 · TypeScript · Tailwind CSS v4 · ReportLab**

Assistente pessoal modular rodando 100% localmente, estruturado em torno de um orquestrador de agentes com `SkillDispatcher` extensível e inferência via **Ollama**.
- **Backend & Agentes:** API assíncrona em FastAPI com persistência SQLite/SQLModel, agendador em background (`SchedulerService`) para lembretes e tarefas, busca/análise de vagas com IA e integração OAuth/e-mail.
- **Automação de Carreira:** geração programática de currículos em PDF monocromático sob demanda com ReportLab a partir de perfil estruturado.
- **Interface:** dashboard web em React 19 + TypeScript + Tailwind CSS v4 servido diretamente pela aplicação.

---

### Camelódromo Digital — Projeto Integrador de ADS (Faculdade Insted)
> [Estudo de Caso & Telas](https://kaikdev.pages.dev/projetos/camelodromo-digital) · `Pesquisa de Campo + Protótipo Funcional` · **React 19 · TypeScript 5.8 · Vite 6 · Recharts**

Plataforma projetada em equipe de 4 estudantes para modernizar a descoberta de lojas e o controle interno de estoque dos **473 boxes** do Camelódromo de Campo Grande (~5 mil visitantes/dia).
- **Validação real em campo:** entrevistas presenciais com **33 lojistas** revelaram que **78,8%** ainda controlavam estoque no caderno de papel e **27%** enfrentavam sinal instável no box. A proposta alcançou **67% de aprovação** (nota média **3,94/5**) e foi apresentada presencialmente à presidência do espaço.
- **Protótipo & Engenharia:** três fluxos isolados por papel (**Comprador** sem login obrigatório, **Lojista** com estoque privado alinhado à **LGPD** e histórico analítico de 60 dias, e **Administrador** antifraude com códigos individuais por box), além de motor de acessibilidade real (escala tipográfica, filtros SVG para daltonismo e audiodescrição em português).
- **Evolução planejada:** backend em **Java / Spring Boot** com **PostgreSQL** e aplicativo mobile em **Flutter** nos próximos semestres do curso.

---

### LaiLumi — Vitrine Digital & Painel Administrativo a R$ 0/mês
> [Site ao vivo](https://lailumi.pages.dev/) · [Estudo de Caso](https://kaikdev.pages.dev/projetos/lailumi) · `Código privado (cliente real)` · **React 18 · Vite 6 · Cloudflare Pages Functions · Workers KV**

Projeto piloto em produção para uma loja real de semijoias e acessórios, combinando vitrine mobile-first com pedido estruturado no WhatsApp e painel administrativo próprio sem mensalidade de plataforma.
- **Custo operacional zero:** catálogo JSON e imagens persistidos serverless em **Cloudflare Workers KV** via Pages Functions.
- **Segurança & Performance:** autenticação do painel com comparação em tempo constante (*timing-safe*), validação estrita de MIME/payload e pipeline client-side via HTML5 `<canvas>` que redimensiona até 1080px e comprime para **WebP** (~60–140 KB, fallback automático para JPEG).
- **Confiabilidade:** regras críticas da API e montagem de pedido isoladas em módulos puros cobertos por testes unitários nativos (`node --test`).

---

## Backend Core & IA Labs

Projetos públicos focados em arquitetura de APIs, regras de negócio em Java/Spring Boot, microsserviços e pipelines de IA/RAG:

| Projeto | Stack | Destaques | Link |
| :--- | :--- | :--- | :--- |
| **Hotel Management API** | `Java 17` · `Spring Boot 3` · `PostgreSQL` | API REST em camadas para gestão hoteleira: cadastro de hóspedes, check-in/checkout, cálculo de estadias e regras de reserva. | [Repositório](https://github.com/KaikeTinoco/hotel) |
| **RPG Campaign Microservices** | `Java` · `Spring Boot` · `Python` · `IA` | API central de controle de campanhas integrada a bots geradores de [histórias](https://github.com/KaikeTinoco/Bot-Gerador-de-Hist-ria) e [personagens](https://github.com/KaikeTinoco/Bot-Gerador-de-Personagens). | [Repositório](https://github.com/KaikeTinoco/API-controle-campanhas-rpg) |
| **Desafios Backend Java** | `Java` · `Spring Boot` | Implementações de desafios técnicos backend com foco em regras de negócio, validações e organização de código. | [PicPay](https://github.com/KaikeTinoco/Desafio-PicPay) · [Tools](https://github.com/KaikeTinoco/Tools-Java-Challenge) |
| **RAG para Análise Industrial** | `Python` · `ChromaDB` · `Ollama` · `Streamlit` | Pipeline RAG 100% local desenvolvido em Hackathon para análise de dados de máquinas industriais com dashboard interativo. | *Hackathon* |

---

## Formação & Atuação Prática

- **Faculdade Insted (Campo Grande, MS)** — *Tecnólogo em Análise e Desenvolvimento de Sistemas (ADS)* · Cursando (Projeto Integrador 1 concluído).
- **Automação & IA em Ambiente Corporativo** — Desenvolvimento de scripts em Python para reconciliação automatizada de dados de alto volume entre sistemas internos com detecção dinâmica de cabeçalhos e regras de negócio, além de engenharia iterativa de prompts em português para triagem de conformidade *(detalhes sensíveis omitidos em conformidade com a LGPD)*.

---

## Stack Técnica

| Área | Tecnologias & Ferramentas |
| :--- | :--- |
| **Backend Core** | `Java 17/21` · `Spring Boot 3` · `Spring Data JPA` · `Hibernate` · `Spring Security` · `JWT` · `JUnit` · `Swagger/OpenAPI` |
| **Python, Automação & IA** | `Python` · `FastAPI` · `SQLModel` · `Ollama` · `RAG` · `ChromaDB` · `Playwright` · `pandas` · `ReportLab` · `pytest` |
| **Dados & Infraestrutura** | `PostgreSQL` · `SQLite` · `SQL (Modelagem até 4FN)` · `Docker` · `Cloudflare Pages / Functions / KV` · `Linux (Fedora/Bash)` · `Git` |
| **Web & Interfaces** | `TypeScript` · `React 18/19` · `Astro` · `Vite` · `Tailwind CSS` · `Recharts` |

---

## Contato

Todos os estudos de caso, detalhes de engenharia e canal direto para projetos ou oportunidades estão reunidos no meu portfólio:

**[kaikdev.pages.dev →](https://kaikdev.pages.dev)**
