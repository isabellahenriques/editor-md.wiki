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