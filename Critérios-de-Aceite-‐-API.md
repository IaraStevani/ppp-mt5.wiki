# Critérios de Aceite para a API de Locação de Equipamentos

#### Foco em Verbos (VADER)

### US01 - GET /api/health

- ✅ Deve retornar 200 (API disponível) ao consultar a saúde da API com o método GET.
- ✅ Deve rejeitar métodos diferentes de GET para o health check, sem executar comportamento não previsto no contrato.
- ✅ Deve responder de forma estável mesmo após chamadas repetidas, sem degradação perceptível da disponibilidade.

### US02 - POST /api/auth/register

- ✅ Deve registrar um novo usuário ao informar name, email e password válidos e retornar 201 (Usuário criado).
- ✅ Deve validar campos obrigatórios ausentes, vazios ou nulos no corpo da requisição e retornar 400 (Campos obrigatórios ausentes).
- ✅ Deve impedir cadastro com e-mail já cadastrado e retornar 409 (E-mail já cadastrado).
- ✅ Deve rejeitar métodos HTTP diferentes de POST para cadastro de usuário, sem criar registros indevidos.

### US03 - POST /api/auth/login

- ✅ Deve autenticar o usuário ao informar e-mail e password corretos e retornar 200 (Login realizado) com token JWT.
- ✅ Deve validar ausência de e-mail ou password e retornar 400 (Campos obrigatórios ausentes).
- ✅ Deve rejeitar credenciais inválidas e retornar 401 (Credenciais inválidas), sem revelar qual campo está incorreto.
- ✅ Deve rejeitar métodos HTTP diferentes de POST para login, sem processar credenciais fora do fluxo esperado.

#### Foco em Autorização (VADER)

### US04 - GET /api/equipment

- ✅ Deve listar equipamentos ao enviar token válido e retornar 200 (Lista de equipamentos).
- ✅ Deve bloquear listagem sem token, com token inválido ou expirado e retornar 401 (Token ausente ou inválido).
- ✅ Deve preservar a estrutura dos dados retornados, incluindo id, name, type, dailyRate, status, createdAt e updatedAt.
- ✅ Deve manter o acesso restrito à rota protegida mesmo em chamadas repetidas, paralelas ou com cabeçalhos de autenticação malformados.

### US05 - POST /api/equipment

- ✅ Deve cadastrar equipamento ao informar name, type e dailyRate válidos com token autorizado e retornar 201 (Equipamento criado).
- ✅ Deve rejeitar cadastro sem token, com token inválido ou expirado e retornar 401 (Token ausente ou inválido).
- ✅ Deve validar payload inválido, campos obrigatórios ausentes e tipos incompatíveis, retornando 400 (Payload inválido).
- ✅ Deve impedir que usuários sem permissão cadastrem itens no inventário, sem persistir dados parciais.
- ✅ Deve tratar dailyRate negativo, zero, texto ou valor extremo como risco financeiro e rejeitar dados incompatíveis com a regra de negócio.

### US06 - GET /api/equipment/{id}

- ✅ Deve retornar 200 (Equipamento encontrado) ao consultar um id existente com token válido.
- ✅ Deve retornar 404 (Equipamento não encontrado) ao consultar id numérico inexistente.
- ✅ Deve retornar erro controlado para id em formato inválido, sem expor stack trace, query interna ou erro 500 indevido.
- ✅ Deve bloquear consulta sem token, com token inválido ou expirado e retornar 401 (Token ausente ou inválido).

### US07 - PUT /api/equipment/{id}

- ✅ Deve alterar dados permitidos do equipamento ao enviar payload válido, id existente e token autorizado, retornando 200 (Equipamento alterado).
- ✅ Deve rejeitar payload inválido, tipos incompatíveis, JSON malformado ou content-type incorreto e retornar 400 (Payload inválido).
- ✅ Deve retornar 404 (Equipamento não encontrado) ao tentar alterar equipamento inexistente.
- ✅ Deve bloquear alteração sem token, com token inválido ou expirado e retornar 401 (Token ausente ou inválido).
- ✅ Deve preservar campos não enviados no payload parcial, sem corromper dados existentes do equipamento.

### US08 - DELETE /api/equipment/{id}

- ✅ Deve excluir equipamento existente sem locação ativa ao enviar token válido e retornar 204 (Equipamento excluído).
- ✅ Deve retornar 404 (Equipamento não encontrado) ao tentar excluir id inexistente.
- ✅ Deve retornar 409 (Equipamento possui locação ativa) ao tentar excluir equipamento vinculado à locação ativa.
- ✅ Deve bloquear exclusão sem token, com token inválido ou expirado e retornar 401 (Token ausente ou inválido).
- ✅ Deve impedir exclusão com id inválido sem causar erro interno ou inconsistência no inventário.

### US09 - GET /api/equipment/{id}/status

- ✅ Deve retornar 200 (Status do equipamento) ao consultar status de equipamento existente com token válido.
- ✅ Deve refletir corretamente os estados available e rented conforme locações ativas e devoluções registradas.
- ✅ Deve retornar 404 (Equipamento não encontrado) ao consultar status de equipamento inexistente.
- ✅ Deve bloquear consulta de status sem token, com token inválido ou expirado e retornar 401 (Token ausente ou inválido).

#### Foco em Regras de Negócio (Datas)

### US10 - GET /api/rentals

- ✅ Deve listar locações ao enviar token válido e retornar 200 (Lista de locações).
- ✅ Deve bloquear listagem sem token, com token inválido ou expirado e retornar 401 (Token ausente ou inválido).
- ✅ Deve retornar locações com userId, equipmentId, startDate, expectedReturnDate e status coerentes com o histórico operacional.
- ✅ Deve manter tempo de resposta aceitável com grande volume de locações ativas e devolvidas, sem truncar ou duplicar registros.

### US11 - POST /api/rentals

- ✅ Deve registrar locação ao informar equipmentId, startDate e expectedReturnDate válidos para equipamento disponível, retornando 201 (Locação registrada).
- ✅ Deve retornar 400 (Payload inválido) quando campos obrigatórios estiverem ausentes, nulos, em formato inválido ou com tipos incompatíveis.
- ✅ Deve retornar 404 (Equipamento não encontrado) ao tentar locar equipamento inexistente.
- ✅ Deve retornar 409 (Equipamento indisponível) ao tentar locar equipamento já alugado.
- ✅ Deve impedir locação com expectedReturnDate anterior a startDate e retornar erro de validação compreensível.
- ✅ Deve tratar startDate igual a expectedReturnDate conforme a regra de diária definida, sem comportamento ambíguo.
- ✅ Deve bloquear múltiplas tentativas simultâneas para o mesmo equipamento disponível, evitando dupla locação.
- ✅ Deve bloquear criação de locação sem token, com token inválido ou expirado e retornar 401 (Token ausente ou inválido).

#### Foco em Dados e Erros (VADER)

### US12 - GET /api/rentals/returns

- ✅ Deve listar devoluções ao enviar token válido e retornar 200 (Lista de devoluções).
- ✅ Deve bloquear listagem sem token, com token inválido ou expirado e retornar 401 (Token ausente ou inválido).
- ✅ Deve retornar registros de devolução com rentalId, equipmentId, userId, returnDate, condition e notes coerentes com a locação original.
- ✅ Deve manter consistência da listagem com devoluções de diferentes usuários, equipamentos e datas, sem misturar relacionamentos.

### US13 - POST /api/rentals/returns

- ✅ Deve registrar devolução ao informar rentalId, returnDate e condition válidos para locação ativa, retornando 201 (Devolução registrada).
- ✅ Deve retornar 400 (Payload inválido) quando rentalId, returnDate ou condition estiverem ausentes, nulos ou com tipos incompatíveis.
- ✅ Deve retornar 404 (Locação não encontrada) ao tentar devolver locação inexistente.
- ✅ Deve retornar 409 (Locação já devolvida ou inconsistente) ao tentar devolver a mesma locação mais de uma vez.
- ✅ Deve impedir devolução com returnDate anterior à startDate da locação e retornar erro de negócio coerente.
- ✅ Deve atualizar o equipamento para available após devolução válida, mantendo a locação com status returned.
- ✅ Deve bloquear registro de devolução sem token, com token inválido ou expirado e retornar 401 (Token ausente ou inválido).
- ✅ Deve tratar JSON malformado, corpo vazio e campos aninhados inesperados sem retornar erro interno 500.

#### Foco em Segurança/Entradas

### US14 - Entradas maliciosas em Auth

- ✅ Deve rejeitar ou tratar com segurança scripts, HTML, caracteres de controle e SQL-like strings nos campos name, email e password.
- ✅ Deve impedir que mensagens de erro de cadastro ou login exponham detalhes internos, stack trace, token, senha ou regras sensíveis de autenticação.
- ✅ Deve preservar a integridade do cadastro ao receber payloads com campos extras, estruturas aninhadas inesperadas ou arrays no lugar de objeto.

### US15 - Entradas maliciosas em Equipamentos

- ✅ Deve rejeitar ou sanitizar scripts, HTML e caracteres especiais nos campos name, type e description de equipamentos.
- ✅ Deve tratar path parameters inválidos em /api/equipment/{id} e /api/equipment/{id}/status sem expor erro interno.
- ✅ Deve impedir manipulação indevida de status do equipamento por payloads extras ou campos não documentados no contrato.
- ✅ Deve manter o inventário consistente quando houver falha de validação, sem criar ou alterar registros parcialmente.

### US16 - Entradas maliciosas em Locações e Devoluções

- ✅ Deve rejeitar ou tratar com segurança scripts, comandos e caracteres especiais em condition e notes da devolução.
- ✅ Deve impedir criação de locações com equipmentId manipulado, formatos inesperados ou valores fora da faixa aceitável.
- ✅ Deve tratar tentativas de injeção em datas e identificadores sem retornar 500 ou expor detalhes internos.
- ✅ Deve manter consistência entre locação, devolução e status do equipamento quando entradas inválidas forem enviadas.

#### Foco em Responsividade (VADER)

### US17 - Performance de Listagem

- ✅ Deve manter tempo de resposta aceitável em GET /api/equipment com muitos equipamentos cadastrados.
- ✅ Deve manter tempo de resposta aceitável em GET /api/rentals com histórico grande de locações.
- ✅ Deve manter tempo de resposta aceitável em GET /api/rentals/returns com alto volume de devoluções.
- ✅ Deve responder chamadas repetidas de listagem sem duplicar registros, omitir dados obrigatórios ou degradar a autenticação.

### US18 - Concorrência Operacional

- ✅ Deve manter consistência ao receber cadastros consecutivos de equipamentos com dados válidos.
- ✅ Deve impedir dupla locação quando múltiplas requisições simultâneas tentarem alugar o mesmo equipamento disponível.
- ✅ Deve impedir devolução duplicada quando múltiplas requisições simultâneas tentarem devolver a mesma locação ativa.
- ✅ Deve retornar respostas coerentes para conflitos de concorrência, priorizando 409 quando houver risco de inconsistência de negócio.
