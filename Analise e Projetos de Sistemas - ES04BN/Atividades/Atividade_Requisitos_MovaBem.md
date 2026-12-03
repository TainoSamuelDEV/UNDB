# Levantamento e Análise de Requisitos e Modelagem UML — Sistema MovaBem

**Docente:** Profa. Lady  
**Equipe:** Gabriel Ordonez, Taino Samuel, Higor Gabriel  

---

## Visão Geral e Abordagem Metodológica

A rede de academias **MovaBem** (composta por 5 unidades, aproximadamente 6.000 alunos ativos, 60 instrutores e cerca de 250 aulas coletivas semanais) enfrenta gargalos operacionais críticos decorrentes da fragmentação tecnológica: fichas cadastrais e de avaliação em papel, reservas de aulas coletivas via WhatsApp sem controle de lotação em tempo real, controle financeiro manual em planilhas eletrônicas e catracas biométricas operando de forma isolada.

Seguindo a sistematização da **Engenharia de Requisitos** (Estudo de Viabilidade → Levantamento → Negociação e Priorização → Análise e Modelagem → Escrita/Documentação) e o método **C.R.A.M.R.** (*Classes, Relacionamentos, Atributos, Métodos, Revisar*), este documento apresenta os **quatro entregáveis integrados e 100% rastreáveis entre si**:
1. **Parte 1:** Documento de Requisitos de Software (DRS);
2. **Parte 2:** Diagrama de Casos de Uso e Especificações Textuais;
3. **Parte 3:** Diagrama de Classes do Domínio;
4. **Parte 4:** Diagrama de Objetos (Retrato do Cenário da Aluna Carla Mendes).

---

## Parte 1 – Documento de Requisitos de Software (DRS)

### 1.1. Identificação dos Stakeholders

Conforme a definição do *SWEBOK (2004)*, requisitos expressam as necessidades de um *stakeholder* para atingir objetivos particulares. Abaixo estão mapeadas todas as partes interessadas do sistema **MovaBem**:

| Stakeholder | Tipo / Papel | Principais Responsabilidades e Expectativas no Sistema |
| :--- | :--- | :--- |
| **Aluno** | Usuário Primário (Web/Mobile) | Realizar matrícula on-line, escolher/alterar plano, pagar mensalidades (Pix/cartão), reservar/cancelar vagas em aulas coletivas, consultar ficha de treino e histórico de avaliações físicas, e solicitar trancamento/cancelamento. |
| **Instrutor** | Usuário Operacional (Web/Tablet/Mobile) | Visualizar lista de inscritos nas aulas coletivas, registrar presença dos alunos, cadastrar resultados de avaliações físicas e montar/atualizar fichas de treino digitais (eliminando o papel). |
| **Recepcionista** | Usuário Operacional (Web/Desktop) | Consultar rapidamente a situação cadastral, financeira e de frequência de qualquer aluno, realizar matrículas ou recebimentos presenciais e gerenciar a grade de aulas coletivas e salas da unidade em tela única. |
| **Equipe Financeira** | Usuário Administrativo (Web) | Acompanhar confirmações automáticas de pagamentos on-line, monitorar bloqueios automáticos de inadimplentes na catraca e emitir relatórios mensais de faturamento, inadimplência e cancelamentos por unidade. |
| **Gerente de Unidade** | Usuário Gerencial (Web) | Acompanhar indicadores estratégicos (KPIs) da unidade: taxa de ocupação das aulas coletivas, frequência dos alunos e taxa de evasão (*churn*). |
| **Administrador do Sistema** | Usuário Técnico / Gestor da Rede (Web) | Configurar unidades da rede, planos, regras padronizadas de multas/trancamento, além de gerenciar perfis de acesso e permissões (RBAC). |
| **Direção da MovaBem** | Cliente / Patrocinador | Centralizar processos das 5 unidades, eliminar filas e cobranças indevidas, padronizar regras de negócio, garantir conformidade com a LGPD e preparar a base de dados para futura aplicação de Inteligência Artificial. |
| **Sistema de Catraca** | Sistema Externo / Hardware | Dispositivo físico e controlador local já existente nas unidades que valida a biometria do aluno e consulta o sistema MovaBem para liberar ou bloquear a entrada conforme a situação financeira e as regras do plano. |
| **Serviço Externo de Pagamentos** | Sistema Externo (Gateway/API) | Processadora de pagamentos que gera cobranças Pix e processa transações de cartão de crédito/débito, notificando o sistema MovaBem automaticamente via *webhook*. |

---

### 1.2. Requisitos Funcionais (RF)

Adotando a estrutura formal padronizada da Engenharia de Requisitos:  
> **`O sistema deve {verbo + complemento + condição}`**, classificando cada sentença em **Entrada**, **Saída** ou **Mudança de Estado**.

| Código | Descrição do Requisito Funcional | Classe de Sentença | Stakeholder Principal |
| :--- | :--- | :--- | :--- |
| **RF01** | O sistema **deve** cadastrar a matrícula do aluno de forma on-line ou presencial, registrando seus dados pessoais, unidade de origem e plano contratado. | Entrada | Aluno / Recepcionista |
| **RF02** | O sistema **deve** permitir ao aluno escolher seu plano no ato da matrícula e alterar seu plano vigente quando solicitado pelo aplicativo ou portal web. | Mudança de Estado | Aluno |
| **RF03** | O sistema **deve** processar o pagamento de mensalidades via Pix ou cartão (integrado ao serviço externo) e registrar pagamentos presenciais (cartão, dinheiro ou Pix). | Entrada / Mudança de Estado | Aluno / Recepcionista / Serviço de Pagamentos |
| **RF04** | O sistema **deve** reservar e cancelar vagas em aulas coletivas para o aluno, quando houver vaga disponível na sala e a matrícula estiver ativa. | Mudança de Estado | Aluno |
| **RF05** | O sistema **deve** exibir ao aluno sua ficha de treino atual detalhada por exercícios e o histórico evolutivo de suas avaliações físicas diretamente pelo aplicativo. | Saída | Aluno |
| **RF06** | O sistema **deve** exibir a lista de alunos inscritos em cada turma de aula coletiva e registrar a presença ou falta informada pelo instrutor. | Entrada / Saída | Instrutor |
| **RF07** | O sistema **deve** permitir ao instrutor montar e atualizar fichas de treino digitais personalizadas com exercícios, séries, repetições e cargas para cada aluno. | Entrada / Mudança de Estado | Instrutor |
| **RF08** | O sistema **deve** registrar os dados das avaliações físicas do aluno (peso, percentual de gordura e medidas corporais) realizadas pelo instrutor. | Entrada | Instrutor |
| **RF09** | O sistema **deve** exibir rapidamente para a recepção a situação consolidada de qualquer aluno da rede (plano ativo, status de pagamentos e histórico de frequência). | Saída | Recepcionista |
| **RF10** | O sistema **deve** permitir à recepção gerenciar a grade de aulas coletivas, horários, instrutores alocados e salas de cada unidade em uma única tela. | Entrada / Mudança de Estado | Recepcionista |
| **RF11** | O sistema **deve** confirmar automaticamente a quitação das parcelas quando receber a notificação de aprovação do serviço externo de pagamentos. | Mudança de Estado | Equipe Financeira / Serviço de Pagamentos |
| **RF12** | O sistema **deve** transformar o acesso do aluno na catraca em bloqueado quando constar parcela vencida (inadimplência), matrícula trancada/cancelada ou tentativa de acesso a outra unidade em plano exclusivo de unidade única. | Mudança de Estado | Sistema de Catraca / Equipe Financeira |
| **RF13** | O sistema **deve** emitir relatórios financeiros mensais contendo o faturamento, a taxa de inadimplência e o total de cancelamentos agrupados por unidade. | Saída | Equipe Financeira |
| **RF14** | O sistema **deve** emitir painéis de indicadores gerenciais contendo a taxa de ocupação das aulas coletivas, a frequência dos alunos e o índice de evasão por unidade. | Saída | Gerente de Unidade |
| **RF15** | O sistema **deve** processar o trancamento ou o cancelamento da matrícula do aluno, aplicando automaticamente as regras padronizadas de multa e prazos em todas as unidades. | Mudança de Estado | Aluno / Recepcionista |
| **RF16** | O sistema **deve** autenticar os usuários e controlar as permissões de acesso por perfil (Aluno, Recepcionista, Instrutor, Gerente, Financeiro e Administrador). | Entrada / Saída | Administrador |
| **RF17** | O sistema **deve** identificar alunos com risco de cancelamento, sugerir treinos personalizados e recomendar melhores horários para novas turmas utilizando Inteligência Artificial *(evolução futura)*. | Saída | Gerente / Instrutor / Aluno |

---

### 1.3. Requisitos Não Funcionais (RNF) e Requisitos Inversos (RI)

Os **Requisitos Não Funcionais** colocam restrições mensuráveis de qualidade no sistema (velocidade, confiabilidade, segurança, portabilidade, facilidade de uso), enquanto os **Requisitos Inversos** expressam situações que **`O sistema não pode + [frase verbal]`** em hipótese alguma.

#### Requisitos Não Funcionais (Mensuráveis)

| Código | Propriedade | Descrição Mensurável do Requisito Não Funcional | Métrica / Referência |
| :--- | :--- | :--- | :--- |
| **RNF01** | **Velocidade (Desempenho)** | O sistema deve responder às consultas de situação do aluno na recepção e às validações de liberação de acesso na catraca em tempo real. | Tempo de resposta $\le$ 2 segundos em 95% das requisições. |
| **RNF02** | **Portabilidade e Compatibilidade** | O sistema deve funcionar de forma responsiva em computadores (navegadores Web modernos), tablets e smartphones (Android e iOS). | Compatibilidade com Chrome/Edge/Safari e telas de 4.7" a 27". |
| **RNF03** | **Segurança e Privacidade (LGPD)** | O sistema deve proteger os dados pessoais, biométricos e de avaliações físicas em conformidade com a Lei Geral de Proteção de Dados (Lei nº 13.709/2018), utilizando criptografia e registro de consentimento. | Criptografia TLS 1.3 em trânsito, AES-256 em repouso e log de auditoria 100% rastreável. |
| **RNF04** | **Segurança (Controle de Acesso)** | O sistema deve restringir funcionalidades mediante controle de acesso baseado em papéis (RBAC), garantindo que cada um dos 6 perfis acesse apenas suas telas autorizadas. | 0% de acesso cruzado não autorizado em testes de intrusão. |
| **RNF05** | **Interoperabilidade (Integração)** | O sistema deve integrar-se às catracas biométricas já existentes nas 5 unidades e a uma API externa de pagamentos (Pix e Cartão). | Confirmação de webhook Pix em até 10 segundos; comunicação local/API com catracas. |
| **RNF06** | **Confiabilidade e Disponibilidade** | O sistema deve operar com alta disponibilidade para atender as 5 unidades, 6.000 alunos ativos e 250 aulas semanais sem interrupção. | Disponibilidade (SLA) $\ge$ 99,5% no horário de funcionamento das academias. |
| **RNF07** | **Facilidade de Uso (Usabilidade)** | A tela única de gestão de grade e consulta da recepção deve permitir que um recepcionista realize consultas ou agendamentos com treinamento mínimo. | Tempo de aprendizado $\le$ 2 horas; conclusão de reserva pelo aluno em até 4 cliques. |

#### Requisitos Inversos (Restrições de Alcance Geral)

* **[RI01]** O sistema **não pode** liberar a entrada na catraca de um aluno que possua mensalidade em atraso (inadimplente) ou matrícula trancada/cancelada.
* **[RI02]** O sistema **não pode** permitir reservas em uma turma de aula coletiva além da capacidade máxima definida para a sala onde a aula ocorre.
* **[RI03]** O sistema **não pode** aplicar regras de multa ou trancamento divergentes entre unidades para um mesmo tipo de plano contratado.
* **[RI04]** O sistema **não pode** expor dados sensíveis de avaliações físicas de um aluno para outros alunos ou funcionários sem permissão específica (violação à LGPD).

---

### 1.4. Regras de Negócio (RN)

| Código | Regra de Negócio | Impacto na Modelagem (Casos de Uso / Classes) |
| :--- | :--- | :--- |
| **RN01** | **Modalidades e Periodicidade de Planos:** Os planos são ofertados nas periodicidades *Mensal*, *Trimestral*, *Semestral* ou *Anual*, e dividem-se em duas categorias de abrangência: **Unidade Única** (acesso restrito à unidade de matrícula) ou **Rede Completa** (acesso liberado às 5 unidades). | Atributos `periodicidade` e `acessoRedeCompleta` na classe `Plano`; validação em `UC18`. |
| **RN02** | **Limite Estrito de Vagas por Sala:** Cada turma de aula coletiva ocorre em uma sala específica e seu limite de vagas é determinado estritamente pela `capacidadeMaxima` daquela sala (ex.: Sala 2 comporta no máximo 20 alunos). | Multiplicidade `Sala (1) --- (0..*) TurmaAula` e método `vagasDisponiveis()` em `TurmaAula`. |
| **RN03** | **Bloqueio Automático por Inadimplência:** Caso uma parcela vença e não tenha pagamento confirmado, o status do pagamento passa a `ATRASADO`, a matrícula assume condição de restrição e o acesso na catraca é bloqueado automaticamente. | Enumerações `StatusPagamento` e `StatusMatricula`; método `verificarAcessoCatraca()`. |
| **RN04** | **Atuação Multiunidade de Instrutores:** Um instrutor pode atuar em uma ou mais unidades da rede MovaBem (relacionamento *muitos-para-muitos* / agregação entre `Unidade` e `Instrutor`). | Agregação `Unidade (1..*) <>--- (0..*) Instrutor`. |
| **RN05** | **Padronização de Cancelamento e Multa Contratual:** O trancamento e o cancelamento podem ser solicitados pelo aplicativo ou na recepção. Para planos com fidelidade (*Trimestral*, *Semestral*, *Anual*) cancelados antes do término da vigência, aplica-se multa percentual padronizada em toda a rede sobre as parcelas vincendas; planos *Mensais* não possuem multa rescisória. | Relacionamento `«extend»` entre `UC17 (Aplicar Multa)` e `UC12 (Trancar/Cancelar Matrícula)`. |
| **RN06** | **Política de Cancelamento de Reserva de Aula:** O aluno só pode reservar vagas se sua matrícula estiver `ATIVA`. Cancelamentos de reserva devem liberar a vaga imediatamente em tempo real para outros alunos. | Relacionamento `«include»` entre `UC03` e `UC16`; casos `UC03` e `UC04`. |

---

### 1.5. Restrições do Sistema

1. **Legado de Hardware (Catracas):** O sistema deve obrigatoriamente reutilizar e integrar-se às catracas biométricas já instaladas nas 5 unidades (não haverá troca do parque de catracas).
2. **Processamento Financeiro Externo:** O processamento de cartões e Pix deve ocorrer por meio de um serviço externo homologado (gateway de pagamentos).
3. **Conformidade Legal (LGPD):** O armazenamento e o tratamento de dados pessoais, biometria e medidas corporais estão restritos às exigências da Lei nº 13.709/2018.
4. **Plataformas Alvo:** A solução deve ser entregue em arquitetura Web e Mobile compatível com computadores, tablets e smartphones.

---

### 1.6. Premissas (Suposições Justificadas da Equipe)

Conforme exigido nas orientações da atividade, todas as suposições feitas pela equipe para suprir lacunas do relato inicial estão registradas abaixo:

* **PR01 (Parcelamento Recorrente de Planos):** Assumiu-se que planos de maior duração (como o *Trimestral Rede* do cenário da Parte 4) geram parcelas mensais sucessivas (1ª parcela no ato da matrícula, 2ª parcela com vencimento no mês seguinte, etc.), permitindo que uma matrícula esteja `ATIVA` enquanto a 1ª parcela está `PAGA` e a 2ª parcela ainda está `EM_ABERTO` (antes da data de vencimento).
* **PR02 (Biometria Sincronizada em Rede):** Assumiu-se que os leitores biométricos das catracas das 5 unidades utilizam tecnologia compatível capaz de validar o template biométrico (`biometriaHash`) centralizado no servidor do sistema MovaBem.
* **PR03 (Regra Padrão de Multa e Trancamento):** Assumiu-se como regra padrão unificada da rede que planos com fidelidade (Trimestral, Semestral, Anual) possuem multa rescisória de 20% sobre o saldo de parcelas restantes em caso de cancelamento antecipado, e direito a trancamento de até 30 dias.
* **PR04 (Antecedência para Reserva e No-Show):** Assumiu-se que o aluno pode cancelar uma reserva de aula coletiva pelo aplicativo até 1 hora antes do início da aula sem penalidade, liberando a vaga imediatamente.
* **PR05 (Estrutura da Ficha de Treino):** Assumiu-se que uma `FichaTreino` é composta por múltiplos itens de exercício (`ItemTreino`), onde cada item especifica o exercício, número de séries, repetições e carga recomendada.

---

### 1.7. Casos de Dúvida (Perguntas para a Próxima Reunião com o Cliente)

Para validar as premissas acima e eliminar ambiguidades em uma segunda rodada de elicitação de requisitos com a diretoria da MovaBem, a equipe elaborou as seguintes perguntas:

1. **Tolerância de Inadimplência na Catraca:** O bloqueio do aluno na catraca deve ocorrer imediatamente no 1º dia após o vencimento da parcela em aberto ou a MovaBem trabalha com uma margem de tolerância (ex.: 3 a 5 dias corridos após o vencimento)?
2. **Penalidade por Ausência (*No-Show*) em Aulas Coletivas:** Como hoje muitos alunos reservam pelo WhatsApp e faltam sem avisar, o novo sistema deve aplicar alguma restrição automática (ex.: suspensão do direito de reservar por 3 dias após 2 faltas não justificadas) e qual é o prazo limite antes da aula para cancelamento livre pelo app?
3. **Regras Exatas de Trancamento e Multa por Plano:** Qual é o percentual exato de multa por quebra de fidelidade nos planos Trimestral, Semestral e Anual, e quantos dias de trancamento cada plano permite por contrato?
4. **Modelo de Cobrança dos Planos Longos:** Nos planos Trimestral, Semestral e Anual, o aluno pode optar entre pagamento à vista com desconto, parcelamento no cartão de crédito (recorrência) ou pagamento mensal via Pix mês a mês?
5. **Agendamento de Avaliação Física:** No novo sistema, o próprio aluno poderá agendar horários vagos de avaliação física pelo aplicativo ou o agendamento continuará sendo marcado pelo instrutor/recepção no sistema?
6. **Especificação Técnica das Catracas:** Qual é o fabricante, modelo e protocolo de comunicação (SDK TCP/IP, API REST local ou banco de dados intermediário) das catracas atuais nas 5 unidades?

---

### 1.8. Priorização de Requisitos (Técnica MoSCoW)

Na etapa de **Negociação e Priorização**, define-se quais requisitos serão entregues em cada ciclo quando entregas parciais são necessárias:

| Categoria MoSCoW | Significado | Requisitos Alocados | Justificativa de Negócio |
| :--- | :--- | :--- | :--- |
| **M — Must Have** *(Obrigatório — MVP)* | Essencial para a primeira entrega; sem eles o sistema não resolve o problema central da MovaBem. | **RF01, RF03, RF04, RF09, RF11, RF12, RF16** *(+ RNF01, RNF03, RNF04, RNF05)* | Elimina imediatamente as fichas de papel na matrícula, o agendamento por WhatsApp, as aulas superlotadas e o acesso de inadimplentes na catraca. |
| **S — Should Have** *(Importante — Fase 2)* | Alta prioridade; agrega forte valor operacional, mas pode entrar logo após o núcleo transacional. | **RF02, RF05, RF06, RF07, RF08, RF10, RF15** *(+ RNF02, RNF06, RNF07)* | Digitaliza as fichas de treino e avaliações físicas dos 60 instrutores, unifica a tela de grade da recepção e padroniza trancamentos/cancelamentos. |
| **C — Could Have** *(Desejável — Fase 3)* | Melhorias gerenciais e analíticas que dependem do histórico acumulado nas fases anteriores. | **RF13, RF14** | Relatórios financeiros mensais consolidados por unidade e dashboards gerenciais de ocupação, frequência e evasão (*churn*). |
| **W — Won't Have (now)** *(Não terá agora — Futuro)* | Planejado estrategicamente para versões futuras após estabilização da base de dados. | **RF17** | Módulo de Inteligência Artificial para predição de risco de cancelamento, recomendação de treinos e sugestão de novos horários de turmas. |

---

## Parte 2 – Diagrama de Casos de Uso

### 2.1. Identificação de Atores, Casos de Uso e Rastreabilidade

Seguindo os princípios de modelagem do **Diagrama de Casos de Uso (UML)**:
* **Atores Humanos (6):** `Aluno`, `Instrutor`, `Equipe Financeira`, `Recepcionista`, `Gerente de Unidade` e `Administrador`.
* **Atores Externos — Sistemas/Hardware (2):** `Serviço Externo de Pagamentos` e `Sistema de Catraca` (posicionados fora da fronteira do sistema).
* **Generalização entre Atores:** Identificou-se herança de comportamentos na hierarquia administrativa da academia: o `Gerente de Unidade` herda do `Recepcionista` (podendo consultar situação de alunos, gerenciar grade de aulas e processar trancamentos em situações excepcionais, além de acompanhar indicadores da unidade), e o `Administrador` herda do `Gerente de Unidade` (acumulando visão gerencial e a administração global de perfis e planos).
* **Especialização de Casos de Uso:** O caso de uso `UC09 - Pagar Mensalidade` possui duas especializações (`Pagar via Pix` e `Pagar com Cartão`), pois representam variantes excludentes de um mesmo comportamento de pagamento em uma execução.

#### Tabela de Rastreabilidade (Casos de Uso $\leftrightarrow$ Requisitos Funcionais do DRS)

| Código UC | Nome do Caso de Uso | Requisito(s) Rastreável(is) | Ator(es) Envolvido(s) |
| :--- | :--- | :--- | :--- |
| **UC01** | Realizar Matrícula | **RF01** | Aluno, Recepcionista |
| **UC02** | Escolher e Alterar Plano | **RF02** | Aluno |
| **UC03** | Reservar Vaga em Aula Coletiva | **RF04** | Aluno |
| **UC04** | Cancelar Reserva de Aula Coletiva | **RF04** | Aluno |
| **UC05** | Consultar Ficha de Treino e Histórico de Avaliações | **RF05** | Aluno |
| **UC06** | Registrar Presença em Aula Coletiva | **RF06** | Instrutor |
| **UC07** | Gerenciar Ficha de Treino | **RF07** | Instrutor |
| **UC08** | Registrar Avaliação Física | **RF08** | Instrutor |
| **UC09** | Pagar Mensalidade *(especializado em Pix e Cartão)* | **RF03, RF11** | Aluno, Equipe Financeira, Serviço Externo de Pagamentos |
| **UC10** | Consultar Situação do Aluno | **RF09** | Recepcionista *(+ Gerente/Admin por herança)* |
| **UC11** | Gerenciar Grade de Aulas e Salas | **RF10** | Recepcionista *(+ Gerente/Admin por herança)* |
| **UC12** | Trancar ou Cancelar Matrícula | **RF15** | Aluno, Recepcionista |
| **UC13** | Acompanhar Indicadores da Unidade | **RF14** | Gerente de Unidade *(+ Admin por herança)* |
| **UC14** | Gerenciar Perfis, Unidades e Planos | **RF16** | Administrador |
| **UC15** | Emitir Relatórios Financeiros Mensais | **RF13** | Equipe Financeira |
| **UC16** | Validar Vagas e Situação da Matrícula | **RF04, RF12** | *(Caso incluído via `«include»` por UC03)* |
| **UC17** | Aplicar Multa Contratual | **RF15** | *(Caso extensor via `«extend»` de UC12)* |
| **UC18** | Validar Acesso na Catraca | **RF12** | Aluno, Sistema de Catraca |

---

### 2.2. Diagrama de Casos de Uso (UML)

![Diagrama de Casos de Uso - Sistema MovaBem](diagrams/parte2_casos_de_uso.png)

---

### 2.3. Justificativa dos Relacionamentos `«include»` e `«extend»`

Com base na especificação UML para relacionamentos avançados entre casos de uso:
1. **Relacionamento `«include»` (Inclusão — Dependência Obrigatória):**
   * **`UC03 (Reservar Vaga em Aula)` $\dashrightarrow$ `UC16 (Validar Vagas e Situação da Matrícula)`:** Toda vez que um aluno solicita reserva em uma aula coletiva, o sistema **obrigatoriamente** precisa verificar em tempo real se há vagas disponíveis na sala (`RN02`) e se a matrícula do aluno está ativa e adimplente (`RN06`). A seta tracejada parte do caso base (`UC03`) para o caso incluído (`UC16`).
   * **`UC01 (Realizar Matrícula)` $\dashrightarrow$ `UC09 (Pagar Mensalidade)`:** Para efetivar a matrícula on-line ou presencial, o fluxo **obrigatoriamente** inclui o processamento do pagamento da primeira mensalidade/parcela do plano escolhido.
2. **Relacionamento `«extend»` (Extensão — Comportamento Condicional/Opcional):**
   * **`UC17 (Aplicar Multa Contratual)` $\dashrightarrow$ `UC12 (Trancar/Cancelar Matrícula)`:** Durante o cancelamento de uma matrícula (`UC12`), a cobrança de multa rescisória **não ocorre sempre**; ela é um comportamento condicional que só é executado **se** o aluno possuir um plano com fidelidade vigente (*Trimestral*, *Semestral* ou *Anual*) sendo encerrado antes do prazo final (`RN05`). Se for um plano *Mensal* ou apenas um trancamento regular, `UC17` não é executado. Conforme a notação UML, a seta tracejada `«extend»` parte do caso extensor (`UC17`) em direção ao caso base (`UC12`).

---

### 2.4. Especificação Textual de 2 Casos de Uso

#### Especificação 01: `UC03 – Reservar Vaga em Aula Coletiva` [RF04]

| Campo | Descrição Detalhada |
| :--- | :--- |
| **Caso de Uso** | `UC03 – Reservar Vaga em Aula Coletiva` |
| **Rastreabilidade** | Requisito Funcional **RF04** e Regra de Negócio **RN02, RN06** |
| **Ator Principal** | `Aluno` |
| **Casos Relacionados** | Inclui obrigatoriamente `UC16 – Validar Vagas e Situação da Matrícula` (`«include»`). |
| **Pré-condições** | 1. O aluno deve estar autenticado no sistema Web ou aplicativo Mobile.<br>2. A grade de aulas coletivas da semana deve estar cadastrada e publicada. |
| **Pós-condições** | 1. Uma nova reserva com status `CONFIRMADA` é registrada e vinculada ao aluno e à turma.<br>2. O contador `totalReservasAtivas` da turma é incrementado em +1 em tempo real.<br>3. O nome do aluno passa a constar na lista de presença do instrutor daquela aula. |

**Fluxo Principal (Caminho Feliz):**
1. O `Aluno` acessa a opção "Aulas Coletivas" no aplicativo ou portal web e seleciona a unidade desejada (ex.: *Unidade Renascença*).
2. O sistema exibe a grade de turmas disponíveis com modalidade, dia da semana, horário, instrutor, sala e número de vagas restantes (ex.: *Spinning – Quinta-feira 19h – Instrutora Paula Rocha – Sala 2 – 18/20 vagas ocupadas*).
3. O `Aluno` seleciona a turma desejada e aciona o botão "Reservar Vaga".
4. O sistema executa o caso de uso incluído **`UC16 – Validar Vagas e Situação da Matrícula`**:
   * 4.1. Verifica que a matrícula do aluno está com status `ATIVA` e sem parcelas vencidas.
   * 4.2. Verifica que o plano do aluno permite acesso à unidade selecionada (`Unidade Única` correspondente ou `Rede Completa`).
   * 4.3. Verifica que o `totalReservasAtivas` da turma é menor que a `capacidadeMaxima` da sala ($18 < 20$) e que o aluno ainda não possui reserva naquela mesma turma.
5. O sistema cria o registro da `Reserva` com status `CONFIRMADA` e incrementa a ocupação da turma em tempo real.
6. O sistema exibe o comprovante digital da reserva ao `Aluno` e encerra o caso de uso.

**Fluxos Alternativos e de Exceção:**
* **FA01 – Turma com Lotação Máxima Atingida (No passo 4.3):**
  1. O sistema identifica que `totalReservasAtivas == capacidadeMaxima` da sala (ex.: $20/20$).
  2. O sistema bloqueia a reserva ([RI02]), exibe a mensagem *"Turma lotada para a capacidade da Sala"* e sugere outras turmas da mesma modalidade com vagas abertas. O caso de uso é encerrado sem criar reserva.
* **FA02 – Aluno com Matrícula Inadimplente ou Trancada (No passo 4.1):**
  1. O sistema identifica que o aluno possui parcela atrasada (`StatusMatricula.INADIMPLENTE`) ou matrícula `TRANCADA`.
  2. O sistema impede a reserva, informa o motivo ao aluno e exibe um atalho direto para o caso de uso `UC09 – Pagar Mensalidade`.
* **FA03 – Unidade Não Coberta pelo Plano do Aluno (No passo 4.2):**
  1. O aluno possui plano de *Unidade Única* (ex.: Unidade Cohama) e tenta reservar aula em outra unidade (ex.: Unidade Renascença).
  2. O sistema informa que o plano atual não cobre outra unidade (`RN01`) e oferece atalho para `UC02 – Escolher e Alterar Plano` (*upgrade* para plano Rede).
* **FA04 – Reserva Duplicada no Mesmo Horário (No passo 4.3):**
  1. O sistema detecta que o aluno já possui reserva ativa para a mesma turma ou para outra aula no mesmo dia e horário.
  2. O sistema exibe alerta de conflito de horário e cancela a operação.

---

#### Especificação 02: `UC09 – Pagar Mensalidade` [RF03, RF11, RF12]

| Campo | Descrição Detalhada |
| :--- | :--- |
| **Caso de Uso** | `UC09 – Pagar Mensalidade` |
| **Rastreabilidade** | Requisitos Funcionais **RF03, RF11, RF12** e Regra de Negócio **RN03** |
| **Atores Envolvidos** | **Primário:** `Aluno` (ou `Recepcionista` presencialmente)<br>**Secundário / Externo:** `Serviço Externo de Pagamentos` |
| **Pré-condições** | 1. O aluno deve possuir uma matrícula cadastrada com ao menos uma parcela no status `EM_ABERTO` ou `ATRASADO` (ou estar concluindo o `UC01 – Realizar Matrícula`). |
| **Pós-condições** | 1. O objeto `Pagamento` referente à parcela tem seu status atualizado para `PAGO`, registrando a `dataPagamento` e a `formaPagamento`.<br>2. Caso o aluno estivesse `INADIMPLENTE`, o status da matrícula retorna automaticamente para `ATIVA`, liberando imediatamente seu acesso nas catracas da rede. |

**Fluxo Principal (Pagamento On-line via Pix):**
1. O `Aluno` acessa a área "Financeiro / Mensalidades" no aplicativo ou sistema Web.
2. O sistema lista as parcelas vinculadas à matrícula do aluno, destacando o número da parcela, valor, data de vencimento e status (`PAGO`, `EM_ABERTO` ou `ATRASADO`).
3. O `Aluno` seleciona uma parcela `EM_ABERTO` (ou `ATRASADO`) e escolhe a modalidade especializada **`Pagar via Pix`**.
4. O sistema solicita ao `Serviço Externo de Pagamentos` a geração de uma cobrança Pix dinâmica com o valor exato da parcela.
5. O `Serviço Externo de Pagamentos` retorna o código *Pix Copia e Cola* e o *QR Code*, que são exibidos na tela do `Aluno`.
6. O `Aluno` realiza o pagamento no aplicativo do seu banco.
7. O `Serviço Externo de Pagamentos` processa a liquidação e envia uma notificação automática (*webhook*) de confirmação ao sistema MovaBem (**RF11**).
8. O sistema registra a `dataPagamento`, altera o status da parcela para `StatusPagamento.PAGO` e verifica se existem outras parcelas vencidas; não havendo, mantém ou restaura a matrícula para `StatusMatricula.ATIVA` (sincronizando a liberação com o controle de catracas — **RF12**).
9. O sistema disponibiliza o comprovante de pagamento ao `Aluno` e encerra o caso de uso.

**Fluxos Alternativos e de Exceção:**
* **FA01 – Pagamento On-line com Cartão de Crédito/Débito (No passo 3):**
  1. O `Aluno` escolhe a especialização **`Pagar com Cartão`** e informa os dados do cartão (ou seleciona cartão tokenizado).
  2. O sistema envia a transação ao `Serviço Externo de Pagamentos`.
  3. O serviço externo aprova a transação e o fluxo prossegue a partir do passo 8 do Fluxo Principal.
* **FA02 – Pagamento Recusado ou QR Code Pix Expirado (No passo 7):**
  1. O `Serviço Externo de Pagamentos` retorna erro de autorização (saldo/limite insuficiente) ou expiração do tempo do QR Code Pix (30 minutos).
  2. O sistema mantém o status da parcela como `EM_ABERTO` (ou `ATRASADO`), notifica o `Aluno` sobre a falha e permite gerar uma nova tentativa ou trocar a forma de pagamento.
* **FA03 – Pagamento Presencial na Recepção (No passo 1):**
  1. O `Aluno` comparece ao balcão da unidade e solicita o pagamento ao `Recepcionista` em dinheiro, cartão na maquininha física ou Pix.
  2. O `Recepcionista` localiza o aluno via `UC10`, recebe o valor e registra a baixa da parcela no sistema, que atualiza imediatamente a situação para `PAGO` e libera a catraca em tempo real.

---

## Parte 3 – Diagrama de Classes

### 3.1. Modelagem Estrutural pelo Método C.R.A.M.R.

Seguindo o método **C.R.A.M.R.** (*1 – Identificar as Classes; 2 – Relacionamentos; 3 – Atributos; 4 – Métodos; 5 – Revisar*), modelamos **13 classes de domínio** e **3 enumerações** (superando o mínimo exigido de 10 classes e 1 enumeração):

1. **`Pessoa` *(Classe Abstrata — Superclasse)*:** Centraliza atributos comuns (`# id`, `# nome`, `# cpf`, `# email`, `# telefone`) e operações de autenticação (`+ autenticar()`, `+ atualizarDados()`).
2. **`Aluno` *(Subclasse de Pessoa)*:** Especializa `Pessoa` com `- dataNascimento`, `- biometriaHash` e `- consentimentoLGPD`, além dos métodos de negócio do aluno (`+ realizarMatricula()`, `+ reservarAula()`, `+ consultarFichaTreino()`, `+ consultarHistoricoAvaliacoes()`).
3. **`Instrutor` *(Subclasse de Pessoa)*:** Especializa `Pessoa` com `- cref`, `- especialidade` e `- ativo`, provendo métodos para `+ registrarPresenca()`, `+ registrarAvaliacao()` e `+ elaborarFichaTreino()`.
4. **`Unidade`:** Representa cada uma das 5 academias da rede (`- id`, `- nome`, `- endereco`, `- cidade`).
5. **`Sala`:** Espaço físico dentro de uma unidade onde ocorrem as aulas coletivas (`- id`, `- numero`, `- nome`, `- capacidadeMaxima`).
6. **`Plano`:** Modelo comercial contratado (`- id`, `- nome`, `- periodicidade`, `- valorMensal`, `- acessoRedeCompleta`, `- multaPercentual`).
7. **`Matricula`:** Vínculo contratual entre o `Aluno`, o `Plano` e sua `Unidade` de origem (`- codigo`, `- dataInicio`, `- dataFim`, `- status: StatusMatricula`).
8. **`Pagamento`:** Representa cada parcela/mensalidade gerada pela matrícula (`- id`, `- numeroParcela`, `- valor`, `- dataVencimento`, `- dataPagamento`, `- formaPagamento: FormaPagamento`, `- status: StatusPagamento`).
9. **`TurmaAula`:** Turma de aula coletiva ofertada na grade semanal (`- id`, `- modalidade`, `- diaSemana`, `- horarioInicio`, `- totalReservasAtivas`).
10. **`Reserva`:** Classe associativa/transacional que registra a inscrição de um `Aluno` em uma `TurmaAula` (`- id`, `- dataHoraReserva`, `- status`, `- presencaConfirmada`). *`Reserva` foi modelada como uma classe própria (e não apenas uma linha de associação simples) porque possui atributos e ciclo de vida próprios (data/hora da solicitação, status e confirmação de presença).*
11. **`AvaliacaoFisica`:** Registro de exame antropométrico realizado por um `Instrutor` para um `Aluno` (`- id`, `- dataAvaliacao`, `- pesoKg`, `- percentualGordura`, `- medidasResumo`).
12. **`FichaTreino`:** Prescrição de treinamento elaborada por um `Instrutor` para um `Aluno` (`- id`, `- dataElaboracao`, `- objetivo`, `- ativa`).
13. **`ItemTreino`:** Exercício individual que compõe uma ficha de treino (`- ordem`, `- nomeExercicio`, `- series`, `- repeticoes`, `- cargaKg`).
14. **Enumerações (`«enumeration»`):** `StatusMatricula` (`ATIVA`, `INADIMPLENTE`, `TRANCADA`, `CANCELADA`), `StatusPagamento` (`EM_ABERTO`, `PAGO`, `ATRASADO`, `ESTORNADO`) e `FormaPagamento` (`PIX`, `CARTAO_CREDITO`, `CARTAO_DEBITO`, `DINHEIRO`).

---

### 3.2. Diagrama de Classes do Domínio (UML)

![Diagrama de Classes - Sistema MovaBem](diagrams/parte3_diagrama_classes.png)

---

### 3.3. Justificativa de Generalização (Herança), Agregação, Composição e Multiplicidades

Conforme os conceitos fundamentais de modelagem orientada a objetos na UML:

1. **Generalização / Herança (`Aluno` e `Instrutor` $\longrightarrow$ `Pessoa`):**
   * **Justificativa:** Tanto `Aluno` quanto `Instrutor` são pessoas físicas no domínio da academia que compartilham atributos cadastrais básicos (`id`, `nome`, `cpf`, `email`, `telefone`) e comportamentos de acesso ao sistema (`autenticar()`, `atualizarDados()`), mas possuem atributos e responsabilidades específicos (o `Aluno` possui biometria da catraca e realiza matrículas/reservas; o `Instrutor` possui registro no CREF, ministra aulas e elabora avaliações e fichas). A superclasse abstrata `Pessoa` evita duplicação de código e reflete fielmente a relação *"é um"*.
2. **Composição — Losango Preenchido (`Unidade 1` $\blacklozenge\!\!\!-\!\!-\!\!-$ `1..* Sala` e `FichaTreino 1` $\blacklozenge\!\!\!-\!\!-\!\!-$ `1..* ItemTreino`):**
   * **Justificativa:** A composição é a relação *todo-parte* forte onde a parte **não existe sem o todo** e pertence a **um único objeto todo** (tempo de vida coincidente).
     * Uma `Sala` física (ex.: *Sala 2 da Unidade Renascença*) só existe dentro de uma única `Unidade`; se a unidade deixar de existir, suas salas também deixam.
     * Da mesma forma, cada linha de prescrição (`ItemTreino`: *4x12 Agachamento com 40kg*) é parte exclusiva de uma `FichaTreino` específica; se a ficha for excluída, seus itens de prescrição são destruídos junto com ela.
3. **Agregação — Losango Vazado (`Unidade 1..*` $\lozenge\!\!\!-\!\!-\!\!-$ `0..* Instrutor`):**
   * **Justificativa:** A agregação representa uma relação *todo-parte* mais fraca onde as partes podem existir independentemente do todo e ser compartilhadas. Na MovaBem, o cliente informou que *"trabalham na rede cerca de 60 instrutores, que podem atuar em mais de uma unidade"* (`RN04`). Portanto, uma `Unidade` agrega `0..*` instrutores em seu corpo técnico, e um `Instrutor` atua em `1..*` unidades, existindo independentemente de uma unidade específica.
4. **Reflexo das Regras de Negócio nas Multiplicidades:**
   * `Matricula (1) --- gera --- (1..*) Pagamento`: Uma matrícula gera ao menos 1 pagamento (plano mensal) ou múltiplas parcelas (ex.: 3 parcelas no plano trimestral, conforme o cenário da Parte 4).
   * `Sala (1) --- sediada em --- (0..*) TurmaAula`: Cada turma de aula coletiva está vinculada a exatamente `1` sala física, permitindo validar o limite de vagas (`capacidadeMaxima`) contra o total de reservas (`RN02`).
   * `TurmaAula (1) --- para --- (0..*) Reserva` e `Aluno (1) --- realiza --- (0..*) Reserva`: Permite que uma turma receba várias reservas até o limite da sala e que o aluno reserve várias aulas ao longo do tempo.

---

## Parte 4 – Diagrama de Objetos

### 4.1. Análise do Cenário (Retrato do Sistema em um Determinado Momento)

> **Cenário proposto:** *"Na unidade Renascença, a aluna Carla Mendes possui uma matrícula ativa no plano Trimestral Rede, que dá acesso a todas as unidades. A primeira parcela do plano foi paga via Pix; a segunda está em aberto, com vencimento em 10/12/2026. Carla reservou uma vaga na aula de Spinning de quinta-feira, às 19h, ministrada pela instrutora Paula Rocha na Sala 2, que comporta 20 alunos e já possui 18 reservas. No dia 03/11/2026, Carla realizou uma avaliação física com o instrutor Rafael Lima, que também elaborou sua ficha de treino atual, composta por três exercícios."*

#### Verificação de Coerência e Registro de Ajustes no Diagrama de Classes

Para que o Diagrama de Classes da Parte 3 desse suporte integral e sem ambiguidades a todos os fatos deste cenário, foram garantidas e registradas as seguintes decisões estruturais no modelo de classes:
1. **Suporte a Múltiplas Parcelas por Matrícula (`1` para `1..*` entre `Matricula` e `Pagamento`):** O cenário informa que a matrícula no plano *Trimestral Rede* possui uma **1ª parcela paga via Pix** e uma **2ª parcela em aberto com vencimento em 10/12/2026**. Por isso, a classe `Pagamento` inclui o atributo `numeroParcela: Inteiro` e a enumeração `StatusPagamento` distingue claramente `PAGO` (parcela quitada), `EM_ABERTO` (parcela futura ainda dentro do prazo, que **não** bloqueia a matrícula) e `ATRASADO` (parcela vencida que gera inadimplência).
2. **Suporte a Instrutores Distintos para Aula Coletiva vs. Avaliação/Ficha de Treino:** No cenário, a instrutora **Paula Rocha** ministra a turma de Spinning (`instPaula : Instrutor`), enquanto o instrutor **Rafael Lima** realizou a avaliação física e elaborou a ficha de treino de Carla (`instRafael : Instrutor`). O Diagrama de Classes suporta isso perfeitamente por meio de associações independentes de `Instrutor` com `TurmaAula` (*ministra*), `AvaliacaoFisica` (*realiza*) e `FichaTreino` (*elabora*).
3. **Composição de Três Exercícios na Ficha de Treino:** Como a ficha de treino atual de Carla é composta por **três exercícios**, a relação `FichaTreino (1) *-- (1..*) ItemTreino` permite instanciar exatamente os três objetos `itemEx1`, `itemEx2` e `itemEx3` vinculados à instância `fichaAtualCarla`.

---

### 4.2. Diagrama de Objetos do Cenário (UML)

![Diagrama de Objetos - Cenário da Aluna Carla Mendes](diagrams/parte4_diagrama_objetos.png)

---

### 4.3. Catálogo de Objetos Instanciados e Validação de Multiplicidades

A tabela abaixo resume as **16 instâncias concretas (objetos)** representadas no diagrama acima, demonstrando total conformidade com os atributos e multiplicidades do Diagrama de Classes (Parte 3):

| Objeto (`nome : Classe`) | Valores dos Atributos Relevantes no Cenário | Vínculos (*Links*) Respeitando o Diagrama de Classes |
| :--- | :--- | :--- |
| **`carla : Aluno`** | `id = 1042`, `nome = "Carla Mendes"`, `consentimentoLGPD = true` | Vinculada a `matCarla` (`1..*`), `resSpinning` (`0..*`), `avalCarlaNov` (`0..*`) e `fichaAtualCarla` (`0..*`). |
| **`unidRenascenca : Unidade`** | `id = 1`, `nome = "Unidade Renascença"`, `cidade = "São Luís - MA"` | Vinculada a `matCarla`, compõe `sala2` (`1..*`) e agrega `instPaula` e `instRafael`. |
| **`planoTrimRede : Plano`** | `id = 3`, `nome = "Trimestral Rede"`, `periodicidade = "TRIMESTRAL"`, `acessoRedeCompleta = true` | Vinculado a `matCarla` (multiplicidade `1` no lado do plano). |
| **`matCarla : Matricula`** | `codigo = "MAT-2026-1042"`, `status = StatusMatricula.ATIVA` | Pertence a `carla` (`1`), vinculada a `unidRenascenca` (`1`), contrata `planoTrimRede` (`1`) e gera `pagParcela1` e `pagParcela2` (`1..*`). |
| **`pagParcela1 : Pagamento`** | `numeroParcela = 1`, `formaPagamento = PIX`, `status = StatusPagamento.PAGO` | Vinculado exclusivamente à matrícula `matCarla` (`1`). |
| **`pagParcela2 : Pagamento`** | `numeroParcela = 2`, `dataVencimento = "10/12/2026"`, `status = StatusPagamento.EM_ABERTO` | Vinculado exclusivamente à matrícula `matCarla` (`1`). |
| **`sala2 : Sala`** | `numero = 2`, `nome = "Sala 2 - Spinning"`, `capacidadeMaxima = 20` | Parte integrante (*composição*) de `unidRenascenca` (`1`) e sedia `aulaSpinningQui` (`0..*`). |
| **`instPaula : Instrutor`** | `id = 204`, `nome = "Paula Rocha"`, `especialidade = "Spinning / Ciclismo"` | Atua em `unidRenascenca` (`1..*`) e ministra `aulaSpinningQui` (`0..*`). |
| **`aulaSpinningQui : TurmaAula`** | `modalidade = "Spinning"`, `diaSemana = "Quinta-feira"`, `horarioInicio = "19:00"`, `totalReservasAtivas = 18` | Sediada em `sala2` (`1`), ministrada por `instPaula` (`1`) e recebe `resSpinning` (`0..*`, com $18 \le 20$). |
| **`resSpinning : Reserva`** | `id = 5501`, `status = "CONFIRMADA"`, `presencaConfirmada = false` | Realizada por `carla` (`1`) para a turma `aulaSpinningQui` (`1`). |
| **`instRafael : Instrutor`** | `id = 209`, `nome = "Rafael Lima"`, `especialidade = "Musculação e Avaliação"` | Atua em `unidRenascenca` (`1..*`), realizou `avalCarlaNov` e elaborou `fichaAtualCarla`. |
| **`avalCarlaNov : AvaliacaoFisica`** | `dataAvaliacao = "03/11/2026"`, `pesoKg = 62.5`, `percentualGordura = 21.4` | Pertence à aluna `carla` (`1`) e foi realizada por `instRafael` (`1`). |
| **`fichaAtualCarla : FichaTreino`** | `dataElaboracao = "03/11/2026"`, `objetivo = "Hipertrofia e Condicionamento"`, `ativa = true` | Pertence a `carla` (`1`), elaborada por `instRafael` (`1`) e composta por 3 objetos `ItemTreino`. |
| **`itemEx1 : ItemTreino`** | `ordem = 1`, `nomeExercicio = "Agachamento Livre"`, `series = 4`, `repeticoes = "10 a 12"`, `cargaKg = 40.0` | Parte exclusiva (*composição*) de `fichaAtualCarla` (`1`). |
| **`itemEx2 : ItemTreino`** | `ordem = 2`, `nomeExercicio = "Leg Press 45°"`, `series = 4`, `repeticoes = "12"`, `cargaKg = 120.0` | Parte exclusiva (*composição*) de `fichaAtualCarla` (`1`). |
| **`itemEx3 : ItemTreino`** | `ordem = 3`, `nomeExercicio = "Cadeira Extensora"`, `series = 3`, `repeticoes = "15"`, `cargaKg = 35.0` | Parte exclusiva (*composição*) de `fichaAtualCarla` (`1`). |

---

## Roteiro Didático de Apresentação (8 a 10 minutos — Dinâmico e Engajador)

Para que a equipe (**Gabriel Ordonez, Taino Samuel e Higor Gabriel**) faça uma apresentação memorável, direta ao ponto e sem cansar a turma, recomendamos dividir a fala em **3 blocos conectados pela história da aluna Carla Mendes**:

### Bloco 1 — O Caos Atual vs. A Solução MovaBem (2,5 min — *Responsável sugerido: Gabriel Ordonez*)
* **Gancho de abertura (30s):** *"Imaginem chegar para treinar às 19h na unidade Renascença, descobrir que a aula de Spinning lotou porque anotaram errado no WhatsApp, que sua ficha de papel sumiu, e enquanto isso quem está com a mensalidade atrasada entra normalmente pela catraca. Esse é o cenário atual da rede MovaBem (5 unidades e 6.000 alunos)."*
* **Conexão com a Engenharia de Requisitos (1 min):** Mostrar no slide de Requisitos como transformamos essas dores em **17 Requisitos Funcionais** usando a estrutura formal (`O sistema deve {verbo + complemento + condição}`), **7 Requisitos Não Funcionais mensuráveis** (catraca respondendo em $\le 2\text{s}$, conformidade LGPD) e **4 Requisitos Inversos** (`O sistema não pode liberar catraca para inadimplente`).
* **Negociação MoSCoW e Visão Crítica (1 min):** Destacar na matriz MoSCoW o que é MVP (*Must Have*: matrícula, pagamento Pix/cartão, reserva em tempo real e integração com catraca) e o que é futuro (*Won't Have now*: IA para evasão), citando 2 dúvidas estratégicas que levantaríamos com o cliente (tolerância de atraso e penalidade por *no-show*).

### Bloco 2 — Visão Externa: Quem Usa e Como Interage (3 min — *Responsável sugerido: Taino Samuel*)
* **Diagrama de Casos de Uso (1,5 min):** Apontar a fronteira do sistema com os **18 casos de uso rastreados aos RFs** (`[RF01]` a `[RF16]`), os 6 atores humanos e os 2 sistemas externos (`Sistema de Catraca` e `Serviço Externo de Pagamentos`).
* **Destaques da Modelagem de Casos de Uso (1,5 min):**
  * Mostrar a **Generalização de Atores**: `Gerente` herda de `Recepcionista`, e `Administrador` herda de `Gerente`.
  * Explicar a diferença prática de **`«include»` vs. `«extend»` vs. Especialização**:
    * Ao reservar aula (`UC03`), validar vagas e situação da matrícula (`UC16`) é obrigatório $\rightarrow$ **`«include»`**.
    * Ao cancelar matrícula (`UC12`), cobrar multa (`UC17`) só ocorre se houver fidelidade ativa $\rightarrow$ **`«extend»`**.
    * Ao pagar mensalidade (`UC09`), escolher `Pagar via Pix` ou `Pagar com Cartão` são variantes excludentes $\rightarrow$ **Especialização**.

### Bloco 3 — Visão Interna: Das Classes ao Retrato Vivo da Aluna Carla (3 min — *Responsável sugerido: Higor Gabriel*)
* **Diagrama de Classes com C.R.A.M.R. (1,5 min):** Mostrar como aplicamos o método **C.R.A.M.R.** para estruturar as **13 classes e 3 enumerações**:
  * **Herança:** `Aluno` e `Instrutor` herdam da classe abstrata `Pessoa`.
  * **Composição (losango fechado):** `Unidade` $\blacklozenge\!\!\!-\!\!-$ `Sala` (a Sala 2 não existe sem a Unidade Renascença) e `FichaTreino` $\blacklozenge\!\!\!-\!\!-$ `ItemTreino`.
  * **Agregação (losango aberto):** `Unidade` $\lozenge\!\!\!-\!\!-$ `Instrutor` (os 60 instrutores podem atuar em mais de uma unidade).
* **O Grande Fechamento — Diagrama de Objetos da Carla Mendes (1,5 min):** Mostrar como todas as 4 partes se provam coerentes no retrato de objetos:
  * A aluna `carla : Aluno` na `unidRenascenca : Unidade` com `matCarla : Matricula` (`ATIVA`) no `planoTrimRede : Plano`.
  * As duas parcelas (`pagParcela1` `PAGA` via `PIX` e `pagParcela2` `EM_ABERTO` para `10/12/2026`).
  * A reserva `resSpinning` na `aulaSpinningQui` (`18/20` vagas na `sala2`) com a instrutora `instPaula`.
  * E a avaliação física `avalCarlaNov` (`03/11/2026`) + `fichaAtualCarla` com os 3 exercícios (`itemEx1`, `itemEx2`, `itemEx3`) prescritos pelo instrutor `instRafael`.
