# CMA — Centro Inteligente de Monitoramento de Ativos Rodoviários

**Challenge 2026 | Motiva + FIAP | Sprint 1 — Pesquisa e documentação | Base para o Gêmeo Digital**

**Pergunta central da Sprint 1:** Como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco, por meio de um Centro Inteligente de Monitoramento de Ativos?

**Pergunta final do Challenge:** Como desenvolver um Gêmeo Digital de um ativo crítico rodoviário capaz de espelhar seu estado em tempo real, simular cenários de degradação e falha e gerar recomendações rastreáveis, integrando IoT, modelos analíticos e visualização?

> Todos os registros, valores e cenários deste documento são **simulados**, criados pela equipe para testar os indicadores e regras propostos. Não representam dados reais da Motiva. As regras e limiares foram definidos e justificados pela equipe e não são regras oficiais da Motiva. A utilização de dados simulados é permitida pelo Challenge, desde que os valores e cenários sejam coerentes e possibilitem testar os indicadores, diagnósticos e recomendações.

---

## Conferência — O que o Challenge pede e onde está

| O que o entregável pede | Onde está neste README |
|---|---|
| Nome da equipe e RMs | [Equipe](#equipe) |
| Descrição do problema e do contexto | [Visão geral](#visão-geral) |
| Resultados das 3 frentes + opções escolhidas | Frente 1 Opção A, Frente 2 Opção A, Frente 3 Opção A + C |
| Definição dos dados e indicadores | [Frente 2](#frente-2--base-técnica-e-organização-dos-dados) |
| Diagrama da arquitetura | [Figura 3 - Arquitetura](#31-arquitetura-7-camadas-do-campo-ao-painel) |
| Regras de diagnóstico, classificação e priorização | [Seção 2.4 e 3.3](#33-regras-de-diagnóstico-classificação-e-priorização) |
| Funcionalidades e visualizações do painel | [Seção 3.5](#35-painel-operacional) |
| Papel da análise computacional e da IA | [Seção 3.6](#36-análise-computacional-e-inteligência-artificial) |
| Plano para a Sprint 02 | [Seção 4](#4-plano-para-a-sprint-02--mvp-do-gêmeo-digital) |
| Cite todas as fontes | [Referências](#referências) |

---

## Visão geral

A Motiva é uma das maiores empresas de infraestrutura de mobilidade do Brasil. Ela opera rodovias e outros sistemas de transporte, com foco em segurança, fluidez e continuidade dos serviços.

### Motiva em números (Apresentação Kickoff, agosto de 2026)

| Indicador | Valor |
|---|---|
| Concessionárias de rodovias | 13 concessionárias (presentes em 7 estados e 263 cidades) |
| Rodovias operadas | +5.000 km de extensão (no site institucional consta 4.698 km de rodovias pedagiadas) |
| Tráfego diário | ~2 milhões de veículos/dia em trechos pedagiados (1/3 da frota nacional de leves e 50% dos comerciais) |
| Ativos no grupo | 37 ativos em 13 estados |
| Colaboradores | +16.000 colaboradores |
| Exemplo de malha: Eixo SP | 1.273 km, 12 rodovias, 62 municípios, 7 milhões de veículos por mês, 3 CCOs |

A operação utiliza câmeras, painéis de mensagens, sistemas de análise de tráfego, estações meteorológicas, dispositivos de emergência, sensores de pista (como pesagem em movimento HS-WIM), pórticos Free Flow e Centros de Controle Operacional (CCOs). Esses equipamentos geram alarmes, registros de funcionamento e históricos de manutenção, que trafegam por rede IP e rede de fibra.

O problema é que esses dados ficam espalhados em sistemas e planilhas. Fica difícil saber o que está piorando e o que deve ser atendido primeiro. Um equipamento pode ter muitos alarmes sem ser urgente. Outro, com poucos alarmes, pode estar degradando e comprometer uma operação crítica.

O CMA junta esses dados, identifica anomalias, calcula indicadores e recomenda prioridades conforme o risco e o impacto. Cada recomendação mostra quais dados e quais regras a geraram. A Sprint 1 é de pesquisa e documentação. Não exige código funcional.

### Onde o CMA entra: rumo ao Gêmeo Digital

O Challenge tem 3 sprints. A Sprint 1 cria a base. A Sprint 2 cria o MVP do Gêmeo Digital. A Sprint 3 torna o Gêmeo Digital dinâmico, com testes e comunicação. O Gêmeo Digital é uma representação virtual do ativo físico que espelha seu estado em tempo real, permite simular cenários de degradação e falha e ajuda a decidir antes que a falha aconteça.

| Sprint | Entrega | O que muda |
|---|---|---|
| 1 - Pesquisa e documentação | README + Apresentação | Define dados, indicadores, arquitetura e regras |
| 2 - Protótipo do Gêmeo Digital (MVP) | Protótipo funcional | Primeira versão do gêmeo, com dados simulados e painel |
| 3 - Gêmeo Digital dinâmico | Gêmeo dinâmico + testes + comunicação | Simulação, visualização 3D / GIS e validação com usuários |

Entrega da Sprint 1, conforme o kickoff: README (este documento) + Apresentação. O Plano para a Sprint 02 está na [Seção 4](#4-plano-para-a-sprint-02--mvp-do-gêmeo-digital).

### Glossário

| Sigla | Significa | Em uma frase |
|---|---|---|
| CFTV | Câmeras de monitoramento | O olho da rodovia: vê acidentes e incidentes |
| PMV | Painéis de Mensagens Variáveis | A voz da rodovia: avisa o motorista sobre obras e perigo |
| SAT | Sistemas de Análise de Tráfego | Conta veículos, mede velocidade e detecta congestionamento |
| SCA | Estações Meteorológicas | Mede chuva, vento, temperatura e visibilidade |
| Callbox | Dispositivos de comunicação de emergência | Permite ao usuário pedir ajuda na via |
| CCO | Centro de Controle Operacional | Onde a equipe monitora a rodovia e aciona atendimento |
| CMA | Centro Inteligente de Monitoramento de Ativos | Junta os dados e recomenda o que fazer primeiro |
| Gêmeo Digital | Representação virtual do ativo físico | Espelha o estado real, simula cenários e apoia a decisão |
| IoT | Internet das Coisas | Sensores e dispositivos conectados que enviam dados |
| GIS | Sistema de Informação Geográfica | Mapa inteligente que localiza ativos e mostra contexto |
| MTBF | Tempo médio entre falhas | Quanto tempo, em média, o equipamento funciona antes de falhar de novo |
| MTTR | Tempo médio para reparar | Quanto tempo, em média, demora para voltar a funcionar |
| Disponibilidade | Percentual do tempo funcionando | Se ficou 97,2% do mês funcionando, ficou 2,8% parado |
| Rastreável | Dá para explicar a decisão | Cada recomendação mostra dado, regra e conta |

Neste documento, os nomes seguem o texto oficial do Challenge e do kickoff: CFTV, PMV, SAT, SCA e Callbox.

---

## Equipe

| Nome | RM | Curso |
|---|---|---|
| Henrique Floriano Alcantara | 575651 | Ciência da Computação |
| Nicolas França | 575343 | Ciência da Computação |
| Katia Regina Bispo | 576044 | Ciência da Computação |
| Yago Souza Araujo | 575200 | Ciência da Computação |

---

## Frente 1 — Contexto e problema

**Aprofundamento escolhido: Opção A.** Três equipamentos pesquisados em detalhe: CFTV, PMV e SCA. Os outros dois, SAT e Callbox, completam o panorama. CCO, sensores de pista e rede de fibra aparecem como contexto da operação.

### 1.1 Quais equipamentos existem e para que servem

| Equipamento | Função | Se ele parar, o que acontece |
|---|---|---|
| CFTV - Câmera | Ver a rodovia e detectar incidentes | Ninguém vê o acidente na hora; a resposta demora |
| PMV - Painel de Mensagens | Avisar o motorista: obra, acidente, neblina | O motorista entra no trecho crítico sem aviso |
| SCA - Estação Meteorológica | Medir chuva, vento, temperatura, visibilidade | Decisão sem base: alerta de pista molhada não é emitido |
| SAT - Análise de Tráfego | Contar veículos, medir velocidade e ocupação | Fluxo medido errado; congestionamento não identificado |
| Callbox - Emergência | Deixar o usuário pedir ajuda na via | Usuário sem canal de emergência; risco à vida |
| Sensores de pista | Medir condição do pavimento e fluxo local | Perda de informação sobre pista molhada ou gelo |
| CCO - Centro de Controle | Monitorar, coordenar e acionar atendimento | Operação sem visão integrada e resposta mais lenta |

### 1.2 Como eles falham e como descobrir

| Equipamento | Falhas típicas | Sinal de problema | Impacto |
|---|---|---|---|
| CFTV | Perda de comunicação, imagem degradada, obstrução, falha de PTZ, infiltração | Heartbeat ausente, latência alta, perda de pacotes, queda de SNR | Perda de visibilidade |
| PMV | LEDs queimados, módulo de display falhando, controlador travado | Heartbeat, status do controlador, módulos com falha | Motorista sem aviso em hora crítica |
| SCA | Sensor sujo ou descalibrado, valor travado, bateria fraca | Leitura fora de faixa, valor igual por horas, bateria baixa | Alertas não emitidos |
| SAT | Deriva de calibração, contagem incoerente, falha de detecção | Contagens incoerentes, sem detecção em horário de pico | Métricas de fluxo erradas |
| Callbox | Bateria esgotada, falha de áudio, vandalismo | Teste periódico falho, bateria baixa, tentativa sem sucesso | Usuário sem ajuda |

### 1.3 Corretiva, preventiva e preditiva

| Tipo | Quando age | Exemplo | Limite |
|---|---|---|---|
| Corretiva | Depois que quebrou | Trocar a câmera depois que ela apagou | O ativo já ficou parado; custo maior |
| Preventiva | Por calendário ou intervalo | Trocar bateria a cada 6 meses | Pode trocar cedo demais ou tarde demais |
| Preditiva | Quando o dado mostra degradação | Ver perda de pacotes subindo e inspecionar antes de cair | Exige histórico e indicador, e isso que o CMA faz |

Sem histórico, a equipe reage a alarme isolado. Com histórico, ela vê tendência: uma câmera cuja perda de pacotes cresce semana a semana, mesmo sem ter caído ainda, já indica inspeção. É a base para o Gêmeo Digital simular a degradação antes da falha.

### 1.4 Aprofundamento Opção A: 3 equipamentos em detalhe

**1. CFTV - Câmera de monitoramento**

Função: ver e detectar incidentes. Principais problemas: perda de comunicação, imagem degradada, obstrução, falha de PTZ, infiltração. Dados para monitorar: heartbeat, latência, perda de pacotes, SNR, eventos de offline, temperatura interna. Se falhar: perda de visibilidade e detecção tardia de incidentes.

**2. PMV - Painel de Mensagens Variáveis**

Função: falar com o motorista em tempo real. Principais problemas: LEDs queimados, módulo de display falhando, falha de comunicação, controlador travado. Dados para monitorar: heartbeat, status do controlador, módulos com falha, tempo desde a última atualização. Se falhar: perda do canal de comunicação em situação de risco.

**3. SCA - Estação Meteorológica**

Função: medir chuva, vento, temperatura, visibilidade e condição do pavimento. Principais problemas: sensor sujo ou descalibrado, valor travado, falha de comunicação, bateria degradada. Dados para monitorar: leituras fora de faixa, timestamp da última leitura, variação do valor, status de bateria. Se falhar: alertas meteorológicos não emitidos e decisões sem base.

---

## Frente 2 — Base técnica e organização dos dados

**Aprofundamento escolhido: Opção A - Estruturação dos dados.** Proposta de organização dos registros, com exemplos simulados, e como consultar e atualizar. Os dados chegam via IoT e rede IP / fibra, e serão usados no Gêmeo Digital.

### 2.1 O que guardar

O CMA guarda três tipos de informação: **cadastro** (o que é e onde está), **histórico de eventos** (o que já deu errado) e **telemetria** (como está evoluindo).

**Cadastro de equipamentos**

| Campo | Tipo | Para que serve |
|---|---|---|
| id_equipamento | texto, ex.: CFTV-014 | Identifica o equipamento; é por ele que se busca |
| tipo | CFTV, PMV, SCA, SAT, Callbox | Diz quais regras valem para ele |
| rodovia / km / sentido | texto / número | Onde ele está na rodovia |
| latitude / longitude | número | Onde ele aparece no mapa e no GIS |
| município | texto | Agrupa por região e ajuda a logística |
| data_instalacao | data | Idade do ativo; ajuda a entender degradação |
| criticidade_operacional | 1 a 5 | Quanto dói se ele parar. 5 é o mais crítico |
| condicao_operacional | OPERANDO, DEGRADADO, INDISPONIVEL | Calculada pelo sistema, nunca digitada à mão |
| ativo_no_cadastro | sim / não | Diferencia desativado de quebrado |
| cco_responsavel | texto | Qual CCO monitora o ativo |

**Histórico de eventos e telemetria**

| Tipo | O que tem dentro | Exemplo |
|---|---|---|
| Histórico de eventos | id, equipamento, abertura, fechamento, tipo, severidade, origem, status, ordem de serviço | CFTV-014 teve FALHA_COMUNICACAO, ALTA, em 05/10, resolvida em 3,5 h |
| Telemetria | equipamento, timestamp, heartbeat, latência, perda de pacotes, temperatura, bateria, métrica específica | CFTV-014 em 02/11: latência 880 ms, perda 9,3%, SNR 17 dB |
| Ordens de serviço (OS) | id, equipamento, tipo de manutenção, abertura, conclusão, horas parado | OS-4471, CFTV-014, CORRETIVA, 3,5 h parado |

Métrica específica muda por tipo: para CFTV é SNR em dB (decimal), para PMV é modulos_ok em inteiro, para SCA é leitura_fora_faixa em contador, para SAT é taxa_ocupacao em decimal e contagem_veiculos em inteiro.

### 2.2 Exemplos simulados: 4 equipamentos na SP-330

Todos os números abaixo são simulados, para testar as regras.

| ID | Tipo | Rodovia / km | Município | Instalado em | Criticidade |
|---|---|---|---|---|---|
| CFTV-014 | CFTV | SP-330 / km 42 | Campinas | 12/03/2021 | 5 |
| PMV-007 | PMV | SP-330 / km 58 | Limeira | 07/08/2019 | 4 |
| SCA-003 | SCA | SP-330 / km 71 | Rio Claro | 22/11/2022 | 3 |
| SAT-022 | SAT | SP-330 / km 85 | Rio Claro | 18/05/2020 | 2 |

**Por que cada criticidade:** CFTV-014 é 5: trecho de alta sinistralidade e sem rota alternativa. PMV-007 é 4: único canal de aviso do trecho, em trecho sem alta sinistralidade registrada. SCA-003 é 3: tem estações vizinhas que cobrem parte. SAT-022 é 2: função auxiliar, contornável.

**CFTV-014 piorando aos poucos**

![Tendência CFTV-014](assets/tendencias.jpg)

*Figura 1: CFTV-014 em degradação progressiva. Perda de pacotes sobe de 0,4% para 9,3% em 5 semanas, enquanto o SNR cai de 32 para 17 dB. A linha tracejada marca o limiar de atenção do SNR, 22 dB.*

| Semana | Latência (ms) | Perda (%) | SNR (dB) | Disponibilidade (%) |
|---|---|---|---|---|
| 05/10/2026 | 180 | 0,4 | 32 | 99,6 |
| 12/10/2026 | 240 | 1,1 | 29 | 99,1 |
| 19/10/2026 | 390 | 2,8 | 25 | 98,4 |
| 26/10/2026 | 620 | 5,6 | 21 | 97,2 |
| 02/11/2026 | 880 | 9,3 | 17 | 96,1 |

**Eventos nos últimos 30 dias**

| Evento | Equipamento | Tipo | Severidade | Status |
|---|---|---|---|---|
| EV-1012 | CFTV-014 | FALHA_COMUNICACAO | ALTA | RESOLVIDO |
| EV-1035 | CFTV-014 | FALHA_COMUNICACAO | ALTA | RESOLVIDO |
| EV-1061 | CFTV-014 | FALHA_COMUNICACAO | ALTA | RESOLVIDO |
| EV-1088 | CFTV-014 | IMAGEM_DEGRADADA | MEDIA | ABERTO |
| EV-1090 | CFTV-014 | FALHA_COMUNICACAO | ALTA | RESOLVIDO |
| EV-1044 | PMV-007 | MODULO_DISPLAY_FALHA | MEDIA | EM ATENDIMENTO |

SAT-022 teve 12 eventos CONTAGEM_INCOERENTE, todos BAIXA e resolvidos automaticamente. SCA-003 teve 3 eventos LEITURA_FORA_FAIXA, também BAIXA e resolvidos automaticamente.

**Indicadores calculados (janela de 30 dias = 720 horas)**

- **Disponibilidade:** percentual do tempo funcionando. Conta: 100 x (720 - horas parado) / 720. Para CFTV-014: 100 x (720 - 19,8) / 720 = 97,2%.
- **MTBF:** tempo médio entre falhas. Conta: (720 - 19,8) / 4 falhas = 175 horas.
- **MTTR:** tempo médio para reparar. Conta: 19,8 / 4 = 5,0 horas.

| Indicador | CFTV-014 | PMV-007 | SCA-003 | SAT-022 |
|---|---|---|---|---|
| Falhas de comunicação | 4 | 0 | 0 | 0 |
| Disponibilidade (%) | 97,2 | 100,0 | 99,9 | 99,8 |
| MTBF (h) | 175 | sem falha no período | sem falha no período | sem falha no período |
| MTTR (h) | 5,0 | sem reparo no período | sem reparo no período | sem reparo no período |
| Eventos abertos | 1 | 1 | 0 | 0 |
| Horas paradas | 19,8 | 0 | 0,7 | 1,4 |
| Condição | DEGRADADO | DEGRADADO | OPERANDO | DEGRADADO |

Conferência: SCA-003: 100 x (720 - 0,7) / 720 = 99,9%. SAT-022: 100 x (720 - 1,4) / 720 = 99,8%. PMV-007 está com 100% mesmo com evento aberto porque **horas_parado** conta apenas parada total. Módulo de display falho é degradação parcial.

### 2.3 Como o computador busca e ordena

Buscar por ID leva direto ao registro, sem varrer tudo. Buscar por trecho usa a lista ordenada por rodovia e km, com busca binária no intervalo. O ranking usa fila de prioridade: os mais urgentes ficam no topo, sem reordenar tudo a cada consulta. O critério é criticidade decrescente e, no empate, menor disponibilidade primeiro.

### 2.4 Como o computador decide a condição

![Fluxograma](assets/fluxograma.png)

*Figura 2: Fluxograma de classificação. Duas perguntas definem a condição. Depois, tendência e risco definem a prioridade.*

```python
def classificar_condicao(equipamento):
    disponibilidade = calcular_disponibilidade(equipamento, 30)
    falhas_com = contar_eventos(equipamento, "FALHA_COMUNICACAO", 30)
    sem_comunicacao_min = minutos_desde(equipamento.ultima_comunicacao)
    modulo_falho_aberto = existe_evento(equipamento, "MODULO_DISPLAY_FALHA", aberto=True)
    eventos_repetidos = maior_contagem_mesmo_tipo(equipamento, 30)

    if sem_comunicacao_min > 60 or disponibilidade < 90:
        return "INDISPONIVEL"
    elif falhas_com >= 3 or disponibilidade < 98 or modulo_falho_aberto or eventos_repetidos >= 10:
        return "DEGRADADO"
    else:
        return "OPERANDO"
```

**Por que cada limiar**

| Limiar | Valor | Por que esse número |
|---|---|---|
| Sem heartbeat | mais de 60 min | Heartbeat a cada 5 min. 60 min são 12 ciclos perdidos |
| Falhas de comunicação | 3 ou mais em 30 dias | 1 falha pode ser pontual. 3 no mês já é recorrência |
| Disponibilidade DEGRADADO | menos de 98% | 98% em 30 dias são cerca de 14 h parado |
| Disponibilidade INDISPONIVEL | menos de 90% | Mais de 3 dias parado no mês |
| Módulo de display falho | 1 ou mais aberto | PMV com módulo falho não entrega a mensagem completa |
| Eventos repetidos | 10 ou mais do mesmo tipo em 30 dias | Repetição indica degradação persistente, mesmo com severidade BAIXA. É o caso do SAT-022 |

**Regras por tipo**

| Tipo | Regra |
|---|---|
| CFTV | Perda maior que 5% ou SNR menor que 22 gera IMAGEM_DEGRADADA |
| PMV | Modulos_ok menor que total gera MODULO_DISPLAY_FALHA e DEGRADADO enquanto aberto |
| SCA | Leitura igual por mais de 6 h gera VALOR_TRAVADO; fora da faixa gera LEITURA_FORA_FAIXA |
| SAT | 10 ou mais eventos CONTAGEM_INCOERENTE em 30 dias gera DEGRADADO, mesmo com severidade baixa |
| Callbox | Teste falho ou bateria baixa gera evento e, se inoperante, sobe para Crítico |

**Correspondência com o Challenge:** OPERANDO = normal, DEGRADADO = atenção, INDISPONIVEL = crítica.

### 2.5 Como consultar e atualizar sem perder histórico

O histórico só cresce, nunca apaga o passado. Se houve erro, registra-se um novo evento corrigindo. Isso permite explicar depois por que uma recomendação foi dada.

| Operação | Quem faz | Regra |
|---|---|---|
| Ingestão de telemetria | Sistema, a cada 5 min | Só insere; nunca sobrescreve leitura anterior |
| Abertura automática de evento | Sistema | Quando a regra detecta condição |
| Abertura manual | Operador | Exige descrição |
| Fechamento de evento | Sistema ou operador | Preenche fechamento; não apaga |
| Atualização da condição | Sistema, a cada 15 min | Recalculada pela regra; nunca editada à mão |
| Mudança de criticidade | Gestor | Rara, com justificativa registrada |

### 2.6 O que os dados significam

| Pergunta | Por que importa | Onde está |
|---|---|---|
| De que tipo são? | 5 falhas de comunicação são diferentes de 5 alertas de temperatura | tipo_evento |
| Em qual período? | 5 em uma semana são diferentes de 5 em um ano | timestamp_abertura |
| Já foram resolvidos? | Aberto pesa diferente de resolvido | status |
| Quanto tempo duraram? | 5 falhas de 10 min são diferentes de 5 de 8 h | timestamp_fechamento |
| Qual a criticidade? | O mesmo alarme importa mais em trecho crítico | criticidade_operacional |

---

## Frente 3 — Arquitetura e inteligência de decisão

**Aprofundamento escolhido: Opção A + Opção C.** Opção A: regras de diagnóstico e priorização. Opção C: arquitetura da solução.

### 3.1 Arquitetura: 7 camadas, do campo ao painel

![Arquitetura](assets/arquitetura.png)

*Figura 3: Arquitetura do CMA. O dado nasce no campo, passa por ingestão e base, vira indicador, vira diagnóstico, vira prioridade e aparece no painel. É a base para o Gêmeo Digital.*

| # | Camada | Faz o que | Não faz |
|---|---|---|---|
| 1 | Campo | Coleta telemetria e eventos nos ativos (CFTV, PMV, SCA, SAT, Callbox) | Não decide nada |
| 2 | Aquisição | Captura telemetria e eventos a cada 5 minutos via IoT e rede IP / fibra | Não calcula indicador |
| 3 | Ingestão | Enfileira, valida formato e organiza registros recebidos | Não aplica regra |
| 4 | Base de dados | Guarda cadastro, eventos, telemetria e OS de forma imutável | Não classifica condição |
| 5 | Análise | Calcula disponibilidade, MTBF e MTTR | Não define prioridade |
| 6 | Diagnóstico | Classifica condição operacional e tendência de evolução | Não executa a ação |
| 7 | Priorização e Painel | Calcula risco ($R = P \times I$), ordena ranking, exibe mapa GIS, ficha e alertas no CCO | Não altera dado de campo |

Transversais: autenticação e perfis, trilha de auditoria, configuração versionada dos limiares, monitoramento da própria plataforma, APIs para integração com o Gêmeo Digital.

Evolução para o Gêmeo Digital (Sprints 2 e 3): visualização 3D do ativo e do trecho, GIS com camadas de clima e tráfego, simulação de cenários (o que acontece se a câmera cair por 24 h?), e modelo de previsão de vida útil.

### 3.2 Três palavras que não podem ser confundidas

| Palavra | O que é | Exemplo |
|---|---|---|
| Condição | Como o equipamento está, segundo os dados | CFTV-014 está DEGRADADO |
| Criticidade | Quanto dói se ele parar | CFTV-014 tem criticidade 5: trecho crítico |
| Risco | Probabilidade x Consequência | CFTV-014: P=3 x I=5 = R=15, Crítico |

Um equipamento pode estar OPERANDO e ser muito importante. OPERANDO com criticidade 5 gera risco 5, Médio, não Baixo.

**Como definir a criticidade**

| Criticidade | Quando usar |
|---|---|
| 5 | Trecho de alta sinistralidade e sem rota alternativa, ou único canal de aviso em trecho de alta sinistralidade |
| 4 | Único canal de aviso em trecho sem alta sinistralidade, ou alto volume com alternativa parcial, ou função sem redundância local |
| 3 | Cobertura parcialmente redundante por vizinhos |
| 2 | Função auxiliar, impacto limitado e contornável |
| 1 | Função complementar, sem impacto perceptível |

### 3.3 Regras de diagnóstico, classificação e priorização

- **Passo 1 - Condição:** OPERANDO, DEGRADADO ou INDISPONIVEL, pela Seção 2.4.
- **Passo 2 - Tendência:** Agravando (piora em 3 semanas seguidas em 2 ou mais indicadores), Estável (sem piora consistente) ou Recuperando (melhora em 2 semanas seguidas após intervenção).
- **Passo 3 - Probabilidade P:** 3 Alta se INDISPONIVEL ou DEGRADADO + Agravando + 3 ou mais eventos ALTA em 30 dias. 2 Média se DEGRADADO nos demais casos. 1 Baixa se OPERANDO.
- **Passo 4 - Risco R = P x I:** I é a criticidade (1 a 5). Resultado de 1 a 15.

![Matriz de risco](assets/matriz.jpg)

*Figura 4: Matriz de risco. P cresce para cima, I cresce para a direita. O desempate é pelo maior I.*

| Faixa de R | Classificação | O que fazer | Prazo |
|---|---|---|---|
| 12 a 15 | Crítico | Atendimento prioritário: verificação remota + equipe em campo | até 24 h |
| 8 a 11 | Alto | Manutenção programada (se único canal, inspeção antes) | até 7 dias (inspeção até 48 h) |
| 4 a 7 | Médio | Inspeção + monitoramento reforçado | até 15 dias |
| 1 a 3 | Baixo | Monitoramento; sem OS | Próximo ciclo |

**Regras de sobreposição:** INDISPONIVEL com I maior ou igual a 4; Callbox inoperante, independente de I; evento de segurança (ex.: PMV mostrando mensagem errada em trecho crítico); tendência Agravando com I maior ou igual a 4 sobe uma faixa.

### 3.4 Aplicação: os 4 equipamentos simulados

| Ativo | Condição | Tendência | P | I | R | Prioridade | Ação |
|---|---|---|---|---|---|---|---|
| CFTV-014 | DEGRADADO | Agravando | 3 | 5 | 15 | Crítica | Até 24 h |
| PMV-007 | DEGRADADO | Estável | 2 | 4 | 8 | Alta | Até 7 dias |
| SAT-022 | DEGRADADO | Estável | 2 | 2 | 4 | Média | Até 15 dias |
| SCA-003 | OPERANDO | Estável | 1 | 3 | 3 | Baixa | Monitoramento |

SAT-022 tem 12 alarmes, o triplo do CFTV-014, e fica em prioridade média, porque o impacto é baixo (I=2). PMV-007 tem zero falhas de comunicação e é prioridade alta, porque o problema é módulo de display e ele é o único canal de aviso do trecho.

**Ficha do CFTV-014**

```
ATIVO: CFTV-014  PRIORIDADE: CRITICA (R = 15)
Condição: DEGRADADO  Tendência: AGRAVANDO  Criticidade: 5

DADOS QUE SUSTENTAM:
- 4 falhas de comunicação em 30 dias (limiar: 3 ou mais)
- Perda de pacotes 0,4% para 9,3% em 5 semanas
- SNR 32 dB para 17 dB (limiar de atenção: menor que 22 dB)
- Disponibilidade 30 dias: 97,2% (limiar: menor que 98%)
- 4 OS corretivas no período, sem tratar a causa raiz

REGRAS APLICADAS:
- Condição DEGRADADO (falhas >= 3 e disponibilidade < 98%)
- Tendência AGRAVANDO (3 janelas de piora em 2 indicadores)
- P = 3, I = 5, R = 15 -> Crítico

RECOMENDAÇÃO: atendimento em até 24 h, verificando o
enlace de comunicação, não apenas reiniciando o equipamento.
```

A ficha mostra dado, limiar, regra e ação. A conta pode ser refeita a partir dos dados.

### 3.5 Painel operacional

![Painel](assets/painel.jpg)

*Figura 5: Painel operacional proposto. Mapa, ranking, ficha, comparação de saúde e fila de atendimento.*

| Visão | O que mostra | Que decisão ajuda |
|---|---|---|
| 1. Mapa da malha | Ativos por rodovia/km, cor por prioridade, camada GIS | Onde concentrar equipe; clusters de problema |
| 2. Ranking de prioridade | Lista ordenada por risco, com filtros | Qual atender primeiro |
| 3. Ficha do ativo | Histórico, OS e gráfico de tendência | Corretiva pontual ou causa raiz? |
| 4. Comparação de saúde | Disponibilidade 30 dias por tipo e rodovia | Comparar trechos e priorizar investimento |
| 5. Fila de atendimento | OS abertas, prazo, atraso, backlog | Gestão da execução, não só do diagnóstico |

**KPIs do painel:** disponibilidade média da malha; MTBF e MTTR por tipo; percentual em DEGRADADO / INDISPONIVEL; tempo entre recomendação e atendimento; backlog por faixa; reincidência (mesmo ativo com nova OS corretiva em 30 dias).

**Nota sobre saúde:** como a opção escolhida na Frente 2 foi a A, a disponibilidade de 30 dias (0 a 100) é usada como proxy visual de saúde, só para comparação. Não é o modelo matemático formal de 0 a 100 da Opção C da Frente 2.

### 3.6 Análise computacional e Inteligência Artificial

| O que é | Como está na proposta | Status |
|---|---|---|
| Análise computacional determinística | Indicadores, condição, tendência, risco e prioridade por regras explícitas | Proposto e especificado nesta Sprint |
| Apoio de IA (futuro) | Detecção de anomalia em séries; estimativa de vida útil; agrupamento de falhas recorrentes | Proposta futura, não implementada nem validada |

As regras deste documento são **regras programadas**, definidas e justificadas pela equipe. **Não são IA** e não foram apresentadas como tal. O uso de IA foi apenas como apoio para organizar ideias e revisar o texto, como o Challenge permite. As decisões, limiares e arquitetura são da equipe e devem ser explicáveis por qualquer integrante.

**Limites:** dados simulados, sem histórico rotulado de falhas reais; regras determinísticas são auditáveis e explicáveis; risco de falso positivo e falso negativo; IA futura exigiria governança: versionamento, monitoramento de deriva e revisão humana.

**O que o CMA não é:** Não é um sistema que substitui a equipe. Não executa a manutenção sozinho. Não adivinha o futuro. Ele organiza dados, mostra tendência, calcula risco e recomenda. A decisão final é humana, com justificativa.

---

## 4. Plano para a Sprint 02 — MVP do Gêmeo Digital

A Sprint 02 transforma a documentação da Sprint 01 em um protótipo funcional do Gêmeo Digital, com um ativo crítico como piloto. O escopo é pequeno de propósito: um ativo bem feito vale mais que vários pela metade.

### 4.1 Objetivo e escopo do MVP

Objetivo: espelhar o estado de um CFTV piloto em tempo real, mostrar sua degradação em painel e simular um cenário de falha, com recomendação rastreável.

Escopo: 1 ativo piloto (CFTV-014, por ser o caso crítico da Sprint 01), 1 CCO, dados simulados ou de teste, painel com mapa GIS e ficha, simulação de 1 cenário (perda de pacotes subindo). Fora do escopo: 3D completo, previsão com IA, integração com todos os sistemas da Motiva.

### 4.2 Funcionalidades, em ordem

| # | Funcionalidade | O que entrega | Base na Sprint 01 |
|---|---|---|---|
| 1 | Cadastro e mapa | Cadastro do CFTV piloto + mapa GIS com localização | Seção 2.1 e 3.5 |
| 2 | Ingestão simulada | Gerador de telemetria simulada a cada 5 min | Seção 2.1 |
| 3 | Indicadores | Disponibilidade, MTBF, MTTR e contagem de eventos | Seção 2.2 |
| 4 | Diagnóstico | Condição + tendência pelas regras | Seção 2.4 |
| 5 | Priorização | Risco R = P x I + ficha de recomendação | Seção 3.3 |
| 6 | Painel | Mapa, ranking, ficha, comparação e fila | Seção 3.5 |
| 7 | Simulação | Simular perda de pacotes subindo e ver o efeito no risco | Base para Gêmeo Digital |

### 4.3 Sequência de desenvolvimento

| Semana | Foco | Entrega parcial |
|---|---|---|
| 1 | Dados e base | Modelo de dados + gerador de telemetria simulada |
| 2 | Regras | Indicadores + diagnóstico + priorização testados com os dados da Sprint 01 |
| 3 | Painel | Mapa GIS + ranking + ficha + fila |
| 4 | Simulação e testes | Cenário de degradação + testes com usuários do CCO + ajustes |

### 4.4 Tecnologias sugeridas

| Camada | Tecnologia sugerida | Por que |
|---|---|---|
| Linguagem | Python | Facilita indicadores, regras e protótipo rápido |
| Front-end / Painel | Streamlit ou React + Leaflet / Mapbox | Mapa GIS rápido e painel interativo |
| Back-end / API | FastAPI | API simples para ingestão e consulta |
| Base de dados | PostgreSQL + TimescaleDB ou SQLite para MVP | Série temporal + cadastro no mesmo lugar |
| Simulação | Gerador em Python com cenários parametrizáveis | Reproduz degradação como a do CFTV-014 |
| Visualização 3D (Sprint 03) | Three.js / Cesium | Deixar para a Sprint 03, quando o MVP estiver validado |

### 4.5 Critérios de sucesso e riscos

**Sucesso na Sprint 02:** piloto mostra condição e tendência em tempo real; ficha explica a recomendação; simulação muda o risco de forma coerente; usuário do CCO consegue dizer qual ativo atender primeiro em menos de 1 minuto.

**Riscos:** dados simulados muito simples (mitigar com cenários baseados nos dados da Sprint 01); escopo crescer (mitigar mantendo 1 ativo piloto); painel bonito mas sem rastreabilidade (mitigar mantendo a ficha sempre visível).

---

## Referências

Todas as fontes abaixo foram verificadas em 30/11/2026.

[1] FIAP / MOTIVA. Apresentação Kickoff Motiva 1CCON Agosto 2026. APRESENTACAO_KICKOFF_MOTIVA_1CCON_AGOSTO_26.pdf (21 slides). Documento interno fornecido em aula. Disponível em: https://fiapcom.sharepoint.com/:f:/s/msteams_a40347/IgARvoeWxuf9SII2utYY9yLxATTHOpkSM3fQsxe1dzBLsUI?e=MraFM2 . Acesso em: 30/11/2026. Fonte de contexto para os números da Motiva, as 3 sprints e a pergunta final do Gêmeo Digital.

[2] MOTIVA. Motiva Group - Structure. Disponível em: https://www.motiva.com.br/en/motiva/structure/ . Acesso em: 30/11/2026. Usado para confirmar estrutura da Motiva e 4.698 km de rodovias pedagiadas informados no site oficial.

[3] IMPLY. Eixo SP Highway Concessionaire modernizes with Imply VMS. Disponível em: https://imply.com/engb/concessionaria-de-rodovias-eixo-sp-increases-the-offer-of-technology-through-vms-imply/ . Acesso em: 30/11/2026. Confirma Eixo SP com mais de 1.200 km, 12 rodovias e 62 municípios.

[4] INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. ISO 55000:2024 - Asset management — Vocabulary, overview and principles. Disponível em: https://www.iso.org/standard/83053.html . Acesso em: 30/11/2026. Base para gestão de ativos, vocabulário e princípios.

[5] INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. ISO 13374-1:2003 - Condition monitoring and diagnostics of machines — Data processing, communication and presentation — Part 1: General guidelines. Disponível em: https://www.iso.org/standard/21832.html . Acesso em: 30/11/2026. Base para processamento, comunicação e apresentação de dados de monitoramento de condição.

[6] ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. ABNT NBR 5462:1994 - Confiabilidade e mantenabilidade - Terminologia. Ficha catalogada em: https://www.dinmedia.de/en/standard/abnt-nbr-5462/180706403 . Acesso em: 30/11/2026. Base para definições de confiabilidade, mantenabilidade, MTBF e MTTR e tipos de manutenção.

[7] FEDERAL HIGHWAY ADMINISTRATION (FHWA). Intelligent Transportation Systems (ITS). Disponível em: https://www.fhwa.dot.gov/ENVIRONMENT/air_quality/cmaq/reference/fhwa_cmaq-intelligent-transportation-systems-brochure.pdf . Acesso em: 30/11/2026. Definição de ITS como aplicação integrada de sensores, computadores, eletrônica e estratégias de gestão para melhorar segurança e eficiência.

[8] INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. ISO 23247 - Digital twin framework for manufacturing. Ver também: ISA. Digital Twin and Simulation: Replicating Industrial Systems. Disponível em: https://www.isa.org/intech-home/2022/august-2022/features/digital-twin-and-simulation-replicating-industrial . Acesso em: 30/11/2026. Definição usada: representação digital adequada de um elemento observável, com sincronização entre elemento e representação.

[9] ESRI. What is GIS? Geographic Information System Mapping Technology. Disponível em: https://www.esri.com/en-us/what-is-gis/overview . Acesso em: 30/11/2026. GIS conecta dados a mapa, integrando localização com informação descritiva.

[10] VAISALA. Road Weather Station RWS200. Disponível em: https://www.vaisala.com/en/products/weather-environmental-sensors/rws200-road-runway-weather-station-roads . Acesso em: 30/11/2026. Exemplo de estação meteorológica rodoviária (RWIS) com sensores de estado da pista, usado como referência para o SCA.

---
