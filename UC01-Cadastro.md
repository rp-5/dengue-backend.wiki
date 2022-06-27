**Nome**| Cadastro
:---:|:---|
**Descrição** |Função para o cadastro de um agente de endemias ou secretária(o) da saúde|
**Atores** | Usuário |
**Prioridade** |Essencial|
**Requisitos não-funcionais associados:** | RNF01, RNF02, RNF03 |
**Pré-condições:** |Acessar o serviço|
**Pós-condições:** |Agente de endemias cadastrado no sistema ou secretária(o) da saúde cadastrado no sistema|
**Fluxo de eventos:**
**Fluxo principal:**| 1. O Usuário acessa o serviço 2. Clica em cadastrar-se 3. Seleciona que quer ser agente de endemias. 4. Preenche os campos: Nome completo, Idade, CPF, Ensino fundamental completo (Sim ou Não), Certificado de conclusão de concurso para agente de endemias, email e senha. 4. Clica em cadastrar-se 5. Cadastrado com sucesso|
**Fluxo alternativo:**| 1. O Usuário acessa o serviço 2. Clica em cadastrar-se 3. Seleciona que quer ser secretária(o) da saúde. 4. Preenche os campos: Nome completo, Idade, CPF, Ensino fundamental completo (Sim ou Não), Comprovante que é secretária(o) da saúde, email e senha. 4. Clica em cadastrar-se 5. Cadastrado com sucesso|
**Fluxo de exceção 1:**|4. O Usuário preenche os campos, porém bota que não concluiu o Ensino fundamental. 5. Clica em cadastrar-se. 6. Sistema informa que não foi possível se cadastrar, pois é necessário ter concluído o Ensino Fundamental.|
**Fluxo de exceção 2:**|4. O Usuário preenche os campos, porém seu certificado é inválido. 5. Clica em cadastrar-se. 6. Sistema informa que o certificado é inválido e impede o cadastro. |
**Fluxo de exceção 3:**|4. O Usuário preenche os campos, porém seu email/cpf já estão em uso. 5. Clica em cadastrar-se. 6. Sistema informa que o email/cpf já foram cadastrados no sistema e impede o cadastro. |
**Fluxo de exceção 4:**|4. O Usuário preenche os campos, porém seu comprovante é inválido. 5. Clica em cadastrar-se. 6. Sistema informa que o comprovante é inválido e impede o cadastro. |

* [Home](https://github.com/rp-5/dengue/wiki)
* [Requisitos Funcionais](https://github.com/rp-5/dengue/wiki/Requisitos-Funcionais)
* [Requisitos Não Funcionais](https://github.com/rp-5/dengue/wiki/Requisitos-Não-Funcionais)