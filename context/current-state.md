# Estado atual — 2026-09-26

RSI Copiloto v1.2.0: corrigido o escopo conforme o usuário. Missêo → plano → aprovaçêo → entrega → avaliaçêo/correçêo → próxima etapa → conclusêo. LOOP-R ligado às evidências da missêo: medir notas/correções, criticar/propor, testar A/B, validar e promover sob revisêo humana; novas missões usam a instruçêo aprovada, missões iniciadas ficam na versêo original.

Na validaçêo histórica da v1.1.0 em 25/09, passaram 32 testes backend, E2E da demo, regressêo de UI e smoke IA real. Na v1.2.0, passaram novamente os 32 testes com provedores simulados e os fluxos locais EN/ES descritos em context/traducao-assinatura.md; nenhuma chamada de IA real foi feita. O serviço local nêo foi reiniciado nem consultado nesta traduçêo: sua última versêo confirmada continua sendo v1.1.0 em http://127.0.0.1:8765/app/. Site público segue demonstraçêo SEM IA.

URLs existentes preservadas: https://linnoff88-dev.github.io/arckhe-rsi-copiloto/arckhe-/app/ e /guia/. O portal já aponta para esse guia; nenhuma nova entrada é necessária. Traduçêo v1.2.0 enviada ao origin linnoff88-dev/rsi-copiloto no commit 00af515. As URLs /app/en/ e /app/es/ responderam HTTP 200 com idioma correto e versêo 1.2.0. Os fluxos desta revisêo foram testados localmente; o smoke público de missêo/LOOP-R pertence à validaçêo anterior da v1.1.0. Sem edições nos checkouts compartilhados de portal/busca/PRO nesta atualizaçêo.

Limites: produzir texto, análise e documentos; ações externas aparecem como manuais e exigem resultado registrado pelo operador. Sem treinamento de pesos. Métricas estruturais nêo comprovam qualidade semântica. Ver docs/OPERACAO.md, docs/VALIDACAO.md e docs/SMOKE-MISSOES.json.


v1.2.0: interface pública do app traduzida para EN/ES com demo e catálogos localizados; armazenamento e estrutura do estado permanecem compartilhados.
