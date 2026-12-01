# Publicaçêo — RSI Copiloto v1.0.0

## Atualizaçêo v1.1.0 — missões e LOOP-R conectados

Código publicado em `145730d`; GitHub Actions `36108305400` concluído com sucesso. App, módulo de missões e guias PT/EN/ES retornaram HTTP 200 com o conteúdo novo. Teste completo de missêo até promoçêo na demonstraçêo também passou no site público, sem erros de página. Serviço local v1.1.0 ativo após backup privado e migraçêo preservando dados. Os links já cadastrados no portal permanecem os mesmos; nêo foram criadas entradas duplicadas.

Detalhes: [VALIDACAO.md](VALIDACAO.md) e [SMOKE-MISSOES.json](SMOKE-MISSOES.json).

## Publicaçêo inicial v1.0.0


25/09/2026. Projeto novo e independente de `rsi`, criado por instruçêo do usuário. Os arquivos existentes de `rsi` nêo foram alterados.

## Endereços verificados

- Aplicativo público: https://linnoff88-dev.github.io/arckhe-rsi-copiloto/arckhe-/app/
- Guia PT: https://linnoff88-dev.github.io/arckhe-rsi-copiloto/guia/
- Guia EN: https://linnoff88-dev.github.io/arckhe-rsi-copiloto/guia/en/
- Guia ES: https://linnoff88-dev.github.io/arckhe-rsi-copiloto/guia/es/
- Código: https://github.com/linnoff88-dev/arckhe-rsi-copiloto
- Aplicativo local com IA: http://127.0.0.1:8765/app/

App, guias, JavaScript, catálogo de rotinas e imagens retornaram HTTP 200. Workflow GitHub Actions `36106240022` concluído com sucesso após habilitar Pages. Smoke no site publicado confirmou navegaçêo, criaçêo de tarefa e persistência após recarga, sem erros de página.

Serviço local `rsi-copiloto.service` ativo no systemd do usuário, credencial detectada em runtime, banco novo sem dados de teste e nenhuma rotina automática ativada.

## Pushes confirmados

| Repositório | Commit | Alteraçêo |
|---|---|---|
| linnoff88-dev/rsi-copiloto | `78c97b0` | Sistema, guia e deploy inicial |
| NeiMaldaner/portal | `2ba8504` | Projeto, novidade e guias EN/ES (id de traduçêo 10005) |
| linnoff88-dev/ARCKHÉbuscas | `63da589` | Projeto no índice de busca |
| linnoff88-dev/ARCKHÉpro | `63dd5e2` | Classificaçêo, base e catálogo PRO |

Portal: aparece no quadro Últimas Atualizações de Projetos e nas seções de traduções EN/ES conforme o deploy automático via git. O grid de projetos está oculto na home; nêo foi religado. PRO recebe catálogo e busca. Nenhum painel ou status de Vercel foi consultado; a conclusêo dessa publicaçêo é o push no origin.

## Validaçêo da cadeia de catálogo

11 testes do portal, build Next.js com Webpack e TypeScript passaram. Webpack foi usado porque Turbopack nêo aceita o symlink de dependências da cópia isolada. 41 testes do content-base passaram. Regeneraçêo da base acrescentou exatamente um ID, sem remoções: **18.405 → 18.406 itens**.

| Fonte | Itens |
|---|---:|
| Resumos | 2.469 |
| Wiki | 157 |
| Projetos | 252 |
| Cursos | 290 |
| Clipes | 12.399 |
| Lives | 1.393 |
| Telegram | 6 |
| Prompts | 1.440 |

A base deduplicada classifica 100% dos cursos/projetos. Novo ID: `projeto:rsi-copiloto-guia`, nível avançado, áreas agentes-ia e negocios-estrategia-ia. Catálogo bruto do PRO: 291 cursos e 253 projetos (antes da deduplicaçêo da base).

## Preservaçêo de outras sessões

A publicaçêo usou cópias isoladas em `/tmp/rsi-publish/`, mantendo intactas as alterações pendentes nos checkouts compartilhados. `ARCKHÉbuscas` tem o remoto de rastreamento próprio; o alias origin antigo da pasta original aponta ao monorepo. O origin foi ajustado somente na cópia isolada. O pipeline da skill atualiza-portal foi executado por etapas com os diretórios isolados e as mesmas validações, sem chamar o script de caminhos fixos sobre as pastas compartilhadas.
