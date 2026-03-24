RF1 – Cadastro de contexto pedagógico
Classificação: Funcional
Descrição: O sistema deve permitir ao professor cadastrar turma, disciplina e conteúdo trabalhado.
Referência: HU1, RdN1

Cenário: Cadastro de turma e conteúdo
Dado que o professor está autenticado no sistema
Quando ele cadastrar uma nova turma, disciplina e conteúdo
Então o sistema deve armazenar os dados corretamente
E permitir seu uso em atividades futuras

RF2 – Criação e aplicação de atividades
Classificação: Funcional
Descrição: O sistema deve permitir ao professor criar e aplicar atividades vinculadas a conteúdos cadastrados.
Referência: HU6, RdN3

RF3 – Consolidação de desempenho
Classificação: Funcional
Descrição: O sistema deve consolidar automaticamente os resultados das atividades por aluno, turma, conteúdo e habilidade.
Referência: HU2, HU7, RdN4

RF4 – Identificação de dificuldades
Classificação: Funcional
Descrição: O sistema deve identificar dificuldades de aprendizagem com base em desempenho abaixo de um limite configurável.
Referência: HU2, RdN5

RF5 – Geração de recomendações personalizadas
Classificação: Funcional
Descrição: O sistema deve sugerir conteúdos e exercícios com base nas dificuldades identificadas.
Referência: HU4, HU10, RdN6, RdN12

Cenário: Geração de recomendação ao aluno
Dado que o aluno possui baixo desempenho em um conteúdo
Quando o sistema processar os resultados da atividade
Então deve sugerir conteúdos e exercícios relacionados
E essas sugestões devem estar vinculadas ao conteúdo trabalhado

RF6 – Envio de feedback do professor
Classificação: Funcional
Descrição: O sistema deve permitir ao professor enviar feedback aos alunos.
Referência: HU3, RdN7

RF7 – Envio de feedback do aluno
Classificação: Funcional
Descrição: O sistema deve permitir ao aluno enviar dúvidas e feedback ao professor.
Referência: HU5, RdN7

RF8 – Visualização de desempenho pelo aluno
Classificação: Funcional
Descrição: O sistema deve permitir ao aluno visualizar seu desempenho ao longo do tempo.
Referência: HU9, RdN15

RF9 – Geração de questões de reforço
Classificação: Funcional
Descrição: O sistema deve gerar sugestões de questões de reforço utilizando IA com contexto controlado.
Referência: HU8, RdN8

RF10 – Controle de acesso por perfil
Classificação: Funcional
Descrição: O sistema deve controlar o acesso às funcionalidades conforme o perfil (professor ou aluno).
Referência: RdN9

Cenário: Restrição de acesso do aluno
Dado que o usuário é um aluno autenticado
Quando ele tentar acessar dados de outro aluno
Então o sistema deve negar o acesso
E exibir mensagem de permissão insuficiente

Requisitos Não Funcionais (RNF):

RNF1 – Usabilidade
Classificação: Não Funcional
Descrição: O sistema deve possuir interface simples, intuitiva e adequada ao contexto escolar.
Referência: Documento de Visão (9. Requisitos não funcionais preliminares)

RNF2 – Desempenho
Classificação: Não Funcional
Descrição: O sistema deve apresentar tempo de resposta inferior a 3 segundos para consultas de desempenho e recomendações.
Referência: RdN11

RNF3 – Segurança
Classificação: Não Funcional
Descrição: O sistema deve garantir proteção dos dados acadêmicos e controle de acesso seguro por autenticação.
Referência: RdN9

RNF4 – Compatibilidade
Classificação: Não Funcional
Descrição: O sistema deve ser compatível com dispositivos móveis e navegadores modernos.
Referência: Documento de Visão (9. Requisitos não funcionais preliminares)

RNF5 – Rastreabilidade
Classificação: Não Funcional
Descrição: O sistema deve registrar logs de ações relevantes para auditoria e acompanhamento.
Referência: RdN10

RNF6 – Confiabilidade da IA
Classificação: Não Funcional
Descrição: As sugestões geradas por IA devem ser rastreáveis, explicáveis e passíveis de validação pelo professor.
Referência: RdN8