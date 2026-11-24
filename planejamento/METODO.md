# Gestoria â€” mÃ©todo de GestÃ£o de IA

Proposta ARCKHÉ: desenvolver a capacidade de uma empresa de operar processos com humanos e agentes de IA, com responsabilidade, evidÃªncias e melhoria contÃ­nua. A unidade de gestÃ£o Ã© **um processo com resultado mensurÃ¡vel**.

## O que estÃ¡ sendo construÃ­do

TrÃªs partes do mesmo sistema:

1. **MÃ©todo:** linguagem, papÃ©is, artefatos e critÃ©rios para construir uma operaÃ§Ã£o hÃ­brida.
2. **FormaÃ§Ã£o:** curso aplicado em que cada mÃ³dulo entrega uma parte dessa operaÃ§Ã£o.
3. **Gestoria:** ferramenta que guarda os artefatos e ajuda o gestor a acompanhar trabalho, decisÃµes e resultados.

Uma possÃ­vel oferta futura Ã© a implantaÃ§Ã£o acompanhada: diagnÃ³stico, piloto, validaÃ§Ã£o e passagem para a equipe da empresa. Ã‰ uma hipÃ³tese de produto, ainda sem preÃ§o ou promessa comercial.

## PrincÃ­pios

- ComeÃ§ar por um processo, um responsÃ¡vel e um resultado.
- Documentar como um bom profissional trabalha antes de automatizar.
- Escolher modelos por evidÃªncia em tarefas reais, sem depender de um fornecedor.
- Dar a cada agente um cargo com limites, ferramentas e critÃ©rios de qualidade.
- Atribuir autonomia por aÃ§Ã£o e risco; o nÃ­vel geral do agente Ã© apenas um resumo.
- Encaminhar exceÃ§Ãµes com contexto e prazo, sem ciclos infinitos entre agentes.
- Medir resultado empresarial, qualidade, custo total e dependÃªncia humana juntos.
- Promover versÃµes avaliadas; registrar e reverter alteraÃ§Ãµes.

## Ciclo de implantaÃ§Ã£o

| Etapa | Pergunta de gestÃ£o | EvidÃªncia para avanÃ§ar |
|---|---|---|
| Mapear | Qual trabalho vale melhorar? | Fluxo atual, volume, tempo, retrabalho, custo e dono |
| Desenhar | Qual parte cabe Ã  IA? | Fluxo futuro e divisÃ£o explÃ­cita de responsabilidades |
| Preparar | O agente sabe e pode fazer? | Cargo, conhecimento, Skills, ferramentas e permissÃµes |
| Avaliar | Em quais condiÃ§Ãµes podemos confiar? | Casos de referÃªncia, rubrica e resultados por versÃ£o |
| Pilotar | A operaÃ§Ã£o funciona em escala limitada? | ExecuÃ§Ãµes acompanhadas, exceÃ§Ãµes, custos e feedback |
| Operar | Quem responde pelo resultado? | SupervisÃ£o, alertas, decisÃµes e procedimento de interrupÃ§Ã£o |
| Melhorar | Qual mudanÃ§a produz ganho comprovÃ¡vel? | Experimento LOOP-R validado e decisÃ£o de promoÃ§Ã£o |

## Os cinco contratos

**Contrato do processo.** Objetivo, gatilho, entrada, saÃ­da, cliente interno, dono humano, volume, baseline, meta, prazo, risco, exclusÃµes e critÃ©rio de conclusÃ£o.

**Contrato do cargo.** MissÃ£o, processo, responsÃ¡vel, modelo/versÃ£o, entradas, entregas, critÃ©rios de qualidade, aÃ§Ãµes permitidas e proibidas, ferramentas, Skills, fontes de conhecimento e memÃ³ria.

**Contrato de execuÃ§Ã£o.** Identificador do caso, versÃ£o dos componentes, orÃ§amento, prazo, contexto mÃ­nimo, passos realizados, decisÃµes, saÃ­da, custo observado e encaminhamento das exceÃ§Ãµes.

**Contrato de avaliaÃ§Ã£o.** Conjunto versionado, origem e autorizaÃ§Ã£o de uso dos dados, resultado esperado, rubrica, avaliador, limiares por risco e comparaÃ§Ã£o com a versÃ£o anterior.

**Contrato de mudanÃ§a.** Problema observado, hipÃ³tese, alteraÃ§Ã£o proposta, responsÃ¡vel, teste, evidÃªncia, decisÃ£o, implantaÃ§Ã£o gradual, monitoramento e reversÃ£o.

## Autonomia: responsabilidade progressiva

| NÃ­vel | Papel da IA | Papel humano | Exemplo |
|---|---|---|---|
| 0 â€” Consulta | Responde e explica | Decide e realiza todas as aÃ§Ãµes | Consultar critÃ©rios comerciais |
| 1 â€” Recomenda | Analisa e sugere uma aÃ§Ã£o | Executa a recomendaÃ§Ã£o | Sugerir classificaÃ§Ã£o de um lead |
| 2 â€” Prepara | Produz um trabalho pronto para revisÃ£o | Aprova antes do efeito externo | Preparar atualizaÃ§Ã£o do CRM |
| 3 â€” Executa | Realiza aÃ§Ãµes especÃ­ficas dentro da polÃ­tica | Acompanha e trata exceÃ§Ãµes | Atualizar um campo permitido do CRM |
| 4 â€” Gerencia | Coordena agentes dentro de um processo aprovado | Responde pelo processo e decisÃµes crÃ­ticas | Distribuir pesquisa e qualificaÃ§Ã£o |

NÃ­vel 4 nÃ£o autoriza novas ferramentas, descontos ou decisÃµes fora do escopo. Um supervisor recebe polÃ­ticas e limites de orÃ§amento; nÃ£o pode ampliar permissÃµes dos subordinados. AprovaÃ§Ãµes devem estar vinculadas ao conteÃºdo exato, Ã  versÃ£o e a um prazo: mudar a proposta invalida a aprovaÃ§Ã£o anterior.

PromoÃ§Ã£o Ã© uma decisÃ£o do responsÃ¡vel humano baseada em avaliaÃ§Ã£o representativa, ausÃªncia de falhas crÃ­ticas no conjunto avaliado, capacidade de reversÃ£o e piloto acompanhado. â€œ95% de acerto em 100 casosâ€ Ã© um limiar didÃ¡tico para qualificaÃ§Ã£o comercial, nÃ£o uma garantia de seguranÃ§a ou um limiar universal. Amostra, representatividade e consequÃªncias precisam ser consideradas.

## Caso condutor: qualificaÃ§Ã£o comercial

**Problema fornecido no briefing:** 300 leads por semana; vendedores pesquisam, consultam CRM, qualificam, escrevem mensagens, fazem contato e acompanham.

**Recorte inicial:** pesquisar e preparar a qualificaÃ§Ã£o. Envio de mensagens, propostas e alteraÃ§Ãµes externas ficam fora do primeiro piloto.

**Fluxo proposto:** entrada â†’ validaÃ§Ã£o de dados â†’ pesquisa â†’ consulta ao histÃ³rico â†’ classificaÃ§Ã£o pelo ICP â†’ justificativa com evidÃªncias â†’ revisÃ£o humana â†’ entrega ao vendedor â†’ feedback.

**Cargo:** agente de qualificaÃ§Ã£o comercial. Recebe nome, empresa e dados de contato; entrega classificaÃ§Ã£o, justificativa e prÃ³xima aÃ§Ã£o. Pode pesquisar fontes autorizadas e consultar o CRM. NÃ£o pode enviar propostas, conceder descontos ou fechar negÃ³cio. Meta inicial de avaliaÃ§Ã£o: 95% de classificaÃ§Ãµes corretas, sem erros crÃ­ticos na amostra. ComeÃ§a no nÃ­vel 2.

**Equipe futura:** pesquisador â†’ qualificador â†’ registrador CRM â†’ preparador de proposta â†’ follow-up â†’ analista. SÃ³ adicionar um cargo separado quando houver responsabilidade, especializaÃ§Ã£o ou fronteira de permissÃ£o que justifique a separaÃ§Ã£o. O supervisor coordena, e o gestor humano mantÃ©m a responsabilidade.

**ExceÃ§Ãµes:** dado insuficiente ou conflitante â†’ revisÃ£o do supervisor; solicitaÃ§Ã£o fora da polÃ­tica â†’ gestor; conteÃºdo crÃ­tico â†’ especialista humano definido pela empresa. Toda exceÃ§Ã£o carrega o caso, motivo, evidÃªncias, tentativas, aÃ§Ã£o pendente e prazo.

## Indicadores que nÃ£o escondem o trabalho humano

Sempre mostrar perÃ­odo, populaÃ§Ã£o, denominador e origem dos valores. Separar mÃ©tricas de teste, piloto e produÃ§Ã£o.

| Indicador | DefiniÃ§Ã£o |
|---|---|
| Acerto estrito | Casos corretos Ã· casos avaliados; aceitÃ¡veis sÃ£o reportados separadamente |
| Qualidade aproveitÃ¡vel | (Corretos + aceitÃ¡veis) Ã· avaliados, quando essa rubrica fizer sentido |
| Erros crÃ­ticos | Contagem e taxa; nunca esconder dentro da mÃ©dia de acerto |
| Trabalho autÃ´nomo | ConcluÃ­dos sem qualquer intervenÃ§Ã£o humana Ã· todos os concluÃ­dos |
| IntervenÃ§Ã£o | Casos concluÃ­dos com participaÃ§Ã£o humana Ã· todos os concluÃ­dos |
| PendÃªncias e falhas | Casos abertos, falhos e cancelados, separados dos concluÃ­dos |
| Custo por caso | Custos observados de IA/ferramentas do perÃ­odo Ã· casos concluÃ­dos; inclui tentativas e falhas no numerador |
| Custo total do processo | IA + ferramentas + infraestrutura + revisÃ£o humana + manutenÃ§Ã£o e retrabalho |
| Tempo de ciclo | ConclusÃ£o âˆ’ entrada; reportar mediana, p95 e tempo de espera |
| Resultado comercial | ConversÃ£o de coortes comparÃ¡veis, com janela de atribuiÃ§Ã£o definida |
| Capacidade liberada | Tempo baseline âˆ’ tempo humano apÃ³s adoÃ§Ã£o; nÃ£o equivale automaticamente a economia financeira |

Para planejamento: benefÃ­cio potencial = horas liberadas Ã— custo/hora. Resultado lÃ­quido estimado = benefÃ­cio potencial âˆ’ custos adicionais. ROI estimado = resultado lÃ­quido Ã· custos adicionais. Com custo adicional zero, ROI percentual Ã© indefinido. O benefÃ­cio sÃ³ vira economia realizada se a empresa reduzir gasto ou realocar capacidade com resultado verificÃ¡vel. Separar investimento inicial do custo recorrente.

## LOOP-R

Neste projeto, LOOP-R Ã© o nome do ciclo fornecido no briefing, sem atribuir significado nÃ£o confirmado Ã s letras:

**Executar â†’ observar â†’ medir â†’ identificar problema â†’ propor melhoria â†’ testar â†’ validar â†’ promover.**

Feedback operacional abre uma proposta. NÃ£o altera automaticamente o agente em produÃ§Ã£o. Cada proposta aponta uma versÃ£o candidata, dados de teste separados do treinamento, evidÃªncia comparativa e um responsÃ¡vel. A validaÃ§Ã£o autoriza promoÃ§Ã£o gradual; piora relevante ou falha crÃ­tica aciona pausa e reversÃ£o. Conhecimento, instruÃ§Ãµes, modelo, Skills e permissÃµes sÃ£o versionados como partes do pacote operacional.

## Rituais de gestÃ£o

- **DiÃ¡rio:** pendÃªncias, erros crÃ­ticos, prazo, orÃ§amento e operaÃ§Ãµes interrompidas.
- **Semanal:** amostragem de qualidade, causas de exceÃ§Ã£o, gargalos e propostas LOOP-R.
- **Por mudanÃ§a:** avaliaÃ§Ã£o, revisÃ£o de permissÃµes, aprovaÃ§Ã£o, implantaÃ§Ã£o e monitoramento.
- **Mensal:** resultado empresarial, custo total, capacidade liberada e priorizaÃ§Ã£o do prÃ³ximo processo.

## Fronteiras da proposta

Gestoria comeÃ§a como ferramenta de desenho e gestÃ£o. Um runtime com execuÃ§Ã£o real, conectores e controles de acesso serÃ¡ outra etapa, detalhada no plano do produto. Regras implementadas no navegador servem ao laboratÃ³rio; controles de produÃ§Ã£o precisam ser aplicados no servidor e nos prÃ³prios conectores.
