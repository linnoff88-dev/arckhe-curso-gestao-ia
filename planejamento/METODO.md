# Gestoria ê¢â¬â mêÂ©todo de GestêÂ£o de IA

Proposta ARCKHê: desenvolver a capacidade de uma empresa de operar processos com humanos e agentes de IA, com responsabilidade, evidêÂªncias e melhoria contêÂ­nua. A unidade de gestêÂ£o êÂ© **um processo com resultado mensurêÂ¡vel**.

## O que estêÂ¡ sendo construêÂ­do

TrêÂªs partes do mesmo sistema:

1. **MêÂ©todo:** linguagem, papêÂ©is, artefatos e critêÂ©rios para construir uma operaêÂ§êÂ£o hêÂ­brida.
2. **FormaêÂ§êÂ£o:** curso aplicado em que cada mêÂ³dulo entrega uma parte dessa operaêÂ§êÂ£o.
3. **Gestoria:** ferramenta que guarda os artefatos e ajuda o gestor a acompanhar trabalho, decisêÂµes e resultados.

Uma possêÂ­vel oferta futura êÂ© a implantaêÂ§êÂ£o acompanhada: diagnêÂ³stico, piloto, validaêÂ§êÂ£o e passagem para a equipe da empresa. êâ° uma hipêÂ³tese de produto, ainda sem preêÂ§o ou promessa comercial.

## PrincêÂ­pios

- ComeêÂ§ar por um processo, um responsêÂ¡vel e um resultado.
- Documentar como um bom profissional trabalha antes de automatizar.
- Escolher modelos por evidêÂªncia em tarefas reais, sem depender de um fornecedor.
- Dar a cada agente um cargo com limites, ferramentas e critêÂ©rios de qualidade.
- Atribuir autonomia por aêÂ§êÂ£o e risco; o nêÂ­vel geral do agente êÂ© apenas um resumo.
- Encaminhar exceêÂ§êÂµes com contexto e prazo, sem ciclos infinitos entre agentes.
- Medir resultado empresarial, qualidade, custo total e dependêÂªncia humana juntos.
- Promover versêÂµes avaliadas; registrar e reverter alteraêÂ§êÂµes.

## Ciclo de implantaêÂ§êÂ£o

| Etapa | Pergunta de gestêÂ£o | EvidêÂªncia para avanêÂ§ar |
|---|---|---|
| Mapear | Qual trabalho vale melhorar? | Fluxo atual, volume, tempo, retrabalho, custo e dono |
| Desenhar | Qual parte cabe êÂ  IA? | Fluxo futuro e divisêÂ£o explêÂ­cita de responsabilidades |
| Preparar | O agente sabe e pode fazer? | Cargo, conhecimento, Skills, ferramentas e permissêÂµes |
| Avaliar | Em quais condiêÂ§êÂµes podemos confiar? | Casos de referêÂªncia, rubrica e resultados por versêÂ£o |
| Pilotar | A operaêÂ§êÂ£o funciona em escala limitada? | ExecuêÂ§êÂµes acompanhadas, exceêÂ§êÂµes, custos e feedback |
| Operar | Quem responde pelo resultado? | SupervisêÂ£o, alertas, decisêÂµes e procedimento de interrupêÂ§êÂ£o |
| Melhorar | Qual mudanêÂ§a produz ganho comprovêÂ¡vel? | Experimento LOOP-R validado e decisêÂ£o de promoêÂ§êÂ£o |

## Os cinco contratos

**Contrato do processo.** Objetivo, gatilho, entrada, saêÂ­da, cliente interno, dono humano, volume, baseline, meta, prazo, risco, exclusêÂµes e critêÂ©rio de conclusêÂ£o.

**Contrato do cargo.** MissêÂ£o, processo, responsêÂ¡vel, modelo/versêÂ£o, entradas, entregas, critêÂ©rios de qualidade, aêÂ§êÂµes permitidas e proibidas, ferramentas, Skills, fontes de conhecimento e memêÂ³ria.

**Contrato de execuêÂ§êÂ£o.** Identificador do caso, versêÂ£o dos componentes, orêÂ§amento, prazo, contexto mêÂ­nimo, passos realizados, decisêÂµes, saêÂ­da, custo observado e encaminhamento das exceêÂ§êÂµes.

**Contrato de avaliaêÂ§êÂ£o.** Conjunto versionado, origem e autorizaêÂ§êÂ£o de uso dos dados, resultado esperado, rubrica, avaliador, limiares por risco e comparaêÂ§êÂ£o com a versêÂ£o anterior.

**Contrato de mudanêÂ§a.** Problema observado, hipêÂ³tese, alteraêÂ§êÂ£o proposta, responsêÂ¡vel, teste, evidêÂªncia, decisêÂ£o, implantaêÂ§êÂ£o gradual, monitoramento e reversêÂ£o.

## Autonomia: responsabilidade progressiva

| NêÂ­vel | Papel da IA | Papel humano | Exemplo |
|---|---|---|---|
| 0 ê¢â¬â Consulta | Responde e explica | Decide e realiza todas as aêÂ§êÂµes | Consultar critêÂ©rios comerciais |
| 1 ê¢â¬â Recomenda | Analisa e sugere uma aêÂ§êÂ£o | Executa a recomendaêÂ§êÂ£o | Sugerir classificaêÂ§êÂ£o de um lead |
| 2 ê¢â¬â Prepara | Produz um trabalho pronto para revisêÂ£o | Aprova antes do efeito externo | Preparar atualizaêÂ§êÂ£o do CRM |
| 3 ê¢â¬â Executa | Realiza aêÂ§êÂµes especêÂ­ficas dentro da polêÂ­tica | Acompanha e trata exceêÂ§êÂµes | Atualizar um campo permitido do CRM |
| 4 ê¢â¬â Gerencia | Coordena agentes dentro de um processo aprovado | Responde pelo processo e decisêÂµes crêÂ­ticas | Distribuir pesquisa e qualificaêÂ§êÂ£o |

NêÂ­vel 4 nêÂ£o autoriza novas ferramentas, descontos ou decisêÂµes fora do escopo. Um supervisor recebe polêÂ­ticas e limites de orêÂ§amento; nêÂ£o pode ampliar permissêÂµes dos subordinados. AprovaêÂ§êÂµes devem estar vinculadas ao conteêÂºdo exato, êÂ  versêÂ£o e a um prazo: mudar a proposta invalida a aprovaêÂ§êÂ£o anterior.

PromoêÂ§êÂ£o êÂ© uma decisêÂ£o do responsêÂ¡vel humano baseada em avaliaêÂ§êÂ£o representativa, ausêÂªncia de falhas crêÂ­ticas no conjunto avaliado, capacidade de reversêÂ£o e piloto acompanhado. ê¢â¬Å95% de acerto em 100 casosê¢â¬Â êÂ© um limiar didêÂ¡tico para qualificaêÂ§êÂ£o comercial, nêÂ£o uma garantia de seguranêÂ§a ou um limiar universal. Amostra, representatividade e consequêÂªncias precisam ser consideradas.

## Caso condutor: qualificaêÂ§êÂ£o comercial

**Problema fornecido no briefing:** 300 leads por semana; vendedores pesquisam, consultam CRM, qualificam, escrevem mensagens, fazem contato e acompanham.

**Recorte inicial:** pesquisar e preparar a qualificaêÂ§êÂ£o. Envio de mensagens, propostas e alteraêÂ§êÂµes externas ficam fora do primeiro piloto.

**Fluxo proposto:** entrada ê¢â â validaêÂ§êÂ£o de dados ê¢â â pesquisa ê¢â â consulta ao histêÂ³rico ê¢â â classificaêÂ§êÂ£o pelo ICP ê¢â â justificativa com evidêÂªncias ê¢â â revisêÂ£o humana ê¢â â entrega ao vendedor ê¢â â feedback.

**Cargo:** agente de qualificaêÂ§êÂ£o comercial. Recebe nome, empresa e dados de contato; entrega classificaêÂ§êÂ£o, justificativa e prêÂ³xima aêÂ§êÂ£o. Pode pesquisar fontes autorizadas e consultar o CRM. NêÂ£o pode enviar propostas, conceder descontos ou fechar negêÂ³cio. Meta inicial de avaliaêÂ§êÂ£o: 95% de classificaêÂ§êÂµes corretas, sem erros crêÂ­ticos na amostra. ComeêÂ§a no nêÂ­vel 2.

**Equipe futura:** pesquisador ê¢â â qualificador ê¢â â registrador CRM ê¢â â preparador de proposta ê¢â â follow-up ê¢â â analista. SêÂ³ adicionar um cargo separado quando houver responsabilidade, especializaêÂ§êÂ£o ou fronteira de permissêÂ£o que justifique a separaêÂ§êÂ£o. O supervisor coordena, e o gestor humano mantêÂ©m a responsabilidade.

**ExceêÂ§êÂµes:** dado insuficiente ou conflitante ê¢â â revisêÂ£o do supervisor; solicitaêÂ§êÂ£o fora da polêÂ­tica ê¢â â gestor; conteêÂºdo crêÂ­tico ê¢â â especialista humano definido pela empresa. Toda exceêÂ§êÂ£o carrega o caso, motivo, evidêÂªncias, tentativas, aêÂ§êÂ£o pendente e prazo.

## Indicadores que nêÂ£o escondem o trabalho humano

Sempre mostrar perêÂ­odo, populaêÂ§êÂ£o, denominador e origem dos valores. Separar mêÂ©tricas de teste, piloto e produêÂ§êÂ£o.

| Indicador | DefiniêÂ§êÂ£o |
|---|---|
| Acerto estrito | Casos corretos êÂ· casos avaliados; aceitêÂ¡veis sêÂ£o reportados separadamente |
| Qualidade aproveitêÂ¡vel | (Corretos + aceitêÂ¡veis) êÂ· avaliados, quando essa rubrica fizer sentido |
| Erros crêÂ­ticos | Contagem e taxa; nunca esconder dentro da mêÂ©dia de acerto |
| Trabalho autêÂ´nomo | ConcluêÂ­dos sem qualquer intervenêÂ§êÂ£o humana êÂ· todos os concluêÂ­dos |
| IntervenêÂ§êÂ£o | Casos concluêÂ­dos com participaêÂ§êÂ£o humana êÂ· todos os concluêÂ­dos |
| PendêÂªncias e falhas | Casos abertos, falhos e cancelados, separados dos concluêÂ­dos |
| Custo por caso | Custos observados de IA/ferramentas do perêÂ­odo êÂ· casos concluêÂ­dos; inclui tentativas e falhas no numerador |
| Custo total do processo | IA + ferramentas + infraestrutura + revisêÂ£o humana + manutenêÂ§êÂ£o e retrabalho |
| Tempo de ciclo | ConclusêÂ£o ê¢Ëâ entrada; reportar mediana, p95 e tempo de espera |
| Resultado comercial | ConversêÂ£o de coortes comparêÂ¡veis, com janela de atribuiêÂ§êÂ£o definida |
| Capacidade liberada | Tempo baseline ê¢Ëâ tempo humano apêÂ³s adoêÂ§êÂ£o; nêÂ£o equivale automaticamente a economia financeira |

Para planejamento: benefêÂ­cio potencial = horas liberadas êâ custo/hora. Resultado lêÂ­quido estimado = benefêÂ­cio potencial ê¢Ëâ custos adicionais. ROI estimado = resultado lêÂ­quido êÂ· custos adicionais. Com custo adicional zero, ROI percentual êÂ© indefinido. O benefêÂ­cio sêÂ³ vira economia realizada se a empresa reduzir gasto ou realocar capacidade com resultado verificêÂ¡vel. Separar investimento inicial do custo recorrente.

## LOOP-R

Neste projeto, LOOP-R êÂ© o nome do ciclo fornecido no briefing, sem atribuir significado nêÂ£o confirmado êÂ s letras:

**Executar ê¢â â observar ê¢â â medir ê¢â â identificar problema ê¢â â propor melhoria ê¢â â testar ê¢â â validar ê¢â â promover.**

Feedback operacional abre uma proposta. NêÂ£o altera automaticamente o agente em produêÂ§êÂ£o. Cada proposta aponta uma versêÂ£o candidata, dados de teste separados do treinamento, evidêÂªncia comparativa e um responsêÂ¡vel. A validaêÂ§êÂ£o autoriza promoêÂ§êÂ£o gradual; piora relevante ou falha crêÂ­tica aciona pausa e reversêÂ£o. Conhecimento, instruêÂ§êÂµes, modelo, Skills e permissêÂµes sêÂ£o versionados como partes do pacote operacional.

## Rituais de gestêÂ£o

- **DiêÂ¡rio:** pendêÂªncias, erros crêÂ­ticos, prazo, orêÂ§amento e operaêÂ§êÂµes interrompidas.
- **Semanal:** amostragem de qualidade, causas de exceêÂ§êÂ£o, gargalos e propostas LOOP-R.
- **Por mudanêÂ§a:** avaliaêÂ§êÂ£o, revisêÂ£o de permissêÂµes, aprovaêÂ§êÂ£o, implantaêÂ§êÂ£o e monitoramento.
- **Mensal:** resultado empresarial, custo total, capacidade liberada e priorizaêÂ§êÂ£o do prêÂ³ximo processo.

## Fronteiras da proposta

Gestoria comeêÂ§a como ferramenta de desenho e gestêÂ£o. Um runtime com execuêÂ§êÂ£o real, conectores e controles de acesso serêÂ¡ outra etapa, detalhada no plano do produto. Regras implementadas no navegador servem ao laboratêÂ³rio; controles de produêÂ§êÂ£o precisam ser aplicados no servidor e nos prêÂ³prios conectores.
