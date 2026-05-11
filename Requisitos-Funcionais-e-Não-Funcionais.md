Histórias de Usuário:

HU1 – Cadastrar contexto pedagógico
Título: Cadastrar contexto pedagógico
Responsável: Grupo
Descrição estendida: Como professor, quero cadastrar turma, disciplina e conteúdo, para organizar o contexto pedagógico antes da aplicação de atividades e geração de sugestões.
Critérios de aceite:
1. Dado que o professor está autenticado no sistema, quando cadastrar uma nova turma, disciplina e conteúdo, então o sistema deve registrar corretamente essas informações.
2. Dado que o professor ainda não cadastrou turma, disciplina e conteúdo, quando tentar criar atividade ou gerar sugestões, então o sistema deve impedir a ação e informar a obrigatoriedade do cadastro prévio.
3. Dado que um conteúdo é cadastrado, quando o cadastro for concluído, então ele deve ficar disponível para vinculação em atividades futuras.
Dependências/notas técnicas: Associado à estrutura pedagógica e ao vínculo com BNCC.
Rastreabilidade: RN-001, RN-002.

HU2 – Consolidar desempenho da turma e dos alunos
Título: Consolidar desempenho
Responsável: Grupo
Descrição estendida: Como professor, quero visualizar a consolidação dos resultados das atividades por aluno, turma, conteúdo e habilidade, para identificar padrões de desempenho e dificuldades de aprendizagem.
Critérios de aceite:
1. Dado que uma atividade foi aplicada e corrigida, quando os resultados forem processados, então o sistema deve consolidá-los por aluno, turma, conteúdo e habilidade.
2. Dado que novos resultados forem inseridos, quando a correção for concluída, então a consolidação deve ser atualizada automaticamente.
3. Dado que existam dados consolidados, quando o professor consultar o desempenho, então o sistema deve apresentar as informações organizadas por recortes pedagógicos relevantes.
Dependências/notas técnicas: Depende do cadastro de contexto e do registro de atividades.
Rastreabilidade: RN-004, RN-005, RN-011.

HU3 – Enviar feedback do professor ao aluno
Título: Enviar feedback pedagógico
Responsável: Grupo
Descrição estendida: Como professor, quero enviar feedback ao aluno, para orientar sua aprendizagem com base nos resultados observados.
Critérios de aceite:
1. Dado que o professor analisou o desempenho do aluno, quando registrar um feedback, então o sistema deve associá-lo ao aluno correspondente.
2. Dado que um feedback foi enviado, quando o aluno acessar sua área, então ele deve conseguir visualizá-lo.
3. Dado que existam interações de feedback, quando professor ou aluno consultarem o histórico, então o sistema deve apresentar os registros anteriores.
Dependências/notas técnicas: Histórico de interações entre professor e aluno.
Rastreabilidade: RN-007.

HU4 – Gerar recomendações personalizadas
Título: Gerar recomendações personalizadas
Responsável: Grupo
Descrição estendida: Como sistema de apoio pedagógico, quero sugerir conteúdos e exercícios complementares com base nas dificuldades identificadas, para apoiar o reforço individualizado do aluno.
Critérios de aceite:
1. Dado que o aluno apresenta desempenho abaixo do limite configurado, quando os resultados forem analisados, então o sistema deve gerar recomendações compatíveis com suas dificuldades.
2. Dado que existam recomendações geradas, quando forem exibidas, então elas devem estar vinculadas ao conteúdo trabalhado.
3. Dado que as recomendações sejam apresentadas ao aluno, então elas devem ser classificadas como conteúdo complementar.
Dependências/notas técnicas: Requer desempenho consolidado e critério de dificuldade configurável.
Rastreabilidade: RN-005, RN-006, RN-012.

HU5 – Permitir resposta do aluno ao feedback
Título: Responder ao feedback
Responsável: Grupo
Descrição estendida: Como aluno, quero responder ao feedback recebido, para registrar dúvidas e interagir com o professor sobre minhas dificuldades.
Critérios de aceite:
1. Dado que o aluno recebeu um feedback, quando responder à mensagem, então o sistema deve registrar a interação.
2. Dado que exista histórico de feedbacks, quando o professor consultar a interação, então ele deve visualizar a resposta do aluno.
3. Dado que um aluno esteja autenticado, quando acessar a funcionalidade, então ele deve visualizar apenas feedbacks direcionados a ele.
Dependências/notas técnicas: Histórico bidirecional de interação.
Rastreabilidade: RN-007, RN-015.

HU6 – Criar e aplicar atividades avaliativas
Título: Criar e aplicar atividades
Responsável: Grupo
Descrição estendida: Como professor, quero criar e aplicar atividades avaliativas vinculadas a uma turma e a um conteúdo cadastrado, para acompanhar a aprendizagem dos alunos.
Critérios de aceite:
1. Dado que o professor cadastrou turma e conteúdo, quando criar uma atividade, então o sistema deve permitir vinculá-la a esses elementos.
2. Dado que a atividade foi criada, quando for aplicada, então ela deve ficar associada à turma específica.
3. Dado que o professor tente criar atividade sem conteúdo cadastrado, então o sistema deve impedir a operação.
Dependências/notas técnicas: Depende do cadastro de contexto pedagógico.
Rastreabilidade: RN-001, RN-003.

HU7 – Consultar mapa de desempenho
Título: Consultar mapa de desempenho
Responsável: Grupo
Descrição estendida: Como professor, quero consultar o mapa de desempenho por conteúdo e habilidade, para identificar os pontos de maior dificuldade da turma e dos alunos.
Critérios de aceite:
1. Dado que existam resultados consolidados, quando o professor consultar o mapa de desempenho, então o sistema deve exibir conteúdos e habilidades com maiores dificuldades.
2. Dado que os dados tenham sido atualizados, quando o professor acessar a consulta, então o sistema deve refletir o estado mais recente do desempenho.
Dependências/notas técnicas: Depende da consolidação dos resultados.
Rastreabilidade: RN-004, RN-005, RN-011.

HU8 – Gerar questões de reforço com IA
Título: Gerar questões de reforço com IA
Responsável: Grupo
Descrição estendida: Como professor, quero receber sugestões de questões de reforço geradas por IA com base em contexto controlado, para complementar o trabalho pedagógico com segurança e supervisão.
Critérios de aceite:
1. Dado que existam dificuldades identificadas, quando o sistema gerar questões de reforço, então ele deve utilizar base de conhecimento controlada.
2. Dado que uma sugestão tenha sido gerada por IA, quando for disponibilizada, então ela deve permitir validação do professor antes do uso.
3. Dado que a sugestão seja aprovada, quando utilizada no processo pedagógico, então ela deve permanecer rastreável para consulta posterior.
Dependências/notas técnicas: Requer mecanismo de IA supervisionado e rastreabilidade.
Rastreabilidade: RN-008.

HU9 – Visualizar desempenho do aluno
Título: Visualizar desempenho individual
Responsável: Grupo
Descrição estendida: Como aluno, quero visualizar meu próprio desempenho, conteúdos sugeridos e feedbacks, para acompanhar minha evolução e saber onde preciso melhorar.
Critérios de aceite:
1. Dado que o aluno esteja autenticado, quando acessar seu painel, então o sistema deve exibir apenas seu próprio desempenho.
2. Dado que existam conteúdos e feedbacks direcionados ao aluno, quando ele acessar sua área, então o sistema deve exibi-los.
3. Dado que o aluno tente acessar informações de outro aluno, então o sistema deve negar o acesso.
Dependências/notas técnicas: Controle de acesso por perfil e escopo individual.
Rastreabilidade: RN-009, RN-015.

HU10 – Sugerir conteúdos complementares
Título: Sugerir conteúdos complementares
Responsável: Grupo
Descrição estendida: Como aluno, quero receber conteúdos complementares relacionados às minhas dificuldades, para reforçar minha aprendizagem de forma direcionada.
Critérios de aceite:
1. Dado que o sistema identifique dificuldade em determinado conteúdo, quando processar os resultados, então deve sugerir materiais relacionados a esse conteúdo.
2. Dado que existam sugestões geradas, quando forem exibidas ao aluno, então devem estar claramente identificadas como complementares.
3. Dado que haja histórico de desempenho, quando novas sugestões forem geradas, então elas devem considerar esse histórico.
Dependências/notas técnicas: Integração com mecanismo de recomendação.
Rastreabilidade: RN-006, RN-012.

HU11 – Responder atividade avaliativa
Título: Responder atividade avaliativa
Responsável: Grupo
Descrição estendida: Como aluno, quero responder às atividades avaliativas disponibilizadas pelo professor, para que meu desempenho seja registrado e acompanhado ao longo do processo de aprendizagem.
Critérios de aceite:

Dado que o professor aplicou uma atividade à turma, quando o aluno acessar sua área, então o sistema deve exibir as atividades disponíveis para resposta.
Dado que o aluno está respondendo uma atividade, quando selecionar uma alternativa em cada questão e confirmar o envio, então o sistema deve registrar as respostas e realizar a correção automática por gabarito.
Dado que o aluno já enviou uma atividade avaliativa, quando tentar respondê-la novamente, então o sistema deve impedir nova submissão para a avaliação original, permitindo apenas atividades de reforço.
Dado que a correção foi realizada, quando o processamento for concluído, então o sistema deve consolidar automaticamente o desempenho do aluno conforme RN-004.

Dependências/notas técnicas: Depende do cadastro de contexto pedagógico (HU1) e da criação da atividade pelo professor (HU6). A correção deve ser automática com base no gabarito registrado na questão.
Rastreabilidade: RN-003, RN-004, RN-009, RN-014.

HU12 – Gerenciar banco de questões
Título: Gerenciar banco de questões
Responsável: Grupo
Descrição estendida: Como professor, quero cadastrar, editar, visualizar e remover questões de múltipla escolha vinculadas a conteúdos e habilidades da BNCC, para manter uma biblioteca de questões reutilizáveis na criação de atividades avaliativas e de reforço.
Critérios de aceite:

Dado que o professor está autenticado, quando cadastrar uma nova questão, então o sistema deve exigir: enunciado, quatro alternativas, indicação do gabarito, vínculo com conteúdo e habilidade da BNCC.
Dado que uma questão foi cadastrada, quando o professor criar uma atividade, então ele deve poder selecionar questões da biblioteca para compor a atividade.
Dado que o professor deseje editar uma questão, quando realizar a alteração, então o sistema deve atualizar o registro e manter rastreabilidade da modificação.
Dado que uma questão esteja vinculada a uma atividade já aplicada, quando o professor tentar removê-la, então o sistema deve impedir a exclusão e informar o vínculo existente.

Dependências/notas técnicas: Depende do cadastro de contexto pedagógico (HU1). As questões devem obrigatoriamente estar vinculadas a um conteúdo e a uma habilidade da BNCC. Base estrutural para HU6 e HU8.
Rastreabilidade: RN-001, RN-002, RN-003, RN-008, RN-010.

HU13 – Cadastrar escola
Título: Cadastrar escola
Responsável: Grupo
Descrição estendida: Como professor, quero cadastrar a escola onde leciono, para que ela sirva de base para o vínculo com minhas turmas e disciplinas dentro do sistema.
Critérios de aceite:

Dado que o professor está autenticado, quando cadastrar uma nova escola informando nome e endereço, então o sistema deve registrar as informações e disponibilizá-las para vínculo com turmas.
Dado que o professor tente cadastrar uma escola com dados incompletos, então o sistema deve impedir o cadastro e informar os campos obrigatórios.
Dado que a escola foi cadastrada, quando o professor for criar uma turma, então a escola deve aparecer como opção de vínculo.

Dependências/notas técnicas: Base necessária para o cadastro de turmas. Associada à estrutura pedagógica do sistema.
Rastreabilidade: RN-001, RN-010.

HU14 – Gerenciar alunos da turma
Título: Gerenciar alunos da turma
Responsável: Grupo
Descrição estendida: Como professor, quero adicionar, visualizar e remover alunos de uma turma, para manter a lista de estudantes atualizada e garantir que apenas os alunos corretos tenham acesso às atividades daquela turma.
Critérios de aceite:

Dado que o professor está autenticado e possui uma turma cadastrada, quando adicionar um aluno à turma, então o sistema deve vinculá-lo corretamente.
Dado que um aluno foi adicionado à turma, quando o professor consultar a lista da turma, então o aluno deve aparecer na listagem.
Dado que o professor deseje remover um aluno da turma, quando confirmar a remoção, então o sistema deve desvincular o aluno sem apagar seu histórico de respostas já registradas.

Dependências/notas técnicas: Depende do cadastro de turma (HU1). A remoção do aluno não deve excluir dados históricos já registrados, preservando a rastreabilidade.
Rastreabilidade: RN-001, RN-009, RN-010.

HU15 – Editar e excluir atividades não aplicadas
Título: Editar e excluir atividades não aplicadas
Responsável: Grupo
Descrição estendida: Como professor, quero editar ou excluir atividades que ainda não foram aplicadas a nenhuma turma, para corrigir erros ou reorganizar o planejamento pedagógico sem impactar dados já registrados.
Critérios de aceite:

Dado que o professor criou uma atividade que ainda não foi aplicada, quando editar o título, as questões ou o conteúdo vinculado, então o sistema deve salvar as alterações corretamente.
Dado que o professor deseje excluir uma atividade não aplicada, quando confirmar a exclusão, então o sistema deve removê-la permanentemente.
Dado que uma atividade já foi aplicada a pelo menos uma turma, quando o professor tentar editá-la ou excluí-la, então o sistema deve impedir a operação e informar o motivo.

Dependências/notas técnicas: Depende de HU6 e HU12. Atividades já aplicadas são imutáveis para preservar a integridade dos dados de desempenho.
Rastreabilidade: RN-003, RN-010.

HU16 – Consultar histórico de atividades por turma
Título: Consultar histórico de atividades por turma
Responsável: Grupo
Descrição estendida: Como professor, quero consultar o histórico de atividades já aplicadas a uma turma, para acompanhar o que já foi avaliado e planejar as próximas etapas pedagógicas.
Critérios de aceite:

Dado que o professor está autenticado, quando acessar o histórico de uma turma, então o sistema deve listar todas as atividades aplicadas com data de aplicação e prazo.
Dado que o professor selecionar uma atividade do histórico, quando abrir os detalhes, então o sistema deve exibir o desempenho geral da turma naquela atividade.
Dado que ainda não existam atividades aplicadas à turma, quando o professor consultar o histórico, então o sistema deve informar que não há registros disponíveis.

Dependências/notas técnicas: Depende de HU6 e HU2. Os dados exibidos devem refletir sempre o estado mais recente.
Rastreabilidade: RN-003, RN-004, RN-011.

HU17 – Visualizar histórico de atividades respondidas
Título: Visualizar histórico de atividades respondidas
Responsável: Grupo
Descrição estendida: Como aluno, quero visualizar o histórico das atividades que já respondi, para acompanhar minha evolução e rever meu desempenho em cada avaliação realizada.
Critérios de aceite:

Dado que o aluno está autenticado, quando acessar seu histórico, então o sistema deve listar todas as atividades respondidas com a nota obtida e a data de envio.
Dado que o aluno selecionar uma atividade do histórico, quando abrir os detalhes, então o sistema deve exibir as questões, as alternativas escolhidas e as respostas corretas.
Dado que o aluno ainda não respondeu nenhuma atividade, quando acessar o histórico, então o sistema deve informar que não há registros disponíveis.

Dependências/notas técnicas: Depende de HU11. O aluno só pode visualizar suas próprias respostas, conforme RN-015.
Rastreabilidade: RN-009, RN-014, RN-015.

HU18 – Realizar atividade de reforço
Título: Realizar atividade de reforço
Responsável: Grupo
Descrição estendida: Como aluno, quero realizar atividades de reforço relacionadas aos conteúdos em que tive dificuldade, para praticar e melhorar meu desempenho de forma direcionada.
Critérios de aceite:

Dado que o sistema identificou dificuldade do aluno em um conteúdo, quando uma atividade de reforço estiver disponível, então o aluno deve conseguir acessá-la e respondê-la.
Dado que o aluno está respondendo uma atividade de reforço, quando finalizar e enviar, então o sistema deve registrar essa tentativa separadamente da avaliação original.
Dado que o aluno realize múltiplas tentativas de reforço, quando os resultados forem processados, então cada tentativa deve ser registrada individualmente sem substituir as anteriores.

Dependências/notas técnicas: Depende de HU11 e HU6. As respostas de reforço não substituem nem interferem nas notas das avaliações originais, conforme RN-014.
Rastreabilidade: RN-005, RN-006, RN-014.

HU19 – Realizar login no sistema
Título: Realizar login no sistema
Responsável: Grupo
Descrição estendida: Como usuário do sistema, quero realizar login com meu e-mail e senha, para acessar as funcionalidades correspondentes ao meu perfil de forma segura.
Critérios de aceite:

Dado que o usuário informe e-mail e senha válidos, quando confirmar o login, então o sistema deve autenticá-lo e redirecioná-lo para a área correspondente ao seu perfil.
Dado que o usuário informe credenciais inválidas, quando tentar fazer login, então o sistema deve negar o acesso e exibir uma mensagem de erro sem especificar qual campo está incorreto.
Dado que o login seja bem-sucedido, quando o token JWT for gerado, então ele deve ter validade de 24 horas e ser renovado automaticamente enquanto o usuário estiver ativo.

Dependências/notas técnicas: Autenticação via JWT com senha armazenada em bcrypt. Base para acesso a qualquer funcionalidade do sistema.
Rastreabilidade: RN-009, RNF-003, RNF-004.

HU20 – Recuperar senha
Título: Recuperar senha
Responsável: Grupo
Descrição estendida: Como usuário do sistema, quero recuperar minha senha em caso de esquecimento, para recuperar o acesso à minha conta sem precisar de intervenção manual.
Critérios de aceite:

Dado que o usuário informe um e-mail cadastrado, quando solicitar a recuperação de senha, então o sistema deve enviar um link de redefinição para o e-mail informado.
Dado que o usuário acesse o link de redefinição, quando informar uma nova senha válida e confirmá-la, então o sistema deve atualizar a senha e invalidar o link utilizado.
Dado que o link de recuperação já tenha sido utilizado ou esteja expirado, quando o usuário tentar acessá-lo, então o sistema deve informar que o link não é mais válido.

Dependências/notas técnicas: O link de recuperação deve ter validade de 1 hora. A nova senha passa pelo mesmo processo de hash bcrypt antes de ser salva.
Rastreabilidade: RNF-003, RNF-004.

HU21 – Utilizar assistente de IA para sugestão de questões
Título: Utilizar assistente de IA para sugestão de questões
Responsável: Grupo
Descrição estendida: Como professor, quero receber sugestões de questões geradas por IA enquanto estou montando uma atividade, para agilizar a criação do banco de questões com base no conteúdo e na habilidade da BNCC selecionados.
Critérios de aceite:

Dado que o professor esteja criando ou editando uma questão com conteúdo e habilidade da BNCC selecionados, quando acionar o assistente de IA, então o sistema deve gerar sugestões de questões compatíveis com o contexto informado.
Dado que a IA gerou uma sugestão de questão, quando o professor optar por utilizá-la, então ele deve conseguir editar o enunciado e as alternativas antes de salvar no banco de questões.
Dado que uma questão foi gerada por IA e aprovada pelo professor, quando for salva, então o sistema deve identificá-la como gerada por IA para fins de rastreabilidade.
Dado que o professor não aprove a sugestão gerada, quando descartá-la, então nenhum registro deve ser criado no banco de questões.

Dependências/notas técnicas: Depende de HU12. Toda questão gerada por IA precisa de validação do professor antes de ser salva, conforme RN-008 e RN-013. A IA utiliza como contexto o conteúdo e a habilidade da BNCC selecionados.
Rastreabilidade: RN-002, RN-008, RN-010, RN-013, RNF-007.

Lista de regras de negócio:

RN-001 – Cadastro obrigatório do contexto pedagógico
Descrição: O professor deve cadastrar turma, disciplina e conteúdo antes de realizar qualquer atividade avaliativa ou gerar sugestões.
Fonte/autoridade: Documento de Visão do Educa+, seções 2, 4 e 5.1.
Impacto: HU1, HU6.

RN-002 – Vinculação à BNCC
Descrição: Todo conteúdo cadastrado deve estar associado a habilidades e códigos da BNCC, garantindo padronização pedagógica.
Fonte/autoridade: Documento de Visão do Educa+, seções 2, 3.2 e 5.1.
Impacto: HU1, HU7.

RN-003 – Registro de atividades avaliativas
Descrição: Toda atividade aplicada deve estar vinculada a um conteúdo previamente cadastrado e a uma turma específica.
Fonte/autoridade: Documento de Visão do Educa+, seções 4 e 5.1.
Impacto: HU6.

RN-004 – Consolidação de desempenho
Descrição: O sistema deve consolidar automaticamente os resultados das atividades por aluno, turma, conteúdo e habilidade.
Fonte/autoridade: Documento de Visão do Educa+, seções 3.1, 3.2 e 5.1.
Impacto: HU2, HU7.

RN-005 – Identificação de dificuldades
Descrição: As dificuldades de aprendizagem devem ser identificadas com base em desempenho abaixo de um limite mínimo configurável.
Fonte/autoridade: Regra derivada do objetivo pedagógico do sistema.
Impacto: HU2, HU4, HU7.

RN-006 – Geração de sugestões ao aluno
Descrição: As sugestões de conteúdos e exercícios devem estar vinculadas ao conteúdo trabalhado, considerar as dificuldades identificadas e ser classificadas como conteúdo complementar.
Fonte/autoridade: Documento de Visão do Educa+, seções 1, 2, 3.2 e 5.1.
Impacto: HU4, HU10.

RN-007 – Controle de feedback pedagógico
Descrição: O professor pode enviar feedback ao aluno, e o aluno pode responder, mantendo histórico de interações.
Fonte/autoridade: Documento de Visão do Educa+, seções 4 e 5.1.
Impacto: HU3, HU5.

RN-008 – Validação de conteúdo gerado por IA
Descrição: Toda sugestão de exercício ou conteúdo gerada por IA deve utilizar base de conhecimento controlada e permitir validação pelo professor antes do uso.
Fonte/autoridade: Documento de Visão do Educa+, requisito não funcional preliminar sobre rastreabilidade da IA.
Impacto: HU8.

RN-009 – Controle de acesso por perfil
Descrição: O sistema deve restringir funcionalidades conforme o perfil do usuário, sendo que o professor possui acesso pedagógico completo e o aluno possui acesso apenas às suas atividades, feedbacks e conteúdos.
Fonte/autoridade: Documento de Visão do Educa+, seções 4 e 5.2.
Impacto: HU3, HU5, HU9.

RN-010 – Rastreabilidade das ações
Descrição: Todas as ações relevantes, incluindo cadastros, atividades, feedbacks e sugestões, devem ser registradas para auditoria e acompanhamento.
Fonte/autoridade: Requisito derivado das necessidades de acompanhamento e revisão pedagógica.
Impacto: HU1, HU3, HU5, HU6, HU8.

RN-011 – Atualização contínua dos dados
Descrição: Os dados de desempenho e sugestões devem ser atualizados automaticamente sempre que uma nova atividade for corrigida.
Fonte/autoridade: Requisito derivado da necessidade de acompanhamento contínuo.
Impacto: HU2, HU7, HU10.

RN-012 – Personalização do aprendizado
Descrição: As recomendações ao aluno devem ser individualizadas, considerando seu histórico de desempenho.
Fonte/autoridade: Documento de Visão do Educa+, seções 1, 3.1, 3.2 e 5.1.
Impacto: HU4, HU10.

RN-013 – Limitação de escopo pedagógico
Descrição: O sistema não deve substituir o professor, tomar decisões pedagógicas automaticamente nem fornecer conteúdo oficial sem validação institucional.
Fonte/autoridade: Documento de Visão do Educa+, seções 1 e 2.
Impacto: HU4, HU8, HU10.

RN-014 – Reaplicação de atividades
Descrição: O aluno pode refazer atividades de reforço, mas essas tentativas devem ser registradas separadamente das avaliações originais.
Fonte/autoridade: Regra derivada do acompanhamento pedagógico individualizado.
Impacto: HU6, HU9.

RN-015 – Visualização restrita de desempenho
Descrição: O aluno só pode visualizar seu próprio desempenho, conteúdos e feedbacks direcionados a ele.
Fonte/autoridade: Documento de Visão do Educa+, seção 5.2.
Impacto: HU5, HU9.

Lista de requisitos não funcionais:

RNF-001 – Usabilidade da interface
Descrição: O sistema deve apresentar interface simples, limpa e adequada ao contexto escolar, permitindo que professores realizem o cadastro inicial de turma, disciplina e conteúdo em até 5 minutos, com taxa de sucesso mínima de 85% em teste com usuários representativos.
Classificação: Usabilidade.
Método de verificação: Teste de usabilidade com usuários representativos.
Critério de aceitação: Pelo menos 85% dos participantes concluem a tarefa proposta sem apoio externo.

RNF-002 – Desempenho nas consultas pedagógicas
Descrição: O sistema deve responder em até 3 segundos para consultas de desempenho e recomendações em 90% das requisições sob carga normal de uso acadêmico.
Classificação: Eficiência de desempenho.
Método de verificação: Teste de desempenho com simulação de carga.
Critério de aceitação: Relatório de testes deve demonstrar tempo de resposta menor ou igual a 3 segundos em 90% das requisições.

RNF-003 – Segurança e autenticação
Descrição: O sistema deve garantir autenticação segura e controle de acesso por perfil, impedindo o acesso de alunos a dados de outros usuários.
Classificação: Segurança.
Método de verificação: Testes funcionais de autorização e auditoria de segurança.
Critério de aceitação: Nenhum usuário do perfil aluno consegue acessar recursos restritos de outro usuário.

RNF-004 – Privacidade e proteção de dados
Descrição: O sistema deve proteger os dados acadêmicos cadastrados por meio de armazenamento seguro, controle de acesso e conformidade com a LGPD.
Classificação: Segurança.
Método de verificação: Auditoria de requisitos de segurança e inspeção de controles implementados.
Critério de aceitação: Todos os dados sensíveis devem estar protegidos por mecanismos compatíveis com as diretrizes de segurança adotadas pelo projeto.

RNF-005 – Compatibilidade de plataforma
Descrição: O sistema deve operar corretamente em dispositivos móveis Android e iOS e em navegadores modernos compatíveis com a solução web adotada.
Classificação: Compatibilidade.
Método de verificação: Testes de compatibilidade em plataformas-alvo.
Critério de aceitação: As funcionalidades essenciais devem executar sem falhas nas plataformas suportadas.

RNF-006 – Rastreabilidade das ações
Descrição: O sistema deve manter registro auditável de cadastros, atividades, feedbacks e sugestões geradas.
Classificação: Confiabilidade.
Método de verificação: Inspeção de logs e testes de auditoria.
Critério de aceitação: Toda ação relevante deve poder ser identificada com usuário, data, hora e tipo de operação.

RNF-007 – Rastreabilidade e revisão das sugestões de IA
Descrição: Toda sugestão gerada por IA deve ser identificável, recuperável para revisão posterior e vinculada ao contexto pedagógico que motivou sua geração.
Classificação: Confiabilidade.
Método de verificação: Demonstração funcional e inspeção dos registros de geração.
Critério de aceitação: O professor deve conseguir consultar a origem e o conteúdo da sugestão antes de utilizá-la.