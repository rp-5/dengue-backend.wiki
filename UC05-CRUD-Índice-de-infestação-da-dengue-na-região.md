**Nome**| índice de infestação da Dengue na região
:---:|:---|
**Descrição** | Uma função simples que registra se a região possui foco de Dengue|
**Atores** | Agente/Secretário/Administrador |
**Prioridade** | Essencial |
**Requisitos não-funcionais associados:** | RNF01, RNF02, RNF03, RNF04 |
**Pré-condições:** | Estar logado no sistema |
**Pós-condições:** | Registro da Dengue|
**Fluxo de eventos:**
**Fluxo principal:**| 1. Agente clica em registrar índice de infestação. 2. Preenche os campos: Endereço, Bairro, Município, Há acumulo de água (sim ou não), Há presença de larvas de mosquito da Dengue (sim ou não). 3. O agente clica em registar.|
**Fluxo alternativo 1:**| 1. Agente/Secretário clica em consultar registros de dengue na região 2. Sistema exibe uma lista com os registros |
**Fluxo alternativo 2:**| 1. Agente/Secretário clica em consultar registros de dengue na região 2. Sistema exibe uma lista com os registros 3. Agente seleciona registro que deseja fazer a edição. 3. Muda os campos que deseja. 4. Clica em Atualizar 5. Sistema atualiza os dados. |
**Fluxo alternativo 3:**| 1. Administrador clica em consultar registros de dengue na região. 2. Sistema exibe uma lista com os registros 3. Administrador seleciona registro que deseja excluir. 4. Administrador clica em excluir.  5. Sistema deleta o registro. |
**Fluxo de exceção 1:**| 2. Não preenche todos os campos. 3. O agente clica em registrar. 4. Sistema informa que não foi possível concluir o registro, pois todos os campos são obrigatórios.|

* [Home](https://github.com/rp-5/dengue/wiki)
* [Requisitos Funcionais](https://github.com/rp-5/dengue/wiki/Requisitos-Funcionais)
* [Requisitos Não Funcionais](https://github.com/rp-5/dengue/wiki/Requisitos-Não-Funcionais)