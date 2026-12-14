# JurisCalc RO — memorial de requisitos
**Data:** 14/12/2026 | **Estado:** concepção e protótipo experimental | **Idealizador:** Wilson Ribeiro — advogado

## 1. Finalidade e decisões consolidadas
Substituir funcionalmente a antiga calculadora judicial do TJRO, relatada indisponível há mais de dois meses. A ferramenta deve ser pública, gratuita, sem cadastro obrigatório e inicialmente orientada à Justiça Estadual de Rondônia, com possibilidade de expansão. Nome JurisCalc RO provisório, sujeito a verificação de disponibilidade e conflitos de marca. Uma aplicação web responsiva para desktop, tablet e celular, preferencialmente PWA instalável; não duas bases de código. Priorizar interface familiar ao advogado, sem identidade oficial do Tribunal. Sem publicidade inicialmente (proposta).

## 2. Fluxo do usuário
Tela inicial: Novo cálculo / Recuperar cálculo por código / Importar backup. Em novo cálculo, organizar em seis abas ou seções: (1) dados processuais; (2) critérios de atualização; (3) lançamentos em grade; (4) multas e honorários; (5) pagamentos e abatimentos; (6) resultados e relatório. Permitir cálculo simplificado com a mesma grade e poucos campos; modo completo com colunas opcionais. Rascunhos locais, navegação sem perda de dados, confirmação para exclusões, mensagens de validação claras. Em celular, grade com rolagem horizontal e colunas essenciais fixas, edição acessível ao toque; em desktop, navegação por teclado.

## 3. Dados processuais
Número CNJ, tribunal, órgão julgador, comarca, classe, assunto, data do ajuizamento, valor da causa (informativo, não necessariamente principal), partes de ambos os polos, advogados e OAB quando disponíveis, responsável pelo cálculo, cidade/UF e observações. Todos editáveis. Consulta DataJud para metadados permitidos; verificar integração autorizada com PJe para nomes das partes/advogados. Se não disponível, preenchimento manual e importação local da capa processual em PDF, com confirmação de campos extraídos. Sem credenciais PJe ou contorno de restrições. Não consultar automaticamente processos sigilosos.

## 4. DataGrid — requisito central
Grade estilo planilha, não formulário independente por lançamento. Adicionar, editar, duplicar, excluir, selecionar, ordenar e agrupar linhas. Colunas essenciais: item, discriminação, início da correção, início dos juros, valor original, incidência de juros. Opcionais: natureza, código de guia (ex. 1007), ID do documento PJe, índice e taxa específicos, incidência de correção, inclusão em bases de honorários/multa, observações. Preferências locais. Parâmetros globais herdados e substituíveis por linha. Colar várias células do Excel/TSV, importar XLSX/CSV com prévia e validação, gerar parcelas recorrentes, seleção múltipla e alteração em lote; Tab/Shift+Tab, Enter, copiar/colar, desfazer/refazer, excluir e menu contextual. Não impor limite baixo arbitrário; limites de segurança e desempenho documentados.

Categorias: principal/condenação, parcelas vencidas, custas iniciais/complementares/intermediárias/recursais, códigos de recolhimento, SISBAJUD, RENAJUD, SIEL, INFOJUD, SERASAJUD, perícias, diligências/oficial de justiça, certidões/emolumentos, honorários individualizados, outras despesas, pagamentos parciais e depósitos judiciais. Valores efetivamente informados pelo usuário; não presumir tarifas ou reembolso automático. Exemplo ilustrativo: principal R$ 1.000,00, custas R$ 100,00, código 1007 R$ 22,60, total nominal R$ 1.122,60.

## 5. Motor de cálculo
Datas distintas de início de correção e juros e data final comum ou parâmetros específicos. Tabela TJRO (verificar vigência e metodologia), IPCA, IPCA-E, INPC, IGP-M, TR, SELIC, Taxa Legal. Juros simples/compostos apenas quando cabíveis, convenções de dias e arredondamento expressos, períodos distintos de índices/taxas, correção sem juros quando aplicável. Multa contratual/processual, honorários sucumbenciais e contratuais quando cabíveis, multa e honorários do art. 523 §1º CPC separadamente, bases explícitas e configuráveis, reembolso de despesas, pagamentos/abatimentos cronológicos. Distinguir depósitos de pagamentos efetivos, evitar duplicidade de encargos. Não automatizar interpretação jurídica controversa. Permitir fator manual com fonte identificada como alternativa. Armazenar versão do motor, versão da tabela, datas, fatores e metodologia para reprodução histórica. Não calcular silenciosamente se faltar índice. Utilizar aritmética decimal, nunca ponto flutuante binário como autoridade contábil.

## 6. Relatório e recuperação
Relatório PDF nos moldes funcionais do TJRO, sem brasão: cabeçalho processual, parâmetros, data final, tabela discriminada com datas iniciais, valor original, fator, corrigido, juros (%) e valor, total; subtotais de créditos/despesas, multas e honorários com bases e taxas, deduções, total geral, responsável, fontes, versão e código público. Memória mensal detalhada quando aplicável. Exportar PDF, XLSX, CSV, JSON; impressão paginada com cabeçalhos repetidos. QR Code opcional para conferência autorizada.
Cada demonstrativo gerado pode ser salvo (salvamento remoto mediante escolha informada; modo local disponível). Código público identifica o cálculo, chave privada de alta entropia recupera os dados; nenhuma chave privada no relatório público. Recuperação em outro aparelho pela internet; carregar campos e permitir alterações, inclusive apenas a data final. Criar nova versão imutável ligada à anterior; preservar relatório e parâmetros originais. Backup JSON permite recuperação independente de servidor. Definir retenção, exclusão, backups e política de privacidade antes do lançamento. Não expor dados pessoais por código público, nem permitir busca por processo no banco de cálculos de terceiros. Considerar criptografia ponta a ponta ou equivalente conforme arquitetura.

## 7. Arquitetura proposta (a confirmar)
TypeScript/JavaScript, HTML/CSS responsivos; biblioteca decimal e DataGrid (ex. Tabulator, conferir licença e recursos). Motor puro separado da UI e do armazenamento. Cloudflare Pages (frontend), Workers (API), D1 (persistência) como hipótese de hospedagem inicial gratuita dentro das cotas vigentes. HTTPS, validação de dados, rate limiting, criptografia, gestão de chaves, backups e migrações. PWA com cache versionado para cálculos offline apenas com índices disponíveis; consulta processual e recuperação remota exigem conexão. Atualização periódica de índices via ingestão validada e snapshots históricos, não depender de uma única fonte em tempo real. Domínio próprio opcional; endereço pages.dev provisório. Sem site público ativo ainda.

## 8. Fontes de referência (verificar vigência, endereço, metodologia e licença)
- Calculadora antiga: https://www.tjro.jus.br/calculadora/calculadora-judicial/calculo-geral
- Manual externo TJRO v1.1.0, divulgado pela OAB/RO: https://www.oab-ro.org.br/gerenciador/data/uploads/2025/01/CLICAR-AQUI-1.pdf
- Provimento 013/98/CG/TJRO: https://atos.tjro.jus.br/detalhar/4588
- Ato 2.132/2025 TJRO: pesquisar no portal https://atos.tjro.jus.br/ (confirmar ato e vigência)
- Tabelas Gilberto Melo (JEBR_N como possível referência, conferir equivalência e direitos de reutilização): https://gilbertomelo.com.br/tabelas-atualizacao-monetaria/
- IBGE/SIDRA para índices oficiais: https://sidra.ibge.gov.br/ ; Banco Central para SELIC/Taxa Legal: https://www.bcb.gov.br/
- CPC arts. 523 e 524: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2015/lei/l13105.htm
- Lei 14.905/2024 (CC arts. 389 e 406): https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2024/lei/l14905.htm
- LGPD: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm
- Resolução CNJ 121/2010: https://atos.cnj.jus.br/atos/detalhar/92
- API pública DataJud: https://datajud-wiki.cnj.jus.br/api-publica/ e https://datajud-wiki.cnj.jus.br/api-publica/glossario/
- Consulta pública PJe TJRO: https://pjepg-consulta.tjro.jus.br/consulta/ConsultaPublica/listView.seam

## 9. Caso de validação histórico anonimizado
Demonstrativo TJRO de 12/02/2025: valor original R$ 59.750,91; início correção e juros 02/01/2024; fator exibido 1,0494612; corrigido R$ 62.706,26; taxa 12% a.a. (1% a.m.), juros exibidos 13,380822%, R$ 8.390,61; principal atualizado R$ 71.096,87; honorários sucumbenciais 10% R$ 7.109,69; subtotal R$ 78.206,56; honorários de cumprimento 10% R$ 7.820,66, sem multa de cumprimento nesse exemplo; total oficial R$ 86.027,21. Há diferença de R$ 0,01 entre total oficial e soma das verbas exibidas, além de possíveis diferenças decorrentes de fatores exibidos arredondados. Investigar precisão integral, convenção de juros e arredondamento; não ajustar artificialmente para bater. Validar com vários demonstrativos anonimizados, múltiplas despesas, períodos de mudança legislativa, ano bissexto, pagamentos parciais, ausência de índices, reabertura e versões, testes de segurança e usabilidade mobile.

## 10. Estado atual e próximos passos
O arquivo `prototipo/index.html` é a versão 0.2 experimental previamente criada: fatores manuais, juros simples, tabelas de créditos e despesas, relatório imprimível, armazenamento local e JSON. Não é a versão final: não tem banco remoto, consulta automática, índices automáticos nem motor juridicamente validado. A última decisão do idealizador é adotar DataGrid estilo Excel como interface principal. Os mockups da conversa não equivalem a funcionalidades implementadas.

Sequência sugerida:
1. Inspecionar protótipo e manual de referência; registrar lacunas, estrutura de projeto e decisões de arquitetura; inicializar Git e README.
2. Construir motor decimal testável e modelo de dados versionado; investigar índices oficiais e regimes jurídicos, com aprovação do idealizador.
3. Implementar interface responsiva com DataGrid, navegação e validação; exportação de relatório e backups locais.
4. Implementar armazenamento remoto seguro, códigos, recuperação, versionamento e política de retenção; integração DataJud e importação local de PDF.
5. Testar contra demonstrativos históricos e revisão jurídica; testes de segurança e acessibilidade; PWA.
6. Publicar beta em conta controlada pelo idealizador após autorização e validação; coletar feedback; somente depois lançamento público.

Este memorial consolida as decisões e propostas da conversa; não é transcrição literal nem comprovação de que funcionalidades futuras já existem. Não contém dados identificáveis das partes do exemplo. O idealizador pode revisar e alterar requisitos.
