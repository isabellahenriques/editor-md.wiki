# Plano e Estratégia de Testes Adaptada

Baseado na ISO-29119-3.

## 1. Épico e Estimativa Geral de Esforço em Testes

Épico: editor Markdown compartilhado, sem login, com interface web e API REST pública no mesmo processo, permitindo criar, listar, abrir, editar, salvar, comentar e manter um rascunho único enquanto a aplicação estiver em execução.

Estimativa geral de esforço em testes: ≈ 14 h.

- Elaboração deste plano: 2 h, em 18/11/2026.
- Especificação dos casos de teste ISO 29119-3 (CT-001 a CT-169): 6 h, realizadas em 19/11, 20/11 e 21/11.
- Execução (22 a 27/11/2026): 6 h, à razão de 1 h por dia — testes manuais de frontend, testes manuais de API, uma missão exploratória VADER (API), uma missão exploratória CRUD (interface), um teste automatizado de API, um teste automatizado de frontend e o planejamento de um teste de performance.

A execução formal cobre uma amostra das condições deste plano. As user stories US-038 a US-041 e parte da US-028 não têm implementação na versão atual; o esforço delas nesta janela é zero.

## 2. User Stories e Estimativa de Esforço em Testes

O esforço abaixo é o tempo previsto de teste desta entrega (amostra + sessões), não o tempo para executar todos os 169 casos.

| Código | Descrição | Esforço |
|---|---|---|
| US-001 | Listar documentos na barra lateral | ≈ 30 min |
| US-002 | Criar documento Markdown | ≈ 1 h |
| US-003 | Abrir documento | ≈ 30 min |
| US-004 | Renomear documento | ≈ 30 min |
| US-005 | Excluir documento | ≈ 30 min |
| US-006 | Aplicar estilos de bloco | ≈ 15 min |
| US-007 | Aplicar formatação inline | ≈ 15 min |
| US-008 | Criar e editar listas | ≈ 15 min |
| US-009 | Inserir linha horizontal | ≈ 6 min |
| US-010 | Alternar modo visual e Markdown | ≈ 15 min |
| US-011 | Buscar no documento | ≈ 15 min |
| US-012 | Abrir arquivo Markdown local | ≈ 15 min |
| US-013 | Baixar documento como Markdown | ≈ 15 min |
| US-014 | Exportar documento para Word | ≈ 15 min |
| US-015 | Exportar documento para PDF | ≈ 15 min |
| US-016 | Salvar documento | ≈ 30 min |
| US-017 | Histórico de versões | ≈ 15 min |
| US-018 | Rascunho compartilhado | ≈ 30 min |
| US-019 | Autosalvamento do rascunho | ≈ 15 min |
| US-020 | Comentar trecho do documento | ≈ 30 min |
| US-021 | Responder comentário | ≈ 15 min |
| US-022 | Resolver e reabrir comentário | ≈ 15 min |
| US-023 | Navegar até o trecho comentado | ≈ 6 min |
| US-024 | Filtrar comentários | ≈ 6 min |
| US-025 | Painel de comentários | ≈ 6 min |
| US-026 | Publicar OpenAPI e Swagger | ≈ 15 min |
| US-027 | Validar corpo e erros da API | ≈ 30 min |
| US-028 | Editar e excluir comentários pela API | ≈ 6 min |
| US-029 | Adaptar layout a telas pequenas | ≈ 6 min |
| US-030 | Acessibilidade básica | ≈ 6 min |
| US-031 | Mensagens de erro na interface | ≈ 6 min |
| US-032 | Atalhos de teclado | ≈ 6 min |
| US-033 | Instalar e iniciar a aplicação | ≈ 15 min |
| US-034 | Popular documentos de exemplo | ≈ 6 min |
| US-035 | Automatizar testes e CI | ≈ 1 h |
| US-036 | Saúde da aplicação e registro de erros | ≈ 6 min |
| US-037 | Configurar persistência MongoDB | ≈ 6 min |
| US-038 | Autenticar usuário | ≈ 0 min |
| US-039 | Controlar acesso por papéis | ≈ 0 min |
| US-040 | Tratar conflito ao salvar | ≈ 0 min |
| US-041 | Colaborar em tempo real | ≈ 0 min |
| US-042 | Aplicar controles de segurança | ≈ 15 min |

## 3. Condições de Teste e Camadas

Cada condição corresponde a um caso de teste ISO 29119-3. Camadas: Frontend, API e Ops.

US-001: Listar documentos na barra lateral

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-001 | Ordenar lista do mais recente ao mais antigo, com desempate por título | Títulos ordenados do documento atualizado mais recentemente para o mais antigo; entre documentos com a mesma data de atualização, o desempate é feito pelo título ("A.md" antes de "B.md") | Frontend |
| CT-002 | Exibir lista vazia mantendo o botão "+" disponível | O botão "+" continua disponível | Frontend |
| CT-003 | Destacar na lista o documento aberto | O documento aberto aparece destacado na lista | Frontend |
| CT-004 | Exibir lista compacta apenas com ícones em telas de até 760 px | A lista aparece apenas com ícones | Frontend |

US-002: Criar documento Markdown

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-005 | Criar documento com o título padrão "Sem título.md" | É criado um documento chamado "Sem título.md" | Frontend |
| CT-006 | Numerar o título padrão quando já existem documentos com esse nome | É criado um documento chamado "Sem título (3).md" | Frontend |
| CT-007 | Criar documento com versão inicial no histórico | O documento tem uma versão inicial no histórico | Frontend |
| CT-008 | Descartar o rascunho compartilhado ao criar um documento | O banner de rascunho não é exibido; o rascunho compartilhado foi descartado | Frontend |
| CT-009 | Rejeitar criação de documento com título duplicado via API | A API retorna status 409 | API |

US-003: Abrir documento

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-010 | Abrir documento pela lista carregando conteúdo, título e comentários | Os comentários do documento aparecem no painel lateral | Frontend |
| CT-011 | Rejeitar solicitação de documento com identificador inválido | A API retorna status 400 | API |
| CT-012 | Retornar 404 em português ao solicitar documento inexistente | A API retorna status 404; a mensagem de erro está em português | API |
| CT-013 | Avisar sobre alterações não salvas ao trocar de documento | O usuário é avisado sobre as alterações não salvas antes de trocar de documento | Frontend |

US-004: Renomear documento

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-014 | Renomear documento com um título válido | O novo título é exibido na lista | Frontend |
| CT-015 | Impedir renomear documento com título vazio | Vê-se a mensagem "O título é obrigatório."; o título do documento não é alterado | Frontend |
| CT-016 | Rejeitar renomeação para título já existente e avisar o usuário | A API retorna status 409 (verificável na aba Rede do navegador); o front-end mostra um aviso claro de que o título já existe | Frontend |
| CT-017 | Remover espaços no início e no fim do título ao renomear | Os espaços das extremidades são removidos; o título exibido é "Título com espaços" | Frontend |
| CT-018 | Rejeitar título que não é texto ao renomear via API | A API retorna status 400 | API |

US-005: Excluir documento

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-019 | Excluir documento existente via API | A API retorna 404, confirmando que o documento foi removido | API |
| CT-020 | Retornar 404 ao excluir documento inexistente via API | A API retorna status 404 | API |
| CT-021 | Pedir confirmação explícita antes de excluir, alertando que o espaço é compartilhado | O documento permanece na lista | Frontend |
| CT-022 | Abrir o próximo documento ou exibir estado vazio após excluir o documento aberto | Como não há outros documentos, é exibido um estado vazio | Frontend |

US-006: Aplicar estilos de bloco

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-023 | Aplicar o estilo "Parágrafo" ao bloco atual | O estilo "Parágrafo" é aplicado ao bloco onde está o cursor | Frontend |
| CT-024 | Aplicar o estilo "Título 1" ao bloco atual | O estilo "Título 1" é aplicado ao bloco onde está o cursor | Frontend |
| CT-025 | Aplicar o estilo "Título 2" ao bloco atual | O estilo "Título 2" é aplicado ao bloco onde está o cursor | Frontend |
| CT-026 | Aplicar o estilo "Título 3" ao bloco atual | O estilo "Título 3" é aplicado ao bloco onde está o cursor | Frontend |
| CT-027 | Aplicar o estilo "Citação" ao bloco atual | O estilo "Citação" é aplicado ao bloco onde está o cursor | Frontend |
| CT-028 | Aplicar o estilo "Bloco de código" ao bloco atual | O estilo "Bloco de código" é aplicado ao bloco onde está o cursor | Frontend |
| CT-029 | Refletir no seletor o estilo do bloco onde está o cursor | O seletor "Estilo do texto" passa a exibir "Parágrafo" | Frontend |
| CT-030 | Preservar o estilo de bloco ao salvar e reabrir o documento | O estilo "Título 2" é preservado | Frontend |

US-007: Aplicar formatação inline

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-031 | Ligar e desligar a formatação "Negrito" por botão | A formatação "Negrito" é removida do trecho | Frontend |
| CT-032 | Ligar e desligar a formatação "Itálico" por botão | A formatação "Itálico" é removida do trecho | Frontend |
| CT-033 | Ligar e desligar a formatação "Sublinhado" por botão | A formatação "Sublinhado" é removida do trecho | Frontend |
| CT-034 | Ligar e desligar a formatação "Riscado" por botão | A formatação "Riscado" é removida do trecho | Frontend |
| CT-035 | Ligar e desligar a formatação "Grifo" por botão | A formatação "Grifo" é removida do trecho | Frontend |
| CT-036 | Ligar e desligar a formatação "Código" por botão | A formatação "Código" é removida do trecho | Frontend |
| CT-037 | Aplicar negrito e itálico por atalhos de teclado | O trecho fica em itálico (além do negrito) | Frontend |
| CT-038 | Exibir botão de negrito ativo quando o cursor está sobre texto em negrito | O botão de negrito aparece ativo | Frontend |
| CT-039 | Preservar sublinhado e grifo ao salvar e reabrir o documento | O sublinhado e o grifo permanecem íntegros | Frontend |

US-008: Criar e editar listas

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-040 | Criar listas com marcadores, numerada e de tarefas pela barra de ferramentas | Lista de tarefas criada | Frontend |
| CT-041 | Marcar e desmarcar item de tarefa salvando o estado em Markdown | O item aparece como "- [ ]" | Frontend |
| CT-042 | Criar novo item ao pressionar Enter em item de lista com texto | Um novo item é criado na lista | Frontend |
| CT-043 | Encerrar a lista ao pressionar Enter em item vazio | A lista é encerrada | Frontend |

US-009: Inserir linha horizontal

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-044 | Inserir linha horizontal no ponto do cursor | O Markdown resultante contém "---" | Frontend |

US-010: Alternar modo visual e Markdown

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-045 | Alternar do modo visual para o texto-fonte Markdown | O texto-fonte em Markdown é exibido | Frontend |
| CT-046 | Voltar do modo fonte para a visualização formatada | A visualização formatada é exibida | Frontend |
| CT-047 | Preservar alterações ao alternar entre os modos visual e Markdown | A alteração aparece no modo visual, sem perda de conteúdo | Frontend |
| CT-048 | Desabilitar ou ocultar a barra de formatação no modo fonte | A barra de formatação fica desabilitada ou oculta | Frontend |

US-011: Buscar no documento

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-049 | Abrir a barra de busca com foco no campo | A barra de busca é aberta com o foco no campo de busca | Frontend |
| CT-050 | Exibir contagem e destacar ocorrências do termo buscado | A contagem de resultados é exibida; as ocorrências são destacadas no texto | Frontend |
| CT-051 | Navegar para o resultado seguinte e anterior | O editor navega para o resultado anterior | Frontend |
| CT-052 | Fechar a barra de busca removendo os destaques | A barra de busca fecha; os destaques são removidos | Frontend |
| CT-053 | Encontrar termos ignorando maiúsculas, minúsculas e acentos na busca | A palavra "Reunião" também é encontrada | Frontend |
| CT-054 | Garantir que a busca não altera o conteúdo do documento | O conteúdo do documento não foi alterado; o indicador não mostra alterações pendentes | Frontend |

US-012: Abrir arquivo Markdown local

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-055 | Aceitar arquivos .md, .markdown e texto simples no seletor de arquivos | O seletor aceita arquivos ".md", ".markdown" e texto simples | Frontend |
| CT-056 | Carregar arquivo .md válido no editor sugerindo o nome como título | O conteúdo do arquivo é carregado no editor; o nome do arquivo ("notas.md") é sugerido como título | Frontend |
| CT-057 | Recusar arquivo maior que 1 MB com mensagem sobre o limite da API | O arquivo é recusado com uma mensagem clara sobre o limite da API | Frontend |
| CT-058 | Orientar a renomear ao abrir arquivo cujo título já existe | O usuário é orientado a renomear o documento | Frontend |

US-013: Baixar documento como Markdown

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-059 | Baixar o documento como arquivo .md com o título do documento | Um arquivo é baixado com o título do documento ("Relatório.md") | Frontend |
| CT-060 | Baixar arquivo com conteúdo idêntico ao exibido no modo Markdown | O conteúdo do arquivo é idêntico ao exibido no modo Markdown | Frontend |
| CT-061 | Baixar arquivo .md em codificação UTF-8 com caracteres acentuados | A codificação é UTF-8; os caracteres acentuados são exibidos corretamente | Frontend |

US-014: Exportar documento para Word

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-062 | Exportar para Word preservando todos os elementos de formatação | O arquivo abre no Word preservando títulos, listas, citações, código, negrito, itálico, sublinhado, riscado e grifo | Frontend |
| CT-063 | Nomear o arquivo Word conforme o título do documento | O nome do arquivo segue o título do documento | Frontend |
| CT-064 | Exportar lista de tarefas para Word com símbolos de caixa marcada e desmarcada | Os itens aparecem com símbolo de caixa marcada ou desmarcada, conforme o estado de cada um | Frontend |

US-015: Exportar documento para PDF

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-065 | Exportar para PDF mantendo a formatação e quebras de página coerentes | O PDF mantém a formatação do documento; as quebras de página são coerentes (sem cortar linhas ou blocos de forma indevida) | Frontend |
| CT-066 | Excluir painéis, barras e botões da interface do PDF exportado | Painéis, barras e botões da interface não aparecem no PDF | Frontend |
| CT-067 | Nomear o arquivo PDF conforme o título do documento | O nome do arquivo segue o título do documento | Frontend |

US-016: Salvar documento

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-068 | Salvar o documento enviando o conteúdo à API com confirmação | O conteúdo é enviado à API (requisição de atualização com sucesso na aba Rede); é exibida uma confirmação de salvamento | Frontend |
| CT-069 | Exibir indicador de estado de salvamento conforme as alterações | O indicador exibe um estado de alterações pendentes | Frontend |
| CT-070 | Rejeitar conteúdo que não é texto ao salvar via API | A API retorna status 400 | API |
| CT-071 | Rejeitar salvamento com título duplicado sem perder o conteúdo digitado | O conteúdo digitado não é perdido e permanece no editor | Frontend |
| CT-072 | Remover o rascunho compartilhado ao salvar o documento | O banner de rascunho não é exibido; o rascunho compartilhado foi removido | Frontend |

US-017: Histórico de versões

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-073 | Adicionar uma versão com título, conteúdo e data a cada salvamento | É adicionada uma nova versão com título, conteúdo e data do salvamento | Frontend |
| CT-074 | Manter apenas as três versões mais recentes ao salvar | Apenas as três versões mais recentes são mantidas; a versão mais antiga foi descartada | Frontend |
| CT-075 | Exibir painel de versões com data e hora | As versões são exibidas com data e hora | Frontend |
| CT-076 | Visualizar uma versão antes de restaurá-la, criando nova versão na restauração | A restauração cria uma nova versão no histórico | Frontend |
| CT-077 | Expor endpoints de listagem e restauração de versões na API | A API expõe a restauração de uma versão (resposta com sucesso) | API |

US-018: Rascunho compartilhado

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-078 | Exibir banner de rascunho com as ações "Abrir rascunho" e "Descartar" | O banner "Há um rascunho compartilhado disponível." é exibido, com as ações "Abrir rascunho" e "Descartar" | Frontend |
| CT-079 | Não oferecer nem manter rascunho vazio ou só com espaços | O rascunho vazio foi removido | Frontend |
| CT-080 | Gravar no rascunho título, conteúdo e documento de origem | O rascunho guarda o título, o conteúdo e o documento de origem | Frontend |
| CT-081 | Remover o rascunho ao salvar um documento ou descartá-lo | O banner de rascunho não é exibido | Frontend |
| CT-082 | Informar que existe um único rascunho para todos | A interface deixa claro que existe um único rascunho para todos os usuários | Frontend |

US-019: Autosalvamento do rascunho

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-083 | Enviar o rascunho à API após pausa na digitação | O rascunho é enviado à API (requisição de rascunho com sucesso) | Frontend |
| CT-084 | Avisar de forma discreta e tentar novamente quando o autosalvamento falha | O sistema tenta novamente e o rascunho é enviado à API | Frontend |
| CT-085 | Garantir que o autosalvamento não cria versão nem altera o documento oficial | O conteúdo do documento oficial não foi alterado | Frontend |

US-020: Comentar trecho do documento

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-086 | Abrir o diálogo de comentário exibindo a prévia do trecho selecionado | O diálogo abre com a prévia do trecho selecionado | Frontend |
| CT-087 | Orientar a selecionar um trecho antes de comentar | O app orienta o usuário a selecionar um trecho antes de comentar | Frontend |
| CT-088 | Validar campos opcional e obrigatório e seus limites no diálogo de comentário | O comentário é limitado a 2000 caracteres ou rejeitado por exceder o limite | Frontend |
| CT-089 | Guardar trecho, autor, data, texto e estado ao enviar o comentário | São guardados o trecho selecionado, o autor, a data, o texto e o estado (aberto) | Frontend |
| CT-090 | Exibir o comentário criado no painel e atualizar a contagem | O comentário criado aparece no painel; a contagem é atualizada (anterior + 1) | Frontend |

US-021: Responder comentário

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-091 | Exibir campos de nome e texto ao clicar em "Responder" | Os campos de nome e de texto da resposta são exibidos | Frontend |
| CT-092 | Exibir as respostas em ordem cronológica abaixo do comentário | As respostas aparecem em ordem cronológica (da mais antiga para a mais recente) abaixo do comentário | Frontend |
| CT-093 | Rejeitar resposta vazia | A resposta é rejeitada e não é adicionada ao comentário | Frontend |
| CT-094 | Retornar 404 ao responder a comentário inexistente via API | A API retorna status 404 | API |

US-022: Resolver e reabrir comentário

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-095 | Marcar comentário como resolvido mantendo-o visível | O comentário continua visível com o rótulo "Resolvido" | Frontend |
| CT-096 | Reabrir comentário resolvido | O comentário volta ao estado aberto (sem o rótulo "Resolvido") | Frontend |
| CT-097 | Rejeitar valor não booleano para o estado do comentário via API | A API retorna status 400 | API |

US-023: Navegar até o trecho comentado

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-098 | Rolar e destacar o trecho ao clicar no comentário | O editor rola até o trecho comentado; o trecho é destacado | Frontend |
| CT-099 | Indicar "trecho não encontrado" quando o trecho comentado mudou | O comentário indica "trecho não encontrado"; o histórico do comentário (texto e respostas) é mantido | Frontend |

US-024: Filtrar comentários

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-100 | Exibir filtros Todos, Abertos e Resolvidos com contagem | Os filtros "Todos", "Abertos" e "Resolvidos" são exibidos; cada filtro mostra sua contagem correta | Frontend |
| CT-101 | Manter o filtro "Abertos" ao trocar de documento durante a sessão | O filtro "Abertos" continua selecionado | Frontend |

US-025: Painel de comentários

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-102 | Fechar o painel de comentários e exibir botão flutuante para reabri-lo | O painel de comentários é reaberto | Frontend |
| CT-103 | Sobrepor o editor com o painel de comentários em telas pequenas | O painel sobrepõe o editor | Frontend |

US-026: Publicar OpenAPI e Swagger

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-104 | Disponibilizar a especificação OpenAPI e o Swagger UI | O Swagger UI é exibido | API |
| CT-105 | Documentar todos os endpoints existentes no OpenAPI | Todos os endpoints existentes estão descritos | API |
| CT-106 | Documentar os modelos Document, Comment, Reply, Draft e Error com exemplos | Os modelos Document, Comment, Reply, Draft e Error estão documentados, cada um com exemplo | API |
| CT-107 | Documentar os códigos 400, 404, 409, 413, 415 e 500 onde se aplicam | Os códigos 400, 404, 409, 413, 415 e 500 estão documentados nos endpoints onde se aplicam | API |

US-027: Validar corpo e erros da API

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-108 | Retornar 415 para requisição com corpo que não é application/json | A API retorna status 415 | API |
| CT-109 | Retornar 400 para requisição com JSON inválido | A API retorna status 400 | API |
| CT-110 | Retornar 413 para requisição com corpo acima de 1 MB | A API retorna status 413 | API |
| CT-111 | Padronizar o corpo de erro no formato { "error": "mensagem" } | O corpo tem o formato { "error": "mensagem" } | API |
| CT-112 | Retornar 400 sem erro 500 para título que não é texto | A API retorna status 400 e não ocorre erro 500 | API |
| CT-113 | Retornar 400 com mensagem específica para campos de comentário inválidos | A API retorna status 400; a mensagem de erro é específica para o campo "text" | API |
| CT-114 | Cobrir com teste automatizado cada caso de validação de entrada | Existe um teste automatizado para cada caso (corpo não JSON, JSON inválido, corpo acima de 1 MB, formato de erro, título não textual, campos de comentário inválidos) | Frontend |

US-028: Editar e excluir comentários pela API

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-115 | Editar e excluir comentário e resposta via API | A operação é concluída com sucesso | API |
| CT-116 | Retornar 404 ao editar ou excluir comentário ou resposta inexistente | A API retorna status 404 | API |
| CT-117 | Documentar no OpenAPI os endpoints de edição e exclusão de comentários e respostas | Todos esses endpoints estão documentados no OpenAPI | API |

US-029: Adaptar layout a telas pequenas

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-118 | Estreitar os painéis laterais em telas de até 1000 px | Os painéis laterais ficam mais estreitos do que em telas largas | Frontend |
| CT-119 | Exibir lista de ícones e comentários sobrepostos em telas de até 760 px | Os comentários viram um painel sobreposto ao editor | Frontend |
| CT-120 | Rolar a barra de ferramentas na horizontal sem quebrar quando não couber | Todos os botões ficam acessíveis | Frontend |
| CT-121 | Manter todos os controles visíveis e acessíveis em telas pequenas | Nenhum controle fica cortado ou inacessível em nenhuma das larguras | Frontend |

US-030: Acessibilidade básica

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-122 | Fornecer aria-label em botões e campos | Botões e campos possuem "aria-label" | Frontend |
| CT-123 | Exibir foco visível em todos os controles na navegação por teclado | Todos os controles exibem foco visível ao receber o foco | Frontend |
| CT-124 | Fechar menu ou diálogo com Esc devolvendo o foco ao gatilho | O diálogo fecha; o foco retorna ao gatilho | Frontend |
| CT-125 | Manter o foco dentro do diálogo de comentário ao navegar por Tab | O foco permanece dentro do diálogo (volta ao primeiro elemento após o último) | Frontend |
| CT-126 | Garantir contraste mínimo de 4.5:1 nos textos secundários | Todos os textos secundários têm contraste mínimo de 4.5:1 | Frontend |
| CT-127 | Anunciar avisos (toast) para leitores de tela via role="status" | O aviso possui role="status" e é anunciado pelo leitor de tela | Frontend |

US-031: Mensagens de erro na interface

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-128 | Exibir mensagem específica em português para falha de rede | Vê-se uma mensagem específica de falha de rede, em português | Frontend |
| CT-129 | Exibir mensagem específica em português para erro 404 | Vê-se uma mensagem específica de documento não encontrado, em português | Frontend |
| CT-130 | Exibir mensagem específica em português para erro 409 | Vê-se uma mensagem específica de título já existente, em português | Frontend |
| CT-131 | Exibir mensagem específica em português para erro 5xx | Vê-se uma mensagem específica de erro do servidor, em português | Frontend |
| CT-132 | Exibir estados de carregamento e de lista vazia | Um estado de lista vazia é exibido | Frontend |
| CT-133 | Dar retorno visual a qualquer ação executada | Cada ação produz algum retorno visual (aviso, indicador, atualização da interface) | Frontend |

US-032: Atalhos de teclado

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-134 | Executar a ação "salvar o documento" com o atalho Ctrl+S | A ação "salvar o documento" é executada | Frontend |
| CT-135 | Executar a ação "abrir a busca do documento" com o atalho Ctrl+F | A ação "abrir a busca do documento" é executada | Frontend |
| CT-136 | Executar a ação "sublinhar o texto selecionado" com o atalho Ctrl+U | A ação "sublinhar o texto selecionado" é executada | Frontend |
| CT-137 | Exibir o atalho correspondente na dica dos botões | A dica exibe o atalho correspondente (ex.: Ctrl+S, Ctrl+B) | Frontend |

US-033: Instalar e iniciar a aplicação

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-138 | Instalar e iniciar o sistema com npm install e npm start, com porta configurável | A aplicação responde na porta definida pela variável "PORT" | Ops |
| CT-139 | Documentar instruções para Windows/PowerShell no README | O README traz instruções para Windows/PowerShell | Ops |
| CT-140 | Exibir mensagem clara e encerrar com código diferente de zero em falha de inicialização | O processo termina com código de saída diferente de zero | Ops |

US-034: Popular documentos de exemplo

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-141 | Popular a base com documentos de exemplo na primeira execução | O documento contém um checklist | Frontend |
| CT-142 | Não executar o seed quando já existem documentos | O seed não é executado: os documentos de exemplo não são adicionados e os documentos existentes permanecem inalterados | Ops |

US-035: Automatizar testes e CI

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-143 | Executar testes de API para as regras de negócio do README | São executados testes de API para todas as regras de negócio do README, incluindo título único, três versões, rascunho e comentários; a suíte conclui sem falhas | Ops |
| CT-144 | Cobrir criar, editar, comentar, exportar e recuperar rascunho nos testes de ponta a ponta | Há testes cobrindo criar, editar, comentar, exportar e recuperar rascunho | Frontend |
| CT-145 | Executar a suíte automaticamente em integração contínua a cada alteração | A suíte de testes roda automaticamente | Frontend |

US-036: Saúde da aplicação e registro de erros

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-146 | Responder 200 na rota de saúde quando aplicação e banco respondem | A API retorna status 200 | API |
| CT-147 | Registrar erros 5xx com rota, método e identificador de requisição | O erro é registrado com rota, método e identificador de requisição | API |

US-037: Configurar persistência MongoDB

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-148 | Usar o banco informado por MONGODB_URI | Ela usa o banco informado: o documento criado permanece após a reinicialização e está presente no banco | Ops |
| CT-149 | Manter o modo em memória sem MONGODB_URI | O documento criado não existe mais (dados em memória) | Ops |
| CT-150 | Não duplicar o seed quando o banco já está populado | O seed não duplica dados: cada documento de exemplo aparece uma única vez | Frontend |
| CT-151 | Documentar a configuração de persistência no README | O README documenta a configuração (variável "MONGODB_URI" e modo demonstração) | Ops |

US-038: Autenticar usuário

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-152 | Obter o nome do autor da conta ao entrar por e-mail ou SSO | O nome do autor vem da conta; não há campo livre para informar o nome | Frontend |
| CT-153 | Conceder acesso somente leitura a visitante não autenticado | O visitante tem acesso somente leitura: a edição e o salvamento não são permitidos | Frontend |
| CT-154 | Negar edição e exclusão de comentário de outro autor | O autor do comentário consegue editá-lo e excluí-lo | Frontend |

US-039: Controlar acesso por papéis

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-155 | Permitir ao papel "leitor" apenas: ver | A ação é negada | Frontend |
| CT-156 | Permitir ao papel "comentarista" apenas: ver e comentar | A ação é negada | Frontend |
| CT-157 | Permitir ao papel "editor" apenas: ver, comentar e editar | A edição é salva com sucesso | Frontend |
| CT-158 | Respeitar o papel atribuído ao acessar o link de compartilhamento | O acesso respeita o papel atribuído: a ação é negada | Frontend |
| CT-159 | Retornar 403 com mensagem clara ao agir sem permissão | A API retorna status 403; a mensagem de erro é clara | API |

US-040: Tratar conflito ao salvar

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-160 | Rejeitar salvamento baseado em revisão desatualizada | A API retorna status 409 | API |
| CT-161 | Oferecer opções de resolução quando ocorre conflito ao salvar | O front-end oferece as opções "ver diferenças", "manter a minha" e "usar a mais recente" | Frontend |
| CT-162 | Documentar que hoje o último a salvar vence sem aviso | Hoje o último a salvar vence sem aviso: prevalece o conteúdo da sessão 2 e nenhum aviso de conflito é exibido | Frontend |

US-041: Colaborar em tempo real

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-163 | Sincronizar em segundos alterações simultâneas sem sobrescrever | As alterações aparecem para todas as pessoas em segundos; nenhuma sobrescreve a outra | Frontend |
| CT-164 | Exibir indicadores de presença e cursores dos outros usuários | Indicadores de presença mostram quem está no documento; os cursores uns dos outros são visíveis | Frontend |

US-042: Aplicar controles de segurança

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| CT-165 | Retornar 429 ao exceder o limite de requisições de escrita | A API retorna status 429 | API |
| CT-166 | Sanitizar HTML malicioso presente no Markdown ao renderizar | O HTML resultante é sanitizado: nenhum script é executado e os elementos maliciosos são removidos ou neutralizados | Frontend |
| CT-167 | Exibir comentário com marcação HTML como texto, nunca como HTML | A marcação aparece como texto literal, nunca interpretada como HTML; nenhum script é executado | Frontend |
| CT-168 | Incluir cabeçalhos CSP e X-Content-Type-Options nas respostas | A resposta traz Content-Security-Policy e X-Content-Type-Options (nosniff) configurados | API |
| CT-169 | Aplicar limite de tamanho de título e de quantidade de comentários por documento | Há limite de quantidade de comentários por documento: o comentário excedente é rejeitado | Frontend |

## 4. Missões de Teste Exploratório

Duas missões baseadas em sessão (45 min de exploração e 15 min de relatório cada), em 24/11/2026 e 25/11/2026.

- Missão 1 — API com heurística VADER. Explorar /api/documents, comentários e /api/draft cobrindo Verbos HTTP, Autenticação (ausência de login e espaço compartilhado), Dados (payloads válidos, inválidos, limites e encoding), Erros (400, 404, 409, 413, 415, 500 e corpo { "error" }) e Recursos (ciclo de vida documento, comentário, rascunho e IDs inválidos). Oráculo: OpenAPI e README. Entrega: relatório de sessão.
- Missão 2 — interface com heurística CRUD. Percorrer Create, Read, Update e Delete de documento, comentário e rascunho na interface, incluindo combinações (criar com rascunho aberto, excluir o documento em edição, salvar após comentar). Oráculo: README e o que a UI promete. Entrega: relatório de sessão.

## 5. Testes Não-Funcionais

Nesta entrega o teste de performance é planejado (mínimo de um). Usabilidade e segurança entram como observação nas sessões, sem laboratório separado.

| Tipo | Teste | Resultado Esperado |
|---|---|---|
| Performance | NF-PERF-001: GET /api/documents com k6, 10 usuários virtuais, 1 minuto, após o seed | p95 inferior a 800 ms; taxa de erro igual a 0%; a listagem continua coerente ao final |
| Performance | NF-PERF-002 (se houver tempo): mistura 70% GET lista, 20% GET por id, 10% PUT salvar, 5 usuários virtuais, 1 minuto | Sem HTTP 5xx; p95 de GET inferior a 1 s |
| Usabilidade | Confirmação ao excluir documento no espaço compartilhado; banner do rascunho único | O usuário entende o risco antes de perder dados |
| Segurança | Markdown ou comentário contendo marcação HTML/script (CT-166 e CT-167) | Nenhum script é executado; HTML de comentário aparece como texto |
| Confiabilidade | Reinício do processo Node | Dados em memória desaparecem e o seed reaparece (comportamento documentado) |

Planejamento de NF-PERF-001 (27/11/2026): ferramenta k6; pré-condição npm start com seed; laço em GET http://localhost:3000/api/documents; 10 VUs por 1 minuto; métricas p95, falhas e iterações; relato com números e interpretação de que o ambiente é local.

## 6. Automação de Testes

Mínimo desta entrega: um teste automatizado de API e um de frontend, em 26/11/2026.

| ID | Condição | Resultado Esperado | Camada |
|---|---|---|---|
| AT-API-001 | Servidor no ar; POST /api/documents com título único; GET do id criado; DELETE do id | HTTP 201, 200 e 204; GET após DELETE retorna 404 | API |
| AT-UI-001 | Abrir /, acionar “+” e observar a lista | Aparece Sem título.md ou o próximo número livre | Frontend |

## 7. Mapeamento dos Dados de Teste

A base está em memória. Reiniciar 
pm start recria o seed e apaga o restante.

| Dado | Tipo | Responsável | Status |
|---|---|---|---|
| Bem-vindo.md | Seed (leitura) | Aplicação | Disponível após o start |
| Reunião de equipe.md | Seed (comentário e resposta) | Aplicação | Disponível após o start |
| Lista de tarefas.md | Seed (checklist) | Aplicação | Disponível após o start |
| Sem título.md / Sem título (n).md | Documento gerado na UI | Tester | Criar na execução; excluir ao final |
| Plano.md | Título para conflito 409 | Tester | Criar via API antes de CT-009 |
| Arquivo .md menor que 1 MB em UTF-8 | Entrada de importação | Tester | Preparar se CT-056 for executado |
| JSON inválido / Content-Type incorreto | Entrada negativa de API | Tester | Usar na execução manual da API |
| Trecho selecionado, autor Isabel, texto de comentário | Entrada de UI | Tester | Criar na hora |
| Rascunho com um parágrafo | Entrada de UI/API | Tester | Criar na missão CRUD; descartar ao final |
| Markdown com script de teste | Entrada de segurança | Tester | Somente no ambiente local |

## 8. Observação

Este plano é uma estimativa. Esforços, datas, amostra de execução, ferramentas e o recorte das condições podem ser alterados a qualquer momento, conforme o andamento dos testes, o que estiver implementado e o tempo disponível.
