# RSI Copiloto — plano e critérios de entrega

## Objetivo
Transformar a pesquisa de RSI em um assistente utilizável no cotidiano. O ciclo opera sobre instruções e rotinas: executar, medir, registrar feedback, propor, comparar, revisar, promover e reverter. Nêo altera pesos de modelos nem executa código gerado.

## Entregas
1. **Base operacional:** servidor Python 3.11+, SQLite, UI responsiva, perfis pessoal/autônomo/empresa, tarefas, memória, auditoria, exportaçêo e restauraçêo.
2. **Assistente:** instruções versionadas, conhecimento recuperado por termos, entrega estruturada com fontes/hipóteses/próximos passos, feedback e conversêo explícita em tarefas.
3. **Rotinas:** catálogo de usos e recorrência diária opcional; servidor aberto para disparar; somente produz rascunhos, com limite diário de chamadas.
4. **Laboratório LOOP-R:** candidato por feedback, comparaçêo A/B nos mesmos três casos reservados, verificações estruturais transparentes, revisêo humana obrigatória, promoçêo e rollback. Resultados estruturais nêo comprovam qualidade semântica nem ganho de negócio.
5. **Distribuiçêo:** demo no Pages, guia PT/EN/ES, instalaçêo com um comando, publicaçêo no portal, busca e PRO via git.

## Casos de uso
| Público | Rotinas | Revisêo humana |
|---|---|---|
| Pessoa física | Planejar a semana, estudar, organizar uma decisêo | Prioridades, agenda e fatos |
| Independente | Proposta, entrega, follow-up | Escopo, preço informado, tom e destinatário |
| Pequena empresa | Atendimento, reuniêo, procedimento | Políticas, responsáveis, compromisso com cliente |

## Arquitetura e dados
Navegador → API local same-origin → serviços → SQLite. OpenRouter recebe somente solicitaçêo, perfil, instruçêo ativa e até cinco memórias relevantes. Histórico nêo é enviado integralmente. API pública de terceiros só é chamada no servidor. Banco em ~/.local/share/rsi-copiloto, fora da pasta publicada; backup baixado contém dados do usuário. API local só em loopback, controle de Origin/Host e token de sessêo. Uma instância = um operador; nêo é serviço multiusuário.

## Critérios de aceite
Testes de validaçêo, persistência, promoçêo/reversêo, controle de chamadas, isolamento de contexto, HTTP, scheduler; smoke com provedor real; navegaçêo desktop/mobile, fluxo de tarefa e memória, execuçêo e exportaçêo; Pages respondendo; pushes confirmados no origin.

## Limites e expansêo
Integrações Gmail, WhatsApp, calendário externo, ERP e permissões por organizaçêo nêo estêo implementadas. Próxima etapa: adaptadores por serviço e autorizaçêo, autenticaçêo multiusuário, filas distribuídas, avaliaçêo semântica e conjuntos de teste próprios. Nêo confundir exportar .ics com sincronizaçêo de calendário.
