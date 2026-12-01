ï»¿# RSI Copiloto

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![RSI Copiloto](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

Assistente local com IA, memêÂ³ria, tarefas e ciclos de melhoria supervisionada para pessoas fêÂ­sicas, profissionais independentes e pequenas empresas. **Projeto separado da [pesquisa RSI](https://linnoff88-dev.github.io/arckhe-/guia/)**.

**[Experimentar demonstraêÂ§êÂ£o](https://linnoff88-dev.github.io/arckhe-/app/)** êÂ· **[Guia de uso](https://linnoff88-dev.github.io/arckhe-/guia/)**

A demonstraêÂ§êÂ£o usa exemplos programados e armazenamento do navegador. A versêÂ£o local chama IA real via OpenRouter e persiste dados em SQLite. A demonstraêÂ§êÂ£o agora oferece interface PT/EN/ES; o guia e o README tambêÂ©m estêÂ£o traduzidos.

## Rodar

Python 3.11+ e Git. Sem dependêÂªncias Python adicionais.

```bash
git clone https://github.com/linnoff88-dev/rsi-copiloto.git
cd rsi-copiloto
python3 -m rsi.server
```

Abra **http://127.0.0.1:8765/app/**. O servidor atende somente em loopback; uso individual.

A credencial `OPENROUTER_API_KEY` êÂ© lida do ambiente ou do arquivo apontado por `RSI_ENV_FILE`. Na mêÂ¡quina do autor, tambêÂ©m procura `~/projetos/openpcbotv2/.env` e `~/projetos/wifi/.env`. NêÂ£o copie chaves para este repositêÂ³rio.

```bash
RSI_ENV_FILE="$HOME/.config/minhas-credenciais.env" python3 -m rsi.server
```

O arquivo indicado precisa conter `OPENROUTER_API_KEY`. ConfiguraêÂ§êÂ£o opcional: `RSI_MODEL` (padrêÂ£o `openai/gpt-5.4-nano`), `RSI_DAILY_CALLS` (50 tentativas/dia UTC), `RSI_DB`, `--port`, `--db`, `--no-scheduler`. AtêÂ© 2.400 tokens de saêÂ­da por chamada. Limite de chamadas nêÂ£o equivale a teto financeiro.

## O que funciona

- TrêÂªs espaêÂ§os: pessoal, autêÂ´nomo e pequena empresa; nove rotinas prontas.
- Entregas com lacunas, fontes de memêÂ³ria, prêÂ³ximos passos, tokens e custo informado.
- Tarefas, conhecimento por perfil e contexto recuperado por palavras.
- Feedback, proposta de instruêÂ§êÂ£o, comparaêÂ§êÂ£o atual/candidata em trêÂªs casos, revisêÂ£o humana, promoêÂ§êÂ£o e reversêÂ£o.
- Rotinas diêÂ¡rias opcionais com servidor aberto; falha pausa a rotina.
- HistêÂ³rico, backup JSON/restauraêÂ§êÂ£o, tarefas CSV e calendêÂ¡rio `.ics`.

O ciclo melhora instruêÂ§êÂµes e processos, **nêÂ£o os pesos do modelo**. Os checks sêÂ£o estruturais, nêÂ£o provam verdade ou ganho de negêÂ³cio. A instruêÂ§êÂ£o ativa vale para os trêÂªs espaêÂ§os. A IA nêÂ£o envia mensagens, movimenta dinheiro nem executa comandos. IntegraêÂ§êÂµes externas e mêÂºltiplos usuêÂ¡rios sêÂ£o etapas futuras.

## Dados

SQLite em `~/.local/share/arckhe-rsi-copiloto/state.sqlite3`, fora do diretêÂ³rio publicado. A API recebe demanda, perfil, instruêÂ§êÂ£o e atêÂ© cinco memêÂ³rias relevantes. Backup contêÂ©m dados dos trêÂªs espaêÂ§os: mantenha-o privado. Importar pausa recorrêÂªncias e exige nova avaliaêÂ§êÂ£o antes de promover instruêÂ§êÂµes; o limite diêÂ¡rio de uso local êÂ© preservado.

## Verificar

```bash
python3 -m unittest discover -s tests -v
# Opcional: teste real pago, atêÂ© oito chamadas, somente dados fictêÂ­cios.
python3 -m scripts.smoke_live
```

[Plano](docs/PLANO-IMPLEMENTACAO.md) êÂ· [OperaêÂ§êÂ£o](docs/OPERACAO.md) êÂ· [ValidaêÂ§êÂ£o](docs/VALIDACAO.md) êÂ· [Changelog](CHANGELOG.md)

Projeto aberto e gratuito de pesquisa e educaêÂ§êÂ£o do [ARCKHÉ AI](https://ARCKHÉ AI).

## MissêÂ£o e LOOP-R: dois ciclos conectados.

VocêÂª define a missêÂ£o. A IA propêÂµe de uma a cinco etapas. Confira o plano e clique em ê¢â¬ÅAprovar plano e executar primeira etapaê¢â¬Â. A entrega aparece na mesma missêÂ£o, aguardando sua avaliaêÂ§êÂ£o.

Clique em ê¢â¬ÅAprovar e executar prêÂ³xima etapaê¢â¬Â para o copiloto continuar usando a entrega e sua avaliaêÂ§êÂ£o. ê¢â¬ÅCorrigir esta etapaê¢â¬Â refaz o trabalho atual. VocêÂª tambêÂ©m pode pausar, recarregar a pêÂ¡gina e retomar. Salvar na memêÂ³ria êÂ© opcional: o histêÂ³rico da missêÂ£o jêÂ¡ êÂ© preservado.

**Executar ê¢â â Medir ê¢â â Criticar ê¢â â Propor ê¢â â Testar ê¢â â Validar ê¢â â Promover ê¢â â Repetir**

Ao concluir, veja sua nota mêÂ©dia e a quantidade de correêÂ§êÂµes. Clique em ê¢â¬ÅIniciar LOOP-R desta missêÂ£oê¢â¬Â. A IA recebe essas evidêÂªncias, critica as falhas e propêÂµe uma instruêÂ§êÂ£o candidata. No laboratêÂ³rio, compare atual e candidata, leia as respostas, registre seu parecer e sêÂ³ entêÂ£o promova.

Novas missêÂµes usam a instruêÂ§êÂ£o promovida. MissêÂµes jêÂ¡ iniciadas mantêÂªm sua versêÂ£o. êâ° evoluêÂ§êÂ£o supervisionada de instruêÂ§êÂµes e procedimentos, sem treino dos pesos do modelo. Os trêÂªs testes gerais verificam estrutura; nêÂ£o comprovam ganho de qualidade ou resultado financeiro.

Na demonstraêÂ§êÂ£o pêÂºblica, as entregas sêÂ£o exemplos programados. O fluxo completo funciona; para executar o conteêÂºdo da sua missêÂ£o com IA, use a versêÂ£o local.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>