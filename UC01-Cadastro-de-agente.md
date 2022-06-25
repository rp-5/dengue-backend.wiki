**Nome**| Cadastro de agente
:---:|:---|
**Descrição** |Função para o cadastro de um agente comunitário|
**Atores** | Usuário |
**Prioridade** |Essencial|
**Requisitos não-funcionais associados:** | RNF01, RNF02 |
**Pré-condições:** |Acessar o serviço|
**Pós-condições:** |Agente comunitário cadastrado no sistema|
**Fluxo de eventos:**
**Fluxo principal:**| 1. O Usuário acessa o serviço 2. Clica em cadastrar-se 3. Preenche os campos: Nome completo, Idade, CPF, Ensino fundamental completo (Sim ou Não), Certificado de conclusão da qualificação básica para a formação de agente comunitário, email e senha. 4. Clica em cadastrar-se 5. Cadastrado com sucesso|
**Fluxo de exceção 1:**|3. O Usuário preenche os campos, porém bota que não concluiu o Ensino fundamental. 4. Clica em cadastrar-se. 5. Sistema informa que não foi possível se cadastrar, pois é necessário ter concluído o Ensino Fundamental.|
**Fluxo de exceção 2:**|3. O Usuário preenche os campos, porém seu certificado é inválido. 4. Clica em cadastrar-se. 5. Sistema informa que o certificado é inválido e impede o cadastro. |
**Fluxo de exceção 3:**|3. O Usuário preenche os campos, porém seu email/cpf já estão em uso. 4. Clica em cadastrar-se. 5. Sistema informa que o email/cpf já foram cadastrados no sistema e impede o cadastro. |

* [Home](https://github.com/rp-5/dengue/wiki)
* [Requisitos Funcionais](https://github.com/rp-5/dengue/wiki/Requisitos-Funcionais)
* [Requisitos Não Funcionais](https://github.com/rp-5/dengue/wiki/Requisitos-Não-Funcionais)