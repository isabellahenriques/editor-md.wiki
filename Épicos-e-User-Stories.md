## 1. Visão do produto

**Problema:** equipes pequenas precisam escrever e revisar textos em Markdown sem conhecimento prévio da linguagem de formatação.

**Solução:** um editor web colaborativo em português, com edição visual e Markdown, documentos compartilhados, comentários com respostas, versões, rascunho e exportação para Word/PDF. Tudo aberto, sem login.

**Proposta de valor:** abrir o link e começar a escrever, comentar e exportar em poucos segundos.

### Personas

- **Autor:** escreve e organiza documentos; precisa formatar rápido e exportar.
- **Revisor:** lê, comenta trechos e responde a comentários.
- **Visitante ocasional:** abre o link, lê e talvez comenta; não quer cadastro.

## 2. Épicos e User Stories

## E01 – Gestão de documentos

**Objetivo:** permitir criar, listar, abrir, renomear e excluir documentos Markdown compartilhados, com título único.

**Resultado esperado:** qualquer visitante organiza o espaço de trabalho sem conflito de nomes.

### US-001 – Listar documentos

**Como** autor, **quero** ver a lista de documentos na barra lateral, **para** encontrar e abrir o que preciso.

```
# language: pt
@US-001 @E01
Funcionalidade: Listar documentos

  Cenário: Ordenação da lista
    Dado que existem documentos
    Quando eu abro a aplicação
    Então vejo os títulos ordenados do mais recentemente atualizado para o mais antigo
    E o desempate é feito pelo título

  Cenário: Lista vazia
    Dado que não há documentos
    Quando eu abro a aplicação
    Então a lista aparece vazia
    E o botão "+" continua disponível

  Cenário: Destaque do documento aberto
    Dado que existem documentos
    Quando eu abro um documento
    Então ele aparece destacado na lista

  Cenário: Lista compacta em telas pequenas
    Dado que a largura da tela é de até 760 px
    Quando eu vejo a lista de documentos
    Então ela aparece apenas com ícones
```

### US-002 – Criar documento

**Como** autor, **quero** criar um novo documento com um clique, **para** começar a escrever imediatamente.

```
# language: pt
@US-002 @E01
Funcionalidade: Criar documento

  Cenário: Criar documento com título padrão
    Dado que não existe um documento chamado "Sem título.md"
    Quando eu clico em "+"
    Então é criado um documento chamado "Sem título.md"

  Cenário: Título padrão já existente
    Dado que já existem "Sem título.md" e "Sem título (2).md"
    Quando eu clico em "+"
    Então é criado um documento chamado "Sem título (3).md"

  Cenário: Versão inicial
    Quando eu crio um documento
    Então ele nasce com uma versão inicial no histórico

  Cenário: Criar descarta o rascunho
    Dado que existe um rascunho compartilhado
    Quando eu crio um documento
    Então o rascunho compartilhado é descartado

  @api
  Cenário: Título duplicado informado via API
    Dado que existe um documento com o título "Plano.md"
    Quando eu envio uma criação com o título "Plano.md"
    Então a API retorna 409
```

### US-003 – Abrir documento

**Como** revisor, **quero** abrir um documento da lista, **para** ler seu conteúdo e comentários.

```
# language: pt
@US-003 @E01
Funcionalidade: Abrir documento

  Cenário: Abrir pela lista
    Dado que existem documentos na lista
    Quando eu clico em um item
    Então o conteúdo é carregado no editor
    E o título aparece na barra superior
    E os comentários do documento aparecem no painel lateral

  @api
  Cenário: Identificador inválido
    Quando eu solicito um documento com identificador inválido
    Então a API retorna 400

  @api
  Cenário: Documento inexistente
    Quando eu solicito um documento que não existe
    Então a API retorna 404
    E a mensagem de erro está em português

  Cenário: Alterações não salvas ao trocar de documento
    Dado que há alterações não salvas no documento atual
    Quando eu tento abrir outro documento
    Então sou avisado antes de trocar
```

### US-004 – Renomear documento

**Como** autor, **quero** renomear um documento, **para** manter os títulos organizados.

```
# language: pt
@US-004 @E01
Funcionalidade: Renomear documento

  Cenário: Renomear com sucesso
    Dado que estou com um documento aberto
    Quando eu clico em "✎" e informo um novo título válido
    Então o novo título é exibido na barra superior
    E o novo título é exibido na lista

  Cenário: Título vazio
    Quando eu tento salvar um título vazio
    Então vejo a mensagem "O título é obrigatório."

  Cenário: Título já existente
    Dado que existe outro documento com o título informado
    Quando eu tento renomear para esse título
    Então a API retorna 409
    E o front-end mostra um aviso claro

  Cenário: Espaços nas extremidades
    Quando eu informo um título com espaços no início e no fim
    Então os espaços das extremidades são removidos

  @api
  Cenário: Título que não é texto
    Quando eu envio um título que não é do tipo texto
    Então a API retorna 400
```

### US-005 – Excluir documento

**Como** autor, **quero** excluir um documento que não é mais necessário, **para** manter o espaço limpo.

```
# language: pt
@US-005 @E01
Funcionalidade: Excluir documento

  @api
  Cenário: Excluir documento existente
    Dado que existe um documento
    Quando eu envio a exclusão
    Então a API remove o documento
    E retorna 204

  @api
  Cenário: Excluir documento inexistente
    Quando eu envio a exclusão de um documento que não existe
    Então a API retorna 404

  @ui @confirmar
  Cenário: Confirmação explícita
    Quando eu clico em excluir
    Então o front-end pede confirmação explícita antes de excluir
    E o aviso informa que a exclusão afeta todos os visitantes, pois o espaço é compartilhado

  Cenário: Após excluir
    Dado que excluí o documento aberto
    Então o editor abre o próximo documento
    Mas se não houver outros documentos, exibe um estado vazio
```

---
## E02 – Edição e formatação de texto

**Objetivo:** oferecer uma experiência de escrita visual simples, com atalhos conhecidos, que gere Markdown correto.

**Resultado esperado:** o usuário formata sem conhecer a sintaxe Markdown e pode alternar para o texto-fonte quando quiser.

### US-006 – Aplicar estilos de bloco

**Como** autor, **quero** escolher entre parágrafo, títulos 1 a 3, citação e bloco de código, **para** estruturar o documento.

```gherkin
# language: pt
@US-006 @E02
Funcionalidade: Aplicar estilos de bloco

  Esquema do Cenário: Aplicar estilo ao bloco atual
    Dado que o cursor está em um bloco de texto
    Quando eu escolho "<estilo>" no seletor "Estilo do texto"
    Então o estilo é aplicado ao bloco onde está o cursor

    Exemplos:
      | estilo         |
      | Parágrafo      |
      | Título 1       |
      | Título 2       |
      | Título 3       |
      | Citação        |
      | Bloco de código|

  Cenário: Seletor acompanha o cursor
    Quando eu movo o cursor para outro bloco
    Então o seletor reflete o estilo do bloco atual

  Cenário: Round-trip Markdown ↔ HTML
    Dado que apliquei um estilo de bloco
    Quando eu salvo e reabro o documento
    Então o estilo é preservado
```

### US-007 – Formatação em linha

**Como** autor, **quero** aplicar negrito, itálico, sublinhado, riscado, grifo e código em linha, **para** dar ênfase ao texto.

```gherkin
# language: pt
@US-007 @E02
Funcionalidade: Formatação em linha

  Esquema do Cenário: Liga/desliga por botão
    Dado que selecionei um trecho de texto
    Quando eu clico no botão "<formato>"
    Então a formatação é aplicada ao trecho
    Quando eu clico novamente no botão "<formato>"
    Então a formatação é removida

    Exemplos:
      | formato     |
      | Negrito     |
      | Itálico     |
      | Sublinhado  |
      | Riscado     |
      | Grifo       |
      | Código      |

  Cenário: Atalhos de teclado
    Dado que selecionei um trecho de texto
    Quando eu pressiono Ctrl+B
    Então o trecho fica em negrito
    Quando eu pressiono Ctrl+I
    Então o trecho fica em itálico

  Cenário: Estado ativo do botão
    Quando o cursor está sobre um texto em negrito
    Então o botão de negrito aparece ativo

  Cenário: Formatos sem equivalente nativo em Markdown
    Dado que apliquei sublinhado e grifo
    Quando eu salvo e reabro o documento
    Então as duas formatações permanecem íntegras
```

### US-008 – Listas e lista de tarefas

**Como** autor, **quero** criar listas com marcadores, numeradas e de tarefas, **para** organizar itens e acompanhar pendências.

```gherkin
# language: pt
@US-008 @E02
Funcionalidade: Listas e lista de tarefas

  Cenário: Tipos de lista na barra de ferramentas
    Quando eu uso a barra de ferramentas
    Então posso criar lista com marcadores, numerada e de tarefas

  Cenário: Estado dos itens de tarefa
    Dado que existe uma lista de tarefas
    Quando eu marco ou desmarco um item
    Então o item exibe caixa de seleção
    E o estado é salvo como "- [x]" ou "- [ ]"

  Cenário: Enter em item preenchido
    Dado que o cursor está em um item de lista com texto
    Quando eu pressiono Enter
    Então um novo item é criado

  Cenário: Enter em item vazio
    Dado que o cursor está em um item de lista vazio
    Quando eu pressiono Enter
    Então a lista é encerrada
```

### US-009 – Linha horizontal

**Como** autor, **quero** inserir uma linha horizontal, **para** separar seções.

```gherkin
# language: pt
@US-009 @E02
Funcionalidade: Linha horizontal

  Cenário: Inserir linha horizontal
    Dado que o cursor está em uma posição do texto
    Quando eu clico no botão de linha horizontal
    Então uma linha é exibida visualmente no ponto do cursor
    E o Markdown resultante contém "---"
```

### US-010 – Alternar entre visualização formatada e Markdown

**Como** usuário avançado, **quero** alternar entre o modo visual e o texto Markdown, **para** editar a sintaxe diretamente.

```gherkin
# language: pt
@US-010 @E02
Funcionalidade: Alternar entre modo visual e Markdown

  Cenário: Ir para o modo fonte
    Dado que estou no modo visual
    Quando eu clico em "Ver .md"
    Então vejo o texto-fonte em Markdown

  Cenário: Voltar ao modo visual
    Dado que estou no modo fonte
    Quando eu clico no botão de alternância
    Então volto à visualização formatada

  Cenário: Sem perda de conteúdo
    Dado que fiz alterações em um dos modos
    Quando eu alterno para o outro modo
    Então as alterações aparecem sem perda de conteúdo

  Cenário: Barra de formatação no modo fonte
    Quando eu estou no modo fonte
    Então a barra de formatação fica desabilitada ou oculta
```

### US-011 – Localizar no documento

**Como** revisor, **quero** buscar um termo no documento, **para** encontrar rapidamente um trecho.

```gherkin
# language: pt
@US-011 @E02
Funcionalidade: Localizar no documento

  Cenário: Abrir a busca
    Quando eu clico em "⌕"
    Então a barra de busca é aberta com foco no campo

  Cenário: Resultados da busca
    Quando eu digito um termo
    Então vejo a contagem de resultados
    E as ocorrências são destacadas

  Cenário: Navegar entre resultados
    Dado que a busca tem vários resultados
    Quando eu clico em "↓" ou "↑"
    Então navego para o resultado seguinte ou anterior

  Cenário: Fechar a busca
    Quando eu clico em "×"
    Então a barra de busca fecha
    E os destaques são removidos

  @desejavel
  Cenário: Ignorar maiúsculas, minúsculas e acentos
    Quando eu busco "reuniao"
    Então encontro também "Reunião"

  Cenário: Busca não altera o documento
    Quando eu uso a busca
    Então o conteúdo do documento não é alterado
```

---

## E03 – Importação e exportação

**Objetivo:** garantir que o conteúdo entre e saia da ferramenta nos formatos mais usados.

### US-012 – Abrir arquivo .md local

**Como** autor, **quero** abrir um arquivo `.md` do meu computador, **para** continuar editando um texto que já tenho.

```gherkin
# language: pt
@US-012 @E03
Funcionalidade: Abrir arquivo .md local

  Cenário: Formatos aceitos
    Quando eu clico em "Abrir .md"
    Então o seletor aceita arquivos ".md", ".markdown" e texto simples

  Cenário: Carregar o arquivo
    Quando eu seleciono um arquivo válido
    Então o conteúdo é carregado no editor
    E o nome do arquivo vira o título sugerido

  Cenário: Arquivo acima do limite
    Quando eu seleciono um arquivo maior que 1 MB
    Então o arquivo é recusado com uma mensagem clara sobre o limite da API

  Cenário: Título já existente
    Dado que já existe um documento com o mesmo título do arquivo
    Quando eu abro o arquivo
    Então sou orientado a renomear
```

### US-013 – Salvar como .md

**Como** autor, **quero** baixar o documento em Markdown, **para** guardar uma cópia ou usar em outro sistema.

```gherkin
# language: pt
@US-013 @E03
Funcionalidade: Salvar como .md

  Cenário: Baixar o arquivo
    Dado que estou com um documento aberto
    Quando eu escolho Exportar > "Salvar .md"
    Então um arquivo é baixado com o título do documento

  Cenário: Conteúdo idêntico ao modo Markdown
    Quando eu abro o arquivo baixado
    Então o conteúdo é idêntico ao exibido no modo Markdown

  Cenário: Codificação
    Dado que o documento contém caracteres acentuados
    Quando eu baixo o arquivo
    Então a codificação é UTF-8
```

### US-014 – Exportar para Word

**Como** autor, **quero** exportar para Word, **para** enviar o texto a quem usa Office.

```gherkin
# language: pt
@US-014 @E03
Funcionalidade: Exportar para Word

  Cenário: Preservação da formatação
    Dado que o documento tem títulos, listas, citações, código, negrito, itálico, sublinhado, riscado e grifo
    Quando eu exporto para Word
    Então o arquivo abre no Word preservando todos esses elementos

  Cenário: Nome do arquivo
    Quando eu exporto para Word
    Então o nome do arquivo segue o título do documento

  Cenário: Listas de tarefas
    Dado que o documento tem uma lista de tarefas
    Quando eu exporto para Word
    Então os itens aparecem com símbolo de caixa marcada ou desmarcada
```

### US-015 – Exportar para PDF

**Como** autor, **quero** exportar para PDF, **para** compartilhar uma versão final e imprimir.

```gherkin
# language: pt
@US-015 @E03
Funcionalidade: Exportar para PDF

  Cenário: Formatação e quebras de página
    Quando eu exporto para PDF
    Então o PDF mantém a formatação do documento
    E as quebras de página são coerentes

  Cenário: Interface fora do PDF
    Quando eu exporto para PDF
    Então painéis, barras e botões da interface não aparecem no PDF

  Cenário: Nome do arquivo
    Quando eu exporto para PDF
    Então o nome do arquivo segue o título do documento
```

---

## E04 – Salvamento, versões e rascunho

**Objetivo:** nunca perder trabalho e dar segurança para editar.

### US-016 – Salvar documento

**Como** autor, **quero** salvar o documento, **para** que as alterações fiquem disponíveis a todos.

```gherkin
# language: pt
@US-016 @E04
Funcionalidade: Salvar documento

  Cenário: Salvar com confirmação
    Dado que fiz alterações no documento
    Quando eu clico em "Salvar"
    Então o conteúdo é enviado à API
    E vejo uma confirmação

  Cenário: Indicador de estado
    Quando não há alterações pendentes
    Então o indicador exibe "Todas as alterações salvas"
    Quando eu altero o texto
    Então o indicador exibe um estado de alterações pendentes

  @api
  Cenário: Conteúdo que não é texto
    Quando eu envio um conteúdo que não é texto
    Então a API retorna 400

  Cenário: Título duplicado ao salvar
    Dado que o título informado já existe em outro documento
    Quando eu salvo
    Então a API retorna 409
    E o conteúdo digitado não é perdido

  Cenário: Salvar remove o rascunho
    Dado que existe um rascunho compartilhado
    Quando eu salvo o documento
    Então o rascunho compartilhado é removido
```

### US-017 – Histórico das três últimas versões

**Como** autor, **quero** que cada salvamento gere uma versão, **para** poder voltar a um estado anterior.

```gherkin
# language: pt
@US-017 @E04
Funcionalidade: Histórico das três últimas versões

  @implementado
  Cenário: Cada salvamento gera uma versão
    Quando eu salvo o documento
    Então é adicionada uma versão com título, conteúdo e data

  @implementado
  Cenário: Retenção das três mais recentes
    Dado que o documento já tem três versões
    Quando eu salvo novamente
    Então apenas as três versões mais recentes são mantidas

  @lacuna @ui
  Cenário: Painel de versões
    Dado que o documento tem versões salvas
    Quando eu abro o painel de versões
    Então vejo as versões com data e hora

  @lacuna @ui
  Cenário: Visualizar e restaurar uma versão
    Dado que estou no painel de versões
    Quando eu seleciono uma versão e escolho restaurar
    Então posso visualizar o conteúdo antes de restaurar
    E a restauração cria uma nova versão

  @lacuna @api
  Cenário: Endpoints de versões
    Então a API expõe a listagem de versões
    E a API expõe a restauração de uma versão
```

### US-018 – Recuperar rascunho compartilhado

**Como** autor, **quero** ser avisado de que existe um rascunho e poder abri-lo, **para** não perder texto não salvo.

```gherkin
# language: pt
@US-018 @E04
Funcionalidade: Recuperar rascunho compartilhado

  Cenário: Banner de rascunho
    Dado que existe um rascunho com conteúdo
    Quando eu abro a aplicação
    Então vejo o banner "Há um rascunho compartilhado disponível."
    E vejo as ações "Abrir rascunho" e "Descartar"

  Cenário: Rascunho vazio
    Dado que o rascunho está vazio ou contém apenas espaços
    Quando eu abro a aplicação
    Então o rascunho não é oferecido
    E ele é removido

  Cenário: Conteúdo do rascunho
    Quando um rascunho é gravado
    Então ele guarda título, conteúdo e o documento de origem

  Cenário: Remoção do rascunho
    Dado que existe um rascunho
    Quando eu salvo um documento ou clico em "Descartar"
    Então o rascunho é removido

  Cenário: Rascunho único
    Quando eu vejo o banner de rascunho
    Então a interface deixa claro que existe um único rascunho para todos
```

### US-019 – Autosalvamento do rascunho

**Como** autor, **quero** que meu texto seja guardado automaticamente enquanto escrevo, **para** não perder nada em caso de fechamento ou queda de conexão.

```gherkin
# language: pt
@US-019 @E04
Funcionalidade: Autosalvamento do rascunho

  Cenário: Envio após pausa na digitação
    Quando eu paro de digitar por um curto intervalo
    Então o rascunho é enviado à API

  Cenário: Falha de rede
    Dado que a rede está indisponível
    Quando o autosalvamento falha
    Então vejo um aviso discreto
    E o sistema tenta novamente

  Cenário: Sem efeito no documento oficial
    Quando o autosalvamento é executado
    Então nenhuma versão é criada
    E o documento oficial não é alterado
```

---

## E05 – Comentários e revisão colaborativa

**Objetivo:** permitir feedback contextual sobre trechos do texto, com conversa e resolução.

### US-020 – Comentar um trecho selecionado

**Como** revisor, **quero** selecionar um trecho e comentar, **para** dar feedback exato.

```gherkin
# language: pt
@US-020 @E05
Funcionalidade: Comentar um trecho selecionado

  Cenário: Abrir o diálogo com a prévia
    Dado que selecionei um trecho do texto
    Quando eu clico em "Comentar seleção"
    Então o diálogo abre com a prévia do trecho selecionado

  Cenário: Sem seleção
    Dado que não há trecho selecionado
    Quando eu clico em "Comentar seleção"
    Então o app orienta a selecionar um trecho antes

  Cenário: Campos e limites
    Quando eu preencho o diálogo
    Então o nome é opcional, com padrão "Anônimo" e até 80 caracteres
    E o comentário é obrigatório, com até 2000 caracteres

  Cenário: Dados guardados
    Quando eu envio o comentário
    Então são guardados trecho, autor, data, texto e estado

  Cenário: Painel atualizado
    Quando o comentário é criado
    Então ele aparece no painel
    E a contagem é atualizada
```

### US-021 – Responder a um comentário

**Como** autor, **quero** responder aos comentários, **para** esclarecer e alinhar decisões.

```gherkin
# language: pt
@US-021 @E05
Funcionalidade: Responder a um comentário

  Cenário: Ação de responder
    Dado que existe um comentário
    Quando eu clico em "Responder"
    Então vejo os campos de nome e texto

  Cenário: Ordem das respostas
    Dado que um comentário tem várias respostas
    Então elas aparecem em ordem cronológica abaixo do comentário

  Cenário: Resposta vazia
    Quando eu envio uma resposta vazia
    Então ela é rejeitada

  @api
  Cenário: Comentário inexistente
    Quando eu respondo a um comentário que não existe
    Então a API retorna 404
```

### US-022 – Resolver e reabrir comentários

**Como** autor, **quero** marcar comentários como resolvidos, **para** saber o que ainda falta tratar.

```gherkin
# language: pt
@US-022 @E05
Funcionalidade: Resolver e reabrir comentários

  Cenário: Resolver sem apagar
    Dado que existe um comentário aberto
    Quando eu o marco como resolvido
    Então ele continua visível com o rótulo "Resolvido"

  Cenário: Reabrir
    Dado que existe um comentário resolvido
    Quando eu o reabro
    Então ele volta ao estado aberto

  @api
  Cenário: Valor não booleano
    Quando eu envio um valor não booleano para o estado do comentário
    Então a API retorna 400
```

### US-023 – Localizar o trecho comentado

**Como** revisor, **quero** clicar em um comentário e ir ao trecho correspondente, **para** entender o contexto.

```gherkin
# language: pt
@US-023 @E05
Funcionalidade: Localizar o trecho comentado

  Cenário: Ir ao trecho
    Dado que o trecho comentado existe no texto
    Quando eu clico no comentário
    Então o editor rola até o trecho
    E o trecho é destacado

  Cenário: Trecho alterado ou removido
    Dado que o trecho comentado foi alterado ou removido
    Quando eu clico no comentário
    Então o comentário indica "trecho não encontrado"
    E o histórico do comentário é mantido
```

### US-024 – Filtrar e organizar comentários

**Como** autor, **quero** filtrar comentários por abertos e resolvidos, **para** focar no que está pendente.

```gherkin
# language: pt
@US-024 @E05
Funcionalidade: Filtrar e organizar comentários

  Cenário: Filtros com contagem
    Quando eu abro o painel de comentários
    Então vejo os filtros "Todos", "Abertos" e "Resolvidos"
    E cada filtro mostra sua contagem

  Cenário: Filtro mantido na sessão
    Dado que escolhi o filtro "Abertos"
    Quando eu troco de documento durante a sessão
    Então o filtro "Abertos" continua selecionado
```

### US-025 – Mostrar e ocultar o painel de comentários

**Como** autor, **quero** fechar o painel de comentários, **para** ter mais espaço de escrita.

```gherkin
# language: pt
@US-025 @E05
Funcionalidade: Mostrar e ocultar o painel de comentários

  Cenário: Fechar e reabrir
    Dado que o painel de comentários está aberto
    Quando eu clico em "×"
    Então o painel fecha
    E um botão flutuante para reabri-lo é exibido

  Cenário: Telas pequenas
    Dado que a tela é pequena
    Quando o painel está aberto
    Então ele sobrepõe o editor
```

---

## E06 – API pública e documentação

**Objetivo:** oferecer uma API REST consistente, validada e bem documentada.

### US-026 – Documentação interativa (OpenAPI/Swagger)

**Como** desenvolvedor integrador, **quero** acessar a especificação OpenAPI e o Swagger UI, **para** testar a API sem ler o código.

```gherkin
# language: pt
@US-026 @E06 @api
Funcionalidade: Documentação interativa (OpenAPI/Swagger)

  Cenário: Especificação e Swagger UI
    Quando eu acesso "/api/openapi.yaml"
    Então recebo a especificação OpenAPI
    Quando eu acesso "/api/docs"
    Então vejo o Swagger UI

  Cenário: Cobertura de endpoints
    Então todos os endpoints existentes estão descritos

  Cenário: Modelos documentados
    Então os modelos Document, Comment, Reply, Draft e Error estão documentados com exemplos

  Cenário: Códigos de resposta
    Então os códigos 400, 404, 409, 413, 415 e 500 estão documentados onde se aplicam
```

### US-027 – Validação consistente de entrada

**Como** desenvolvedor integrador, **quero** erros claros e padronizados, **para** corrigir minhas chamadas rapidamente.

```gherkin
# language: pt
@US-027 @E06 @api
Funcionalidade: Validação consistente de entrada

  @implementado
  Esquema do Cenário: Erros de corpo da requisição
    Quando eu envio uma requisição <situação>
    Então a API retorna <status>

    Exemplos:
      | situação                            | status |
      | com corpo que não é application/json| 415    |
      | com JSON inválido                   | 400    |
      | com corpo acima de 1 MB             | 413    |

  @implementado
  Cenário: Formato padronizado de erro
    Quando a API retorna um erro
    Então o corpo tem o formato { "error": "mensagem" }

  @lacuna @defeito
  Cenário: Título que não é texto
    Quando eu envio "title" que não é texto em "PUT /documents/{id}" ou "PATCH .../title"
    Então a API retorna 400
    E não ocorre erro 500

  @lacuna
  Cenário: Campos de comentário ausentes ou não textuais
    Quando eu envio "selectedText" ou "text" ausentes ou não textuais em um comentário
    Então a API retorna 400
    E a mensagem de erro é específica para o campo

  @lacuna
  Cenário: Cobertura de testes
    Então existe um teste automatizado para cada caso acima
```

### US-028 – Ciclo completo de comentários via API

**Como** desenvolvedor integrador, **quero** listar, editar e excluir comentários e respostas, **para** integrar fluxos de revisão.

```gherkin
# language: pt
@US-028 @E06 @api
Funcionalidade: Ciclo completo de comentários via API

  Cenário: Editar e excluir comentário e resposta
    Dado que existem um comentário e uma resposta
    Quando eu edito ou excluo o comentário ou a resposta
    Então a operação é concluída com sucesso

  Cenário: Recursos inexistentes
    Quando eu edito ou excluo um comentário ou resposta que não existe
    Então a API retorna 404

  Cenário: Documentação
    Então todos esses endpoints estão documentados no OpenAPI
```

---

## E07 – Experiência, responsividade e acessibilidade

**Objetivo:** uma interface agradável, rápida e usável por todos, em qualquer dispositivo.

### US-029 – Uso confortável em celular e tablet

**Como** usuário móvel, **quero** que a interface se adapte à minha tela, **para** ler e editar de qualquer dispositivo.

```gherkin
# language: pt
@US-029 @E07 @ui
Funcionalidade: Uso confortável em celular e tablet

  Cenário: Telas de até 1000 px
    Dado que a largura da tela é de até 1000 px
    Então os painéis laterais ficam mais estreitos

  Cenário: Telas de até 760 px
    Dado que a largura da tela é de até 760 px
    Então a lista de documentos vira uma coluna de ícones
    E os comentários viram um painel sobreposto

  Cenário: Barra de ferramentas
    Dado que a barra de ferramentas não cabe na tela
    Então ela rola na horizontal sem quebrar

  Cenário: Controles acessíveis
    Então nenhum controle fica cortado ou inacessível
```

### US-030 – Acessibilidade (WCAG 2.1 AA)

**Como** usuário de tecnologia assistiva, **quero** navegar e editar por teclado e leitor de tela, **para** usar o produto com autonomia.

```gherkin
# language: pt
@US-030 @E07 @ui
Funcionalidade: Acessibilidade (WCAG 2.1 AA)

  Cenário: Rótulos acessíveis
    Então botões e campos têm "aria-label"

  Cenário: Foco visível
    Quando eu navego por teclado
    Então todos os controles exibem foco visível

  Cenário: Menus e diálogos por teclado
    Dado que um menu ou diálogo está aberto
    Quando eu pressiono Esc
    Então ele fecha
    E o foco retorna ao gatilho

  Cenário: Foco preso no diálogo de comentário
    Dado que o diálogo de comentário está aberto
    Quando eu navego por Tab
    Então o foco permanece dentro do diálogo

  @lacuna
  Cenário: Contraste mínimo
    Então os textos secundários têm contraste mínimo de 4.5:1
    # Hoje há vários cinzas claros de baixo contraste para revisar

  Cenário: Avisos anunciados
    Quando um aviso (toast) é exibido
    Então ele é anunciado por leitores de tela via role="status"
```

### US-031 – Feedback claro de erros e estados

**Como** usuário, **quero** mensagens compreensíveis quando algo falha, **para** saber o que fazer.

```gherkin
# language: pt
@US-031 @E07 @ui
Funcionalidade: Feedback claro de erros e estados

  Esquema do Cenário: Mensagens específicas
    Quando ocorre <falha>
    Então vejo uma mensagem específica em português

    Exemplos:
      | falha          |
      | falha de rede  |
      | erro 404       |
      | erro 409       |
      | erro 5xx       |

  Cenário: Estados de carregamento e vazio
    Então estados de carregamento e de lista vazia são exibidos

  Cenário: Retorno visual
    Quando eu executo qualquer ação
    Então recebo algum retorno visual
```

### US-032 – Atalhos de teclado

**Como** autor frequente, **quero** atalhos para salvar, localizar e formatar, **para** escrever sem tirar a mão do teclado.

```gherkin
# language: pt
@US-032 @E07 @ui
Funcionalidade: Atalhos de teclado

  Esquema do Cenário: Atalhos disponíveis
    Quando eu pressiono "<atalho>"
    Então a ação "<ação>" é executada

    Exemplos:
      | atalho | ação                          |
      | Ctrl+S | salvar o documento            |
      | Ctrl+F | abrir a busca do documento    |
      | Ctrl+U | sublinhar o texto selecionado |

  Cenário: Dicas nos botões
    Quando eu passo o mouse sobre um botão com atalho
    Então a dica exibe o atalho correspondente
```

---

## E08 – Operação, dados de teste e qualidade

**Objetivo:** facilitar instalar, rodar, demonstrar e manter o sistema com confiança.

### US-033 – Instalar e executar com poucos comandos

**Como** mantenedor, **quero** instalar e iniciar o sistema com `npm install` e `npm start`, **para** colocá-lo no ar rapidamente.

```gherkin
# language: pt
@US-033 @E08
Funcionalidade: Instalar e executar com poucos comandos

  Cenário: Execução com Node 20+
    Dado que o ambiente tem Node 20 ou superior
    Quando eu executo "npm install" e "npm start"
    Então o sistema inicia
    E a porta é configurável pela variável "PORT"

  Cenário: Documentação para Windows
    Então o README traz instruções para Windows/PowerShell

  Cenário: Falha de inicialização
    Quando a inicialização falha
    Então é exibida uma mensagem clara
    E o processo termina com código de saída diferente de zero
```

### US-034 – Dados de exemplo para demonstração

**Como** novo usuário, **quero** encontrar documentos de exemplo na primeira execução, **para** entender o produto sem criar conteúdo.

```gherkin
# language: pt
@US-034 @E08
Funcionalidade: Dados de exemplo para demonstração

  Cenário: Seed na primeira execução
    Dado que não há documentos na base
    Quando a aplicação inicia
    Então a base contém "Bem-vindo.md"
    E contém "Reunião de equipe.md" com um comentário e uma resposta
    E contém "Lista de tarefas.md" com um checklist

  Cenário: Seed só em base vazia
    Dado que já existem documentos na base
    Quando a aplicação inicia
    Então o seed não é executado
```

### US-035 – Testes automatizados

**Como** mantenedor, **quero** uma suíte de testes de API e de ponta a ponta, **para** evoluir sem regressões.

```gherkin
# language: pt
@US-035 @E08
Funcionalidade: Testes automatizados

  Cenário: Testes de API
    Quando eu executo "npm test"
    Então são rodados testes de API para todas as regras de negócio do README
    E isso inclui título único, três versões, rascunho e comentários

  Cenário: Testes de ponta a ponta
    Então eles cobrem criar, editar, comentar, exportar e recuperar rascunho

  Cenário: Integração contínua
    Quando há uma alteração no repositório
    Então a suíte roda automaticamente em integração contínua
```

### US-036 – Observabilidade básica

**Como** mantenedor, **quero** logs estruturados e uma rota de saúde, **para** diagnosticar problemas e monitorar o serviço.

```gherkin
# language: pt
@US-036 @E08 @api
Funcionalidade: Observabilidade básica

  Cenário: Rota de saúde
    Dado que a aplicação e o banco respondem
    Quando eu acesso "GET /api/health"
    Então a API retorna 200

  Cenário: Registro de erros 5xx
    Quando ocorre um erro 5xx
    Então ele é registrado com rota, método e identificador de requisição
```

---

## E09 – Persistência, segurança e colaboração avançada

**Objetivo:** evoluir de uma demonstração compartilhada para um produto utilizável em produção. Hoje os dados vivem em memória (MongoDB em memória) e somem a cada reinicialização; não há contas nem controle de acesso.

### US-037 – Persistência real dos dados

**Como** mantenedor, **quero** conectar a um MongoDB persistente por variável de ambiente, **para** que os dados sobrevivam a reinicializações.

```gherkin
# language: pt
@US-037 @E09
Funcionalidade: Persistência real dos dados

  Cenário: Banco persistente
    Dado que a variável "MONGODB_URI" está definida
    Quando a aplicação inicia
    Então ela usa o banco informado

  Cenário: Modo demonstração
    Dado que a variável "MONGODB_URI" não está definida
    Quando a aplicação inicia
    Então ela mantém o modo em memória

  Cenário: Seed sem duplicação
    Dado que o banco já está populado
    Quando a aplicação inicia
    Então o seed não duplica dados

  Cenário: Documentação
    Então o README documenta a configuração
```

### US-038 – Autenticação e identidade dos autores

**Como** autor, **quero** entrar com minha conta, **para** que meus comentários e edições tenham minha identidade real.

```gherkin
# language: pt
@US-038 @E09
Funcionalidade: Autenticação e identidade dos autores

  Cenário: Login
    Quando eu entro por e-mail ou SSO
    Então o nome do autor vem da conta
    E não de um campo livre

  Cenário: Visitante não autenticado
    Dado que o acesso de visitantes está habilitado na configuração
    Quando um visitante não autenticado abre um documento
    Então ele tem acesso somente leitura

  Cenário: Edição e exclusão de comentários
    Dado que existe um comentário de outro autor
    Quando eu tento editá-lo ou excluí-lo
    Então a ação é negada
    Mas o autor do comentário pode editá-lo ou excluí-lo
```

### US-039 – Permissões e compartilhamento por documento

**Como** autor, **quero** definir quem pode ver, comentar ou editar cada documento, **para** proteger conteúdo sensível.

```gherkin
# language: pt
@US-039 @E09
Funcionalidade: Permissões e compartilhamento por documento

  Esquema do Cenário: Papéis
    Dado que um usuário tem o papel "<papel>" em um documento
    Então ele pode "<pode>"

    Exemplos:
      | papel       | pode                      |
      | leitor      | ver                       |
      | comentarista| ver e comentar            |
      | editor      | ver, comentar e editar    |

  Cenário: Link de compartilhamento
    Quando alguém acessa o link de compartilhamento
    Então o acesso respeita o papel atribuído

  @api
  Cenário: Acesso negado
    Quando um usuário tenta uma ação sem permissão
    Então a API retorna 403
    E a mensagem de erro é clara
```

### US-040 – Proteção contra conflitos de edição

**Como** autor, **quero** ser avisado quando outra pessoa salvou o mesmo documento antes de mim, **para** não sobrescrever o trabalho dela.

```gherkin
# language: pt
@US-040 @E09
Funcionalidade: Proteção contra conflitos de edição

  @api
  Cenário: Controle de versão otimista
    Dado que abri um documento na revisão A
    E outra pessoa salvou a revisão B
    Quando eu tento salvar com base na revisão A
    Então a API retorna 409
    # Por exemplo, via updatedAt ou número de revisão

  @ui
  Cenário: Resolução do conflito
    Dado que ocorreu um conflito ao salvar
    Então o front-end oferece "ver diferenças", "manter a minha" e "usar a mais recente"

  @lacuna
  Cenário: Situação atual
    Dado que duas pessoas salvam o mesmo documento
    Então hoje o último a salvar vence sem aviso
```

### US-041 – Edição simultânea em tempo real

**Como** equipe, **queremos** editar juntos e ver o cursor uns dos outros, **para** colaborar ao vivo.

```gherkin
# language: pt
@US-041 @E09
Funcionalidade: Edição simultânea em tempo real

  Cenário: Alterações simultâneas
    Dado que duas ou mais pessoas editam o mesmo documento
    Quando cada uma faz alterações
    Então as alterações aparecem para todas em segundos
    E nenhuma sobrescreve a outra

  Cenário: Presença
    Quando há várias pessoas no documento
    Então indicadores de presença mostram quem está nele
    E os cursores uns dos outros são visíveis
```

### US-042 – Proteção contra abuso e conteúdo malicioso

**Como** mantenedor, **quero** limitar requisições e sanitizar o conteúdo exibido, **para** reduzir spam e ataques (XSS) em um espaço público.

```gherkin
# language: pt
@US-042 @E09
Funcionalidade: Proteção contra abuso e conteúdo malicioso

  @api
  Cenário: Limite de requisições
    Dado que um IP excedeu o limite de requisições nas rotas de escrita
    Quando ele envia nova requisição de escrita
    Então a API retorna 429

  Cenário: Sanitização de HTML
    Dado que o Markdown contém HTML malicioso
    Quando o documento é renderizado
    Então o HTML resultante é sanitizado

  Cenário: Comentários como texto
    Dado que um comentário contém marcação HTML
    Quando ele é exibido
    Então aparece como texto, nunca como HTML

  @api
  Cenário: Cabeçalhos de segurança
    Quando eu faço uma requisição à aplicação
    Então a resposta traz CSP e X-Content-Type-Options configurados

  Cenário: Limites de tamanho e quantidade
    Então há limite de tamanho de título
    E há limite de quantidade de comentários por documento
```
