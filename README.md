# JURISCAN — engine de inteligência jurídica

Repositório **público de vitrine** do produto **JURISCAN**: uma **engine de inteligência jurídica** pensada para **operação em escala**, com **enriquecimento de dados**, **governança** e **segurança da informação** alinhadas à **LGPD** e a boas práticas de ambientes **enterprise**.

> **Importante:** aqui não há código-fonte do produto, nem integrações proprietárias, nem credenciais. Isto protege o teu **IP** e reduz risco de cópia mecânica, mantendo **credibilidade** para investidores, parceiros e recrutadores.

---

## Visão em uma frase

A JURISCAN transforma **sinais brutos** do ecossistema jurídico (captações, estoque, corridas de coleta, métricas por UF) em **inteligência acionável**: painéis claros, trilha de auditoria conceitual e experiência **premium** desde o primeiro acesso.

---

## O que a engine faz (nível MVP / produto)

- **Captação e monitorização** de volume ao longo do tempo (ex.: janelas 6M / 12M / YTD) com leitura operacional imediata.
- **Cartões de estado** para acumulados, estoque na base, aprovados, prioridade e **última coleta** — linguagem de produto, não só de dados.
- **Explicação inline** do comportamento da fonte (ex.: re-listagens vs. deduplicação de itens já conhecidos), para reduzir ruído analítico e aumentar confiança no número.
- **Portal seguro** (login enterprise) com mensagem clara de **ambiente jurídico**, **autenticação** e **escala**.

---

## Enriquecimento e qualidade de dados

Camada de inteligência desenhada para:

- Normalizar e **contextualizar** informação dispersa.
- Suportar **priorização** (ex.: atenção a alto impacto) sem expor regras proprietárias neste README.
- Preparar evolução para **exportações** e **integrações** controladas (contrato de API, limites, observabilidade).

*(Detalhes de conectores, modelo de dados e motor de regras permanecem no repositório privado.)*

---

## Segurança de dados e LGPD (compromisso de desenho)

A plataforma é pensada desde o início para **minimização**, **finalidade**, **transparência** e **controle de acessos**:

- **Separação** entre ambiente de demonstração e produção (credenciais e segredos **nunca** versionados).
- **Autenticação** e fluxos de sessão com mentalidade **zero trust** no desenho do front e das APIs.
- **Trilhas** de operação (coletas, batches, runs) para **auditabilidade** — essencial em contexto jurídico.
- **Encriptação em trânsito** (HTTPS), **hardening** de headers e práticas de **least privilege** em workers e bases.
- **LGPD** como eixo: bases legais explícitas no produto, retenção proporcional e mecanismos de correção/revogação onde aplicável *(implementação no código privado)*.

Este repositório **não contém** dados reais de titulares: apenas **capturas de interface** de ambiente de desenvolvimento/demonstração.

---

## Pré-visualização (UI)

<p align="center">
  <b>Acesso — identidade visual enterprise</b><br />
  <img src="./assets/juriscan-login.png" alt="JURISCAN — login e posicionamento premium" width="780" />
  <br /><br />
  <b>Inteligência operacional — volume e métricas por UF</b><br />
  <img src="./assets/juriscan-dashboard.png" alt="JURISCAN — painel de volume de captações e cartões" width="780" />
</p>

---

## Stack (alto nível — sem expor o repositório privado)

- **Frontend:** Next.js, React, TypeScript, Tailwind — UI responsiva e acessível.
- **Backend:** FastAPI, workers assíncronos, PostgreSQL, Redis — padrão **API + filas** para coleta e processamento pesado.
- **Infra:** Docker / Compose em desenvolvimento; deploy em cloud com variáveis seguras.

*(Versões e pacotes exatos vivem no lockfile do projeto privado.)*

---

## Porque este repo existe

1. **Credibilidade** pública sem entregar a “receita do bolo”.
2. **SEO de marca** e âncora para o teu **GitHub** e **LinkedIn**.
3. **Ponto de fixação** no perfil GitHub (pin) junto aos outros projetos.

Quando abrires o repositório **privado** com o código, este README pode ganhar um link “Documentação interna” ou “Changelog público” — mantendo o núcleo fechado.

---

## Autor

**Rodrigo Fabrício Velozo** — [@RodrinexusIA](https://github.com/RodrinexusIA) · [LinkedIn](https://www.linkedin.com/in/rodrigo-fabricio-velozo-63256b37b)

---

## Licença do conteúdo desta vitrine

Texto e imagens deste README são **material de portfólio**. O uso comercial do nome **JURISCAN**, da marca e do software completo **não** é concedido por este repositório.
