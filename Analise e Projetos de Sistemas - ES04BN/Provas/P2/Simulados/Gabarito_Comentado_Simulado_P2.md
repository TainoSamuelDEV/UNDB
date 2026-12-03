# GABARITO OFICIAL COMENTADO & GUIA DE ESTUDOS — SIMULADO P2
**Componente Curricular:** Análise e Projetos de Sistemas  
**Curso:** Engenharia de Software / Ciência da Computação — UNDB  
**Docente:** Prof.ª Ms. Lady Débora Ferreira da Silva  
**Coordenação:** Prof. João Vitor Rego Muniz (Escola de Tecnologia — UNDB)  
**Turma:** ES04BN | **Turno:** Noturno | **Período:** 2026.2

---

## 1. QUADRO RESUMO DE RESPOSTAS (FOLHA DE RESPOSTAS)

| Questão | Habilidade | Tema Principal | Pontuação | Resposta Correta |
| :---: | :---: | :--- | :---: | :---: |
| **1** | HTE01 | Diagrama de Casos de Uso | 1,0 ponto | **C** |
| **2** | HTE02 | Diagrama de Atividades | 1,0 ponto | **A** |
| **3** | HTE03 | Diagrama de Classes (Relacionamentos) | 1,0 ponto | **D** |
| **4** | HTE04 | Diagrama de Objetos | 1,0 ponto | **B** |
| **5** | HTE01 / HTE03 | Especificação de Casos de Uso & C.R.A.M.R. | 1,0 ponto | **E** |
| **6** | HTE01–HTE04 | Estudo de Caso Integrador (PBL + Auditoria UML) | 1,0 ponto | Parecer Técnico Estruturado (Itens A, B e C) |
| **TOTAL** | — | — | **6,0 pontos** | — |

---

## 2. COMENTÁRIOS DETALHADOS E JUSTIFICATIVAS PADRÃO UNDB

### QUESTÃO 1: HTE01 (1,0 ponto)
* **Alternativa Correta:** **(c)**
* **Justificativa Técnica Padrão UNDB:**
  1. **Identificação de Atores e Fronteira do Sistema:** Na UML, atores representam papéis desempenhados por entidades externas (pessoas, outros softwares ou dispositivos) que **interagem diretamente** com o sistema. Por isso:
     - O **cidadão presencial** no balcão **não é ator**, pois ele entrega o documento ao recepcionista e não opera o sistema (analogia direta ao caso do cliente da Loja de CDs visto na Aula 11).
     - **Recepcionista**, **Paciente Online** e **Gateway Financeiro** (sistema externo) são atores válidos e ficam **fora** do retângulo da fronteira do sistema.
  2. **Sentido das Setas (`<<include>>` vs. `<<extend>>`):**
     - **`<<include>>`** indica dependência obrigatória: a seta pontilhada parte do **caso de uso base** (`Solicitar Consulta`) para o **caso incluído** (`Autenticar Usuário`).
     - **`<<extend>>`** indica comportamento opcional/condicional: a seta pontilhada parte do **caso extensor** (`Aplicar Cupom de Desconto`) para o **caso base** (`Solicitar Consulta`).
  3. **Especialização de Casos de Uso:** Quando existem variantes **excludentes** de um mesmo comportamento (`Pagar com PIX` ou `Pagar com Cartão`, onde o usuário escolhe um ou outro), aplica-se **especialização** (seta de herança apontando dos casos filhos para o caso pai `Processar Pagamento`), e não `<<extend>>` (que acrescenta algo opcional sem substituir o caso base) nem `<<include>>`.
* **Análise das Alternativas Incorretas:**
  * *(a)* Erra duplamente: coloca o cidadão passivo como ator e exclui indevidamente o `Gateway Financeiro` (sistemas externos que trocam dados com o software são atores).
  * *(b)* Inverte a direção de ambas as setas (`<<include>>` e `<<extend>>`).
  * *(d)* Usa `<<include>>` para variantes excludentes, o que obrigaria a execução de todas as formas de pagamento simultaneamente em vez de especializá-las.
  * *(e)* Posiciona atores humanos dentro da fronteira do sistema; na UML, **todos** os atores ficam fora da fronteira (o retângulo envolve apenas os casos de uso do sistema).

---

### QUESTÃO 2: HTE02 (1,0 ponto)
* **Alternativa Correta:** **(a) Apenas I e II.**
* **Justificativa Técnica Padrão UNDB:**
  * **Assertiva I (Verdadeira):** O Diagrama de Atividades é comportamental e orientado a fluxos de controle. Todo diagrama possui um nó inicial e ao menos um nó final (podendo existir múltiplos nós finais para encerrar caminhos alternativos, como pagamento recusado vs. pedido despachado). As raias (*swimlanes*) organizam responsabilidades entre atores, objetos ou componentes.
  * **Assertiva II (Verdadeira):** A barra de **Fork** (uma entrada, múltiplas saídas) dispara atividades concorrentes em paralelo (`Separar Itens` e `Emitir Nota Fiscal`). A barra de **Join** (múltiplas entradas, uma saída) atua como barreira de sincronização, aguardando o término de **todos** os fluxos paralelos antes de prosseguir para `Despachar Pedido`.
  * **Assertiva III (Falsa):** O losango de **Merge** (mesclagem) reúne caminhos **alternativos** mutuamente exclusivos (oriundos de uma decisão), deixando o fluxo continuar assim que qualquer um dos caminhos chegar; ele **não sincroniza** fluxos paralelos como o *Join*. Confundir *Merge* com *Join* é erro grave de semântica UML.
  * **Assertiva IV (Falsa):** O Diagrama de Atividades pertence ao grupo dos diagramas **comportamentais** (e não estruturais), sendo amplamente indicado justamente para modelar processos de negócio, especificar operações e detalhar algoritmos complexos.

---

### QUESTÃO 3: HTE03 (1,0 ponto)
* **Alternativa Correta:** **(d) 3 - 5 - 2 - 4 - 1.**
* **Justificativa Técnica Padrão UNDB (Associação dos Pares):**
  1. **(3) Composição:** Forma forte de agregação (todo-parte) em que a parte pertence exclusivamente a um único todo e compartilha seu ciclo de vida (destruído o todo, destroem-se as partes). Notação: linha sólida com **losango preenchido** no lado do todo (`Casa` ◆— `Cômodo`).
  2. **(5) Dependência:** Relacionamento fraco e temporário no qual uma classe usa outra apenas momentaneamente para executar um serviço/método, sem vínculo estrutural permanente. Notação: **seta tracejada** (`Sistema` - - -> `Impressora`).
  3. **(2) Agregação:** Relação todo-parte mais branda, na qual as partes podem existir de maneira independente do todo. Notação: linha sólida com **losango vazado** no lado do todo (`Departamento` ◇— `Professor`).
  4. **(4) Generalização (Herança):** Relação em que uma superclasse compartilha atributos e métodos com subclasses especializadas. Notação: linha sólida com **triângulo vazado** apontando para a superclasse (`Carro` —▷ `Veículo`).
  5. **(1) Associação Simples:** Ligação estrutural genérica entre classes, podendo conter nome, sentido de leitura e multiplicidades (`1`, `0..1`, `1..*`, `0..*`, `m..n`). Notação: **linha sólida simples** (`Cliente` — `ContaBancaria`).

---

### QUESTÃO 4: HTE04 (1,0 ponto)
* **Alternativa Correta:** **(b) V - V - F - V - F.**
* **Justificativa Técnica Padrão UNDB:**
  * **Item 1 (V):** O Diagrama de Objetos é um diagrama estrutural da UML que retrata um *snapshot* (retrato instantâneo) dos objetos concretos em memória, com os valores de seus atributos e seus *links* em um momento específico da execução.
  * **Item 2 (V):** Na notação UML do Diagrama de Objetos, o título no compartimento superior é **sublinhado** no formato `nomeObjeto : NomeClasse` (ou `: NomeClasse` para instância anônima), e o segundo compartimento traz pares `atributo = valor`.
  * **Item 3 (F):** No Diagrama de Objetos **não se exibe** o compartimento de métodos/operações (pois métodos pertencem à definição da classe no Diagrama de Classes) e **não se escrevem multiplicidades** (`1`, `0..*`) nos *links* entre objetos (os *links* são ligações concretas entre instâncias que já satisfazem as regras do Diagrama de Classes).
  * **Item 4 (V):** Pelo Diagrama de Classes fornecido, cada `Reserva` associa-se a `1` `Aluno` e a `1` `Sala`. Logo, uma instância `r1 : Reserva` deve ligar-se a exatamente uma instância de `Aluno` e a exatamente uma instância de `Sala`.
  * **Item 5 (F):** A ligação entre `Predio` e `Sala` é uma **Composição** (losango preenchido em `Predio`). Na composição, o tempo de vida das partes coincide com o do todo: se `p1 : Predio` for destruído, `s1 : Sala` e `s2 : Sala` deixam de existir com ele, não podendo sobreviver independentemente para serem transferidas a `p2 : Predio`.

---

### QUESTÃO 5: HTE01 / HTE03 (1,0 ponto)
* **Alternativa Correta:** **(e)**
* **Justificativa Técnica Padrão UNDB:**
  * Na especificação de casos de uso: o **Fluxo Principal** descreve o caminho feliz/normal sem erros; o **Fluxo Alternativo (`FA1`)** descreve uma escolha alternativa válida do ator para alcançar seu objetivo (pagamento em dinheiro por Cliente Fiel); e o **Fluxo de Exceção (`FE1`)** trata falhas ou eventos inesperados (cartão recusado).
  * No Diagrama de Classes (método C.R.A.M.R.), uma relação como `Reserva` torna-se uma **classe** quando possui atributos próprios relevantes ao domínio (`id`, `dataSolicitacao`, `horarioInicio`, `status`), enquanto `status` permanece como atributo (e não vira uma classe isolada) por representar apenas um conjunto finito de valores possíveis.
* **Análise das Alternativas Incorretas:**
  * *(a)* Inverte os conceitos: o caso de uso **Essencial** é independente de tecnologia (não cita botões HTML ou bancos), enquanto o caso de uso **Real** menciona detalhes tecnológicos/interface.
  * *(b)* Inverte `FA1` (que é Fluxo Alternativo) com `FE1` (que é Fluxo de Exceção).
  * *(c)* Inverte **Pré-condições** (o que deve ser verdadeiro *antes* de o caso de uso iniciar) com **Pós-condições** (estado do sistema *após* a conclusão), além de confundir fórmula matemática (Regra de Negócio) com pós-condição.
  * *(d)* Contraria a regra de modelagem de domínio da Aula 14: `Reserva` deve virar classe justamente por ter atributos próprios, e `StatusReserva` não precisa virar classe por ser um conjunto finito de valores.

---

### QUESTÃO 6: HTE01 / HTE02 / HTE03 / HTE04 (1,0 ponto) — RESPOSTA PADRÃO ESPERADA (ESTUDO DE CASO PBL)

#### **ITEM A (0,30 ponto) — Auditoria do Diagrama de Casos de Uso**
1. **Os 3 erros do Artefato 1 e suas correções:**
   * **Erro 1 (`Visitante Presencial` como ator):** Quem apenas conversa presencialmente no balcão sem interagir com o software não é ator. **Correção:** Remover `Visitante Presencial` e associar `Consultar Acervo` apenas ao ator que opera o sistema (ex.: `Bibliotecário` ou `Usuário/Aluno` no portal).
   * **Erro 2 (Direção invertida do `<<extend>>`):** A seta partiu do caso base `Realizar Empréstimo` para `Aplicar Multa por Atraso`. **Correção:** Inverter a seta pontilhada `<<extend>>` para partir do caso extensor (`Aplicar Multa por Atraso`) apontando para o caso base (`Realizar Empréstimo`).
   * **Erro 3 (`Sistema Acadêmico` dentro da fronteira):** Todo ator (humano ou sistema externo) fica fora da fronteira do sistema modelado. **Correção:** Mover `Sistema Acadêmico` para fora do retângulo do sistema SERI, mantendo dentro apenas os casos de uso do SERI.
2. **Diferenciação conceitual:**
   * **`<<include>>`:** Comportamento obrigatório sempre executado pelo caso base (seta: Base `-->` Incluído).
   * **`<<extend>>`:** Comportamento opcional/condicional que estende o caso base em um ponto específico sem substituí-lo (seta: Extensor `-->` Base).
   * **Especialização:** Variantes mutuamente excludentes que herdam e especializam o comportamento de um caso de uso pai (seta de herança com triângulo vazado: Filho `—▷` Pai).

#### **ITEM B (0,35 ponto) — Correção do Diagrama de Atividades**
1. **Por que usar *Join* após uma *Decisão* é erro lógico:**
   * Uma **Decisão** libera a execução de **apenas um** dos dois ramos (`[exemplar danificado]` OU `[exemplar íntegro]`). Como a barra de **Join** exige que **todos** os fluxos de entrada sejam concluídos para liberar a saída, o diagrama ficaria bloqueado indefinidamente (*deadlock*), aguardando o ramo que nunca foi executado.
   * **Elemento correto:** Deve-se usar um losango de **Merge (Mesclagem)** para reunir caminhos alternativos sem sincronização.
2. **Estrutura corrigida do fluxo (com Raias, Decisão + Merge e Fork + Join):**
   * **Raias (*Swimlanes*):** Dividir o diagrama em duas raias: `Bibliotecário` e `Sistema SERI`.
   * **Fluxo corrigido:**
     1. `[Raia Bibliotecário]` Nó Inicial → `Receber e Conferir Exemplar`.
     2. `[Raia Sistema SERI]` **Decisão**:
        - `[exemplar danificado]` → `[Raia Bibliotecário]` `Registrar Ocorrência` → entra no **Merge**;
        - `[exemplar íntegro]` → vai direto para o **Merge**.
     3. Após o **Merge**, `[Raia Sistema SERI]` executa `Encerrar Devolução` (ou entra na barra de **Fork** após encerrar o registro).
     4. **Fork (Bifurcação)** divide o fluxo em paralelo para: `Atualizar Estoque` **e** `Emitir Comprovante` (executados simultaneamente na raia `Sistema SERI`).
     5. **Join (Junção)** sincroniza a conclusão de ambos os ramos paralelos → Nó Final (ou `[Raia Bibliotecário]` `Entregar Comprovante ao Aluno` → Nó Final).

#### **ITEM C (0,35 ponto) — Refatoração de Classes e Diagrama de Objetos Válido**
1. **Troca de Composição para Agregação (`Biblioteca` — `Exemplar`):**
   * **Justificativa:** Na **Composição** (losango preenchido), a parte não existe sem o todo e é destruída com ele. Como a regra da rede permite transferir os exemplares para outra biblioteca caso uma unidade feche, os objetos `Exemplar` têm existência independente do objeto `Biblioteca` específico.
   * **Notação:** Deve-se usar **Agregação**, representada por uma linha sólida com **losango vazado (sem preenchimento)** encostado na classe todo (`Biblioteca`).
2. **Os 3 erros no Diagrama de Objetos do júnior:**
   * **Erro 1 (Cabeçalho fora do padrão UML):** O objeto `Emprestimo` não possui nome de instância nem está sublinhado (deveria estar no formato sublinhado `emp01 : Emprestimo` ou `: Emprestimo`).
   * **Erro 2 (Compartimento de métodos presente):** O objeto exibe o método `+calcularMulta()`, o que não pertence à notação de Diagrama de Objetos (que mostra apenas identificação sublinhada e atributos com valores concretos).
   * **Erro 3 (Violação de multiplicidade):** O mesmo objeto `Emprestimo` (`codigo = 991`) está ligado simultaneamente a dois objetos `Aluno` (`a1 : Aluno` e `a2 : Aluno`), violando a multiplicidade `1` definida no Diagrama de Classes (cada empréstimo pertence a exatamente 1 aluno).
3. **Diagrama de Objetos Corrigido (Exemplo válido):**

```text
+--------------------+          +--------------------------+          +--------------------+
|    a1 : Aluno      |          |    emp01 : Emprestimo    |          |   ex01 : Exemplar  |
|  (sublinhado)      |          |       (sublinhado)       |          |    (sublinhado)    |
|--------------------|          |--------------------------|          |--------------------|
| matricula = "201"  |----------| codigo = 991             |----------| tombo = "EX-44"    |
+--------------------+          | data = "03/12/2026"      |          +--------------------+
                                +--------------------------+
```

```mermaid
classDiagram
    class a1["<u>a1 : Aluno</u>"] {
        matricula = "201"
    }
    class emp01["<u>emp01 : Emprestimo</u>"] {
        codigo = 991
        data = "03/12/2026"
    }
    class ex01["<u>ex01 : Exemplar</u>"] {
        tombo = "EX-44"
    }
    a1 -- emp01
    emp01 -- ex01
```

---

## 3. RESUMO DE REVISÃO RELÂMPAGO — PEGADINHAS CLÁSSICAS DA P2

| Diagrama UML | Categoria UML | O que modela / Foco | Elementos-Chave | Pegadinhas Mais Cobradas em Prova |
| :--- | :--- | :--- | :--- | :--- |
| **Casos de Uso** | Comportamental | Visão externa: **o quê** o sistema faz (requisitos funcionais) e quem interage com ele. | Atores (humanos e externos), Casos de Uso (verbo), Fronteira, Associação, `<<include>>`, `<<extend>>`, Especialização. | 1) Quem não toca no software **não é ator**.<br>2) `<<include>>` sai do **Base → Incluído**; `<<extend>>` sai do **Extensor → Base**.<br>3) Variantes excludentes usam **Especialização**, não `<<extend>>`.<br>4) Atores ficam **fora** da fronteira. |
| **Atividades** | Comportamental | Fluxo de controle passo a passo (processos de negócio, operações, algoritmos). | Nó Inicial, Ações, Transições, Decisão (`[guarda]`), *Merge*, *Fork*, *Join*, Raias (*Swimlanes*), Nós Finais. | 1) Confundir **Merge** (junta caminhos alternativos de decisão) com **Join** (sincroniza caminhos paralelos de um *Fork*).<br>2) Achar que só pode haver 1 nó final (podem haver vários).<br>3) Esquecer que ele é **comportamental**, não estrutural. |
| **Classes** | Estrutural | Estrutura estática do domínio: classes, atributos, métodos e relacionamentos. | Classes (substantivo singular), Atributos, Métodos, Multiplicidade (`1`, `0..1`, `1..*`, `0..*`), Associação, Agregação, Composição, Generalização, Dependência. | 1) **Agregação** (losango vazado: parte sobrevive sem o todo) vs. **Composição** (losango preenchido: parte morre com o todo).<br>2) **Dependência** é seta tracejada temporária.<br>3) Associação com atributos próprios (ex.: `Reserva`) vira **classe**; lista fixa de valores (`status`) fica como atributo. |
| **Objetos** | Estrutural | *Snapshot* (retrato instantâneo) de instâncias concretas em tempo de execução. | Retângulo com `<u>obj : Classe</u>`, atributos com valores reais (`nome = "Ana"`), *links* (sem multiplicidade). | 1) Esquecer o **sublinhado** no nome `objeto : Classe`.<br>2) Colocar **métodos** ou **multiplicidades** (`0..*`) no diagrama de objetos (proibido).<br>3) Criar *links* que violam as multiplicidades ou regras de composição do Diagrama de Classes. |
