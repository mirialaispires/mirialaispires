![Miria Lais Pires — desenvolvimento web, backend e dados](docs/portfolio/banner.png)

Estudo **Análise e Desenvolvimento de Sistemas na UNINOVE** e desenvolvo projetos web que ajudam a organizar processos, conectar informações e resolver problemas do dia a dia. Minha experiência em atendimento na saúde me ajuda a compreender necessidades e pensar com atenção na experiência do usuário.

**Busco estágio ou oportunidade júnior em desenvolvimento de software e TI**, com interesse em backend, bancos de dados e segurança de aplicações.

**[Acessar portfólio interativo — experimente os projetos](https://mirialaispires-portfolio.vercel.app/)**

[LinkedIn](https://www.linkedin.com/in/mirialaispires/) · [English summary](#english)

## Projetos selecionados

| Projeto | Problema resolvido | Evidência técnica |
| --- | --- | --- |
| [Memomi Hub](https://github.com/mirialaispires/memomi-hub) | Gestão comercial e integridade de vendas/estoque | [Transações e sincronização](https://github.com/mirialaispires/memomi-hub/blob/main/docs/case-de-produto.md) · [CI](https://github.com/mirialaispires/memomi-hub/actions) |
| [Colector](https://github.com/mirialaispires/colector) | Organização de acervos e continuidade de dados | [Sincronização e recuperação](https://github.com/mirialaispires/colector/blob/main/docs/case-de-produto.md) · [CI](https://github.com/mirialaispires/colector/actions) |
| [Tape Club](https://github.com/mirialaispires/tape-club) | Descoberta de filmes e avaliações em grupo | [Ranking e serviços integrados](https://github.com/mirialaispires/tape-club/blob/main/docs/case-de-produto.md) · [CI](https://github.com/mirialaispires/tape-club/actions) |

Os cases mostram decisões implementadas, arquivos para inspeção, testes e limites — sem métricas fictícias de produção.

### [Memomi Hub](https://github.com/mirialaispires/memomi-hub)

**Sistema de gestão comercial** criado a partir das necessidades de uma pequena loja, reunindo catálogo, vendas, estoque e finanças.

- Integração com a API da Nuvemshop e sincronização opcional de dados.
- Controle de consistência entre vendas e estoque com transações SQLite.
- Assistente em Python baseado em regras, sessões autenticadas e proteção CSRF.

<a href="https://github.com/mirialaispires/memomi-hub/blob/main/docs/screenshots/dashboard.webp"><img src="https://github.com/mirialaispires/memomi-hub/blob/main/docs/screenshots/dashboard.webp?raw=true" width="600" alt="Painel do Memomi Hub com indicadores, gráfico de vendas e pedidos fictícios"></a>

[Case de produto](https://github.com/mirialaispires/memomi-hub/blob/main/docs/case-de-produto.md) · [Backend](https://github.com/mirialaispires/memomi-hub/tree/main/backend) · [Testes da API](https://github.com/mirialaispires/memomi-hub/blob/main/backend/test/assistant.test.js)

### [Colector](https://github.com/mirialaispires/colector)

**Organizador de coleções pessoais** de photocards, listas de desejos e compras coletivas. Possui modo local e sincronização entre dispositivos, autenticação, recuperação de senha e rotinas de backup e restauração.

<a href="https://github.com/mirialaispires/colector/blob/main/docs/screenshots/inicio.png"><img src="https://github.com/mirialaispires/colector/blob/main/docs/screenshots/inicio.png?raw=true" width="600" alt="Captura da interface inicial do Colector com dados de demonstração"></a>

[Case de produto](https://github.com/mirialaispires/colector/blob/main/docs/case-de-produto.md) · [Cliente de sincronização](https://github.com/mirialaispires/colector/blob/main/js/api.js) · [Testes de backup](https://github.com/mirialaispires/colector/blob/main/test/backup.test.js)

### [Tape Club](https://github.com/mirialaispires/tape-club)

**Catálogo privado de cinema** com avaliações, sessões e recomendações. O Node.js integra um serviço REST em Python que consulta o TMDB e ordena sugestões por critérios explícitos. Possui modo de demonstração local.

<a href="https://github.com/mirialaispires/tape-club/blob/main/docs/screenshots/inicio.webp"><img src="https://github.com/mirialaispires/tape-club/blob/main/docs/screenshots/inicio.webp?raw=true" width="600" alt="Captura da interface inicial do Tape Club com dados de demonstração"></a>

[Case de produto](https://github.com/mirialaispires/tape-club/blob/main/docs/case-de-produto.md) · [Serviço Python](https://github.com/mirialaispires/tape-club/blob/main/bot/server.py) · [Testes de integração](https://github.com/mirialaispires/tape-club/blob/main/test/chat.test.js)

## Tecnologias e práticas

- **Interfaces:** HTML, CSS e JavaScript.
- **Backend e integrações:** Node.js, Express, Python (serviços REST e ferramentas por regras) e APIs REST.
- **Dados:** SQL, SQLite, IndexedDB e sincronização.
- **Qualidade e segurança:** Git, testes com `node:test` e `unittest`, autenticação, sessões, CSRF e recuperação de senha.

**Onde verificar:** os três projetos incluem documentação técnica, instruções de execução local, capturas reais com dados de exemplo e testes automatizados no GitHub Actions.

Atualmente aprofundo meus conhecimentos em Python, SQL e segurança de aplicações web.

## English

I'm studying Systems Analysis and Development at UNINOVE, Brazil. My portfolio includes web applications focused on business management, collections and cinema recommendations. I work with JavaScript, Node.js and SQLite, and use Python in rule-based tools and REST services. I'm looking for an internship or entry-level opportunity in software development or IT.

[Explore my interactive portfolio](https://mirialaispires-portfolio.vercel.app/) · [Connect on LinkedIn](https://www.linkedin.com/in/mirialaispires/)
