# Critérios de Aceite para a Aplicação Web LocaPro

## Foco em Acesso e Sessão

### US01 - Tela de acesso

- ✅ Deve exibir a tela de login ao abrir a aplicação sem sessão ativa, sem mostrar o conteúdo operacional.
- ✅ Deve alternar entre os formulários de login e de cadastro pelos links "Criar conta" e "Entrar".
- ✅ Deve limpar a mensagem de erro ao alternar entre login e cadastro.

### US02 - Cadastro de conta

- ✅ Deve criar a conta ao informar nome, e-mail e senha válidos, autenticar o usuário e exibir a área operacional.
- ✅ Deve exigir nome, e-mail e senha, impedindo o envio com campos vazios (valueMissing).
- ✅ Deve rejeitar e-mail em formato inválido, sem enviar a requisição.
- ✅ Deve rejeitar senha com menos de seis caracteres e exibir "A senha deve possuir ao menos seis caracteres.".
- ✅ Deve exibir a mensagem da API quando o e-mail já estiver cadastrado, mantendo o usuário na tela de cadastro.
- ✅ Deve desabilitar o botão e exibir "Aguarde..." durante o envio, restaurando o texto original ao final.

### US03 - Login

- ✅ Deve autenticar o usuário ao informar e-mail e senha corretos, exibindo a área operacional.
- ✅ Deve exibir nome e e-mail do usuário autenticado no perfil lateral.
- ✅ Deve exigir e-mail e senha, impedindo o envio com campos vazios.
- ✅ Deve rejeitar e-mail em formato inválido.
- ✅ Deve exibir mensagem de erro clara para credenciais inválidas, sem revelar qual campo está incorreto.
- ✅ Deve manter a tela de login visível após falha de autenticação, com o botão habilitado novamente.

### US04 - Sessão e logout

- ✅ Deve manter o usuário autenticado ao recarregar a página durante a sessão.
- ✅ Deve encerrar a sessão ao clicar em sair, removendo token e dados do usuário do armazenamento da sessão.
- ✅ Deve retornar à tela de login após o logout, com os formulários limpos.
- ✅ Deve exigir novo login após limpar o armazenamento da sessão ou fechar a aba.

## Foco em Navegação e Painel

### US05 - Navegação principal

- ✅ Deve navegar entre Visão geral, Equipamentos, Locações e Devoluções pelo menu lateral.
- ✅ Deve destacar o item ativo e atualizar o título da página conforme a área exibida.
- ✅ Deve refletir a área no hash da URL e abrir a área correspondente ao acessar o hash diretamente.
- ✅ Deve ocultar o botão de ação rápida "Novo equipamento" na área de Equipamentos.
- ✅ Deve disponibilizar o link para a documentação Swagger (/api-docs).

### US06 - Visão geral

- ✅ Deve exibir total de equipamentos, disponíveis, em locação e taxa de ocupação coerentes entre si.
- ✅ Deve exibir o percentual de disponibilidade e a legenda de disponíveis e em locação.
- ✅ Deve exibir até quatro atividades recentes, com locações em andamento e devoluções.
- ✅ Deve atualizar indicadores e atividades após cadastrar equipamento, registrar locação ou devolução.
- ✅ Deve exibir 0% e zeros, sem erro, quando não houver equipamentos.

## Foco em Equipamentos

### US07 - Listagem de equipamentos

- ✅ Deve exibir cartões com nome, tipo, valor da diária em reais e status.
- ✅ Deve identificar o status como DISPONÍVEL ou EM LOCAÇÃO conforme o estado do equipamento.
- ✅ Deve exibir "Nenhum equipamento encontrado." quando não houver resultados.

### US08 - Busca de equipamentos

- ✅ Deve filtrar por nome ao digitar no campo de busca (ex.: "Gerador 150 kVA" retorna apenas esse equipamento).
- ✅ Deve filtrar por tipo, sem diferenciar maiúsculas de minúsculas.
- ✅ Deve restaurar a lista completa ao limpar o campo de busca.
- ✅ Deve tratar caracteres especiais e HTML digitados na busca sem executar conteúdo nem gerar erro.

### US09 - Cadastro de equipamento

- ✅ Deve abrir a janela de cadastro pelo botão da área de equipamentos e pela ação rápida do cabeçalho.
- ✅ Deve cadastrar o equipamento ao informar nome, tipo e valor da diária válidos, exibindo "Equipamento cadastrado com sucesso.".
- ✅ Deve exibir o novo equipamento na lista com status DISPONÍVEL.
- ✅ Deve exigir nome, tipo e valor da diária, impedindo o envio com campos vazios.
- ✅ Deve rejeitar diária igual a zero ou negativa, exibindo "Valor da diária deve ser maior que zero." e mantendo a janela aberta.
- ✅ Deve rejeitar diária não numérica, sem concluir o cadastro.
- ✅ Deve tratar valores extremos de diária sem quebrar o layout nem gerar erro.
- ✅ Deve manter o inventário inalterado ao cancelar ou fechar a janela.

## Foco em Locações (Regras de Negócio e Datas)

### US10 - Listagem de locações

- ✅ Deve exibir equipamento, número do contrato, início, devolução prevista e status de cada locação.
- ✅ Deve exibir o status ATIVA ou DEVOLVIDA e as datas no padrão brasileiro.
- ✅ Deve exibir o botão "Registrar devolução" apenas em locações ativas.

### US11 - Registro de locação

- ✅ Deve registrar a locação ao selecionar equipamento disponível e informar as datas, exibindo "Locação registrada com sucesso.".
- ✅ Deve exibir a nova locação no topo da tabela com status ATIVA.
- ✅ Deve alterar o equipamento locado para EM LOCAÇÃO.
- ✅ Deve listar na seleção apenas equipamentos disponíveis, sem o equipamento já locado.
- ✅ Deve exibir "Não há equipamentos disponíveis para locação." quando todos estiverem locados.
- ✅ Deve exigir data de início e devolução prevista, impedindo o envio com campos vazios.
- ✅ Deve impedir devolução prevista anterior à data de início, com mensagem compreensível.
- ✅ Deve tratar data de início igual à devolução prevista sem comportamento ambíguo.

## Foco em Devoluções

### US12 - Registro de devolução

- ✅ Deve abrir a janela de devolução com equipamento e contrato corretos ao clicar em "Registrar devolução".
- ✅ Deve registrar a devolução ao informar data e condição válidas, exibindo "Devolução registrada com sucesso.".
- ✅ Deve aceitar observações como campo opcional.
- ✅ Deve alterar a locação para DEVOLVIDA e remover o botão de devolução dessa locação.
- ✅ Deve alterar o equipamento para DISPONÍVEL, voltando a aparecer na seleção de nova locação.
- ✅ Deve exigir data e condição, impedindo o envio com campos vazios.
- ✅ Deve rejeitar data anterior ao início da locação, exibindo "A devolução não pode ser anterior ao início da locação." e mantendo a janela aberta.
- ✅ Deve impedir devolução duplicada da mesma locação.

### US13 - Histórico de devoluções

- ✅ Deve exibir equipamento, condição, observações e data de cada devolução.
- ✅ Deve exibir a devolução recém-registrada no topo do histórico.
- ✅ Deve exibir "Sem devoluções registradas." quando não houver devoluções.
- ✅ Deve exibir "Equipamento removido" quando o equipamento relacionado não existir mais.

## Foco em Segurança e Entradas

### US14 - Entradas maliciosas

- ✅ Deve tratar scripts, HTML e caracteres especiais em nome e tipo de equipamento sem executar conteúdo.
- ✅ Deve tratar scripts, HTML e caracteres especiais em condição e observações da devolução sem executar conteúdo.
- ✅ Deve tratar scripts e SQL-like strings em nome, e-mail e senha de login e cadastro sem executar conteúdo nem expor detalhes internos.
- ✅ Deve exibir os dados informados como texto, sem interpretá-los como código.

### US15 - Proteção da sessão

- ✅ Deve armazenar o token apenas no armazenamento da sessão, sem persistência após o fechamento da aba.
- ✅ Deve manter campos de senha mascarados e não exibir a senha em mensagens ou na interface.
- ✅ Deve exigir novo login após o fim da sessão ou a expiração do token.

## Foco em Usabilidade, Acessibilidade e Responsividade

### US16 - Feedback e usabilidade

- ✅ Deve exibir confirmações e erros na área de notificação, ocultando-as automaticamente após alguns segundos.
- ✅ Deve permitir cancelar e fechar as janelas sem registrar dados.
- ✅ Deve apresentar textos, mensagens, datas e valores monetários em português do Brasil.
- ✅ Deve concluir o fluxo principal (cadastrar equipamento, locar e devolver) sem recarregar a página.

### US17 - Acessibilidade e layout

- ✅ Deve associar rótulos aos campos e permitir o preenchimento dos formulários pelo teclado.
- ✅ Deve fornecer nomes acessíveis aos botões de sair e fechar e à navegação principal.
- ✅ Deve adaptar o layout a diferentes tamanhos de tela, sem sobreposição nem perda de funcionalidade.
- ✅ Deve responder à busca e à navegação de forma imediata, mesmo após interações repetidas.

## Foco em Testabilidade

### US18 - Seletores e execução

- ✅ Deve disponibilizar atributos data-cy nos elementos de interação e verificação das telas de acesso, equipamentos, locações e devoluções.
- ✅ Deve permitir que os testes Cypress dispensem texto, classes CSS e posição dos elementos.
- ✅ Deve ser executada em http://localhost:3000 e passar nos testes web em modo headless e no pipeline de CI.
