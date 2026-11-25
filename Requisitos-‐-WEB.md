# Requisitos da Aplicação Web LocaPro

## Requisitos Funcionais

### RF01 - Exibir tela de acesso

- A aplicação deve exibir a tela de autenticação ao ser aberta sem sessão ativa.
- A aplicação deve permitir alternar entre os formulários de login e de cadastro.
- A aplicação deve ocultar o conteúdo operacional (navegação, painéis e listas) enquanto o usuário não estiver autenticado.

### RF02 - Cadastrar conta

- A aplicação deve permitir a criação de conta por meio do formulário de cadastro, integrado ao endpoint POST /api/auth/register.
- A aplicação deve exigir os campos nome, e-mail e senha.
- A aplicação deve exigir senha com no mínimo seis caracteres.
- A aplicação deve validar o formato do e-mail informado.
- A aplicação deve autenticar o usuário automaticamente após o cadastro bem-sucedido.
- A aplicação deve exibir a mensagem retornada pela API quando o e-mail já estiver cadastrado.

### RF03 - Realizar login

- A aplicação deve permitir login por meio do formulário de acesso, integrado ao endpoint POST /api/auth/login.
- A aplicação deve exigir e-mail e senha.
- A aplicação deve exibir a área operacional após login bem-sucedido.
- A aplicação deve exibir o nome e o e-mail do usuário autenticado no perfil lateral.
- A aplicação deve exibir mensagem de erro clara quando as credenciais forem inválidas.
- A aplicação deve desabilitar o botão de envio e indicar "Aguarde..." enquanto a requisição de autenticação estiver em andamento.

### RF04 - Encerrar sessão

- A aplicação deve permitir encerrar a sessão pelo botão de sair.
- A aplicação deve remover o token e os dados do usuário armazenados na sessão ao sair.
- A aplicação deve limpar os formulários de login e cadastro ao sair.
- A aplicação deve retornar à tela de login após o logout.

### RF05 - Manter sessão ativa

- A aplicação deve armazenar o token JWT e os dados do usuário no armazenamento da sessão do navegador após a autenticação.
- A aplicação deve restaurar a sessão automaticamente ao recarregar a página quando houver token e usuário salvos.
- A aplicação não deve manter a sessão após o fechamento da aba do navegador.

### RF06 - Navegar entre áreas

- A aplicação deve disponibilizar navegação lateral entre Visão geral, Equipamentos, Locações e Devoluções.
- A aplicação deve destacar o item de navegação da área ativa.
- A aplicação deve atualizar o título da página conforme a área exibida.
- A aplicação deve refletir a área ativa no hash da URL e abri-la diretamente quando o hash for informado.
- A aplicação deve disponibilizar o atalho para a documentação Swagger da API.

### RF07 - Visualizar painel de visão geral

- A aplicação deve exibir os indicadores de total de equipamentos, equipamentos disponíveis, equipamentos em locação e taxa de ocupação.
- A aplicação deve exibir o percentual de disponibilidade do inventário com a legenda de disponíveis e em locação.
- A aplicação deve exibir a lista de atividades recentes com locações em andamento e devoluções registradas.
- A aplicação deve limitar a lista de atividades recentes a quatro itens.
- A aplicação deve atualizar os indicadores após cadastro de equipamento, locação ou devolução.

### RF08 - Listar equipamentos

- A aplicação deve exibir os equipamentos em cartões com nome, tipo, valor da diária e status.
- A aplicação deve identificar o status do equipamento como DISPONÍVEL ou EM LOCAÇÃO.
- A aplicação deve formatar o valor da diária em reais (BRL).
- A aplicação deve exibir a mensagem "Nenhum equipamento encontrado." quando a lista ou a busca não retornar resultados.

### RF09 - Buscar equipamentos

- A aplicação deve permitir filtrar equipamentos por meio do campo de busca.
- A aplicação deve filtrar por nome e por tipo, sem diferenciar maiúsculas de minúsculas.
- A aplicação deve atualizar a lista a cada alteração do texto digitado.

### RF10 - Cadastrar equipamento

- A aplicação deve permitir o cadastro de equipamento por meio de formulário em janela modal.
- A aplicação deve disponibilizar o cadastro pelo botão da área de equipamentos e pela ação rápida do cabeçalho.
- A aplicação deve exigir os campos nome, tipo e valor da diária.
- A aplicação deve rejeitar valor da diária igual a zero, negativo ou não numérico.
- A aplicação deve exibir a mensagem "Valor da diária deve ser maior que zero." e manter a janela aberta quando o valor for inválido.
- A aplicação deve cadastrar o equipamento com status disponível.
- A aplicação deve exibir a mensagem "Equipamento cadastrado com sucesso." após o cadastro.

### RF11 - Listar locações

- A aplicação deve exibir as locações em tabela com equipamento, número do contrato, data de início, devolução prevista e status.
- A aplicação deve identificar o status da locação como ATIVA ou DEVOLVIDA.
- A aplicação deve formatar as datas no padrão brasileiro.
- A aplicação deve exibir a ação de registrar devolução apenas para locações ativas.

### RF12 - Registrar locação

- A aplicação deve permitir o registro de locação por meio de formulário em janela modal.
- A aplicação deve exigir equipamento, data de início e data de devolução prevista.
- A aplicação deve listar para seleção apenas equipamentos com status disponível.
- A aplicação deve exibir a mensagem "Não há equipamentos disponíveis para locação." quando nenhum equipamento estiver disponível.
- A aplicação deve criar a locação com status ativa e alterar o equipamento para em locação.
- A aplicação deve exibir a mensagem "Locação registrada com sucesso." após o registro.
- A aplicação deve exibir a nova locação no topo da tabela.

### RF13 - Registrar devolução

- A aplicação deve permitir o registro de devolução a partir de uma locação ativa, por meio de formulário em janela modal.
- A aplicação deve exibir o equipamento e o contrato relacionados à devolução.
- A aplicação deve exigir data da devolução e condição do equipamento.
- A aplicação deve permitir o envio opcional de observações.
- A aplicação deve rejeitar data de devolução anterior à data de início da locação.
- A aplicação deve exibir a mensagem "A devolução não pode ser anterior ao início da locação." e manter a janela aberta quando a data for inválida.
- A aplicação deve alterar o status da locação para devolvida e o equipamento para disponível após devolução válida.
- A aplicação deve exibir a mensagem "Devolução registrada com sucesso." após o registro.

### RF14 - Listar devoluções

- A aplicação deve exibir o histórico de devoluções em cartões com equipamento, condição, observações e data da devolução.
- A aplicação deve exibir a mensagem "Sem devoluções registradas." quando não houver devoluções.
- A aplicação deve exibir a devolução recém-registrada no topo do histórico.

### RF15 - Fornecer feedback ao usuário

- A aplicação deve exibir mensagens de confirmação e de erro em área de notificação visível.
- A aplicação deve ocultar automaticamente a notificação após alguns segundos.
- A aplicação deve permitir cancelar e fechar as janelas modais sem registrar dados.
- A aplicação deve exibir o nome do equipamento como "Equipamento removido" quando o registro relacionado não for encontrado.

## Requisitos Não Funcionais

### RNF01 - Segurança de autenticação

- A aplicação deve autenticar o usuário por meio de token JWT retornado pela API.
- A aplicação não deve exibir nem armazenar a senha do usuário após o envio do formulário.
- A aplicação deve manter os campos de senha mascarados.
- A aplicação deve armazenar o token apenas no armazenamento da sessão, e não de forma persistente.

### RNF02 - Controle de acesso

- A aplicação deve impedir o acesso às áreas operacionais por usuários não autenticados.
- A aplicação deve exibir novamente a tela de login quando a sessão for encerrada.

### RNF03 - Validação de dados

- A aplicação deve validar campos obrigatórios antes do envio dos formulários.
- A aplicação deve validar formato de e-mail, tamanho mínimo da senha, valor numérico positivo da diária e formato das datas.
- A aplicação deve limpar a mensagem de validação personalizada quando o usuário alterar o campo.
- A aplicação deve manter a janela aberta e os dados preenchidos quando a validação falhar.

### RNF04 - Tratamento de erros

- A aplicação deve exibir mensagens de erro claras e compreensíveis em português.
- A aplicação deve apresentar a mensagem de erro retornada pela API quando disponível, ou uma mensagem padrão quando não for possível concluir a operação.
- A aplicação não deve exibir stack trace ou detalhes técnicos ao usuário.
- A aplicação deve restaurar o estado do botão de envio após falha de autenticação.

### RNF05 - Consistência de estado

- A aplicação deve manter coerência entre locação ativa e equipamento em locação.
- A aplicação deve manter coerência entre locação devolvida e equipamento disponível.
- A aplicação deve manter indicadores, listas e tabelas sincronizados após cada operação.
- A aplicação deve impedir nova locação de equipamento que esteja em locação.

### RNF06 - Segurança de entradas

- A aplicação deve tratar textos com HTML, scripts e caracteres especiais sem executar conteúdo malicioso.
- A aplicação deve exibir os dados informados pelo usuário (nome do equipamento, tipo, condição e observações) como texto, sem interpretá-los como código.

### RNF07 - Usabilidade

- A aplicação deve utilizar rótulos, textos e mensagens em português do Brasil.
- A aplicação deve formatar valores monetários e datas no padrão brasileiro.
- A aplicação deve apresentar identificação visual distinta para os status DISPONÍVEL, EM LOCAÇÃO, ATIVA e DEVOLVIDA.
- A aplicação deve manter o fluxo principal (cadastrar equipamento, locar e devolver) acessível em poucas interações.

### RNF08 - Acessibilidade

- A aplicação deve associar rótulos aos campos dos formulários.
- A aplicação deve disponibilizar atributos de acessibilidade em regiões e controles relevantes, como navegação principal, botão de sair, botão de fechar e notificações.
- A aplicação deve permitir o uso dos formulários e das janelas modais pelo teclado.

### RNF09 - Responsividade e desempenho

- A aplicação deve responder às ações de navegação, busca e filtro de forma imediata, sem recarregar a página.
- A aplicação deve adaptar o layout a diferentes tamanhos de tela.
- A aplicação deve manter estabilidade em interações repetidas, como filtros sucessivos e abertura e fechamento de janelas.

### RNF10 - Testabilidade

- A aplicação deve disponibilizar seletores exclusivos data-cy nos elementos de interação e de verificação.
- A aplicação deve permitir que os testes não dependam de texto, classes CSS ou posição dos elementos.
- A aplicação deve ser executável localmente em http://localhost:3000, servida pela própria API.

### RNF11 - Compatibilidade

- A aplicação deve funcionar nos navegadores modernos, utilizando recursos nativos de validação de formulário, janelas modais e armazenamento de sessão.

### RNF12 - Aderência ao contrato da API

- A aplicação deve utilizar os endpoints, métodos, campos e códigos de resposta definidos em resources/swagger.json.
- Alterações no contrato da API devem ser refletidas nos formulários e nas mensagens da aplicação.
