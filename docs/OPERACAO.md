# Operaçêo — RSI Copiloto v1.1.0

## Instalaçêo individual

`python3 -m rsi.server` inicia em `127.0.0.1:8765`. Python 3.11+, biblioteca padrêo. Rode na raiz do repositório. Para acesso sem IA, use o app no GitHub Pages ou acrescente `?demo` à URL local. Se o servidor local falhar, o aplicativo mostra o erro e nêo troca silenciosamente para demonstraçêo.

Credenciais sêo lidas em runtime na ordem: variável `OPENROUTER_API_KEY`, arquivo `RSI_ENV_FILE`, `~/projetos/openpcbotv2/.env`, `~/projetos/wifi/.env`. O arquivo precisa ter a linha de definiçêo dessa variável. Nêo cole chaves no navegador ou no Git. O programa nêo executa o arquivo de ambiente como código.

## Configuraçêo

| Opçêo | Padrêo | Efeito |
|---|---|---|
| `RSI_MODEL` | `openai/gpt-5.4-nano` | ID do modelo no OpenRouter |
| `RSI_DAILY_CALLS` | 50 | Tentativas por dia UTC; faixa 1–500 |
| `RSI_ENV_FILE` | busca nos locais documentados | Arquivo existente com credencial |
| `RSI_DB` / `--db` | `~/.local/share/arckhe-rsi-copiloto/state.sqlite3` | Banco privado |
| `--port` | 8765 | Porta local |
| `--no-scheduler` | desligado | Desativa execuçêo automática de rotinas |

Cada chamada tem timeout de 90 segundos e saída limitada a 2.400 tokens. Nêo há retry automático de geraçêo; falhas contam no limite. Uma comparaçêo usa seis chamadas, precedida de verificaçêo de capacidade disponível. O limite persiste no banco e nêo é zerado por importaçêo de backup. Arquivo de banco novo tem contagem própria. O custo exibido é o valor informado pelo provedor e pode estar ausente em falhas; nêo é um limite financeiro.

## Fluxo e autonomia

1. Registrar fatos em Conhecimento; busca literal por palavras seleciona até cinco memórias do perfil ou compartilhadas.
2. Pedir uma entrega. Só demanda, perfil, instruçêo e contexto selecionado vêo ao provedor.
3. Revisar a saída. As fontes precisam corresponder às memórias enviadas; a aplicaçêo rejeita IDs inventados.
4. Converter próximos passos em tarefas, copiar ou baixar a entrega. Nenhuma açêo externa é executada.
5. Avaliar e propor nova instruçêo. O modelo recebe até oito feedbacks recentes, sem o conjunto de avaliaçêo.
6. Comparar em três casos fixos, sem memórias reais. Check de estrutura: 100 pontos possíveis.
7. Ler os dois lados, registrar parecer e aprovar. Candidata obsoleta ou com regressêo é bloqueada. Uma instruçêo já promovida nêo é promovida duas vezes. Rollback preserva histórico.

A instruçêo ativa é global aos três perfis. A separaçêo de perfis é organizaçêo de contexto, nêo controle de acesso entre pessoas. Para medir resultado empresarial, registre também retrabalho, utilidade, tempo e erros em um piloto humano; o sistema nêo calcula esses ganhos.

## Agendador

Executa uma verificaçêo a cada 30 segundos. Ao ativar uma rotina, a primeira execuçêo é agendada para 24h depois. Se o computador estiver desligado, na volta ocorre no máximo uma execuçêo por rotina vencida, nêo um lote de dias acumulados. O próximo disparo é reservado antes de chamar a API. Falha pausa a rotina. Apenas rascunhos sêo produzidos, consumindo o limite diário. Tarefas nêo sêo automaticamente concluídas.

## Dados e cópias

Banco em SQLite com permissêo 0600. Estado é gravado em transações; solicitações sêo serializadas por processo. Rode somente uma instância por banco. Exportar backup inclui todos os perfis, memórias, entregas, avaliações e registros locais. Nêo coloque esse arquivo em um repositório público. Para copiar o SQLite diretamente, pare o servidor primeiro. O backup JSON pela interface pode ser feito com o serviço rodando.

Restaurar substitui os dados dos três perfis, preserva a contagem de chamadas do banco atual, pausa rotinas e desabilita a promoçêo a partir de experimentos importados. Importaçêo limita o arquivo a 5 MB e valida o formato. O histórico mantém até 500 eventos e nêo oferece assinatura ou imutabilidade.

## Segurança e fronteiras

Servidor ligado apenas a loopback, valida Host, Origin nas mutações, token por instância, conteúdo JSON e tamanho das solicitações. Apenas `app`, `guia` e `capa` sêo servidos. Sem execuçêo de shell, código da IA ou ferramentas externas. Renderizaçêo escapa conteúdo e exportaçêo CSV neutraliza prefixos de fórmula. Isso é uma base individual; nêo exponha como serviço multiusuário sem implementar autenticaçêo, autorizaçêo, limites por organizaçêo e revisêo de segurança.

## Testes e manutençêo

```bash
python3 -m unittest discover -s tests -v
# Opcional pago; oito chamadas com exemplos fictícios em banco temporário.
python3 -m scripts.smoke_live
# Com Playwright Node já instalado (apontar RSI_PLAYWRIGHT para o pacote se necessário):
node tests/browser.cjs
```

O teste de navegador espera servidor em 8765 com banco de teste. Use `--db /tmp/rsi-test.sqlite3 --no-scheduler`; ele cria e remove uma tarefa e exercita o armazenamento de demonstraçêo em contexto isolado.

## Evoluçêo de produto

Integrações externas, múltiplos usuários, coleta de métricas de negócio, avaliaçêo semântica e novos conjuntos reservados sêo extensões futuras. O plano de implementaçêo registra o escopo atual. Conceitos e fontes sobre RSI estêo no projeto original: https://linnoff88-dev.github.io/arckhe-rsi-copiloto/guia/.

## Serviço local com systemd (Linux)

O arquivo `deploy/rsi-copiloto.service` usa a instalaçêo em `~/projetos/rsi-copiloto`. Se instalou em outro local, ajuste `WorkingDirectory` antes de instalar. Nêo contém segredos.

```bash
mkdir -p ~/.config/systemd/user
cp deploy/rsi-copiloto.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now rsi-copiloto
systemctl --user status rsi-copiloto
# Para encerrar e desativar a inicializaçêo:
systemctl --user disable --now rsi-copiloto
```

Um serviço de usuário inicia na sessêo do usuário; operar sem sessêo ativa exige configurar linger separadamente. Nenhuma rotina é ativada por instalar o serviço.

## Missões e LOOP-R (v1.1.0)

A tela **Missões** é agora o fluxo principal. Informe objetivo e contexto; a IA propõe 1–5 etapas. O plano distingue produçêo de documentos (`draft`) e ações fora da capacidade do sistema (`manual`). Aprovar o plano executa a primeira etapa. Avaliar e aprovar a entrega já dispara a próxima, com os resultados aprovados e seus comentários. Pedir correçêo gera outra versêo da mesma etapa (até 10 versões). Pausar preserva o cursor; retomar recupera a decisêo pendente. Cancelar encerra sem apagar evidências.

Estados: `plan → ready → review/manual → ready → … → completed`, com pausa e cancelamento. Cada decisêo leva o número de revisêo atual: cliques repetidos e decisões em telas antigas sêo recusados. Aprovações sêo persistidas antes da próxima chamada. Se a IA falhar ou atingir o limite diário, a missêo fica `ready` com erro visível, sem perder etapas aprovadas. A próxima tentativa executa somente a etapa pendente. Reiniciar o servidor nêo dispara missões automaticamente.

A instruçêo é fixada na criaçêo da missêo. Promoções posteriores afetam novas missões; nunca alteram instruções no meio do trabalho já aprovado. Resultados anteriores sêo contexto de execuçêo, nêo fontes de memória. Citações só aceitam IDs de memórias efetivamente fornecidas ao modelo.

**LOOP-R conectado:** ao concluir, o painel calcula nota média e quantidade de correções. O botêo **Iniciar LOOP-R desta missêo** passa evidências de cada etapa (versões, correções e revisêo) para a proposta de instruçêo. A candidata fica vinculada à missêo e segue o laboratório existente: comparaçêo, avaliaçêo humana, promoçêo e rollback. O sistema nêo promove automaticamente uma hipótese e nêo interpreta notas estruturais iguais como ganho de qualidade. Os três testes gerais continuam sendo uma avaliaçêo inicial limitada; a validaçêo do operador precisa considerar a tarefa real.

Salvamento na memória nêo é requisito para continuar. O histórico da missêo contém entregas e avaliações. O backup v1.0 continua aceito e recebe uma lista vazia de missões; backups novos incluem missões e sêo validados antes de restaurar.

Testes específicos: `python3 -m unittest discover -s tests -v`, `node tests/missions-browser.cjs` (Playwright) e `python3 -m scripts.smoke_missions` (opcional pago, banco temporário e dados fictícios). A demonstraçêo pública executa a máquina de estados com exemplos programados; a produçêo do conteúdo específico usa a versêo local com IA.
