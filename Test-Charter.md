# Test Charters para a API de Locação de Equipamentos

| Alvo | Test Charter |
|---|---|
| US01 - GET /api/health | Explore GET /api/health com métodos HTTP alternativos como POST, PUT, PATCH e DELETE para descobrir se a API rejeita operações não suportadas sem afetar a disponibilidade do health check. |
| US02 - POST /api/auth/register | Explore POST /api/auth/register com métodos HTTP diferentes de POST para descobrir se a API impede criações de usuário por verbos indevidos e retorna erro coerente para método não permitido. |
| US03 - POST /api/auth/login | Explore POST /api/auth/login com métodos GET, PUT e DELETE para descobrir se credenciais não são processadas por rotas ou verbos não previstos no contrato. |
| US04 - GET /api/equipment | Explore GET /api/equipment com os métodos POST, PUT, PATCH e DELETE usando token válido para descobrir se a API diferencia corretamente consulta, criação, alteração e exclusão de equipamentos. |
| US05 - POST /api/rentals | Explore POST /api/rentals com métodos GET, PUT, PATCH e DELETE usando payload válido de locação para descobrir se a API bloqueia registros de locação por verbos não permitidos. |
| US06 - POST /api/rentals/returns | Explore POST /api/rentals/returns com métodos GET, PUT, PATCH e DELETE usando payload válido de devolução para descobrir se a API evita devoluções acidentais por uso incorreto de método HTTP. |
| US07 - GET /api/equipment | Explore GET /api/equipment com token ausente, token malformado e token expirado para descobrir se a API protege a listagem de equipamentos contra acesso indevido. |
| US08 - POST /api/equipment | Explore POST /api/equipment com usuários sem token e tokens inválidos para descobrir se a API bloqueia cadastro indevido de equipamentos e retorna 401 sem persistir dados. |
| US09 - PUT /api/equipment/{id} | Explore PUT /api/equipment/{id} com token ausente, token inválido e token de outro usuário para descobrir se a API impede alterações não autorizadas em equipamentos cadastrados. |
| US10 - DELETE /api/equipment/{id} | Explore DELETE /api/equipment/{id} com credenciais ausentes ou inválidas para descobrir se a API protege exclusões de equipamentos contra usuários sem permissão. |
| US11 - GET /api/rentals | Explore GET /api/rentals com token ausente, token inválido e token de usuário diferente para descobrir se a API evita exposição indevida do histórico de locações. |
| US12 - POST /api/rentals | Explore POST /api/rentals com token ausente, token malformado e token expirado para descobrir se a API impede criação de locação por usuário não autenticado. |
| US13 - POST /api/rentals/returns | Explore POST /api/rentals/returns com token ausente, token inválido e token expirado para descobrir se a API bloqueia registro de devolução por usuários não autenticados. |
| US14 - POST /api/auth/register | Explore POST /api/auth/register com name, email e password ausentes, vazios, nulos e com tipos incorretos para descobrir se a API valida campos obrigatórios antes de criar usuários. |
| US15 - POST /api/auth/register | Explore POST /api/auth/register com e-mails duplicados, e-mails sem formato válido e variações de caixa no e-mail para descobrir se a API preserva unicidade e consistência do cadastro. |
| US16 - POST /api/auth/login | Explore POST /api/auth/login com combinações de e-mail inexistente, senha incorreta, campos vazios e tipos inválidos para descobrir se a API rejeita credenciais inválidas sem revelar dados sensíveis. |
| US17 - POST /api/equipment | Explore POST /api/equipment com name, type e dailyRate ausentes, vazios, nulos e com tipos incompatíveis para descobrir se a API bloqueia equipamentos incompletos ou estruturalmente inválidos. |
| US18 - POST /api/equipment | Explore POST /api/equipment com dailyRate negativo, zero, texto, decimal extremo e valor muito alto para descobrir se a API protege a precificação da locação contra dados financeiramente inválidos. |
| US19 - PUT /api/equipment/{id} | Explore PUT /api/equipment/{id} com payload parcial, campos extras e valores nulos para descobrir se a API atualiza apenas dados permitidos sem corromper informações existentes. |
| US20 - GET /api/equipment/{id} | Explore GET /api/equipment/{id} com id numérico inexistente, zero, negativo e muito alto para descobrir se a API diferencia corretamente equipamento inexistente de requisição malformada. |
| US21 - GET /api/equipment/{id}/status | Explore GET /api/equipment/{id}/status com ids válidos, inexistentes e inconsistentes com locações ativas para descobrir se o status do equipamento reflete corretamente sua disponibilidade. |
| US22 - POST /api/rentals | Explore POST /api/rentals com equipmentId ausente, nulo, texto, negativo e inexistente para descobrir se a API impede locações vinculadas a equipamentos inválidos. |
| US23 - POST /api/rentals | Explore POST /api/rentals com startDate e expectedReturnDate em formatos inválidos, datas impossíveis e valores nulos para descobrir se a API valida datas antes de registrar a locação. |
| US24 - POST /api/rentals/returns | Explore POST /api/rentals/returns com rentalId ausente, inexistente, nulo e em tipo texto para descobrir se a API rejeita devoluções sem locação válida associada. |
| US25 - POST /api/rentals/returns | Explore POST /api/rentals/returns com condition ausente, vazia, nula, muito longa e contendo valores inesperados para descobrir se a API preserva a qualidade do registro de devolução. |
| US26 - GET /api/equipment/{id} | Explore GET /api/equipment/{id} com id em formato alfabético, símbolos e SQL-like strings para descobrir se a API retorna erro controlado sem expor stack trace ou erro interno. |
| US27 - PUT /api/equipment/{id} | Explore PUT /api/equipment/{id} com JSON malformado e content-type incorreto para descobrir se a API responde com erro de cliente claro sem falhar com 500. |
| US28 - POST /api/rentals | Explore POST /api/rentals com payload malformado, campos aninhados inesperados e arrays no lugar de objeto para descobrir se a API trata exceções de validação sem instabilidade. |
| US29 - POST /api/rentals/returns | Explore POST /api/rentals/returns com datas inválidas, rentalId inválido e corpo vazio para descobrir se a API diferencia erro de validação, locação inexistente e conflito de negócio. |
| US30 - DELETE /api/equipment/{id} | Explore DELETE /api/equipment/{id} com equipamento inexistente, id inválido e equipamento com locação ativa para descobrir se a API retorna 404, 400 ou 409 conforme o risco real. |
| US31 - GET /api/equipment | Explore GET /api/equipment com muitos equipamentos cadastrados e consultas repetidas autenticadas para descobrir se a listagem permanece responsiva e estável sob volume. |
| US32 - GET /api/rentals | Explore GET /api/rentals com histórico grande de locações ativas e devolvidas para descobrir se a API mantém tempo de resposta aceitável sem truncar ou duplicar registros. |
| US33 - POST /api/equipment | Explore POST /api/equipment com cadastros consecutivos e payloads de descrição extensa para descobrir se a API sustenta criação em sequência sem degradar ou perder dados. |
| US34 - POST /api/rentals | Explore POST /api/rentals com múltiplas tentativas simultâneas para o mesmo equipmentId disponível para descobrir se a API evita dupla locação e responde aos conflitos de concorrência. |
| US35 - POST /api/rentals/returns | Explore POST /api/rentals/returns com devoluções repetidas e próximas no tempo para a mesma locação para descobrir se a API evita processamento duplicado e mantém respostas consistentes. |
| US36 - POST /api/rentals | Explore POST /api/rentals com expectedReturnDate anterior a startDate para descobrir se a API impede locações com período invertido e retorna mensagem de validação compreensível. |
| US37 - POST /api/rentals | Explore POST /api/rentals com startDate igual a expectedReturnDate para descobrir se a API aceita ou rejeita locações de diária única conforme a regra de negócio esperada. |
| US38 - POST /api/rentals | Explore POST /api/rentals com datas muito antigas, datas futuras distantes e datas no limite de virada de ano para descobrir se a API trata períodos de locação de forma consistente. |
| US39 - POST /api/rentals | Explore POST /api/rentals com um equipamento já marcado como rented para descobrir se a API bloqueia nova locação concorrente e retorna conflito de disponibilidade. |
| US40 - DELETE /api/equipment/{id} | Explore DELETE /api/equipment/{id} com equipamento associado a locação ativa para descobrir se a API impede exclusão que quebraria o histórico operacional. |
| US41 - POST /api/rentals/returns | Explore POST /api/rentals/returns com rentalId já devolvido para descobrir se a API impede devolução duplicada e preserva o estado returned da locação. |
| US42 - POST /api/rentals/returns | Explore POST /api/rentals/returns com returnDate anterior a startDate da locação para descobrir se a API bloqueia devolução cronologicamente inconsistente. |
| US43 - POST /api/rentals/returns | Explore POST /api/rentals/returns com returnDate posterior a expectedReturnDate e notes explicativas para descobrir se a API registra devolução tardia sem corromper status do equipamento. |
| US44 - POST /api/auth/register | Explore POST /api/auth/register com caracteres especiais, HTML e scripts nos campos name, email e password para descobrir se a API sanitiza entradas e evita persistir conteúdo executável. |
| US45 - POST /api/auth/login | Explore POST /api/auth/login com payloads contendo SQL-like strings e caracteres de controle em email e password para descobrir se a API resiste a tentativas de injeção. |
| US46 - GET /api/equipment/{id} | Explore GET /api/equipment/{id} com path parameters contendo scripts, encoded characters e traversal strings para descobrir se a API valida rotas dinâmicas sem expor comportamento inseguro. |
| US47 - POST /api/equipment | Explore POST /api/equipment com scripts, tags HTML e caracteres especiais em name, type e description para descobrir se dados de equipamentos são armazenados e retornados de forma segura. |
| US48 - POST /api/rentals/returns | Explore POST /api/rentals/returns com scripts e comandos em condition e notes para descobrir se a API evita injeção de conteúdo em registros históricos de devolução. |
| US49 - GET /api/equipment | Explore GET /api/equipment com base de dados contendo equipamentos disponíveis, alugados e recém-alterados para descobrir se a listagem reflete o estado atual do inventário. |
| US50 - GET /api/equipment/{id} | Explore GET /api/equipment/{id} com equipamentos recém-criados, alterados e excluídos para descobrir se a consulta por ID acompanha corretamente o ciclo de vida do equipamento. |
| US51 - GET /api/rentals/returns | Explore GET /api/rentals/returns com devoluções de diferentes usuários, equipamentos e datas para descobrir se a listagem apresenta registros completos sem misturar relacionamentos. |
