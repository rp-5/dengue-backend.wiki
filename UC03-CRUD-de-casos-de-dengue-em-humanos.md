**Nome**| CRUD de casos de dengue em humanos
:---:|:---|
**Descrição** |Função para o registrar, editar, ver e excluir registro de casos de dengue em humanos|
**Atores** | Agente/Secretário/Administrador |
**Prioridade** | Essencial |
**Requisitos não-funcionais associados:** | RNF01, RNF02, RNF03, RNF04 |
**Pré-condições:** | Estar logado no sistema |
**Pós-condições:** | Registrar, editar, ver ou excluir um registro|
**Fluxo de eventos:**
**Fluxo principal:**| 1. Agente clica em registrar infestação em humanos 2. Preenche os campos: Nome, Idade, Endereço, Complemento, Sintomas, Gravidade do infectado e o seu status (por exemplo: Suspeito). 3. Clica em registrar infestação. |
**Fluxo alternativo 1:**| 1. Agente/Secretário clica em consultar registros de dengue em humanos 2. Sistema exibe uma lista com os registros |
**Fluxo alternativo 2:**| 1. Agente/Secretário clica em consultar registros de dengue em humanos 2. Sistema exibe uma lista com os registros 3. Agente seleciona registro que deseja fazer a edição. 3. Muda os campos que deseja. 4. Clica em Atualizar 5. Sistema atualiza os dados. |
**Fluxo alternativo 3:**| 1. Administrador clica em consultar registros de dengue em humanos 2. Sistema exibe uma lista com os registros 3. Administrador seleciona registro que deseja excluir. 4. Administrador clica em excluir.  5. Sistema deleta o registro. |
**Fluxo de exceção 1:**|1. Agente clica em registrar infestação em humanos 2. Deixa de preencher qualquer um dos campos. 3. Clica em registar. 4. Sistema informa que todos os campos são obrigatórios. |

* [Home](https://github.com/rp-5/dengue/wiki)
* [Requisitos Funcionais](https://github.com/rp-5/dengue/wiki/Requisitos-Funcionais)
* [Requisitos Não Funcionais](https://github.com/rp-5/dengue/wiki/Requisitos-Não-Funcionais)