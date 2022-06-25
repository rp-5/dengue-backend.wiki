**Nome**| Registro da infestação em animais
:---:|:---|
**Descrição** | Função para registrar a infestação de doenças transmitidas por mosquitos em animais|
**Atores** | Agente |
**Prioridade** | Essencial |
**Requisitos não-funcionais associados:** | RNF01, RNF02, RNF03 |
**Pré-condições:** | Estar logado no sistema |
**Pós-condições:** | Registrar a infestação de doenças em animais|
**Fluxo de eventos:**
**Fluxo principal:**| 1. O agente clica em registrar infestação em animais. 2. O agente preenche os campos: nome do animal, endereço em que reside, o animal possui algum tipo de sintoma (sim ou não), quais os sintomas (caso a resposta anterior seja sim), o ambiente possui água parada (sim ou não), 3. O agente clica em registrar.|
**Fluxo de exceção 1:**| 2. O agente deixa de preencher algum dos campos. 3. Clica em registrar. 4. Sistema informa que os campos são obrigatórios e não conclui o registro.|

* [Home](https://github.com/rp-5/dengue/wiki)
* [Requisitos Funcionais](https://github.com/rp-5/dengue/wiki/Requisitos-Funcionais)
* [Requisitos Não Funcionais](https://github.com/rp-5/dengue/wiki/Requisitos-Não-Funcionais)