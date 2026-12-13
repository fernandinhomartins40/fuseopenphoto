# Fuse Open Photo: plano de produto
> Gerado em 13/12/2026 a partir da auditoria FUSE e de pesquisa de mercado. Commit: 9f60a72 (branch studio-redesign; o repositório não tem main). Para implementar com o Claude Code: comece pela seção 9.

## 1. Resumo em uma página

| Item | Resposta |
|---|---|
| O que é | Editor de imagens para Windows (e web em WebAssembly), em Rust, fork do PhotoCraft (storytold, licença MIT OU Apache-2.0). O PhotoCraft se descreve como reimplementação aberta e independente do Adobe Photoshop 2026. A Fuse trocou a marca (`brand.env`), o ícone, criou a tela "Studio" e pôs o Codex dentro do app ("Criar com IA" e "Imagem para PSD editável"). |
| Para quem | Não há público definido no repositório. Inferido: quem precisa abrir e editar PSD sem pagar Photoshop (social media, pequeno negócio, estudante), e o próprio Charles como piloto da "Fuse Suite". |
| Por que alguém pagaria | Hoje, por quase nada: Affinity ficou gratuito em 30/10/2025, Photopea é gratuito com anúncios e GIMP é gratuito. O único ângulo pago plausível é a IA operando o editor (o Codex do próprio usuário edita camadas reais) com compatibilidade PSD, e isso ainda não foi validado com nenhum cliente. |
| Estado atual em uma frase | Motor amplo herdado em alpha (cerca de 45% "pronto para trabalho real", 953 issues abertas no upstream, PSD gravado ainda não aceito de forma confiável pelo Photoshop), marca Fuse aplicada, instalador Windows público sem login, e o README publicado ainda é o do upstream com marcas ArtCraft. |
| Nota da matriz FUSE | 52 de 100 (em construção, classe E). |
| Recomendação | **Não levar ao mercado sozinho agora: pausar como produto e manter como base técnica da Fuse Suite.** Reavaliar só depois que o Fusemovie (ou outro app da suíte) provar que a combinação "editor aberto + IA do próprio usuário" vende. Se o Charles quiser vender mesmo assim, reposicionar para um nicho estreito: "transforme uma imagem em PSD editável e ajuste com IA", não "Photoshop grátis". |
| 3 próximos passos | 1) Publicar o commit local que remove as marcas ArtCraft (tarefa 1). 2) Charles decide entre pausar, uso pessoal ou nicho pago (seção 11). 3) Limpar o repositório: `main` protegida e remoção dos 8 branches `worktree-agent-*` antigos no GitHub (tarefa 2). |

## 2. Nome, marca e domínio

### 2.1 Diagnóstico

- Sem domínio no DNS da FUSE. `fuseopenphoto.com.br` e `fuseopenphoto.com` estão **livres** (Hostinger, 13/12/2026).
- "Fuse Open Photo" é longo, mistura três palavras em inglês e não diz o benefício. Os nomes da suíte são provisórios por decisão registrada (`docs/fuse-suite/README.md`, seção "Nomes"), e trocar é editar `brand.env`.
- Para um público brasileiro, um nome em português e curto ajuda na busca e na memorização (inferido).

### 2.2 Nomes sugeridos (conferidos em 13/12/2026)

| Nome | .com.br | .com | Comentário |
|---|---|---|---|
| **Fuse Foto** | livre | livre | Recomendado se ficar na suíte Fuse: curto e em português. |
| **Foto Aberta** | livre | livre | Comunica código aberto e arquivo aberto. |
| **Camada Livre** | livre | livre | Fala com quem edita em camadas e quer sair do Photoshop. |
| **Retoque Pronto** | livre | livre | Bom para o nicho "IA que retoca por você". |
| Fuse Open Photo | livre | livre | Pode ficar como nome técnico; registrar os dois domínios se mantiver. |
| PSD Livre | livre | livre | **Não recomendado:** PSD é o formato do Photoshop, e usar a sigla no nome do produto aproxima a marca da Adobe. |

### 2.3 Riscos de marca e de terceiros

| Risco | Evidência | O que fazer |
|---|---|---|
| Marcas ArtCraft no repositório público | A licença de marca do upstream (`docs/brand/LICENSE-brand.txt`) exige remover nome, logotipo e símbolo ArtCraft de versões modificadas publicadas; o clone ainda tem `docs/brand/` e o README do upstream com os logotipos | O piloto preparou o commit local `20036d2` (patch `0001-sem-marcas-artcraft.patch`); **não está no GitHub**. Publicar (tarefa 1). |
| Posicionamento como clone do Photoshop | `ROADMAP.md` ("Target: Adobe Photoshop 2026"), `docs/target-app-parity.md`, `apps/photocraft/src/photoshop_settings.rs` | Não usar "Photoshop" nem a aparência da Adobe no marketing; manter a regra de sala limpa do upstream (`AGENTS.md`, regra Rust 2: não copiar código, ativos, textos ou arte de outro produto) |
| Textos da interface citam "Photoshop" | 6 linhas do catálogo pt-BR (`crates/ui-egui/src/i18n/pt-br.tsv`), por exemplo "Documento do Photoshop danificado" e "Photoshop (PSD)" | Uso descritivo de compatibilidade é comum; preferir "PSD" sozinho onde der e revisar com advogado antes de vender |
| Rodízio de contas do ChatGPT ao bater limite | `docs/fuse-suite/01-codex.md` ("Várias contas... Limite atingido vira um cartão com as outras contas"); `apps/photocraft/src/codex.rs` | Pode ser lido como forma de contornar limites de uso do provedor (inferido). Para produto comercial, revisar os termos da OpenAI e, se preciso, trocar por "usar chave de API" |
| Codex CLI embutido no instalador | `.github/workflows/build-windows.yml` linhas 53 a 68 (`npm install -g @openai/codex`, copia `codex.exe`) | Conferir a licença do pacote antes de vender (o repositório público do Codex se declara Apache-2.0; a conferir para o binário distribuído) |

## 3. O que o produto faz hoje

Base herdada (números do upstream, `ROADMAP.md`, revisado em 17/10/2026, versão 0.6.0): amplitude de recursos cerca de 76% (menus 628 de 628, ferramentas 56 de 68, painéis 30 de 35), "pronto para trabalho real" cerca de 45%, usuário essencial cerca de 61%, 3 de 25 metas de desempenho atingidas, 1.004 PRs mesclados. No clone: 26 crates, 4 apps, cerca de 950 mil linhas em arquivos `.rs` (contagem direta com `find` e `wc`, inclui testes), 477 arquivos de teste segundo a auditoria.

### 3.1 Funcionalidades herdadas (com evidência)

| Módulo | Funcionalidade | Evidência |
|---|---|---|
| Fluxos centrais | Abrir, camadas, seleção, pintura, ajustes, filtros, texto, salvar; os seis fluxos do "portão alpha" (retoque, composição, recorte, design, pintura, troca de PSD) completam de ponta a ponta | `ROADMAP.md` ("Why alpha") |
| Formatos | PSD, KRA, ORA, PDN, XCF, RAW de câmeras (NEF, ARW), exportação vetorial em PDF | `docs/{kra,ora,pdn,xcf,nikon-nef-development,sony-arw-metadata,pdf-vector-export,file-format-parity}.md` |
| Ações | Carregar e salvar ações `.atn` | `docs/atn.md`; pt-BR "Actions panel" |
| Filtros inteligentes, vetores embutidos, impressão | Filtros não destrutivos, edição vetorial, impressão com tamanhos de papel | `docs/smart-filters.md`, `docs/embedded-vector-editing.md`, `docs/printing.md` |
| Plug-ins | Base de plug-ins | `docs/plugins.md` |
| Controle por agentes | Canal de controle JSON e servidor MCP (`photocraft-cli mcp --bridge`) | `docs/mcp.md`, `docs/control-protocol.md` |
| Idiomas | Catálogo pt-BR com 4.677 linhas não vazias, mais 8 idiomas documentados | `crates/ui-egui/src/i18n/pt-br.tsv`, `docs/localization*.md` |
| Web | Versão WebAssembly com receita Docker e nginx para auto-hospedagem | `apps/photocraft-web`, `Dockerfile`, `packaging/web` |
| Plataformas | Empacotamento para Windows, macOS, Linux e FreeBSD no upstream | `packaging/{windows,macos,linux,freebsd}` |

### 3.2 Acrescentado pela Fuse

| Funcionalidade | Evidência | Estado |
|---|---|---|
| Marca isolada | `brand.env` (`BRAND_NAME=Fuse Open Photo`, `BRAND_ID=com.fuse.openphoto`) | feito |
| Tela Studio (Início, Novo documento, modos, tema) | `crates/ui-egui/src/studio.rs`, `crates/ui-egui/src/studio/`, prints em `docs/redesign/` | feito |
| Codex dentro do app: login ChatGPT, modelos, várias contas, anexos, conversas salvas, imagem gerada vira camada | `apps/photocraft/src/codex.rs`, `crates/ui-egui/src/codex_panel.rs`, `docs/fuse-suite/01-codex.md` | feito |
| "Criar com IA" e "Imagem para PSD editável" | `crates/ui-egui/src/create_ai.rs`; `codex_panel.rs` linha 1036 | feito |
| Instalador MSI e zip por Actions, com Codex CLI dentro | `.github/workflows/build-windows.yml` | feito |
| Guias para replicar na suíte (playbook, Codex, Studio, build, lições) | `docs/fuse-suite/` | feito |
| Verificação de atualização desligada | `apps/photocraft/src/services.rs` linha 766 (`check_updates: None`) | decisão de fork |

### 3.3 O que está no ar

Só a pré-release do instalador Windows no GitHub. Nenhum site e nenhuma versão web publicada pela Fuse.

## 4. O que falta ou está quebrado

| # | Problema | Evidência | Gravidade |
|---|---|---|---|
| Q1 | README público e `docs/brand/` ainda do upstream com marcas ArtCraft | clone em 9f60a72; registro do piloto | Alta (licença de marca) |
| Q2 | Sem `main`; branch padrão `studio-redesign`; a regra 8 da casa exige `main` protegida | `git ls-remote`; `AGENTS.md` regra 8 | Média |
| Q3 | 8 branches `worktree-agent-*` antigos publicados no GitHub | `git ls-remote --heads origin` | Baixa (higiene) |
| Q4 | Sem login nem licença; instalador aberto a qualquer pessoa | nenhum código de acesso; o plano `ACESSO.md` do Fusemovie prevê este app só na etapa S3 | Alta se for vender |
| Q5 | PSD gravado ainda não é aceito de forma confiável pelo Photoshop | `ROADMAP.md` (issues #1281 e #2469 do upstream) | Alta (é a promessa central) |
| Q6 | Desempenho: 3 de 25 metas atingidas | `ROADMAP.md`, dimensão "Performance" 25% | Alta |
| Q7 | Estabilidade 45%; 953 issues abertas no upstream (13/10/2026) | `ROADMAP.md` | Alta |
| Q8 | Instalador sem assinatura de código | sem etapa de assinatura em `build-windows.yml` | Alta se for vender |
| Q9 | Sem decisão de produto registrada (público, preço, se vende) | não há `PLANO.md` nem `DECISOES.md` da Fuse neste repositório | Alta |
| Q10 | Recursos de IA dependem de conta ChatGPT do usuário e do rodízio de contas | `01-codex.md` | Média |
| Q11 | Workflows da casa chamam `storytold/craft-common-actions` (regra 11); o fork depende de ações de terceiros que podem mudar | `AGENTS.md` regra 11 | Média |
| Q12 | Sem política de privacidade, termos ou canal de suporte da Fuse | nada no repositório | Média |

## 5. Pesquisa de mercado

### 5.1 Público e problema

- **Problema:** abrir e ajustar PSD e fazer retoques rápidos custa a assinatura do Photoshop (R$ 65 por mês no plano anual, hardware.com.br), e o leigo não sabe usar um editor profissional.
- **Público possível:** social media freelancer que recebe PSD de agência, pequeno negócio que faz arte de produto, estudante.

### 5.2 Concorrentes

Preços vistos em 13/12/2026, salvo indicação.

| Nome | País | O que faz | Preço público | Ponto forte | Ponto fraco | Fonte |
|---|---|---|---|---|---|---|
| Adobe Photoshop | EUA | Editor profissional de imagens | R$ 65/mês no plano anual pago mensalmente; R$ 98 sem fidelidade | Padrão da indústria, IA Firefly | Caro para iniciante | hardware.com.br (19/11/2025) |
| Affinity (Canva) | Reino Unido / Austrália | Foto, vetor e layout num app só | Gratuito desde 30/10/2025; recursos de IA exigem Canva pago | Profissional e gratuito | IA atrelada ao Canva | petapixel.com; canva.com/newsroom |
| Photopea | República Tcheca | Editor tipo Photoshop no navegador, abre PSD | Gratuito com anúncios; o preço do Premium não aparece na página pública | Gratuito, roda no navegador, ótimo com PSD | Anúncios; não é offline | photopea.com/api/accounts |
| Pixlr | Singapura | Editor online com IA | Plus US$ 2,49/mês; Premium US$ 9,99; Ultra a partir de US$ 24,99 (mais baratos no anual) | Barato, fácil | Menos profundo | pixlr.com/pricing |
| Photoroom | França | Fotos de produto com IA (remover fundo, cenários) | Pro US$ 7,50/mês; Max US$ 20,99; Ultra US$ 82,50 (cobrança anual); Enterprise sob consulta | Resolve a dor do pequeno vendedor | Não é editor completo | photoroom.com/pricing (cópia de 12/12/2026) |
| GIMP | Comunidade | Editor aberto | Gratuito | Gratuito e maduro | Interface pouco amigável (inferido) | (não consultado nesta pesquisa) |

### 5.3 Tamanho e tendências

- A entrada do Affinity gratuito (30/10/2025) e a redução do Photoshop no Brasil em até 39% (novembro de 2025, hardware.com.br) mostram um mercado em que o editor em si virou quase gratuito e a disputa foi para a IA e a integração (inferido a partir das duas fontes).
- O Canva, dono do Affinity, tinha mais de 31 milhões de assinantes pagantes no fim de 2025 (TechCrunch, 18/02/2026), o que indica que a receita vem de assinatura de plataforma, não de editor avulso.
- Não achei número com fonte do mercado brasileiro de editores de imagem.

### 5.4 O que faz o cliente pagar e o que reclama

- Paga por: economia de tempo (remover fundo, gerar variação), modelos prontos, compatibilidade com o que o cliente manda (PSD).
- Reclama: preço do Photoshop em assinatura; editores gratuitos complicados; anúncios no Photopea (inferido a partir da tabela).

### 5.5 Diferencial possível

1. **"Imagem para PSD editável":** a IA separa uma imagem pronta em camadas editáveis. É o recurso mais diferente que o código mostra.
2. **IA que opera o editor de verdade** com a conta do próprio usuário, sem créditos da Fuse.
3. **Offline e aberto:** o arquivo não precisa subir para nuvem.

Os três só valem se a gravação de PSD ficar confiável (Q5).

## 6. Proposta de produto

**Recomendação principal:** pausar como produto avulso. Manter o fork sincronizado com o upstream, publicar a limpeza de marca e usar o app como laboratório da suíte (Studio, Codex, instalador), que já é o papel descrito em `docs/fuse-suite/README.md`.

**Se o Charles quiser vender (nicho):**
- Posicionamento: "Mande uma imagem, receba um PSD em camadas e ajuste com IA, no seu computador."
- Cliente ideal: social media e pequeno negócio que recebem ou precisam entregar PSD.
- Plano sugerido: editor grátis; "Fuse Foto IA" a R$ 19 por mês com Imagem para PSD, Criar com IA e modelos de arte para redes. Preço abaixo do Photoshop e próximo do Photoroom Pro; validar com 10 usuários.
- Canal: vídeos curtos mostrando a conversão de imagem em camadas; venda junto com o Fusemovie num pacote "Fuse Suite" (inferido).

## 7. Inventário completo de melhorias

| ID | Área | Melhoria | Por que importa | Prio | Esf. | Critério de pronto |
|---|---|---|---|---|---|---|
| LIC-01 | Segurança | Publicar o commit `20036d2` (remove marcas ArtCraft, README próprio) | Licença de marca | P0 | P | `docs/brand` ausente no GitHub; README da Fuse |
| LIC-02 | Segurança | Conferir licença do Codex CLI distribuído e registrar em `ATTRIBUTION.md` | Redistribuição | P1 | P | Licença registrada com fonte |
| LIC-03 | Segurança | Revisar termos da OpenAI sobre o rodízio de várias contas; decidir manter, limitar ou trocar por chave de API | Risco com o provedor | P1 | P | Decisão registrada |
| LIC-04 | Segurança | Revisar textos com "Photoshop" na interface e no marketing | Marca da Adobe | P1 | P | Lista revisada; uso só descritivo |
| LIC-05 | Segurança | Tela de licenças de terceiros no app | Obrigação das licenças | P2 | P | Janela Sobre lista licenças |
| INF-01 | Infraestrutura | Criar `main` protegida a partir de `studio-redesign` | Regra 8 da casa | P0 | P | `main` padrão e protegida |
| INF-02 | Infraestrutura | Apagar os 8 branches `worktree-agent-*` antigos do GitHub (com OK do Charles) | Higiene | P2 | P | Só `main` e branches ativos |
| INF-03 | Infraestrutura | Rotina mensal de sincronização com o upstream | Correções de PSD e desempenho chegam de graça | P0 | P | Documento de rotina e primeira sincronização |
| INF-04 | Infraestrutura | Criar `docs/fuse/DECISOES.md` e `PLANO.md` neste repositório | Hoje não há decisão de produto registrada | P0 | P | Arquivos com a decisão do Charles |
| INF-05 | Infraestrutura | Assinatura de código do instalador | SmartScreen | P1 (se vender) | M | MSI assinado |
| INF-06 | Infraestrutura | Canal estável de release separado da pré-release contínua | Não entregar build quebrado | P1 (se vender) | M | Release estável versionada |
| INF-07 | Infraestrutura | Publicar a versão web auto-hospedada num subdomínio de teste | Testar sem instalar | P3 | M | URL de teste com HTTPS |
| INF-08 | Infraestrutura | Reativar verificação de atualização apontando para releases da Fuse | Manter usuários atualizados | P2 | M | App avisa nova versão da Fuse |
| ACE-01 | Vendas/cobrança | Porta "Entrar no Fuse" (reaproveitar o módulo do Fusemovie, etapa S3 do `ACESSO.md`) | Controle de acesso | P1 (se vender ou para amigos) | M | Mesmos testes do `ACESSO.md` |
| ACE-02 | Vendas/cobrança | Recurso "IA" liberado por plano no passe | Monetizar | P2 | M | IA só com recurso no passe |
| ACE-03 | Vendas/cobrança | Página de vendas e checkout | Receita | P2 | M | Página no domínio |
| QUA-01 | Qualidade | Teste real do dono: abrir PSD de cliente, editar, salvar e reabrir no Photoshop de alguém | Promessa central | P0 | P | Relatório com 5 arquivos reais |
| QUA-02 | Qualidade | Teste automático de ida e volta de PSD com arquivos de amostra livres | Regressões | P1 | M | Teste no CI |
| QUA-03 | Qualidade | Teste de "Imagem para PSD editável" com respostas gravadas do modelo | Recurso diferencial | P1 | M | Teste headless passa |
| QUA-04 | Qualidade | Matriz de máquinas (GPU integrada, notebook fraco) | Estabilidade 45% | P1 | M | Relatório de 4 máquinas |
| QUA-05 | Qualidade | Acompanhar metas de desempenho do upstream e registrar as do fork | 3 de 25 | P2 | P | Painel do scorecard atualizado |
| PRD-01 | Produto | Fluxo guiado "Imagem para PSD" na tela Início | Diferencial visível | P1 | M | Um clique na Início abre o fluxo |
| PRD-02 | Produto | Modelos de arte para redes (post, story, banner) em pt-BR | Público leigo | P2 | M | 20 modelos com licença registrada |
| PRD-03 | Produto | Remover fundo e recorte de produto com IA local ou do usuário | Dor do pequeno vendedor (ver Photoroom) | P2 | M | Ferramenta funciona em 10 fotos de teste |
| PRD-04 | Produto | Exportação em lote com presets de redes | Produtividade | P2 | M | Lote de 20 imagens exportado |
| PRD-05 | Produto | Modo simples (esconde painéis profissionais) | Leigos | P2 | M | Modo simples com Início, camadas, IA e exportar |
| PRD-06 | Produto | Revisão do catálogo pt-BR nas telas principais | Qualidade percebida | P1 | M | Revisão feita |
| PRD-07 | Produto | Integração com o Fusemovie (mandar arte para o vídeo) | Valor da suíte | P3 | M | Arquivo abre no Fusemovie |
| PRD-08 | Produto | Claude Code como segundo provedor (como no Fusemovie) | Escolha do usuário | P3 | M | Provedor Claude funciona |
| UX-01 | UX | Primeira execução: idioma, conectar IA, arquivo de exemplo | Ativação | P1 | M | Usuário novo edita exemplo sem ajuda |
| UX-02 | UX | Mensagens de erro em pt-BR para login de IA e limite | Suporte | P1 | P | Cada erro com ação |
| ONB-01 | Onboarding | PSD de exemplo livre embutido | Ativação | P2 | P | Exemplo com licença registrada |
| ONB-02 | Onboarding | 5 vídeos tutoriais curtos | Ativação | P3 | P | Vídeos publicados |
| LGP-01 | LGPD | Política de privacidade: o que vai para a IA (imagens anexadas) | Transparência | P1 (se vender) | P | Página publicada |
| LGP-02 | LGPD | Aviso antes de enviar imagem ao provedor de IA | Consentimento | P1 | P | Diálogo na primeira vez |
| SEG-01 | Segurança | Teste: token de controle só por variável de ambiente, nunca em arquivo ou log | Segurança local | P1 | P | Teste automatizado |
| SEG-02 | Segurança | Revisar `sandbox: read-only` e aprovação automática das ferramentas MCP | O modelo edita o documento sem perguntar | P2 | P | Riscos documentados |
| MKT-01 | Marketing/SEO | README e página próprios sem citar Photoshop ou Adobe | Marca | P0 | P | Sem nomes de terceiros |
| MKT-02 | Marketing/SEO | Vídeo de demonstração do "Imagem para PSD" | Aquisição | P2 | P | Vídeo publicado |
| SUP-01 | Suporte | Central de ajuda em pt-BR (aproveitar `docs/user`) | Suporte | P2 | M | 10 artigos |
| SUP-02 | Suporte | Pacote de diagnóstico sem segredos | Suporte | P3 | M | Arquivo gerado sem tokens |

Total: 40 itens.

## 8. Roteiro em fases

| Fase | Objetivo | Itens | Critério de saída |
|---|---|---|---|
| **0. Arrumar a casa** | Repositório limpo e decisão tomada | LIC-01, INF-01, INF-02, INF-03, INF-04, MKT-01, QUA-01 | Marcas removidas no GitHub; `main` protegida; decisão em `DECISOES.md` |
| **1. Produto vendável mínimo** (só se o Charles escolher o nicho pago) | PSD confiável e fluxo de IA estável | LIC-02 a LIC-04, QUA-02 a QUA-04, PRD-01, PRD-06, UX-01, UX-02, ACE-01, LGP-01, LGP-02, SEG-01, INF-05, INF-06 | 10 testadores convertem e reabrem 5 arquivos cada com sucesso acima de 80% |
| **2. Lançamento** | Primeiros pagantes | ACE-02, ACE-03, PRD-02, PRD-03, PRD-04, PRD-05, ONB-01, MKT-02, SUP-01, INF-08 | 50 assinantes |
| **3. Crescimento** | Suíte integrada | PRD-07, PRD-08, INF-07, ONB-02, SUP-02, LIC-05, QUA-05, SEG-02 | Pacote Fuse Suite à venda |

Se a decisão for pausar: só a Fase 0 e INF-03 contínuo.

## 9. Plano de execução para o Claude Code

Regras do repositório: o `AGENTS.md` traz as regras da casa storytold (no topo) e as regras Rust (nunca entrar em pânico, sem `unsafe`, sala limpa, ativos registrados em `ATTRIBUTION.md`, só Rust no app nativo). Destaques: regra 8 (`main` muda por PR), regra 9 (parar e perguntar sobre licença fora da lista, publicação, releases, segredos, gastos e git destrutivo), regra 11 (não mudar CI num PR de recurso), regra 15 (sem atribuição de agente no PR). As lições de `docs/fuse-suite/04-licoes.md` valem (por exemplo, não usar `ctx.data` dentro de `ctx.data_mut`; usar `Id::unique`). Strings novas por `tl!` com linha em `crates/ui-egui/src/i18n/pt-br.tsv`.

### Tarefa 1: Publicar a remoção das marcas ArtCraft
- **Fecha:** LIC-01, MKT-01.
- **Aceite:** `docs/brand` ausente; README da Fuse; NOTICE, ATTRIBUTION e licenças MIT e Apache mantidas; gitleaks limpo.
- **Prompt para o Claude Code:**
```
Leia AGENTS.md. Num branch novo a partir de studio-redesign, aplique o patch
0001-sem-marcas-artcraft.patch se estiver disponível; senão, refaça: remova docs/brand/, mova o
README atual para docs/upstream-README.md sem as imagens de marca, escreva um README curto do
Fuse Open Photo em pt-BR (o que é, que é fork do PhotoCraft da storytold sob MIT OU Apache-2.0,
como instalar pela página de Releases) sem citar Photoshop nem Adobe, e ajuste NOTICE, ATTRIBUTION,
docs/contributing.md, docs/fuse-suite/00-playbook.md e book/ para não usar nome, logotipo ou
símbolo ArtCraft. Mantenha copyright e licenças. Não mude código. Abra PR; não faça push direto.
```

### Tarefa 2: main protegida e limpeza de branches
- **Fecha:** INF-01, INF-02.
- **Passos:** a criação de `main`, a proteção e a remoção de branches no GitHub são do Charles (regra 9). O Claude Code prepara workflows e uma lista.
- **Prompt para o Claude Code:**
```
Ajuste .github/workflows/build-windows.yml e checks.yml para rodar em push e pull_request para
main (mantendo studio-redesign até a troca). Liste em docs/fuse/LIMPEZA-DE-BRANCHES.md os branches
worktree-agent-* do remoto, com o último commit de cada e se ele já está contido em studio-redesign
(git branch -r --contains / git merge-base). Não apague nada e não mude configurações do GitHub.
```

### Tarefa 3: Registro de decisões e rotina de upstream
- **Fecha:** INF-03, INF-04.
- **Prompt para o Claude Code:**
```
Crie docs/fuse/DECISOES.md (decisões com data, quem decidiu e por quê, começando pelas que já estão
em docs/fuse-suite: marca em brand.env, Codex embutido, atualização desligada, Studio) e
docs/fuse/UPSTREAM.md com a rotina de sincronização mensal com storytold/photocraft: adicionar o
remoto upstream, mesclar em branch próprio, arquivos que costumam conflitar (brand, studio,
codex_panel, create_ai, build-windows.yml), testes a rodar e como registrar. Deixe um espaço
"Decisão do dono: pausar, uso pessoal ou nicho pago" a preencher pelo Charles.
```

### Tarefa 4: Teste de ida e volta de PSD
- **Fecha:** QUA-02.
- **Prompt para o Claude Code:**
```
Procure nos testes existentes (tests/, crates/*/tests) testes de leitura e gravação de PSD. Se não
houver um teste de ida e volta (abrir, gravar, reabrir e comparar camadas, nomes, máscaras e modos
de mesclagem) com arquivos de amostra de licença livre, escreva-o usando só amostras geradas no
próprio teste ou já presentes no repositório com licença em ATTRIBUTION.md. Siga as regras Rust do
AGENTS.md. Rode o teste e informe só o que rodou.
```

### Tarefa 5: Teste headless de "Imagem para PSD editável"
- **Fecha:** QUA-03.
- **Prompt para o Claude Code:**
```
Em crates/ui-egui (codex_panel.rs e create_ai.rs), escreva um teste kittest que aciona "Image to
editable PSD" com respostas gravadas do servidor Codex (sem rede), verifica que o documento termina
com várias camadas nomeadas e que o estado do painel mostra o resultado. Use os padrões de teste de
docs/fuse-suite/04-licoes.md. Não chame serviços externos.
```

### Tarefas seguintes
Só depois da decisão do Charles registrada em `docs/fuse/DECISOES.md`, seguir a Fase 1 da seção 8.

## 10. Métricas de sucesso

| Métrica | Meta |
|---|---|
| PSD gravado que reabre no Photoshop sem erro (amostra de teste) | acima de 95% |
| Conversões "Imagem para PSD" aprovadas pelos testadores | acima de 70% |
| Falhas por 100 sessões | abaixo de 2 |
| Se vender: assinantes em 6 meses | 100 (a validar) |

## 11. Riscos, dependências e decisões do Charles

| Decisão ou risco | Por que importa | Sugestão |
|---|---|---|
| **Pausar, uso pessoal ou nicho pago** | Concorrentes fortes gratuitos (Affinity, Photopea, GIMP) | Pausar até o Fusemovie validar o modelo |
| Marcas ArtCraft no GitHub | Descumpre a licença de marca do upstream | Publicar a tarefa 1 já |
| Dependência do upstream (PSD, desempenho) | O fork não tem time para fechar 953 issues | Sincronizar todo mês |
| Rodízio de contas do ChatGPT | Possível conflito com termos do provedor | Revisar antes de vender |
| Nome | Registro de domínio com CPF/CNPJ | Fuse Foto (livre nos dois domínios em 13/12/2026) |
| Assinatura de código | Custo anual | Só se vender |

## 12. Fontes

Consultadas em 13/12/2026, salvo indicação.
- Adobe no Brasil, preços (19/11/2025): https://www.hardware.com.br/noticias/photoshop-illustrator-premiere-pro-mais-barato-brasil/amp/
- Affinity gratuito: https://petapixel.com/2025/10/30/all-new-all-in-one-affinity-app-for-creative-pros-is-available-now-for-free e https://www.canva.com/newsroom/news/all-new-affinity/
- Pixlr, preços: https://pixlr.com/pricing/
- Photopea, contas: https://www.photopea.com/api/accounts
- Photoroom, preços (cópia de 12/12/2026): https://www.photoroom.com/pricing
- Canva, assinantes (18/02/2026): https://techcrunch.com/2026/02/18/canva-gets-to-4b-in-revenue-as-llm-referral-traffic-rises/
- Disponibilidade de domínios: ferramenta Hostinger `domains_availability_check`, 13/12/2026
- Documentos do repositório: `ROADMAP.md`, `AGENTS.md`, `brand.env`, `docs/fuse-suite/`, `.github/workflows/build-windows.yml`
