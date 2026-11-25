# Heurística VADER - Escrita em 2016 por Stuart Ashman

## Testes VADER - API REST de Locação de Equipamentos

### Foco em Verbos (VADER):

#### US01 - GET /api/health

- ✅ CT1 - Verbs: O verbo GET deve permitir consultar a saúde da API e retornar 200 com status operacional disponível.
- ✅ CT2 - Verbs: Verbos não documentados como POST, PUT, PATCH e DELETE devem ser explorados para verificar se a API não executa comportamento indevido no endpoint de saúde.
- ✅ CT3 - Errors: A resposta do health check deve ser controlada e não deve expor detalhes internos da aplicação em caso de falha.
- ✅ CT4 - Responsiveness: O tempo de resposta do health check deve permanecer aceitável em chamadas repetidas para indicar disponibilidade real do serviço.

#### US02 - POST /api/auth/register

- ✅ CT1 - Verbs: O verbo POST deve permitir registrar usuário quando name, e-mail e password forem válidos.
- ✅ CT2 - Data: Enviar campos obrigatórios ausentes, vazios, nulos, tipos incompatíveis e campos extras para verificar aderência ao esquema do Swagger.
- ✅ CT3 - Errors: Verificar retornos 201 (Usuário criado), 400 (Campos obrigatórios ausentes) e 409 (E-mail já cadastrado).
- ✅ CT4 - Security: Explorar envio de scripts, HTML, SQL-like strings e caracteres especiais em name, e-mail e password para descobrir se a API sanitiza ou rejeita entradas perigosas.
- ✅ CT5 - Responsiveness: Verificar tempo de resposta e estabilidade ao registrar usuários em sequência, incluindo tentativas com e-mails duplicados.

#### US03 - POST /api/auth/login

- ✅ CT1 - Verbs: O verbo POST deve permitir autenticar usuário com e-mail e password válidos.
- ✅ CT2 - Data: Enviar e-mail inexistente, password incorreto, campos ausentes, campos vazios e tipos incompatíveis para descobrir se a API valida credenciais sem ambiguidade.
- ✅ CT3 - Errors: Verificar retornos 200 (Login realizado), 400 (Campos obrigatórios ausentes) e 401 (Credenciais inválidas).
- ✅ CT4 - Security: Explorar se mensagens de erro de login não revelam se o e-mail existe, se a senha está incorreta ou detalhes internos da autenticação.
- ✅ CT5 - Responsiveness: Verificar tempo de resposta em múltiplas tentativas de login válidas e inválidas para identificar degradação ou comportamento inconsistente.

### Foco em Autorização (VADER):

#### US04 - GET /api/equipment

- ✅ CT1 - Authorization: A listagem de equipamentos deve exigir token Bearer válido.
- ✅ CT2 - Authorization: Explorar token ausente, token inválido, token expirado, token sem prefixo Bearer e header Authorization malformado para verificar retorno 401.
- ✅ CT3 - Data: Verificar se a resposta 200 contém apenas os campos previstos no Swagger: ID, name, type, description, dailyRate, status, createdAt e updatedAt.
- ✅ CT4 - Errors: Verificar se falhas de autenticação retornam mensagem controlada sem stack trace ou detalhes do JWT.
- ✅ CT5 - Responsiveness: Verificar tempo de resposta da listagem com muitos equipamentos cadastrados e chamadas repetidas autenticadas.

#### US05 - POST /api/equipment

- ✅ CT1 - Verbs: O verbo POST deve permitir cadastrar equipamento quando name, type e dailyRate forem válidos.
- ✅ CT2 - Authorization: Usuários sem token, com token inválido ou token expirado não devem conseguir cadastrar equipamentos.
- ✅ CT3 - Data: Enviar name, type e dailyRate ausentes, vazios, nulos, com tipos incompatíveis e com campos extras para verificar aderência ao contrato.
- ✅ CT4 - Data: Explorar dailyRate com string, zero, número negativo, decimal válido, valor muito alto e notação incomum para descobrir limites de validação de preço.
- ✅ CT5 - Errors: Verificar retornos 201 (Equipamento criado), 400 (Payload inválido) e 401 (Token ausente ou inválido).
- ✅ CT6 - Security: Enviar scripts, HTML e caracteres especiais em name, type e description para verificar se dados perigosos não são armazenados ou retornados de forma insegura.
- ✅ CT7 - Responsiveness: Verificar tempo de resposta e consistência ao cadastrar equipamentos em sequência.

#### US06 - GET /api/equipment/{id}

- ✅ CT1 - Verbs: O verbo GET deve permitir consultar equipamento por ID existente.
- ✅ CT2 - Authorization: A consulta por ID deve bloquear acesso sem token, com token inválido ou token expirado.
- ✅ CT3 - Data: Explorar ID existente, inexistente, zero, negativo, decimal, texto, símbolos e valor muito alto para descobrir como a API diferencia entrada inválida de recurso inexistente.
- ✅ CT4 - Errors: Verificar retornos 200 (Equipamento encontrado), 401 (Token ausente ou inválido) e 404 (Equipamento não encontrado), observando se ID inválido causa erro 500.
- ✅ CT5 - Security: Enviar parâmetros de rota com scripts, traversal strings e caracteres codificados para verificar robustez contra entradas maliciosas.

#### US07 - PUT /api/equipment/{id}

- ✅ CT1 - Verbs: O verbo PUT deve permitir alterar equipamento existente com payload válido.
- ✅ CT2 - Authorization: Alterações devem ser bloqueadas sem token, com token inválido ou token expirado.
- ✅ CT3 - Data: Enviar payload parcial, campos extras, campos nulos, dailyRate inválido e tipos incompatíveis para verificar se apenas campos permitidos são alterados.
- ✅ CT4 - Errors: Verificar retornos 200 (Equipamento alterado), 400 (Payload inválido), 401 (Token ausente ou inválido) e 404 (Equipamento não encontrado).
- ✅ CT5 - Security: Explorar scripts e HTML em name, type e description para verificar risco de armazenamento inseguro de conteúdo.
- ✅ CT6 - Responsiveness: Verificar tempo de resposta e consistência em alterações consecutivas do mesmo equipamento.

#### US08 - DELETE /api/equipment/{id}

- ✅ CT1 - Verbs: O verbo DELETE deve permitir excluir equipamento existente sem locação ativa.
- ✅ CT2 - Authorization: Exclusões devem ser bloqueadas sem token, com token inválido ou token expirado.
- ✅ CT3 - Data: Explorar ID inexistente, ID inválido, ID negativo e equipamento já excluído para verificar comportamento de busca e remoção.
- ✅ CT4 - Errors: Verificar retornos 204 (Equipamento excluído), 401 (Token ausente ou inválido), 404 (Equipamento não encontrado) e 409 (Equipamento possui locação ativa).
- ✅ CT5 - Business: Tentar excluir equipamento com locação ativa para descobrir se a API protege o histórico operacional e evita quebra de relacionamento.

#### US09 - GET /api/equipment/{id}/status

- ✅ CT1 - Verbs: O verbo GET deve permitir consultar status de equipamento existente.
- ✅ CT2 - Authorization: A consulta de status deve exigir token Bearer válido.
- ✅ CT3 - Data: Explorar IDs válidos, inexistentes e inválidos para verificar se o status é retornado apenas para equipamento existente.
- ✅ CT4 - Errors: Verificar retornos 200 (Status do equipamento), 401 (Token ausente ou inválido) e 404 (Equipamento não encontrado).
- ✅ CT5 - Business: Verificar se o status alterna corretamente entre available e rented após criação de locação e devolução.

### Foco em Regras de Negócio (Datas):

#### US10 - GET /api/rentals

- ✅ CT1 - Verbs: O verbo GET deve permitir listar locações autenticadas.
- ✅ CT2 - Authorization: A listagem de locações deve bloquear token ausente, inválido ou expirado.
- ✅ CT3 - Data: Verificar se os registros retornam ID, userId, equipmentId, startDate, expectedReturnDate, status, createdAt e updatedAt conforme o Swagger.
- ✅ CT4 - Errors: Verificar retorno 200 (Lista de locações) e 401 (Token ausente ou inválido).
- ✅ CT5 - Responsiveness: Explorar volume alto de locações ativas e devolvidas para avaliar tempo de resposta, duplicidade e ordenação dos registros.

#### US11 - POST /api/rentals

- ✅ CT1 - Verbs: O verbo POST deve permitir registrar locação para equipamento disponível.
- ✅ CT2 - Authorization: A criação de locação deve bloquear usuário sem token, token inválido ou token expirado.
- ✅ CT3 - Data: Enviar equipmentId ausente, nulo, texto, negativo, inexistente e com tipo decimal para verificar validação de identificador.
- ✅ CT4 - Data: Enviar startDate e expectedReturnDate em formatos inválidos, datas impossíveis, valores nulos e strings não parseáveis para descobrir limites de validação.
- ✅ CT5 - Business: Criar locação com expectedReturnDate anterior a startDate para descobrir se a API impede conflito cronológico de datas.
- ✅ CT6 - Business: Criar locação com startDate igual a expectedReturnDate para descobrir se a regra aceita ou rejeita diária única.
- ✅ CT7 - Business: Tentar locar equipamento com status rented para verificar se a API retorna 409 (Equipamento indisponível).
- ✅ CT8 - Errors: Verificar retornos 201 (Locação registrada), 400 (Payload inválido), 401 (Token ausente ou inválido), 404 (Equipamento não encontrado) e 409 (Equipamento indisponível).
- ✅ CT9 - Responsiveness: Explorar múltiplas requisições simultâneas para o mesmo equipmentId disponível para descobrir risco de dupla locação.

### Foco em Dados e Erros (VADER):

#### US12 - GET /api/rentals/returns

- ✅ CT1 - Verbs: O verbo GET deve permitir listar devoluções autenticadas.
- ✅ CT2 - Authorization: A listagem de devoluções deve bloquear token ausente, inválido ou expirado.
- ✅ CT3 - Data: Verificar se cada devolução retorna ID, rentalId, equipmentId, userId, returnDate, condition, notes e createdAt conforme o Swagger.
- ✅ CT4 - Errors: Verificar retorno 200 (Lista de devoluções) e 401 (Token ausente ou inválido).
- ✅ CT5 - Responsiveness: Explorar volume alto de devoluções para verificar tempo de resposta, consistência e ausência de registros duplicados.

#### US13 - POST /api/rentals/returns

- ✅ CT1 - Verbs: O verbo POST deve permitir registrar devolução para locação ativa.
- ✅ CT2 - Authorization: O registro de devolução deve bloquear usuário sem token, token inválido ou token expirado.
- ✅ CT3 - Data: Enviar rentalId ausente, nulo, texto, negativo, inexistente e com tipo decimal para verificar validação do vínculo com a locação.
- ✅ CT4 - Data: Enviar returnDate ausente, nulo, inválido, impossível e anterior à data de retirada para verificar validação cronológica.
- ✅ CT5 - Data: Enviar condition ausente, vazia, nula, muito longa e com valores inesperados para avaliar consistência do registro de devolução.
- ✅ CT6 - Business: Tentar devolver locação já devolvida para verificar se a API retorna 409 e impede duplicidade operacional.
- ✅ CT7 - Business: Verificar se devolução válida altera a locação para returned e o equipamento para available.
- ✅ CT8 - Errors: Verificar retornos 201 (Devolução registrada), 400 (Payload inválido), 401 (Token ausente ou inválido), 404 (Locação não encontrada) e 409 (Locação já devolvida ou inconsistente).
- ✅ CT9 - Responsiveness: Explorar requisições simultâneas de devolução para a mesma rentalId para descobrir risco de processamento duplicado.

### Foco em Segurança/Entradas:

#### US14 - Fluxo E2E de locação e devolução

- ✅ CT1 - VADER: Registrar usuário, autenticar, cadastrar equipamento, criar locação, consultar status, registrar devolução e consultar status novamente para verificar consistência do fluxo completo.
- ✅ CT2 - Verbs: Explorar verbos incorretos nos endpoints do fluxo E2E para descobrir se a API rejeita operações fora do contrato sem mudar estado.
- ✅ CT3 - Authorization: Executar o fluxo alternando token válido, token ausente e token inválido para verificar se endpoints protegidos não permitem avanço indevido.
- ✅ CT4 - Data: Alterar tipos de dados entre etapas do fluxo, como string em campo inteiro, número em campo textual e datas inválidas, para verificar robustez da validação.
- ✅ CT5 - Errors: Validar se erros intermediários não deixam equipamento alugado sem locação ativa, locação ativa sem equipamento rented ou devolução sem vínculo válido.
- ✅ CT6 - Responsiveness: Verificar tempo de resposta do fluxo completo e consistência do estado quando o fluxo é repetido com diferentes equipamentos.

#### US15 - Entradas maliciosas e robustez

- ✅ CT1 - Data: Enviar payloads com campos a mais e campos faltando em cadastro, equipamento, locação e devolução para verificar aderência ao Swagger.
- ✅ CT2 - Security: Enviar scripts, HTML, SQL-like strings, caracteres especiais e caracteres de controle em campos textuais para descobrir risco de injeção ou armazenamento inseguro.
- ✅ CT3 - Security: Enviar parâmetros de rota codificados, traversal strings e identificadores malformados nos endpoints /api/equipment/{id} e /api/equipment/{id}/status.
- ✅ CT4 - Errors: Verificar se entradas maliciosas retornam erro controlado e não expõem stack trace, estrutura de banco, segredo JWT ou detalhes internos.
- ✅ CT5 - Responsiveness: Explorar payloads grandes em description e notes para verificar tempo de resposta, truncamento e estabilidade da API.

#### US16 - Concorrência e consistência de negócio

- ✅ CT1 - Responsiveness: Enviar múltiplas criações de locação simultâneas para o mesmo equipamento disponível para verificar se somente uma locação ativa é permitida.
- ✅ CT2 - Responsiveness: Enviar múltiplas devoluções simultâneas para a mesma locação ativa para verificar se somente uma devolução é registrada.
- ✅ CT3 - Errors: Verificar se conflitos de concorrência retornam 409 quando houver risco de dupla locação, devolução duplicada ou estado inconsistente.
- ✅ CT4 - Business: Conferir se equipamento com locação ativa não pode ser excluído mesmo sob chamadas paralelas de DELETE e POST /api/rentals.
- ✅ CT5 - Business: Conferir se falhas no meio do fluxo não deixam estados divergentes entre equipment.status e rental.status.
