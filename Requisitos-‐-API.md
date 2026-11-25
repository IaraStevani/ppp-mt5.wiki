# Requisitos da API de Locação de Equipamentos

## Requisitos Funcionais

### RF01 - Verificar saúde da API

- A API deve disponibilizar o endpoint GET /api/health para consulta de disponibilidade do serviço.
- A API deve retornar 200 quando estiver disponível.
- A resposta deve informar o status operacional da API.

### RF02 - Registrar usuário

- A API deve permitir o cadastro de um novo usuário por meio do endpoint POST /api/auth/register.
- A API deve exigir os campos name, email e password para criação do usuário.
- A API deve retornar 201 quando o usuário for criado com sucesso.
- A API deve retornar 400 quando campos obrigatórios estiverem ausentes, vazios ou inválidos.
- A API deve retornar 409 quando o e-mail informado já estiver cadastrado.

### RF03 - Autenticar usuário

- A API deve permitir autenticação por meio do endpoint POST /api/auth/login.
- A API deve exigir email e password para realizar login.
- A API deve retornar 200 quando as credenciais forem válidas.
- A API deve retornar o usuário autenticado e um token JWT após login bem-sucedido.
- A API deve retornar 400 quando campos obrigatórios estiverem ausentes.
- A API deve retornar 401 quando as credenciais forem inválidas.

### RF04 - Listar equipamentos

- A API deve permitir a listagem de equipamentos por meio do endpoint GET /api/equipment.
- A API deve exigir token de autenticação válido para listar equipamentos.
- A API deve retornar 200 com a lista de equipamentos cadastrados.
- Cada equipamento listado deve conter dados como id, name, type, description, dailyRate, status, createdAt e updatedAt.
- A API deve retornar 401 quando o token estiver ausente, inválido ou expirado.

### RF05 - Cadastrar equipamento

- A API deve permitir o cadastro de equipamentos por meio do endpoint POST /api/equipment.
- A API deve exigir token de autenticação válido para cadastrar equipamentos.
- A API deve exigir os campos name, type e dailyRate.
- A API deve permitir o envio opcional do campo description.
- A API deve retornar 201 quando o equipamento for cadastrado com sucesso.
- A API deve retornar 400 quando o payload estiver inválido ou com campos obrigatórios ausentes.
- A API deve retornar 401 quando o usuário não estiver autenticado.

### RF06 - Consultar equipamento por ID

- A API deve permitir consulta de equipamento específico por meio do endpoint GET /api/equipment/{id}.
- A API deve exigir token de autenticação válido para consultar equipamento por ID.
- A API deve retornar 200 quando o equipamento existir.
- A API deve retornar 404 quando o equipamento não for encontrado.
- A API deve retornar 401 quando o token estiver ausente, inválido ou expirado.

### RF07 - Alterar equipamento

- A API deve permitir alteração de equipamento por meio do endpoint PUT /api/equipment/{id}.
- A API deve exigir token de autenticação válido para alterar equipamentos.
- A API deve permitir alteração dos campos name, type, description e dailyRate.
- A API deve retornar 200 quando o equipamento for alterado com sucesso.
- A API deve retornar 400 quando o payload estiver inválido.
- A API deve retornar 404 quando o equipamento não for encontrado.
- A API deve retornar 401 quando o usuário não estiver autenticado.

### RF08 - Excluir equipamento

- A API deve permitir exclusão de equipamento por meio do endpoint DELETE /api/equipment/{id}.
- A API deve exigir token de autenticação válido para excluir equipamentos.
- A API deve retornar 204 quando o equipamento for excluído com sucesso.
- A API deve retornar 404 quando o equipamento não for encontrado.
- A API deve retornar 409 quando o equipamento possuir locação ativa.
- A API deve retornar 401 quando o usuário não estiver autenticado.

### RF09 - Consultar status do equipamento

- A API deve permitir consulta do status de um equipamento por meio do endpoint GET /api/equipment/{id}/status.
- A API deve exigir token de autenticação válido para consultar o status.
- A API deve retornar 200 com o equipmentId e o status do equipamento.
- A API deve retornar 404 quando o equipamento não for encontrado.
- A API deve retornar 401 quando o token estiver ausente, inválido ou expirado.

### RF10 - Listar locações

- A API deve permitir listagem de locações por meio do endpoint GET /api/rentals.
- A API deve exigir token de autenticação válido para listar locações.
- A API deve retornar 200 com a lista de locações.
- Cada locação deve conter id, userId, equipmentId, startDate, expectedReturnDate, status, createdAt e updatedAt.
- A API deve retornar 401 quando o usuário não estiver autenticado.

### RF11 - Registrar locação

- A API deve permitir criação de locação por meio do endpoint POST /api/rentals.
- A API deve exigir token de autenticação válido para registrar locação.
- A API deve exigir os campos equipmentId, startDate e expectedReturnDate.
- A API deve retornar 201 quando a locação for registrada com sucesso.
- A API deve retornar 400 quando o payload estiver inválido.
- A API deve retornar 404 quando o equipamento informado não existir.
- A API deve retornar 409 quando o equipamento estiver indisponível.
- A API deve impedir locação com data de devolução prevista anterior à data de retirada.
- A API deve impedir dupla locação ativa para o mesmo equipamento.

### RF12 - Listar devoluções

- A API deve permitir listagem de devoluções por meio do endpoint GET /api/rentals/returns.
- A API deve exigir token de autenticação válido para listar devoluções.
- A API deve retornar 200 com a lista de devoluções.
- Cada devolução deve conter id, rentalId, equipmentId, userId, returnDate, condition, notes e createdAt.
- A API deve retornar 401 quando o usuário não estiver autenticado.

### RF13 - Registrar devolução

- A API deve permitir registro de devolução por meio do endpoint POST /api/rentals/returns.
- A API deve exigir token de autenticação válido para registrar devolução.
- A API deve exigir os campos rentalId, returnDate e condition.
- A API deve permitir o envio opcional do campo notes.
- A API deve retornar 201 quando a devolução for registrada com sucesso.
- A API deve retornar 400 quando o payload estiver inválido.
- A API deve retornar 404 quando a locação não for encontrada.
- A API deve retornar 409 quando a locação já tiver sido devolvida ou estiver inconsistente.
- A API deve atualizar o status da locação para returned após devolução válida.
- A API deve atualizar o status do equipamento para available após devolução válida.

### RF14 - Buscar registros por identificador

- A API deve permitir busca de equipamento por identificador no endpoint GET /api/equipment/{id}.
- A API deve permitir busca de status de equipamento por identificador no endpoint GET /api/equipment/{id}/status.
- A API deve diferenciar registros inexistentes de entradas inválidas.
- A API deve retornar mensagens de erro compreensíveis quando o identificador informado não puder ser processado.

### RF15 - Controlar estados operacionais

- A API deve controlar o status de equipamentos usando os estados available e rented.
- A API deve controlar o status de locações usando os estados active e returned.
- A API deve manter coerência entre locação ativa e equipamento alugado.
- A API deve manter coerência entre locação devolvida e equipamento disponível.

## Requisitos Não Funcionais

### RNF01 - Segurança de autenticação

- A API deve proteger endpoints de equipamentos, locações e devoluções com autenticação Bearer JWT.
- A API deve rejeitar tokens ausentes, inválidos, expirados ou malformados.
- A API não deve expor senha, segredo de token ou detalhes sensíveis nas respostas.

### RNF02 - Autorização e controle de acesso

- A API deve impedir que usuários não autenticados cadastrem, alterem, excluam, consultem ou movimentem equipamentos.
- A API deve retornar 401 para tentativas de acesso sem autenticação válida.
- A API deve manter comportamento consistente de autorização em todos os endpoints protegidos.

### RNF03 - Validação de dados

- A API deve validar tipos de dados recebidos em campos numéricos, textuais e datas.
- A API deve rejeitar campos obrigatórios ausentes, nulos, vazios ou com tipos incompatíveis.
- A API deve validar formatos de data nos campos startDate, expectedReturnDate e returnDate.
- A API deve validar formato de e-mail no cadastro e no login.

### RNF04 - Tratamento de erros

- A API deve retornar códigos HTTP compatíveis com o tipo de falha: 400, 401, 404 ou 409.
- A API deve retornar mensagens de erro claras e compreensíveis.
- A API não deve retornar stack trace, detalhes de banco de dados ou exceções internas para o consumidor.
- A API deve evitar respostas 500 para falhas previsíveis de validação, autenticação, busca ou conflito de negócio.

### RNF05 - Integridade de negócio

- A API deve impedir conflitos de datas em locações e devoluções.
- A API deve impedir que equipamento com locação ativa seja excluído.
- A API deve impedir que equipamento indisponível receba nova locação ativa.
- A API deve impedir devolução duplicada para a mesma locação.
- A API deve manter consistência entre o histórico de locações, devoluções e status do equipamento.

### RNF06 - Segurança de entradas

- A API deve tratar entradas com scripts, HTML, caracteres especiais, comandos e SQL-like strings sem executar conteúdo malicioso.
- A API deve sanitizar ou rejeitar entradas perigosas em campos textuais como name, description, condition e notes.
- A API deve tratar identificadores inválidos em path parameters sem expor comportamento inseguro.

### RNF07 - Responsividade

- A API deve responder listagens de equipamentos, locações e devoluções em tempo aceitável mesmo com crescimento do volume de dados.
- A API deve manter estabilidade em chamadas repetidas aos endpoints principais.
- A API deve responder a conflitos de concorrência sem degradar o serviço.

### RNF08 - Concorrência

- A API deve impedir dupla locação em requisições simultâneas para o mesmo equipamento.
- A API deve impedir devolução duplicada em requisições simultâneas para a mesma locação.
- A API deve manter transições de status consistentes mesmo sob chamadas paralelas.

### RNF09 - Consistência de resposta

- A API deve retornar respostas em JSON nos endpoints que possuem corpo de resposta.
- A API deve manter estrutura padronizada para mensagens de erro.
- A API deve retornar os campos definidos no contrato OpenAPI para usuários, equipamentos, locações e devoluções.

### RNF10 - Manutenibilidade do contrato

- A API deve manter aderência ao contrato descrito em resources/swagger.json.
- A API deve preservar compatibilidade dos endpoints, métodos, campos obrigatórios e códigos de resposta documentados.
- Alterações no comportamento da API devem ser refletidas no contrato OpenAPI.
