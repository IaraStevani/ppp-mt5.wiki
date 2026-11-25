<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plano de Casos de Teste Web - Heurísticas</h1>
<p>Aplicação: LocaPro - Gestão de locações de equipamentos para construção de rodovias</p>
<p>Base URL: http://localhost:3000 (a API serve a aplicação web)</p>
<p>Fonte do código: <code>portfolio-web/dist</code> (index.html, app.js, auth.js, web-validation.js, styles.css, auth.css) e testes Cypress em <code>test/web</code>.</p>
<h2>Heurísticas Utilizadas</h2>
<p>A heurística VADER não foi usada, pois é específica para API.</p>

Heurística | Material | Como foi aplicada
-- | -- | --
Ataques de Tipos de Dados | Heurísticas de Teste (Júlio de Lima) | Nomes, datas e valores dos formulários e do armazenamento da sessão
Testes de Strings | Heurísticas de Teste (Júlio de Lima) | Todos os campos de texto: nome, tipo, e-mail, senha, condição, observações e busca
Testes de UI | Heurísticas de Teste (Júlio de Lima) | Voltar, atualizar, URL/hash, JavaScript desativado, validação de HTML e CSS
Sabedoria em Testes | Heurísticas de Teste (Júlio de Lima) | Experimentos, falhas agrupadas e abordagem contrária
Heurísticas Gerais (CRUD, Siga os Dados, Interrupções) | Heurísticas de Teste (Júlio de Lima) | Ciclo de vida de equipamentos, locações e devoluções; dependências; interrupções
ALTR FACE | Júlio de Lima | Comportamento visual e de interface: ativação, camadas, tempo, remoção, flutuação, alcance, colisão e expansão
Heuristic Test Strategy Model (HTSM) | James Bach | Técnicas gerais de teste, elementos do produto e critérios de qualidade


<p>Candidatos prioritários para automação: ST-09, ST-10 (XSS), DT-28 (datas invertidas), AF-T03 (toasts sobrepostos), AF-H01 a AF-H03 (viewports), UI-06 (persistência) e DT-15 (sessão corrompida).</p></body></html><!--EndFragment-->
</body>
</html>