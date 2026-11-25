# Test Charters para a Aplicação Web LocaPro

Cada charter segue o formato "Explore [área] com [recursos/dados] para descobrir se [informação buscada]". A referência (US) liga o charter aos Critérios de Aceite ‐ WEB e a heurística indica a abordagem exploratória. A heurística VADER não foi usada, pois é específica para API.

## Foco em Acesso e Sessão

| Charter | Descrição |
|---|---|
| TC01 - Tela de acesso (US01 · Abordagem contrária) | Explore a tela de acesso com links diretos para áreas internas (#equipment, #rentals), navegação por teclado e cliques na região do menu para descobrir se o conteúdo operacional permanece inacessível sem sessão. |
| TC02 - Cadastro de conta (US02 · Strings, Dados) | Explore o formulário de cadastro com nome, e-mail e senha vazios, só com espaços, com 5 e 6 caracteres, e-mails sem formato válido e e-mail duplicado para descobrir se a aplicação valida os campos antes de enviar e exibe mensagens claras. |
| TC03 - Cadastro com entradas especiais (US02 · Testes de Strings) | Explore o formulário de cadastro com HTML, scripts, SQL-like strings, acentos, caracteres asiáticos e nomes de 300 caracteres para descobrir se o nome exibido no perfil é tratado como texto e o layout se mantém. |
| TC04 - Login (US03 · Dados, Interrupções) | Explore o login com credenciais válidas, senha incorreta, e-mail inexistente, campos vazios e e-mail com caixa diferente para descobrir se a aplicação rejeita acessos indevidos sem revelar qual campo está incorreto. |
| TC05 - Login sob falha de rede (US03 · Interrupções, Tempo limite) | Explore o login com modo offline, latência alta, resposta lenta e cliques repetidos no botão de envio para descobrir se a aplicação dá feedback, evita envios duplicados e não deixa o botão travado em "Aguarde...". |
| TC06 - Persistência da sessão (US04 · Atualizar página, Manipular URL) | Explore a sessão com atualização da página, fechamento e reabertura da aba, remoção do token e alteração de locapro_user no sessionStorage para descobrir se a aplicação restaura, expira e trata sessões inválidas de forma segura. |
| TC07 - Logout (US04 · Botão Voltar, Interrupções) | Explore o logout com o botão Voltar do navegador, janela modal aberta e reentrada com outro usuário para descobrir se dados, perfil e formulários da sessão anterior são removidos. |

## Foco em Navegação e Visão Geral

| Charter | Descrição |
|---|---|
| TC08 - Navegação por menu e URL (US05 · Manipular URL, Botão Voltar) | Explore a navegação com cliques no menu, hashes válidos e inválidos (#xyz, #__proto__), Voltar e Avançar do navegador para descobrir se a área, o título e o item ativo permanecem coerentes e sem tela em branco. |
| TC09 - Indicadores da Visão geral (US06 · Siga os Dados) | Explore a Visão geral com cadastros, locações e devoluções em sequência, zero equipamentos e muitos equipamentos para descobrir se totais, percentuais, anel de disponibilidade e atividades recentes refletem o estado real. |
| TC10 - Atividades recentes (US06 · Siga os Dados) | Explore a lista de atividades recentes com mais de quatro movimentações, equipamentos removidos e nomes longos para descobrir se limite, ordem e conteúdo são exibidos corretamente. |

## Foco em Equipamentos

| Charter | Descrição |
|---|---|
| TC11 - Listagem e busca de equipamentos (US07, US08 · Strings) | Explore a busca de equipamentos com nome parcial, tipo, caixa alta, acentos, caracteres especiais e texto muito longo para descobrir se o filtro responde a cada tecla e exibe a mensagem de lista vazia quando não há resultado. |
| TC12 - Cadastro de equipamento (US09 · Domain Testing) | Explore o cadastro de equipamento com diária negativa, zero, 0.01, decimal, texto, valor muito alto e campos vazios para descobrir se a aplicação protege a precificação e mantém a janela aberta nas falhas. |
| TC13 - Nomes de equipamento (US09 · Ataques de tipos de dados) | Explore o cadastro com nomes duplicados, só com espaços, com 1 caractere, com 256 caracteres e com caracteres especiais para descobrir se a aplicação define regras claras de unicidade e tamanho. |
| TC14 - HTML em equipamentos (US09 · Testes de Strings) | Explore o cadastro com tags HTML, scripts e atributos de evento em nome e tipo para descobrir se cartões, tabelas e atividades exibem o conteúdo como texto sem executá-lo. |
| TC15 - Layout com textos longos (US09 · ALTR FACE: Expansion) | Explore cartões, tabelas e painéis com nomes sem espaços, textos longos e diárias muito altas para descobrir se os componentes mantêm o tamanho e não geram rolagem horizontal. |
| TC16 - CRUD de equipamentos (Heurística geral: CRUD) | Explore a interface de equipamentos em busca de opções de editar e excluir para descobrir quais operações do ciclo de vida existem na web e quais lacunas há em relação à API. |

## Foco em Locações

| Charter | Descrição |
|---|---|
| TC17 - Registro de locação (US11 · Siga os Dados) | Explore a criação de locação com equipamento disponível, nenhum equipamento disponível e todos os equipamentos locados para descobrir se status, seleção, tabela e indicadores se atualizam de forma consistente. |
| TC18 - Datas da locação (US11 · Dados, Formatos de data) | Explore as datas de início e devolução prevista com período invertido, datas iguais, 30/02, 29/02 em ano bissexto e não bissexto, anos extremos e fusos horários diferentes para descobrir se a aplicação valida e exibe as datas corretamente. |
| TC19 - Locação de equipamento indisponível (US11 · Abordagem contrária) | Explore a locação com a seleção alterada pelo DevTools, duas abas abertas e cliques repetidos em Salvar para descobrir se a aplicação impede dupla locação do mesmo equipamento. |
| TC20 - Números de contrato (US10 · Siga os Dados) | Explore a criação de várias locações seguidas, com números de contrato aleatórios, para descobrir se os números permanecem únicos e se a busca do contrato na devolução encontra sempre a linha correta. |
| TC21 - Tabela de locações (US10 · ALTR FACE: Achievable) | Explore a tabela de locações em viewports de 1280, 768 e 375 px com muitas linhas para descobrir se todas as colunas e o botão de devolução continuam alcançáveis. |

## Foco em Devoluções

| Charter | Descrição |
|---|---|
| TC22 - Registro de devolução (US12 · Siga os Dados) | Explore a devolução de locações ativas com datas válidas e inválidas, condição vazia e observações opcionais para descobrir se locação, equipamento, histórico e indicadores são atualizados em conjunto. |
| TC23 - Datas da devolução (US12 · Dados) | Explore a devolução com data anterior ao início, igual ao início, muito futura e em locações iniciadas em meses abreviados (set., mai.) para descobrir se a validação compara a data com o contrato correto. |
| TC24 - Devolução duplicada (US12 · Abordagem contrária) | Explore a devolução da mesma locação em duas abas, com cliques rápidos e após recarregar a página para descobrir se a aplicação impede devoluções duplicadas e mantém o status coerente. |
| TC25 - HTML em devoluções (US14 · Testes de Strings) | Explore condição e observações da devolução com HTML, scripts, aspas e textos de 1000 caracteres para descobrir se o histórico exibe o conteúdo como texto e preserva o layout. |
| TC26 - Histórico de devoluções (US13 · Siga os Dados) | Explore o histórico com histórico vazio, equipamentos removidos e muitas devoluções para descobrir se mensagens, ordem e dados dos cartões estão corretos. |

## Foco em Interface, Camadas e Tempo (ALTR FACE)

| Charter | Descrição |
|---|---|
| TC27 - Janelas modais (US16 · Activation, Removable) | Explore as janelas de cadastro, locação e devolução com botões Cancelar, ×, Esc, clique no fundo e reabertura para descobrir se fecham sem registrar dados e abrem sempre com campos vazios. |
| TC28 - Camadas de mensagens (US16 · ALTR FACE: Layers) | Explore as mensagens de validação exibidas com a janela modal aberta, a tela de acesso e o menu lateral para descobrir se cada mensagem fica à frente dos demais elementos e legível. |
| TC29 - Tempo das mensagens (US16 · ALTR FACE: Timing) | Explore o toast com ações em sequência rápida, mensagens de validação e de sucesso e a transição da tela de acesso para descobrir se cada mensagem permanece pelo tempo previsto e desaparece corretamente. |
| TC30 - Elementos flutuantes (US17 · ALTR FACE: Float) | Explore a rolagem de listas longas com menu lateral, cabeçalho, toast e janelas modais para descobrir se os elementos fixos se comportam como planejado e não se deslocam. |
| TC31 - Alcance em telas pequenas (US17 · ALTR FACE: Achievable) | Explore a aplicação em 1280, 768 e 375 px, com altura reduzida e zoom de 200% para descobrir se menu, botão de sair, documentação e ações principais continuam alcançáveis. |
| TC32 - Colisão de elementos (US17 · ALTR FACE: Collision) | Explore passagem do mouse, foco, alternância entre login e cadastro e inclusão de cartões na grade para descobrir se elementos vizinhos se movem ou se sobrepõem de forma indevida. |

## Foco em Heurísticas Gerais e Fluxos

| Charter | Descrição |
|---|---|
| TC33 - Atualizar página (Testes de UI) | Explore a atualização da página em cada etapa do fluxo de equipamento, locação e devolução, com janela modal aberta e durante o envio do login para descobrir quais dados são mantidos e quais são perdidos. |
| TC34 - JavaScript desativado (Testes de UI) | Explore a aplicação com JavaScript desativado para descobrir se há mensagem orientativa, se o envio de login recarrega a página e se algum dado operacional é exposto. |
| TC35 - Validação de HTML e CSS (Testes de UI) | Explore index.html, styles.css e auth.css nos validadores do W3C para descobrir erros de marcação, estrutura de títulos e problemas de acessibilidade estrutural. |
| TC36 - Persistência e integração com a API (Testes como experimentos) | Explore a aba Rede do navegador durante cadastro de equipamento, locação e devolução para descobrir se as operações chamam a API, usam o token de autenticação e sobrevivem à reinicialização do servidor. |
| TC37 - Alegações da interface (HTSM: Claims Testing) | Explore textos como "API preparada", "Usuário demo", avatar "IS" e "Autenticação segura via JWT" com a API desligada e com outro usuário logado para descobrir se a interface reflete o estado e os dados reais. |
| TC38 - Fluxos completos (HTSM: Flow e Scenario Testing) | Explore o fluxo cadastro de conta, equipamento, locação, devolução, nova locação e logout sem recarregar a página para descobrir se status, histórico e perfil permanecem consistentes até o fim. |
| TC39 - Carga de dados na interface (HTSM: Stress Testing) | Explore a aplicação com 200 equipamentos, 100 locações e 100 devoluções cadastrados em sequência, busca e navegação para descobrir se a interface permanece responsiva e sem duplicar ou omitir registros. |
| TC40 - Usuários e acessibilidade (HTSM: User Testing) | Explore o fluxo principal usando apenas teclado, leitor de tela e perfis de gestor e operador de pátio para descobrir se rótulos, foco, nomes acessíveis e etapas permitem concluir o trabalho sem ajuda. |
