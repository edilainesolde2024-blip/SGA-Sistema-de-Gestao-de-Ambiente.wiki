Expansão dos Casos de Uso — Sistema de Gestão Escolar

Esta seção apresenta o detalhamento dos principais casos de uso do Sistema de Gestão Escolar, descrevendo os atores envolvidos, objetivos, fluxos de execução, regras de negócio e resultados esperados.

🔐 UC01 – Autenticar Usuário
👥 Atores
Secretária
Docente
Coordenação
Administrador do Sistema
🎯 Objetivo

Permitir que usuários autorizados acessem o sistema mediante validação de suas credenciais.

📋 Pré-condições
Usuário cadastrado no sistema.
Sistema disponível para acesso.
🔄 Fluxo Principal
O usuário acessa a tela de login.
Seleciona seu perfil de acesso.
Informa usuário e senha.
O sistema valida as credenciais.
O sistema identifica o perfil selecionado.
Uma sessão autenticada é criada.
O usuário é redirecionado para sua área de trabalho.
⚠️ Fluxos Alternativos
FA01 – Perfil não selecionado
O sistema exibe uma mensagem solicitando a seleção do perfil.
FA02 – Credenciais inválidas
O sistema informa erro de autenticação.
O usuário permanece na tela de login.
FA03 – Usuário bloqueado
O sistema informa que a conta está inativa ou bloqueada.
O acesso é negado.
FA04 – Recuperação de senha
O usuário solicita redefinição de senha.
O sistema envia instruções para o e-mail cadastrado.
✅ Pós-condições
Sessão ativa.
Permissões carregadas conforme o perfil.
🏫 UC02 – Cadastrar Turma
👥 Ator
Secretária
🎯 Objetivo

Registrar novas turmas no sistema.

📋 Pré-condições
Usuário autenticado.
Curso ou disciplina previamente cadastrados.
🔄 Fluxo Principal
Acessar o módulo de turmas.
Selecionar Cadastrar Turma.
Informar nome, código, série/período e quantidade de vagas.
O sistema valida os dados.
O sistema salva o cadastro.
Uma mensagem de confirmação é exibida.
⚠️ Fluxos Alternativos
FA01 – Campos obrigatórios não preenchidos
O sistema destaca os campos pendentes.
FA02 – Código duplicado
O sistema informa que o código já está em uso.
✅ Pós-condições
Turma cadastrada com sucesso.
🏢 UC03 – Reservar Ambiente
👥 Ator
Docente
🎯 Objetivo

Reservar salas ou laboratórios para atividades acadêmicas.

🔗 Relacionamentos
Include → Verificar Disponibilidade
Include → Consultar Ambiente
📋 Pré-condições
Docente autenticado.
Ambientes cadastrados.
🔄 Fluxo Principal
Acessar a funcionalidade de reserva.
Informar data, horário e tipo de ambiente.
O sistema verifica a disponibilidade.
São exibidos os ambientes livres.
O docente seleciona o ambiente desejado.
A reserva é registrada.
O sistema confirma a operação.
⚠️ Fluxos Alternativos
FA01 – Nenhum ambiente disponível
O sistema informa a indisponibilidade.
FA02 – Conflito de agenda
O sistema identifica sobreposição de atividades.
✅ Pós-condições
Ambiente reservado com sucesso.
🔍 UC04 – Verificar Disponibilidade
👥 Atores
Secretária
Docente
Coordenação
🎯 Objetivo

Consultar ambientes disponíveis em determinado período.

📋 Pré-condições
Ambientes cadastrados.
🔄 Fluxo Principal
Informar data, bloco e horário.
O sistema consulta as reservas existentes.
O sistema apresenta os ambientes livres.
✅ Pós-condições
Disponibilidade exibida ao usuário.
🏢 UC05 – Consultar Ambiente
👥 Atores
Secretária
Coordenação
Administrador do Sistema
🎯 Objetivo

Consultar informações dos ambientes cadastrados.

📋 Pré-condições
Usuário autenticado.
🔄 Fluxo Principal
Acessar a consulta de ambientes.
Informar filtros de pesquisa.
O sistema apresenta os resultados encontrados.
🔎 Filtros Disponíveis
Número
Bloco
Tipo
✅ Pós-condições
Informações exibidas para consulta.
📚 UC06 – Visualizar Turmas
👥 Ator
Docente
🎯 Objetivo

Consultar as turmas associadas ao professor.

📋 Pré-condições
Docente autenticado.
Turmas vinculadas.
🔄 Fluxo Principal
Acessar o módulo de turmas.
Visualizar a lista de turmas atribuídas.
Selecionar uma turma.
Consultar seus detalhes.
✅ Pós-condições
Informações da turma exibidas.
🗓️ UC07 – Visualizar Horários
👥 Ator
Docente
🎯 Objetivo

Consultar a grade semanal de aulas.

📋 Pré-condições
Horários cadastrados.
🔄 Fluxo Principal
Acessar o módulo de horários.
Visualizar a grade semanal.
✅ Pós-condições
Grade horária apresentada ao docente.
👨‍🏫 UC08 – Cadastrar Docente
👥 Ator
Coordenação
🎯 Objetivo

Registrar novos professores no sistema.

📋 Pré-condições
Coordenador autenticado.
🔄 Fluxo Principal
Acessar o cadastro de docentes.
Informar nome, NIF, disciplina e contato.
O sistema valida os dados.
O cadastro é salvo.
O sistema confirma a operação.
⚠️ Fluxos Alternativos
FA01 – NIF já cadastrado
O sistema bloqueia o cadastro e informa o erro.
✅ Pós-condições
Docente registrado com sucesso.
⏰ UC09 – Gerenciar Horários
👥 Ator
Coordenação
🎯 Objetivo

Criar e manter a grade horária das turmas.

📋 Pré-condições
Turmas e docentes cadastrados.
🔄 Fluxo Principal
Acessar o módulo de horários.
Definir dias e horários das aulas.
O sistema valida a consistência da grade.
As alterações são salvas.
⚠️ Fluxos Alternativos
FA01 – Conflito detectado
O sistema identifica choque de horários.
O salvamento é bloqueado até a correção.
✅ Pós-condições
Grade horária atualizada.
🔗 UC10 – Associar Turma, Docente e Ambiente
👥 Ator
Coordenação
🎯 Objetivo

Vincular turmas, docentes e ambientes.

🔗 Relacionamentos
Include → Consultar Ambiente
📋 Pré-condições
Turma cadastrada.
Docente cadastrado.
Ambiente cadastrado.
🔄 Fluxo Principal
Selecionar a turma.
Escolher o docente.
Selecionar o ambiente.
O sistema valida a associação.
O vínculo é registrado.
O sistema exibe confirmação.
⚠️ Fluxos Alternativos
FA01 – Indisponibilidade de ambiente ou docente
O sistema informa o conflito.
Uma nova seleção deve ser realizada.
✅ Pós-condições
Associação concluída.
🏛️ UC11 – Cadastrar Ambiente
👥 Ator
Administrador do Sistema
🎯 Objetivo

Cadastrar ambientes físicos da instituição.

📋 Pré-condições
Administrador autenticado.
🔄 Fluxo Principal
Acessar o cadastro de ambientes.
Informar nome, bloco, tipo e capacidade.
O sistema valida os dados.
O cadastro é salvo.
🏷️ Exemplos de Ambientes
Sala de Aula
Laboratório
Auditório
Sala Multimídia
✅ Pós-condições
Ambiente cadastrado.
✏️ UC12 – Alterar Ambiente
👥 Ator
Administrador do Sistema
🎯 Objetivo

Atualizar informações de ambientes já cadastrados.

📋 Pré-condições
Ambiente previamente registrado.
🔄 Fluxo Principal
Localizar o ambiente desejado.
Editar as informações necessárias.
O sistema valida os novos dados.
As alterações são salvas.
✅ Pós-condições
Dados do ambiente atualizados com sucesso.