<p align="center">
  <img src="docs/assets/img/mascote-eco-frente.png" alt="Mascote silencioso do CaraCore Eco, com relógio no peito e sinal sobre a cabeça" width="180" height="217"><br>
  <small>Eco acompanha em silêncio.</small>
</p>

# Wiki da Cara Core Informática

## Sobre este Wiki

O Wiki da Cara Core Informática foi criado como um guia completo para **estagiários**, **colaboradores** e **pessoas interessadas** em nossos projetos de tecnologia.

### Objetivo Principal

Fornecer explicações **claras e acessíveis** sobre o que a Cara Core entrega. Os **quatro produtos-chave** são **PDV** (caixa no computador da loja), **CSO** (gestão de frotas no ar + CSO Courier, com o Virtual Tracker integrado alvo em 2028), **Hub** (encomendas de marketplace em ponto de retirada; GA Windows 06/Abr/2027) e **Ink Agenda** (agenda, clientes e financeiro de hora marcada; Desktop v2.3.0, publicado em 24/12/2026). O restante do portfólio (PDV Rust, Seed, Helianto, MKT, Gaspar e Eco) está documentado sem competir com esse núcleo. O Wiki está alinhado ao **mapa do ecossistema** (apelido interno: Eco Mundo — matriz → produtos → oficinas → lojas em [docs/ecosistema.html](docs/ecosistema.html)); o link **Mapa** está na navegação de 43 das 53 páginas publicadas.

## Projetos Documentados

1. **CaraCore PDV Desktop (Java · Quarkus)** — Linha atual da frente de caixa: **v4.1.1**, pré-release publicada em 22/12/2026 sobre a **v4.1.0** (19/12/2026), com corte Windows (.msi e ZIP portátil) e pacote Linux, Java 25 embutido e lista de hashes assinada por duas chaves Ed25519 — download em [pdv.caracore.com.br](https://pdv.caracore.com.br/download.html#v4-1-1). A **v4.0.0** foi lançada em 08/11/2026 para Windows 10/11 x64 (launcher no Edge, banco local, migração da linha 3.2.x no primeiro acesso) e ficou no histórico: **não é a versão indicada** e não tem pacote público, porque o repositório `caracore-pdv4-releases`, onde ela foi publicada em 06/11/2026, não existe mais (a API do GitHub responde 404, conferido em 22/12/2026). O aviso automático de versão nova também não está no ar: `releases/pdv-v4/latest.json` responde 404 (medido em 22/12/2026). A **v3.2.12-free** é a versão anterior multi-plataforma (Windows · Linux · macOS, venda no navegador), com manutenção encerrada em 08/11/2026 e pacotes ainda disponíveis. A **v4.0.0-candidata de 31/10/2026**, a **rc6** e a **rc5** ficam no histórico. SCA do pacote é OSV de 06/11/2026 (NVD não medido). Na linha v4 publicada hoje, nem o Free nem o Premium emitem nota nem fazem PIX pelo sistema — o PIX é feito pela maquininha do banco, fora do PDV. PIX integrado (Mercado Pago) e NFC-e sob demanda (TecnoSpeed PlugNotas) são módulos do **Plano Pro na v4.2.0** (roadmap), com meta em 24/03/2027, e nenhum dos dois está na pré-release v4.1.1; NF-e e NFS-e não estão no escopo planejado.
2. **CaraCore PDV (Rust + Tauri 2)** — Linha desktop piloto Windows, instaladores pt-BR, release **v0.1.4**; download na loja pdv-rust.caracore.com.br (artefatos no GitHub, tag v0.1.4); coexiste com o PDV Desktop Java (não substitui)
3. **Ink Agenda** — Gestão para tatuagem, odontologia e beleza; Desktop Windows e Linux **v2.3.0** (24/Dez/2026), metamórfico com três perfis, equipe com papéis, agendamento por profissional e mensageria WhatsApp/Telegram; a **v2.2.1** (04/Nov/2026) fica como versão anterior; PWA em roadmap (**não antes de 2028**; macOS, Android; sem DMG)
4. **CaraCore Seed** — Aplicativo local complementar para gestão de clientes e licenças; piloto público gratuito sob MIT, sem convite. Pré-release candidata Windows x64 `0.1.5` para avaliação; `0.1.4` é a release estável anterior. Instalador unsigned, 216.466.586 bytes, SHA-256 `e449ca2cee74fda135ac098d2333fe674c2c476773a7d4adb60bc016a767db16`; homologação independente pendente, Linux fora desta etapa. API protegida, porta dinâmica, Swagger UI local sem CDN, heartbeat em UTC do servidor e migração V8 compatível com bancos 0.1.3/0.1.4. Cada produto mantém seu próprio aplicativo e banco.
5. **Cara Core Hub** — Gestão logística interna para pontos de retirada (PUDOs), com encomendas de ML, Shopee e Temu; aplicação web 2.1 sobre Tomcat embutido no instalador; **v2.2.0**, publicada em 30/12/2026, para avaliação em download.caracore.com.br (instalador Windows x64, pacotes Linux x64 e ZIP portátil, todos sem assinatura digital; a pré-release v2.1.0-rc1.10, de 07/11/2026, fica no histórico); produto Free, com suporte opcional e pagamento recorrente de R$ 79,90/mês a partir do GA do instalador Windows **06/Abr/2027**. Não é orquestrador interno nem Python/Flask.
6. **Helianto Condominium** — Administração condominial com soberania de dados e motor financeiro auditável (loja helianto.caracore.com.br; lançamento 30/Dez/2029)
7. **CaraCore CSO** — Duas aplicações, uma solução: Frotas Web disponível em cso.caracore.com.br, sem GPS hoje; CSO Courier — o componente do computador, publicado na 1.0.2 em 23/12/2026, só Windows — e o Virtual Tracker integrado, em desenvolvimento, com alvo conjunto em **08/11/2028**, sujeito à prova móvel, capacidade e homologação. Não é terceiro produto. Frotas encaminhará conteúdo cifrado sem ler ou persistir trajetos; mapa, histórico e chave privada somente no desktop, sem fila offline. A vitrine courier.caracore.com.br apresenta a proposta sem contratação antecipada; o CSO Frotas é contratado à parte, de 3 a 50 veículos conforme o plano. Planejamento: 10 sprints locais estimadas + 21 tarefas INT em 6 etapas (0/21); total de sprints a fechar em INT-03. Alinhamento: [hub CSO](docs/projeto-cso.html). Atualização local de copy não confirma deploy.
8. **Cara Core MKT** — Vitrine gratuita e Sala Cara Core (mkt.caracore.com.br · tools.caracore.com.br/sala/); não vendemos
9. **CaraCore Eco** — Mede quanto tempo cada mesa, comanda ou credencial fica ocupada; app **Android** com SQLite no aparelho, com o pacote **1.0.3 publicado em 08/12/2026** (casca React/Capacitor, `versionCode` 4), sucedendo a **1.0.1** de 30/11/2026 e a 1.0.0 de 29/11/2026 (retirada da oferta), baixável na Central de Downloads (download.caracore.com.br/eco/), vitrine em eco.caracore.com.br. O upgrade 1.0.1 → 1.0.3 preservou as 16 linhas do banco do aparelho e criou o `eco_cobertura.db` (esquema 3). O canal do gateway responde 200 com a 1.0.3 e a chave vai embutida no pacote, mas o aviso de novidade ainda não aparece — o canal serve manifesto plano, sem envelope assinado — e a instalação é manual. Ficha: [docs/projeto-eco.html](docs/projeto-eco.html). O nome do produto não se confunde com «Eco Mundo», o apelido interno do mapa do ecossistema.
10. **Gaspar (mascote do PDV) e Gasparzinho (app do celular)** — Leva o recado do caixa ao celular da loja, no chip e no plano que a loja já tem, sem mensalidade por SMS. São dois programas com download separado: o **Gaspar do computador** está na **1.7.4** (Windows e Linux) e o **Gasparzinho do celular** na **1.8** — release `android-v1.8` publicada em 28/12/2026 (`versionCode` 10), feita sobre a base 1.7.4 como ponte para quem ainda não migrou. As três pernas da linha: a **1.8** compatível com o Gaspar 1.7.4 (par medido em bancada em 28/12/2026; o par já provado em aparelho continua o **1.7 × 1.7.4**), o **2.0** publicado em 13/12/2026 no repositório do Gaspar (`android-v2.0`) e o pacote conjunto **Mascotes 2.0**, que segue em banho-maria, sem data de lançamento. A 1.8 está validada por máquina e a homologação humana está planejada para a janela **02/01–03/01/2027**. Fonte do app do celular: [github.com/chmulato/caracore-gasparzinho](https://github.com/chmulato/caracore-gasparzinho); guia em [docs/gaspar/](docs/gaspar/) — cinco páginas: visão geral, instalação, SMS pelo celular, privacidade e BlackBox.

## Design Responsivo

Os pontos de ruptura estão em `docs/assets/css/wiki-responsive.css` (com reforços em `wiki.css`):

- **Desktop** — a partir de 1025 px: grades de 3 e 4 colunas (`:365`, `:373`) e a barra de navegação presa ao topo ao rolar (`wiki.css:109`)
- **Tablet** — 768 a 1024 px: margens menores e navegação compacta (`:174`, `:235`)
- **Celular** — até 767 px: coluna única e menu fechado no botão de navegação (`wiki.js:52`)
- **Celular pequeno** — até 480 px (`:760`) e até 360 px (`:801`), com as laterais do conteúdo caindo para 12 px e 8 px
- **Alvo de toque** — 44 px (`--wiki-touch`, `:15`) em tela de ponteiro grosseiro ou abaixo de 1025 px (`:681`)

## Tecnologias Utilizadas

- **HTML5** — estrutura semântica, uma página por assunto
- **CSS3** — variáveis próprias e camadas em `docs/assets/css/` (`wiki.css`, `wiki-responsive.css` e um arquivo por produto)
- **JavaScript** — vanilla, em `docs/assets/js/` (`wiki.js`, `wiki-search.js`, `theme-toggle.js`, `analytics.js`, `wiki-mermaid.js`)
- **Bootstrap 5.3.3** — `docs/assets/vendor/bootstrap/`, sem CDN externa
- **Bootstrap Icons** — `docs/assets/vendor/bootstrap-icons/`, usado em 39 das 53 páginas; **Font Awesome** subsetado aparece só em 4
- **Inter** — self-hosted em `docs/assets/fonts/` (`inter-latin.woff2` e `inter-latin-ext.woff2`)
- **Tailwind** — só o CSS compilado em `docs/assets/vendor/tailwind.css`, carregado por 4 páginas

Nenhuma dessas bibliotecas vem de servidor externo: o portal funciona offline a partir do próprio domínio.

## Estrutura de Arquivos

```text
caracore-wiki/
├── README.md
├── docs/                       # raiz publicada: é o que o wiki.caracore.com.br serve
│   ├── index.html              # página principal
│   ├── guia-estagiario.html    # guia para novos estagiários
│   ├── trilha-estagiario.html  # trilha de aprendizado
│   ├── projetos-overview.html  # lista de todos os projetos
│   ├── ecosistema.html         # o mapa do ecossistema (apelido interno: Eco Mundo)
│   ├── status.html             # estado publicado de cada produto
│   ├── glossario.html
│   ├── projeto-*.html          # 9 fichas de produto (uma por projeto)
│   ├── pdv/ (16) · hub/ (10) · gaspar/ (5) · politica/ (1)
│   ├── sitemap.xml · robots.txt · CNAME
│   └── assets/
│       ├── css/ · js/ · vendor/ · fonts/ · img/ · pdv/
│       └── js/wiki-search.js   # busca interna
├── scripts/                    # utilitários de consolidação das wikis das lojas
└── tmp/                        # notas de trabalho
```

São **53 páginas publicadas**: 21 na raiz de `docs/` e 32 nas quatro seções. Não há CDN externa — Bootstrap, ícones e fontes vêm de `docs/assets/vendor/` e `docs/assets/fonts/`.

## Migração (histórico)

A wiki nasceu como uma pasta dentro da loja da Área 51 e foi unificada num portal só.

- **Antes** — `area51/wiki/`: documentação técnica do projeto Área 51, escrita para quem já programa.
- **Depois** — este repositório (`caracore-wiki`), publicado como **wiki.caracore.com.br** a partir de `docs/`, cobrindo todos os projetos com linguagem para leigos e estagiários.
- **Título do portal**: "Wiki Cara Core — Portal de Conhecimento". O rótulo antigo ("Wiki Técnico - Guia para Estagiários e Colaboradores") não circula mais.

## Características do Design

### Paleta de Cores por Projeto

Cada produto tem um gradiente próprio, definido em `docs/assets/css/wiki.css` e nos arquivos `projeto-*.css`:

- **CaraCore Hub**: Gradiente azul-verde (`#43cea2` → `#185a9d`)
- **CaraCore Seed**: Gradiente laranja-amarelo (`#f7971e` → `#ffd200`)
- **Documentação**: Gradiente azul-roxo (`#667eea` → `#764ba2`)

### Seções Especiais

- **Leigos**: bloco de fundo claro com a explicação simples (`.leigos-section`, `wiki.css:352`)
- **Estagiários**: bloco de fundo próprio com a orientação técnica (`.estagiario-section`, `wiki.css:360`)
- **Alertas**: os três blocos aparecem em 6 páginas; nas demais o texto corre corrido
- **Níveis de dificuldade**: iniciante, intermediário e avançado aparecem como **texto** em 3 páginas (`contribuindo.html`, `tecnologias.html`, `projeto-hub.html`) — não há um sistema de cores por nível

## Funcionalidades JavaScript

- **Navegação ativa** — destaca a página atual no menu (`wiki.js:24`)
- **Busca interna** — `assets/js/wiki-search.js` filtra o conteúdo a partir de um índice local de páginas e seções
- **Filtro e recolhimento das fichas** — a lista de projetos filtra por texto e mostra mais itens sob demanda (`wiki.js:267`)
- **Rolagem suave para âncoras** — `scroll-behavior: smooth` em `wiki.css:665`; com `prefers-reduced-motion: reduce` volta a ser imediata (`wiki-responsive.css:733`, `:742`)
- **Tema claro e escuro** — escolha guardada em `localStorage` (`theme-toggle.js:24`, `:58`)
- **Menu responsivo** — colapsa em celular (`wiki.js:52`)
- **Fade-in** — só nos resultados da busca (`wiki-search.js:708`), não em todos os cards
- **Imagens com `loading="lazy"`** — em 1 página (`docs/pdv/parceiros.html`), não no portal inteiro
- **Analytics sob consentimento** — o Google Analytics só carrega depois do aceite gravado em `cc-ga-consent` (`analytics.js:12`)

## Público-Alvo

### Para Pessoas Leigas

- Explicações usando **analogias do cotidiano**
- **Linguagem acessível** sem jargões técnicos
- **Exemplos práticos** de como os sistemas funcionam

### Para Estagiários

- **Guias passo a passo** para configuração de ambiente
- **Orientações técnicas** específicas por projeto
- **Práticas de desenvolvimento** da empresa
- **Primeiros passos** na contribuição para projetos

### Para Desenvolvedores

- **Documentação técnica** detalhada
- **Stack tecnológico** de cada projeto
- **APIs e integrações** disponíveis

## Suporte e Contato

Para estagiários ou dúvidas sobre o Wiki:

- **Email**: [suporte@caracore.com.br](mailto:suporte@caracore.com.br)
- **Wiki publicada**: [wiki.caracore.com.br](https://wiki.caracore.com.br/)

---

**© 2026 Cara Core Informática - CNPJ: 23.969.028/0001-37**  
*Wiki criado para orientação de estagiários e divulgação técnica*
