# Plano de Casos de Teste de API - VADER

Fonte: `resources/swagger.json` e implementação em `src`.

**API: Locação de Equipamentos para Construção de Rodovias**

<details>
<summary>Índice</summary>

- [Escopo](#escopo)
- [Pré-condições e Dados de Teste](#pré-condições-e-dados-de-teste)
- [Fluxo Base E2E](#fluxo-base-e2e)
- [V - Verbs](#v---verbs)
- [A - Authorization](#a---authorization)
- [D - Data](#d---data)
- [E - Errors](#e---errors)
- [R - Responsiveness](#r---responsiveness)
- [Health - Verifica Saúde da API](#health---verifica-saúde-da-api)
- [Equipamentos](#equipamentos)
- [Locações e Devoluções](#locações-e-devoluções)

</details>


Base URL: `http://localhost:3000`

## Escopo

| Método | Endpoint | Funcionalidade | Autenticação |
|---|---|---|---|
| GET | `/api/health` | Verifica saúde da API | Público |
| POST | `/api/auth/register` | Registra usuário | Público |
| POST | `/api/auth/login` | Realiza login | Público |
| GET | `/api/equipment` | Lista equipamentos | Bearer JWT |
| POST | `/api/equipment` | Cadastra equipamento | Bearer JWT |
| GET | `/api/equipment/{id}` | Consulta equipamento por ID | Bearer JWT |
| PUT | `/api/equipment/{id}` | Altera equipamento | Bearer JWT |
| DELETE | `/api/equipment/{id}` | Exclui equipamento | Bearer JWT |
| GET | `/api/equipment/{id}/status` | Consulta status do equipamento | Bearer JWT |
| GET | `/api/rentals` | Lista locações | Bearer JWT |
| POST | `/api/rentals` | Registra locação de equipamento | Bearer JWT |
| GET | `/api/rentals/returns` | Lista devoluções | Bearer JWT |
| POST | `/api/rentals/returns` | Registra devolução de equipamento | Bearer JWT |

## Pré-condições e Dados de Teste

| Item | Dado |
|---|---|
| Usuário válido novo | `name: Maria Oliveira`, `email: maria.api.vader@example.com`, `password: senha123` |
| Usuário previamente cadastrado | Mesmo payload do usuário válido, criado antes dos testes de login e duplicidade |
| Credenciais válidas | `email: maria.api.vader@example.com`, `password: senha123` |
| Credenciais inválidas | `email: maria.api.vader@example.com`, `password: senha-incorreta` |
| Token válido | Gerado por cadastro ou login bem-sucedido. |
| Token inválido | `Authorization: Bearer token-inválido` |
| Equipamento válido | `name: Escavadeira hidráulica`, `type: terraplenagem`, `description: Escavadeira para corte e carregamento de solo`, `dailyRate: 1200` |
| Locação válida | `equipmentId` de equipamento `available`, `startDate: 2026-08-05`, `expectedReturnDate: 2026-08-12` |
| Devolução válida | `rentalId` de locação `active`, `returnDate: 2026-08-10`, `condition: bom`, `notes: Sem avarias` |

## Fluxo Base E2E

| Passo | Ação | Resultado esperado |
|---:|---|---|
| 1 | `POST /api/auth/register` com usuário novo | Status `201`; retorna `user` sanitizado e `token`. |
| 2 | Validar corpo da resposta do cadastro | `user` contém `id`, `name`, `email`, `createdAt`, `updatedAt`; não retorna `password` nem `passwordHash`. |
| 3 | `POST /api/auth/login` com o email e senha cadastrados | Status `200`; retorna `user` sanitizado e novo `token`. |
| 4 | Usar o token em um endpoint protegido, por exemplo `GET /api/equipment` | Token deve autenticar; endpoint protegido não deve retornar `401`. |
| 5 | `POST /api/equipment` com token válido | Status `201`; equipamento criado com `status: available`. |
| 6 | `GET /api/equipment/{id}/status` | Status `200`; status `available`. |
| 7 | `POST /api/rentals` para o equipamento criado | Status `201`; locação criada com `status: active`. |
| 8 | `GET /api/equipment/{id}/status` | Status `200`; status `rented`. |
| 9 | `POST /api/rentals/returns` para a locação ativa | Status `201`; devolução registrada. |
| 10 | `GET /api/equipment/{id}/status` | Status `200`; status `available`. |

## V - Verbs

| ID | Cenário | Esperado |
|---|---|---|
| V1 | Executar `POST /api/auth/register` com payload válido. | `201` com objeto `user` e `token` JWT. |
| V2 | Executar `POST /api/auth/login` com credenciais válidas. | `200` com objeto `user` e `token` JWT. |
| V3 | Executar `GET /api/auth/register`. | Esperado contratual: método não suportado. Como não há handler `405`, a API tende a responder `404`; registrar divergência se não seguir um padrão de erro. |
| V4 | Executar `GET /api/auth/login`. | Esperado contratual: método não suportado. Como não há handler `405`, a API tende a responder `404`; registrar divergência se não seguir um padrão de erro. |
| V5 | Executar `PUT`, `PATCH` ou `DELETE` em `/api/auth/register`. | Método não deve criar usuário; esperado `404` ou `405`, sem efeitos colaterais. |
| V6 | Executar `PUT`, `PATCH` ou `DELETE` em `/api/auth/login`. | Método não deve autenticar usuário; esperado `404` ou `405`, sem token na resposta. |
| V7 | Executar `OPTIONS /api/auth/register` e `OPTIONS /api/auth/login`. | Resposta coerente com comportamento Express; se houver cabeçalho `Allow`, deve indicar `POST`. |

## A - Authorization

| ID | Cenário | Esperado |
|---|---|---|
| A1 | Registrar usuário sem cabeçalho `Authorization`. | `201` para payload válido; endpoint é público. |
| A2 | Realizar login sem cabeçalho `Authorization`. | `200` para credenciais válidas; endpoint é público. |
| A3 | Registrar usuário enviando `Authorization: Bearer token-inválido`. | Token deve ser ignorado porque rota é pública; resultado depende apenas do payload. |
| A4 | Realizar login enviando `Authorization: Bearer token-inválido`. | Token deve ser ignorado porque rota é pública; resultado depende apenas das credenciais. |
| A5 | Validar token retornado pelo cadastro em endpoint protegido. | Token deve ser aceito até expirar, pois é assinado com JWT e `expiresIn: 1h`. |
| A6 | Validar token retornado pelo login em endpoint protegido. | Token deve ser aceito até expirar, pois é assinado com JWT e `expiresIn: 1h`. |
| A7 | Validar payload do token decodificado. | Deve conter `id`, `name` e `email`; não deve conter senha ou hash. |

## D - Data

### Classes de equivalência - campos obrigatórios do cadastro

Regra real no código: `name`, `email` e `password` são obrigatórios por truthiness. Valores ausentes, vazios, `null`, `false` ou `0` falham.

| Classe | Faixa/Valor | Resultado esperado |
|---|---|---|
| REG-V1 | `name`, `email` e `password` preenchidos | `201` com usuário e token. |
| REG-I1 | `name` ausente, vazio ou valor falsy | `400` com `Nome, email e senha são obrigatórios`. |
| REG-I2 | `email` ausente, vazio ou valor falsy | `400` com `Nome, email e senha são obrigatórios`. |
| REG-I3 | `password` ausente, vazio ou valor falsy | `400` com `Nome, email e senha são obrigatórios`. |
| REG-R1 | `email` sem formato válido, ex. `maria` | Defeito provável: API aceita, apesar do Swagger declarar `format: email`. |
| REG-R2 | `password` muito curta, ex. `1` | Defeito provável: API aceita, pois não há regra mínima de senha. |

### Classes de equivalência - campos obrigatórios do login

Regra real no código: `email` e `password` são obrigatórios por truthiness; credenciais devem existir e bater com hash armazenado.

| Classe | Faixa/Valor | Resultado esperado |
|---|---|---|
| LOG-V1 | Email cadastrado e senha correta | `200` com usuário e token. |
| LOG-I1 | `email` ausente, vazio ou valor falsy | `400` com `Email e senha são obrigatórios`. |
| LOG-I2 | `password` ausente, vazio ou valor falsy | `400` com `Email e senha são obrigatórios`. |
| LOG-I3 | Email não cadastrado | `401` com `Credenciais inválidas`. |
| LOG-I4 | Email cadastrado e senha incorreta | `401` com `Credenciais inválidas`. |

### Casos de dados - cadastro

| ID | Cenário | Esperado |
|---|---|---|
| D1 | Registrar usuário com `name`, `email` e `password` válidos. | `201`; resposta contém `user.id`, `user.name`, `user.email`, `user.createdAt`, `user.updatedAt` e `token`. |
| D2 | Registrar usuário sem `name`. | `400` com `Nome, email e senha são obrigatórios`. |
| D3 | Registrar usuário com `name: ""`. | `400` com `Nome, email e senha são obrigatórios`. |
| D4 | Registrar usuário sem `email`. | `400` com `Nome, email e senha são obrigatórios`. |
| D5 | Registrar usuário com `email: ""`. | `400` com `Nome, email e senha são obrigatórios`. |
| D6 | Registrar usuário sem `password`. | `400` com `Nome, email e senha são obrigatórios`. |
| D7 | Registrar usuário com `password: ""`. | `400` com `Nome, email e senha são obrigatórios`. |
| D8 | Registrar usuário com email já cadastrado. | `409` com `Email já cadastrado`. |
| D9 | Registrar usuário com `email: "maria"` sem formato de email. | Defeito provável: API retorna `201`; esperado pelo contrato seria rejeitar formato inválido. |
| D10 | Registrar usuário com `password: "1"`. | Defeito provável: API retorna `201`; avaliar se deveria haver política mínima de senha. |
| D11 | Registrar usuário com campos extras, ex. `role: "admin"`. | `201`; campos extras não devem aparecer em `user` nem afetar autorização. |
| D12 | Validar que cadastro não retorna `password` nem `passwordHash`. | Resposta não deve expor segredo. |

### Casos de dados - login

| ID | Cenário | Esperado |
|---|---|---|
| D13 | Login com email cadastrado e senha correta. | `200`; resposta contém `user` sanitizado e `token`. |
| D14 | Login sem `email`. | `400` com `Email e senha são obrigatórios`. |
| D15 | Login com `email: ""`. | `400` com `Email e senha são obrigatórios`. |
| D16 | Login sem `password`. | `400` com `Email e senha são obrigatórios`. |
| D17 | Login com `password: ""`. | `400` com `Email e senha são obrigatórios`. |
| D18 | Login com email não cadastrado. | `401` com `Credenciais inválidas`. |
| D19 | Login com email cadastrado e senha incorreta. | `401` com `Credenciais inválidas`. |
| D20 | Login com mesmo email em caixa diferente, ex. `MARIA.API.VADER@EXAMPLE.COM`. | Comportamento atual esperado: `401`, pois busca por email e case-sensitive. Avaliar regra desejada. |
| D21 | Validar que login não retorna `password` nem `passwordHash`. | Resposta não deve expor segredo. |

## E - Errors

| ID | Cenário | Esperado |
|---|---|---|
| E1 | Cadastro com campos obrigatórios ausentes. | `400` no schema `{ error: { message, details } }`; mensagem `Nome, email e senha são obrigatórios`. |
| E2 | Cadastro com email duplicado. | `409` no schema `{ error: { message, details } }`; mensagem `Email já cadastrado`. |
| E3 | Login com campos obrigatórios ausentes. | `400` no schema `{ error: { message, details } }`; mensagem `Email e senha são obrigatórios`. |
| E4 | Login com credenciais inválidas. | `401` no schema `{ error: { message, details } }`; mensagem `Credenciais inválidas`. |
| E5 | Enviar JSON malformado em `/api/auth/register`. | `400` do parser JSON. Defeito provável: resposta pode não seguir o schema `ErrorResponse` da API. |
| E6 | Enviar JSON malformado em `/api/auth/login`. | `400` do parser JSON. Defeito provável: resposta pode não seguir o schema `ErrorResponse` da API. |
| E7 | Enviar `Content-Type: text/plain` com corpo textual. | Deve rejeitar payload inválido ou tratar como campos ausentes; não deve criar usuário nem autenticar. |
| E8 | Acessar rota inexistente, ex. `/api/auth/me`. | `404`; defeito provável: resposta padrão pode não seguir `ErrorResponse`. |

## R - Responsiveness

| ID | Cenário | Esperado |
|---|---|---|
| R1 | Medir tempo de resposta de cadastro com payload válido. | `201` abaixo de 300 ms em ambiente local estável. |
| R2 | Medir tempo de resposta de login com credenciais válidas. | `200` abaixo de 300 ms em ambiente local estável. |
| R3 | Executar 20 cadastros sequenciais com emails únicos. | Todos retornam `201`; IDs não se repetem. |
| R4 | Executar 20 logins sequenciais para o mesmo usuário. | Todos retornam `200`; tokens válidos e sem erro intermitente. |
| R5 | Disparar dois cadastros concorrentes com o mesmo email. | Apenas um deveria retornar `201` e o outro `409`. Defeito provável: banco em memória e verificação antes da criação podem permitir corrida em implementações paralelas. |
| R6 | Reiniciar a API após cadastrar usuário e tentar login. | Defeito provável: login retorna `401`, pois os dados ficam em memória e são perdidos no restart. Confirmar se isto é aceitável para o escopo. |

## Health - Verifica Saúde da API

### V - Verbs

| ID | Cenário | Esperado |
|---|---|---|
| H-V1 | Executar `GET /api/health`. | `200` com corpo `{ "status": "ok" }`. |
| H-V2 | Executar `POST /api/health`. | Método não deve alterar estado; esperado `404` ou `405` conforme Express. |
| H-V3 | Executar `PUT`, `PATCH` ou `DELETE /api/health`. | Método não suportado; esperado `404` ou `405`, sem efeito colateral. |

### A - Authorization

| ID | Cenário | Esperado |
|---|---|---|
| H-A1 | Acessar `GET /api/health` sem token. | `200`; endpoint público. |
| H-A2 | Acessar `GET /api/health` com token inválido. | `200`; token deve ser ignorado porque a rota é pública. |

### D - Data

| ID | Cenário | Esperado |
|---|---|---|
| H-D1 | Validar schema da resposta de saúde. | Corpo deve conter `status: "ok"`. |
| H-D2 | Enviar query params extras, ex. `/api/health?verbose=true`. | `200`; parâmetros extras não devem quebrar a rota. |

### E - Errors

| ID | Cenário | Esperado |
|---|---|---|
| H-E1 | Acessar rota similar inexistente, ex. `/api/healthz`. | `404`; registrar se resposta não seguir schema de erro padrão. |

### R - Responsiveness

| ID | Cenário | Esperado |
|---|---|---|
| H-R1 | Medir tempo de resposta de `GET /api/health`. | `200` abaixo de 200 ms em ambiente local estável. |
| H-R2 | Executar 50 chamadas sequenciais de `GET /api/health`. | Todas retornam `200`, sem erro intermitente. |

## Equipamentos

### V - Verbs

| ID | Cenário | Esperado |
|---|---|---|
| EQ-V1 | `GET /api/equipment` com token válido. | `200` com array de equipamentos. |
| EQ-V2 | `POST /api/equipment` com token válido e payload válido. | `201` com equipamento criado e `status: available`. |
| EQ-V3 | `GET /api/equipment/{id}` com ID existente. | `200` com equipamento correspondente. |
| EQ-V4 | `PUT /api/equipment/{id}` com payload parcial válido. | `200` com campos alterados. |
| EQ-V5 | `DELETE /api/equipment/{id}` sem locação ativa. | `204` sem corpo. |
| EQ-V6 | `GET /api/equipment/{id}/status` com ID existente. | `200` com `equipmentId` e `status`. |
| EQ-V7 | Executar `PATCH /api/equipment/{id}`. | Método não suportado; esperado `404` ou `405`, sem alteração do equipamento. |
| EQ-V8 | Executar `POST /api/equipment/{id}/status`. | Método não suportado; status do equipamento não deve ser alterado. |

### A - Authorization

| ID | Cenário | Esperado |
|---|---|---|
| EQ-A1 | Acessar `GET /api/equipment` sem `Authorization`. | `401` com `Token de autenticação não informado`. |
| EQ-A2 | Criar equipamento sem token. | `401` com `Token de autenticação não informado`. |
| EQ-A3 | Consultar, atualizar, excluir ou consultar status com token inválido. | `401` com `Token de autenticação inválido ou expirado`. |
| EQ-A4 | Executar todos os endpoints de equipamentos com token válido. | Endpoint prossegue para a regra de negócio, sem `401`. |
| EQ-A5 | Usuário autenticado A cria equipamento e usuário B autenticado lista/edita/exclui. | Comportamento atual esperado: permitido. Defeito provável: não há regra de ownership/perfil. |

### D - Data

#### Classes de equivalência - `dailyRate`

Regra real no código: na criação, `dailyRate` e obrigatório; quando informado, deve ser numérico e `Number(dailyRate) > 0`.

| Classe | Faixa/Valor | Resultado esperado |
|---|---|---|
| EQ-DR-V1 | Número maior que `0`, ex. `0.01` ou `1200` | Aceito. |
| EQ-DR-I1 | Ausente ou string vazia na criação | `400` com `Campos obrigatórios ausentes`. |
| EQ-DR-I2 | Igual a `0` | `400` com `Valor diário deve ser maior que zero`. |
| EQ-DR-I3 | Menor que `0` | `400` com `Valor diário deve ser maior que zero`. |
| EQ-DR-I4 | Não numérico, ex. `abc` | `400` com `Valor diário deve ser maior que zero`. |

#### Casos de borda - `dailyRate`

| ID | Cenário | Esperado |
|---|---|---|
| EQ-D1 | Criar equipamento com `dailyRate: -0.01`. | `400`; abaixo do limite. |
| EQ-D2 | Criar equipamento com `dailyRate: 0`. | `400`; limite exato inválido. |
| EQ-D3 | Criar equipamento com `dailyRate: 0.01`. | `201`; primeiro valor positivo representativo. |
| EQ-D4 | Atualizar equipamento com `dailyRate: "1200"`. | `200`; valor deve ser convertido para número. |
| EQ-D5 | Atualizar equipamento com `dailyRate: "abc"`. | `400`; valor não numérico. |

#### Classes de equivalência - `id`

| Classe | Faixa/Valor | Resultado esperado |
|---|---|---|
| EQ-ID-V1 | ID numérico existente | `200` nas consultas/alterações ou `204` na exclusão. |
| EQ-ID-I1 | ID numérico inexistente | `404` com `Equipamento não encontrado`. |
| EQ-ID-I2 | ID não numérico, ex. `abc` | `404` com `Equipamento não encontrado`. |
| EQ-ID-I3 | ID `0` ou negativo | `404` com `Equipamento não encontrado`. |

#### Casos de dados - equipamentos

| ID | Cenário | Esperado |
|---|---|---|
| EQ-D6 | Criar equipamento sem `name`. | `400` com detalhe de campo ausente. |
| EQ-D7 | Criar equipamento sem `type`. | `400` com detalhe de campo ausente. |
| EQ-D8 | Criar equipamento sem `description`. | `201` com `description: null`. |
| EQ-D9 | Criar equipamento com campos extras. | `201`; campos extras não devem aparecer no retorno. |
| EQ-D10 | Atualizar equipamento com payload vazio `{}`. | Comportamento atual esperado: `200`, atualizando apenas `updatedAt`; avaliar se deveria ser `400`. |
| EQ-D11 | Consultar `GET /api/equipment/abc`. | `404` com `Equipamento não encontrado`. |
| EQ-D12 | Consultar status de equipamento inexistente. | `404` com `Equipamento não encontrado`. |

### E - Errors

| ID | Cenário | Esperado |
|---|---|---|
| EQ-E1 | Criar equipamento com payload inválido. | `400` no schema `{ error: { message, details } }`. |
| EQ-E2 | Consultar equipamento inexistente. | `404` com `Equipamento não encontrado`. |
| EQ-E3 | Atualizar equipamento inexistente. | `404` com `Equipamento não encontrado`. |
| EQ-E4 | Excluir equipamento inexistente. | `404` com `Equipamento não encontrado`. |
| EQ-E5 | Excluir equipamento com locação ativa. | `409` com `Equipamento com locação ativa não pode ser excluído`. |
| EQ-E6 | Enviar JSON malformado em `POST /api/equipment`. | `400`; registrar se resposta não seguir `ErrorResponse`. |

### R - Responsiveness

| ID | Cenário | Esperado |
|---|---|---|
| EQ-R1 | Criar 50 equipamentos sequencialmente. | Todos retornam `201`; IDs incrementais sem duplicidade. |
| EQ-R2 | Listar equipamentos após massa de dados. | `200` abaixo de 500 ms em ambiente local. |
| EQ-R3 | Atualizar o mesmo equipamento em duas requisições concorrentes. | Estado final deve refletir uma atualização consistente, sem corrupção de campos. |
| EQ-R4 | Reiniciar API após criar equipamentos. | Defeito provável: dados são perdidos porque armazenamento é em memória. |

## Locações e Devoluções

### V - Verbs

| ID | Cenário | Esperado |
|---|---|---|
| LOC-V1 | `GET /api/rentals` com token válido. | `200` com array de locações. |
| LOC-V2 | `POST /api/rentals` com equipamento disponivel. | `201` com locação `active`. |
| LOC-V3 | `GET /api/rentals/returns` com token válido. | `200` com array de devoluções. |
| LOC-V4 | `POST /api/rentals/returns` para locação ativa. | `201` com registro de devolução. |
| LOC-V5 | Executar `PUT /api/rentals`. | Método não suportado; esperado `404` ou `405`, sem criar locação. |
| LOC-V6 | Executar `DELETE /api/rentals/returns`. | Método não suportado; esperado `404` ou `405`, sem remover devoluções. |

### A - Authorization

| ID | Cenário | Esperado |
|---|---|---|
| LOC-A1 | Listar locações sem token. | `401` com `Token de autenticação não informado`. |
| LOC-A2 | Criar locação sem token. | `401` com `Token de autenticação não informado`. |
| LOC-A3 | Listar devoluções ou devolver equipamento sem token. | `401` com `Token de autenticação não informado`. |
| LOC-A4 | Usar token inválido em qualquer endpoint de locações. | `401` com `Token de autenticação inválido ou expirado`. |
| LOC-A5 | Usuário B devolver locação criada pelo usuário A. | Comportamento atual esperado: permitido se locação estiver ativa. Defeito provável: não há validação de propriedade. |

### D - Data

#### Classes de equivalência - `equipmentId` e `rentalId`

Regra real no código: IDs em payload são obrigatórios por truthiness e buscados com `Number(id)`.

| Classe | Faixa/Valor | Resultado esperado |
|---|---|---|
| LOC-ID-V1 | ID existente e em estado correto | Aceito. |
| LOC-ID-I1 | ID ausente, `0`, vazio ou `null` | `400` por campo obrigatório. |
| LOC-ID-I2 | ID inexistente positivo | `404`. |
| LOC-ID-I3 | ID não numérico | `404`, se passar pela obrigatoriedade. |

#### Classes de equivalência - datas

Regra real no código: `Date.parse(value)` deve produzir data válida; não há validação de ordem cronológica entre datas.

| Classe | Faixa/Valor | Resultado esperado |
|---|---|---|
| LOC-DT-V1 | Data parseável, ex. `2026-08-05` | Aceita. |
| LOC-DT-I1 | Data ausente, vazia ou não parseável | `400` com mensagem do campo inválido. |
| LOC-DT-R1 | `expectedReturnDate` anterior a `startDate` | Defeito provável: API aceita; regra de negócio deveria avaliar rejeição. |
| LOC-DT-R2 | `returnDate` anterior a `startDate` da locação | Defeito provável: API aceita; regra de negócio deveria avaliar rejeição. |

#### Casos de dados - locações

| ID | Cenário | Esperado |
|---|---|---|
| LOC-D1 | Criar locação com equipamento `available` e datas válidas. | `201`; locação com `status: active`; equipamento muda para `rented`. |
| LOC-D2 | Criar locação sem `equipmentId`. | `400` com `equipmentId, startDate e expectedReturnDate são obrigatórios`. |
| LOC-D3 | Criar locação com `equipmentId: 0`. | `400`; valor falsy tratado como ausente. |
| LOC-D4 | Criar locação para equipamento inexistente. | `404` com `Equipamento não encontrado`. |
| LOC-D5 | Criar locação para equipamento já alugado. | `409` com `Equipamento indisponível para locação`. |
| LOC-D6 | Criar locação com `startDate` inválida. | `400` com `startDate deve ser uma data válida`. |
| LOC-D7 | Criar locação com `expectedReturnDate` inválida. | `400` com `expectedReturnDate deve ser uma data válida`. |
| LOC-D8 | Criar locação com `expectedReturnDate` anterior a `startDate`. | Defeito provável: API tende a retornar `201`; avaliar regra esperada. |

#### Casos de dados - devoluções

| ID | Cenário | Esperado |
|---|---|---|
| LOC-D9 | Registrar devolução de locação ativa com dados válidos. | `201`; devolução criada; locação vira `returned`; equipamento vira `available`. |
| LOC-D10 | Registrar devolução sem `rentalId`. | `400` com `rentalId, returnDate e condition são obrigatórios`. |
| LOC-D11 | Registrar devolução com `rentalId: 0`. | `400`; valor falsy tratado como ausente. |
| LOC-D12 | Registrar devolução para locação inexistente. | `404` com `Locação não encontrada`. |
| LOC-D13 | Registrar devolução de locação já devolvida. | `409` com `Locação já foi devolvida`. |
| LOC-D14 | Registrar devolução com `returnDate` inválida. | `400` com `returnDate deve ser uma data válida`. |
| LOC-D15 | Registrar devolução sem `condition`. | `400` com `rentalId, returnDate e condition são obrigatórios`. |
| LOC-D16 | Registrar devolução sem `notes`. | `201` com `notes: null`. |
| LOC-D17 | Registrar devolução com `returnDate` anterior ao início da locação. | Defeito provável: API tende a retornar `201`; avaliar regra esperada. |

### E - Errors

| ID | Cenário | Esperado |
|---|---|---|
| LOC-E1 | Criar locação com payload obrigatório incompleto. | `400` no schema `{ error: { message, details } }`. |
| LOC-E2 | Criar locação para equipamento inexistente. | `404` com `Equipamento não encontrado`. |
| LOC-E3 | Criar locação para equipamento indisponível. | `409` com `Equipamento indisponível para locação`. |
| LOC-E4 | Registrar devolução com payload obrigatório incompleto. | `400` no schema `{ error: { message, details } }`. |
| LOC-E5 | Registrar devolução para locação inexistente. | `404` com `Locação não encontrada`. |
| LOC-E6 | Registrar devolução duplicada para a mesma locação. | `409` com `Locação já foi devolvida`. |
| LOC-E7 | Enviar JSON malformado em `POST /api/rentals` ou `/api/rentals/returns`. | `400`; registrar se resposta não seguir `ErrorResponse`. |

### R - Responsiveness

| ID | Cenário | Esperado |
|---|---|---|
| LOC-R1 | Criar 30 locações para equipamentos distintos. | Todas retornam `201`; equipamentos terminam como `rented`. |
| LOC-R2 | Listar locações após massa de dados. | `200` abaixo de 500 ms em ambiente local. |
| LOC-R3 | Disparar duas locações concorrentes para o mesmo equipamento `available`. | Apenas uma deveria retornar `201` e a outra `409`. Defeito provável: não há transação/lock explícito. |
| LOC-R4 | Disparar duas devoluções concorrentes para a mesma locação ativa. | Apenas uma deveria retornar `201` e a outra `409`; estado final consistente. |
| LOC-R5 | Simular falha após criar locação e antes de atualizar equipamento. | Deve haver rollback ou consistência final. Defeito provável: não há transação entre criação da locação e atualização do equipamento. |
| LOC-R6 | Simular falha após criar devolução e antes de fechar locação/atualizar equipamento. | Deve haver rollback ou consistência final. Defeito provável: não há transação entre devolução, locação e equipamento. |
| LOC-R7 | Reiniciar API após criar locações e devoluções. | Defeito provável: dados são perdidos porque armazenamento é em memória. |
