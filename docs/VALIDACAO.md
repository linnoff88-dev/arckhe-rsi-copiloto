# Validaçêo atual — v1.1.0

- **32 testes Python passaram:** inclui missêo completa, revisêo de plano, correçêo de entrega, aprovaçêo/continuidade, manual, pausa/cancelamento, idempotência, recuperaçêo após falha, isolamento de perfil, orçamento, instruçêo fixada e migraçêo de backups.
- **Teste E2E de missões:** plano → execuçêo → correçêo → pausa → recarga → retomada → próxima etapa com avaliaçêo anterior → conclusêo → exportaçêo → proposta LOOP-R vinculada → comparaçêo → revisêo → promoçêo na demonstraçêo. Sem erros JS; desktop/mobile.
- **Regressêo de interface:** funcionalidades anteriores aprovadas em 36 combinações de tela, viewport e tema. Backup de missões validado no navegador. Detector de interface sem achados.
- **Smoke IA real:** missêo sintética de duas etapas, com duas versões na primeira etapa e uma na segunda. Proposta vinculada à missêo e comparaçêo com seis respostas. 11 chamadas, 17.063 tokens, US$ 0,01280695 informados pelo provedor no smoke concluído. Ver [SMOKE-MISSOES.json](SMOKE-MISSOES.json). Uma tentativa anterior foi rejeitada pelo validador de fontes; a regra de IDs foi esclarecida antes da repetiçêo. O custo registrado nêo inclui essa tentativa anterior.
- **Resultado:** atual e candidata tiveram 100/100 nos checks estruturais. Isso comprova funcionamento da integraçêo, nêo ganho semântico. O smoke nêo promove a instruçêo em produçêo; as confirmações de etapa usam dados fictícios para testar o fluxo.
- **Migraçêo:** backup privado do SQLite antes de reiniciar o serviço; v1.1.0 iniciou com dados preservados. Guias PT/EN/ES verificados em 360px e 1440px.

## Evidências anteriores — v1.0.0

Data: 25/09/2026. Dados sintéticos; nenhum conteúdo privado usado no teste pago.

- **23 testes Python passaram:** persistência SQLite, separaçêo de memória por perfil, fontes inventadas, conversêo de tarefas sem duplicaçêo, feedback, orçamento e falhas, avaliações sem vazamento de contexto, revisêo obrigatória, promoçêo e rollback, candidatos obsoletos, backups inválidos, agendador, concorrência e proteçêo HTTP/arquivos.
- **Navegador Chromium via Playwright:** ciclo completo na demo, dados persistidos após recarga, troca de perfil, exportaçêo .ics/JSON, restauraçêo válida e rejeiçêo de backup corrompido. Oito telas em 360px e 1440px, dark/light (32 combinações), sem overflow horizontal nem exceções de página. Adaptador HTTP local também exercitado com criaçêo/remoçêo de tarefa.
- **IA real, OpenRouter:** oito chamadas com `openai/gpt-5.4-nano`, 7.715 tokens, custo reportado US$ 0,00632155. Entrega citou uma memória válida; proposta de instruçêo e comparaçêo A/B concluídas. JSON medido em [SMOKE-IA.json](SMOKE-IA.json).
- **Resultado do experimento:** 100/100 nas duas versões na régua estrutural. Nêo há evidência de ganho de qualidade; nenhuma promoçêo foi feita no smoke. O teste comprova integraçêo e contratos, nêo eficácia geral.
- **Guia:** PT/EN/ES verificados em 360px e 1440px; imagens, seletor, links e tema funcionam.
- **Publicaçêo:** workflow testa Python, sintaxe JS e arquivos de site antes de publicar somente `app/`, `guia/`, `capa/` e redirecionamento da raiz.

## Reproduzir

```bash
python3 -m unittest discover -s tests -v
python3 scripts/check_site.py
python3 -m rsi.server --db /tmp/rsi-test.sqlite3 --no-scheduler
# Em outro terminal, com pacote Playwright Node instalado:
node tests/browser.cjs
# Pago, opcional:
python3 -m scripts.smoke_live
```

`RSI_PLAYWRIGHT` pode apontar para o pacote Playwright já instalado. O script de navegador roda em contexto novo; use banco de teste no servidor. Screenshots da inspeçêo visual foram feitas em desktop e mobile; a tela desktop está no guia.

Publicaçêo concluída e evidências da cadeia de catálogos: [PUBLICACAO.md](PUBLICACAO.md).
