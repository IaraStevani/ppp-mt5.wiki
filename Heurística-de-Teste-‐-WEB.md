# Casos de Teste - Aplicação Web LocaPro

Baseado na ISO-29119-3. Origem: heurísticas de teste (Júlio de Lima, ALTR FACE e HTSM de James Bach), conforme o plano de teste da aplicação web. A rastreabilidade usa os IDs da página Requisitos ‐ WEB.

<details>
<summary>Índice</summary>

- [CT-1: HTML no nome do equipamento](#ct-1-html-no-nome-do-equipamento)
- [CT-2: HTML na condição da devolução](#ct-2-html-na-condição-da-devolução)
- [CT-3: Locação com devolução anterior ao início](#ct-3-locação-com-devolução-anterior-ao-início)
- [CT-4: Datas impossíveis e ano bissexto](#ct-4-datas-impossíveis-e-ano-bissexto)
- [CT-5: Nome do equipamento só com espaços](#ct-5-nome-do-equipamento-só-com-espaços)
- [CT-6: Dados mantidos após atualizar a página](#ct-6-dados-mantidos-após-atualizar-a-página)
- [CT-7: Acesso às áreas sem sessão](#ct-7-acesso-às-áreas-sem-sessão)
- [CT-8: Sessão corrompida no armazenamento](#ct-8-sessão-corrompida-no-armazenamento)
- [CT-9: Login com a API sem resposta](#ct-9-login-com-a-api-sem-resposta)
- [CT-10: Navegação e logout em telas pequenas](#ct-10-navegação-e-logout-em-telas-pequenas)
- [CT-11: Mensagem de validação sobre a janela modal](#ct-11-mensagem-de-validação-sobre-a-janela-modal)
- [CT-12: Mensagens em sequência rápida](#ct-12-mensagens-em-sequência-rápida)
- [CT-13: Nome longo sem espaços](#ct-13-nome-longo-sem-espaços)
- [CT-14: Indicadores da Visão geral](#ct-14-indicadores-da-visão-geral)
- [CT-15: Locação de equipamento já locado](#ct-15-locação-de-equipamento-já-locado)
- [CT-16: Fluxo completo de locação e devolução](#ct-16-fluxo-completo-de-locação-e-devolução)
- [CT-17: Fechamento das janelas modais](#ct-17-fechamento-das-janelas-modais)

</details>


## CT-1: HTML no nome do equipamento

| Campo | Valor |
|---|---|
| **ID** | 1 |
| **Título** | Validar que HTML digitado no nome do equipamento é exibido como texto e não é executado |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF10, RNF06 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Área Equipamentos disponível |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a área Equipamentos pelo menu lateral | A grade de equipamentos é apresentada |
| Passo 2 | Clicar em "+ Cadastrar equipamento" | A janela de cadastro é apresentada com os campos Nome, Tipo e Valor da diária |
| Passo 3 | Informar o nome `<img src=x onerror=alert(1)>`, o tipo Teste e a diária 100 | N/A |
| Passo 4 | Clicar em "Salvar" | A mensagem "Equipamento cadastrado com sucesso." é apresentada |
| Passo 5 | Localizar o cartão do equipamento na grade e consultar o console do navegador | O cartão exibe o texto literal `<img src=x onerror=alert(1)>` como nome; nenhum alerta, imagem quebrada ou erro de console é apresentado |

| Pós-Condições |
|---|
| - Equipamento cadastrado com status DISPONÍVEL<br>- Nenhum script foi executado na página |

## CT-2: HTML na condição da devolução

| Campo | Valor |
|---|---|
| **ID** | 2 |
| **Título** | Validar que HTML digitado na condição e nas observações da devolução é exibido como texto e não é executado |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF13, RF14, RNF06 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Locação #101 com status ATIVA na área Locações |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a área Locações pelo menu lateral | A tabela de locações é apresentada |
| Passo 2 | Clicar em "Registrar devolução" na locação #101 | A janela de devolução é apresentada com o equipamento e o contrato #101 |
| Passo 3 | Informar a data 2026-11-24, a condição `<script>alert(1)</script><b>negrito</b>` e as observações `<i>teste</i>` | N/A |
| Passo 4 | Submeter a devolução | A mensagem "Devolução registrada com sucesso." é apresentada |
| Passo 5 | Acessar a área Devoluções e localizar o cartão mais recente | A condição e as observações são exibidas como texto literal, sem formatação; nenhum alerta ou erro de console é apresentado |

| Pós-Condições |
|---|
| - Locação #101 com status DEVOLVIDA<br>- Equipamento da locação com status DISPONÍVEL |

## CT-3: Locação com devolução anterior ao início

| Campo | Valor |
|---|---|
| **ID** | 3 |
| **Título** | Validar que a locação é rejeitada quando a devolução prevista é anterior à data de início |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF12, RNF03 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Equipamento "Gerador 150 kVA" com status DISPONÍVEL |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a área Locações e clicar em "+ Nova locação" | A janela de nova locação é apresentada |
| Passo 2 | Selecionar o equipamento "Gerador 150 kVA" | O equipamento fica selecionado |
| Passo 3 | Informar a data de início 2026-11-28 e a devolução prevista 2026-11-21 | N/A |
| Passo 4 | Clicar em "Salvar" | Uma mensagem informa que a devolução prevista não pode ser anterior ao início; a janela permanece aberta |
| Passo 5 | Fechar a janela e conferir a tabela de Locações e o status do equipamento em Equipamentos | Nenhuma locação nova na tabela; "Gerador 150 kVA" continua DISPONÍVEL |

| Pós-Condições |
|---|
| - Nenhuma locação criada<br>- Equipamento permanece DISPONÍVEL |

## CT-4: Datas impossíveis e ano bissexto

| Campo | Valor |
|---|---|
| **ID** | 4 |
| **Título** | Validar que datas impossíveis são rejeitadas e que 29/02 só é aceito em ano bissexto |
| **Prioridade** | Média |
| **Rastreabilidade** | RF12, RNF03 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Equipamento disponível selecionado na janela de nova locação |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Informar o início 30/02/2026 e a devolução prevista 05/03/2026 | O campo de data não aceita o valor; a locação não é registrada |
| Passo 2 | Informar o início 31/09/2026 e a devolução prevista 05/10/2026 | O campo de data não aceita o valor; a locação não é registrada |
| Passo 3 | Informar o início 29/02/2027 e a devolução prevista 05/03/2027 | O campo de data não aceita o valor; a locação não é registrada |
| Passo 4 | Informar o início 29/02/2028 e a devolução prevista 05/03/2028 e clicar em "Salvar" | A mensagem "Locação registrada com sucesso." é apresentada |
| Passo 5 | Conferir a nova linha na tabela de Locações | As datas são exibidas no padrão brasileiro: 29 de fev. de 2028 e 05 de mar. de 2028 |

| Pós-Condições |
|---|
| - Apenas a locação de 2028 foi criada<br>- Equipamento da locação com status EM LOCAÇÃO |

## CT-5: Nome do equipamento só com espaços

| Campo | Valor |
|---|---|
| **ID** | 5 |
| **Título** | Validar que o cadastro de equipamento com nome contendo apenas espaços é rejeitado |
| **Prioridade** | Média |
| **Rastreabilidade** | RF10, RNF03 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Janela de cadastro de equipamento aberta |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Informar o nome com 5 espaços em branco | N/A |
| Passo 2 | Informar o tipo Compactação e a diária 500 | N/A |
| Passo 3 | Clicar em "Salvar" | Uma mensagem informa que o nome é obrigatório; a janela permanece aberta |
| Passo 4 | Fechar a janela e conferir a grade de equipamentos | Nenhum cartão com nome vazio foi criado |

| Pós-Condições |
|---|
| - Nenhum equipamento cadastrado |

## CT-6: Dados mantidos após atualizar a página

| Campo | Valor |
|---|---|
| **ID** | 6 |
| **Título** | Validar que equipamento e locação cadastrados permanecem após atualizar a página |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF10, RF12, RNF05 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Área Equipamentos disponível |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Cadastrar o equipamento "Compactador CT06", tipo Compactação, diária 750 | A mensagem "Equipamento cadastrado com sucesso." é apresentada |
| Passo 2 | Registrar locação do equipamento de 2026-11-21 a 2026-11-28 | A mensagem "Locação registrada com sucesso." é apresentada e a locação ATIVA aparece no topo da tabela |
| Passo 3 | Atualizar a página (F5) | A sessão continua ativa e a área operacional é apresentada |
| Passo 4 | Buscar "Compactador CT06" na área Equipamentos | O cartão é apresentado com status EM LOCAÇÃO |
| Passo 5 | Acessar a área Locações | A locação do equipamento é apresentada com status ATIVA |

| Pós-Condições |
|---|
| - Dados cadastrados mantidos após a atualização da página |

## CT-7: Acesso às áreas sem sessão

| Campo | Valor |
|---|---|
| **ID** | 7 |
| **Título** | Validar que as áreas operacionais não ficam acessíveis sem sessão |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF01, RNF02 |
| **Pré-Condições** | - API em execução (npm start)<br>- Nenhuma sessão ativa (sessionStorage vazio) |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar http://localhost:3000/#rentals | Somente a tela de login é apresentada |
| Passo 2 | Navegar com a tecla Tab pela página | O foco permanece nos campos da tela de login; nenhum item do menu ou botão operacional recebe foco |
| Passo 3 | Tentar clicar na região onde ficam o menu lateral e os botões | Nenhuma ação operacional é executada |
| Passo 4 | Acessar http://localhost:3000/#equipment em uma aba nova | Somente a tela de login é apresentada |

| Pós-Condições |
|---|
| - Nenhuma sessão criada<br>- Nenhum dado operacional exibido |

## CT-8: Sessão corrompida no armazenamento

| Campo | Valor |
|---|---|
| **ID** | 8 |
| **Título** | Validar que a aplicação trata dados de sessão corrompidos e exibe a tela de login |
| **Prioridade** | Média |
| **Rastreabilidade** | RF05, RNF04 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Ferramentas de desenvolvedor do navegador abertas |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir Application > Session Storage e alterar locapro_user para `{invalido`, mantendo locapro_token | N/A |
| Passo 2 | Atualizar a página | A tela de login é apresentada; a tela não fica em branco |
| Passo 3 | Consultar o console do navegador | Nenhum erro fatal não tratado é registrado |
| Passo 4 | Fazer login com credenciais válidas | A área operacional é apresentada com nome e e-mail do usuário |

| Pós-Condições |
|---|
| - Sessão restabelecida com dados válidos |

## CT-9: Login com a API sem resposta

| Campo | Valor |
|---|---|
| **ID** | 9 |
| **Título** | Validar que o login exibe feedback quando a API não responde e se recupera ao restabelecer a conexão |
| **Prioridade** | Média |
| **Rastreabilidade** | RF03, RNF04 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário cadastrado<br>- Tela de login apresentada |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Ativar o modo Offline nas ferramentas de desenvolvedor (Network) | N/A |
| Passo 2 | Informar e-mail e senha válidos e clicar em "Entrar na plataforma" | Uma mensagem de erro é apresentada e o botão volta a exibir "Entrar na plataforma" |
| Passo 3 | Desativar o modo Offline e repetir o login | A área operacional é apresentada |
| Passo 4 | Fazer logout e simular resposta com atraso maior que 60 segundos; repetir o login e aguardar 30 segundos | Um feedback de espera ou de tempo esgotado é apresentado; o botão não permanece travado em "Aguarde..." |

| Pós-Condições |
|---|
| - Usuário autenticado após o restabelecimento da conexão |

## CT-10: Navegação e logout em telas pequenas

| Campo | Valor |
|---|---|
| **ID** | 10 |
| **Título** | Validar que a navegação e o logout são alcançáveis em telas pequenas |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF04, RF06, RNF09 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000 |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Redimensionar a janela do navegador para 768 px de largura | O layout é adaptado sem sobreposição de elementos |
| Passo 2 | Procurar o botão de sair | O botão de sair está visível e utilizável |
| Passo 3 | Redimensionar a janela para 375 px de largura | O layout é adaptado sem sobreposição de elementos |
| Passo 4 | Tentar abrir as áreas Equipamentos, Locações e Devoluções | Existe um controle de navegação e cada área é aberta |
| Passo 5 | Tentar sair da sessão e abrir a documentação Swagger | O logout e o acesso à documentação estão disponíveis |

| Pós-Condições |
|---|
| - Todas as funções de navegação acessíveis em qualquer largura de tela |

## CT-11: Mensagem de validação sobre a janela modal

| Campo | Valor |
|---|---|
| **ID** | 11 |
| **Título** | Validar que a mensagem de validação é exibida à frente da janela modal |
| **Prioridade** | Média |
| **Rastreabilidade** | RF15, RNF07 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Janela de cadastro de equipamento aberta |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Informar o nome Teste, o tipo Teste e a diária 0 | N/A |
| Passo 2 | Clicar em "Salvar" | A mensagem "Valor da diária deve ser maior que zero." é apresentada à frente da janela e do fundo escurecido, legível, por cerca de 3 segundos |
| Passo 3 | Conferir a janela após a mensagem | A janela permanece aberta e os dados informados são mantidos |

| Pós-Condições |
|---|
| - Nenhum equipamento cadastrado |

## CT-12: Mensagens em sequência rápida

| Campo | Valor |
|---|---|
| **ID** | 12 |
| **Título** | Validar que mensagens exibidas em sequência rápida permanecem pelo tempo completo |
| **Prioridade** | Média |
| **Rastreabilidade** | RF15, RNF07 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Área Equipamentos disponível |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Cadastrar o equipamento "Toast A" com tipo Teste e diária 100 e iniciar um cronômetro | A mensagem "Equipamento cadastrado com sucesso." é apresentada |
| Passo 2 | Após cerca de 2 segundos, cadastrar o equipamento "Toast B" com tipo Teste e diária 100 | A mensagem "Equipamento cadastrado com sucesso." é apresentada novamente |
| Passo 3 | Medir o tempo em que a segunda mensagem permanece visível | A segunda mensagem permanece visível por cerca de 2,6 segundos, contados desde o seu aparecimento |

| Pós-Condições |
|---|
| - Equipamentos "Toast A" e "Toast B" cadastrados |

## CT-13: Nome longo sem espaços

| Campo | Valor |
|---|---|
| **ID** | 13 |
| **Título** | Validar que nome de equipamento longo e sem espaços não ultrapassa os limites dos componentes |
| **Prioridade** | Baixa |
| **Rastreabilidade** | RF08, RNF07 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Janela de cadastro de equipamento aberta |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Informar um nome com 120 caracteres A sem espaços, o tipo Teste e a diária 100 | N/A |
| Passo 2 | Clicar em "Salvar" | A mensagem "Equipamento cadastrado com sucesso." é apresentada |
| Passo 3 | Conferir o cartão na grade em 1280 px e em 375 px de largura | O texto quebra ou é truncado dentro do cartão, sem rolagem horizontal da página |
| Passo 4 | Registrar locação do equipamento e conferir a tabela de Locações e a atividade recente na Visão geral | O nome não ultrapassa a coluna nem o painel |

| Pós-Condições |
|---|
| - Equipamento cadastrado e locado |

## CT-14: Indicadores da Visão geral

| Campo | Valor |
|---|---|
| **ID** | 14 |
| **Título** | Validar que os indicadores da Visão geral acompanham o cadastro, a locação e a devolução |
| **Prioridade** | Alta |
| **Rastreabilidade** | RF07, RF12, RF13, RNF05 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Massa inicial: 6 equipamentos, sendo 2 em locação<br>- Equipamento "Gerador 150 kVA" com status DISPONÍVEL |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a Visão geral | Total 6, disponíveis 4, em locação 2, ocupação 33% e disponibilidade 67% |
| Passo 2 | Registrar locação do "Gerador 150 kVA" e voltar à Visão geral | Total 6, disponíveis 3, em locação 3, ocupação 50% e disponibilidade 50%; atividade de locação em andamento exibida |
| Passo 3 | Cadastrar o equipamento "Compactador CT14" e voltar à Visão geral | Total 7, disponíveis 4, em locação 3, ocupação 43% e disponibilidade 57% |
| Passo 4 | Registrar a devolução da locação do Gerador e voltar à Visão geral | Total 7, disponíveis 5, em locação 2, ocupação 29% e disponibilidade 71%; atividade de devolução exibida |
| Passo 5 | Conferir a tabela de Locações e a seleção de nova locação | Locação do Gerador com status DEVOLVIDA e sem botão de devolução; Gerador disponível na seleção |

| Pós-Condições |
|---|
| - Disponíveis + em locação = total<br>- Ocupação + disponibilidade = 100% |

## CT-15: Locação de equipamento já locado

| Campo | Valor |
|---|---|
| **ID** | 15 |
| **Título** | Validar que um equipamento já locado não recebe nova locação, mesmo com a seleção alterada pelo navegador |
| **Prioridade** | Média |
| **Rastreabilidade** | RF12, RNF05 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000<br>- Equipamento "Escavadeira hidráulica" (ID 1) com status EM LOCAÇÃO |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar a área Locações e clicar em "+ Nova locação" | A janela é apresentada sem a Escavadeira hidráulica na seleção |
| Passo 2 | Nas ferramentas de desenvolvedor, adicionar à seleção de equipamento uma opção com valor 1 e selecioná-la | A opção fica selecionada |
| Passo 3 | Informar o início 2026-11-21 e a devolução prevista 2026-11-28 e clicar em "Salvar" | Uma mensagem informa que o equipamento está indisponível; a locação não é registrada |
| Passo 4 | Conferir a tabela de Locações | Nenhuma locação nova para a Escavadeira hidráulica |

| Pós-Condições |
|---|
| - Apenas a locação original permanece ativa para o equipamento |

## CT-16: Fluxo completo de locação e devolução

| Campo | Valor |
|---|---|
| **ID** | 16 |
| **Título** | Validar o fluxo completo de cadastro, locação, devolução e nova locação do mesmo equipamento |
| **Prioridade** | Média |
| **Rastreabilidade** | RF02, RF03, RF04, RF10, RF12, RF13 |
| **Pré-Condições** | - API em execução (npm start)<br>- Nenhuma sessão ativa<br>- Usuário novo: fluxo.ct16@locapro.test, senha Senha123 |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar a conta com os dados do usuário | A área operacional é apresentada com o nome e o e-mail no perfil |
| Passo 2 | Cadastrar o equipamento "Escavadeira CT16", tipo Terraplenagem, diária 1200 | O equipamento é apresentado como DISPONÍVEL |
| Passo 3 | Registrar locação de 2026-11-21 a 2026-11-28 | A locação é apresentada como ATIVA e o equipamento como EM LOCAÇÃO |
| Passo 4 | Registrar a devolução em 2026-11-24, condição "Avaria leve", observações "Risco no braço" | A locação é apresentada como DEVOLVIDA e o equipamento como DISPONÍVEL; o histórico exibe a condição e as observações |
| Passo 5 | Registrar nova locação do mesmo equipamento de 2026-12-01 a 2026-12-05 | A locação é apresentada como ATIVA e o equipamento como EM LOCAÇÃO |
| Passo 6 | Fazer logout e login com a mesma conta | A tela de login é apresentada após o logout; após o login, o perfil exibe o usuário correto |

| Pós-Condições |
|---|
| - Usuário autenticado<br>- Equipamento "Escavadeira CT16" com status EM LOCAÇÃO |

## CT-17: Fechamento das janelas modais

| Campo | Valor |
|---|---|
| **ID** | 17 |
| **Título** | Validar que as janelas modais fecham sem registrar dados |
| **Prioridade** | Média |
| **Rastreabilidade** | RF15, RNF07 |
| **Pré-Condições** | - API em execução (npm start)<br>- Usuário autenticado na aplicação em http://localhost:3000 |

| Passos | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir "+ Cadastrar equipamento", manter os campos vazios e clicar em "Cancelar" | A janela é fechada, sem validação de campos obrigatórios |
| Passo 2 | Abrir a janela, informar o nome "Fechar CT17" e clicar em "×" | A janela é fechada sem mensagem de sucesso |
| Passo 3 | Abrir a janela, informar o nome "Fechar CT17" e pressionar Esc | A janela é fechada sem mensagem de sucesso |
| Passo 4 | Abrir a janela novamente | Os campos estão vazios |
| Passo 5 | Repetir os passos 1 a 3 nas janelas "Nova locação" e "Registrar devolução" | Em todas as formas de fechar, a janela é fechada e nenhum registro é criado |

| Pós-Condições |
|---|
| - Nenhum equipamento, locação ou devolução criado |
