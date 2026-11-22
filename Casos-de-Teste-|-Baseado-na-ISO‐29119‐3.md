## CT-001: Ordenar lista do mais recente ao mais antigo, com desempate por título

| | |
|---|---|
| **ID** | CT-001 |
| **Título** | Ordenar lista do mais recente ao mais antigo, com desempate por título |
| **Prioridade** | Média |
| **Rastreabilidade** | US-001 – Cenário: Ordenação da lista |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existem documentos com datas de atualização distintas<br>- Existem dois documentos com a mesma data de atualização e títulos "A.md" e "B.md" |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Observar a lista de documentos na barra lateral | Títulos ordenados do documento atualizado mais recentemente para o mais antigo; entre documentos com a mesma data de atualização, o desempate é feito pelo título ("A.md" antes de "B.md") |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-002: Exibir lista vazia mantendo o botão "+" disponível

| | |
|---|---|
| **ID** | CT-002 |
| **Título** | Exibir lista vazia mantendo o botão "+" disponível |
| **Prioridade** | Média |
| **Rastreabilidade** | US-001 – Cenário: Lista vazia |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Não há documentos cadastrados |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Observar a lista de documentos na barra lateral | A lista aparece vazia |
| Passo 3 | Observar o botão "+" | O botão "+" continua disponível |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-003: Destacar na lista o documento aberto

| | |
|---|---|
| **ID** | CT-003 |
| **Título** | Destacar na lista o documento aberto |
| **Prioridade** | Média |
| **Rastreabilidade** | US-001 – Cenário: Destaque do documento aberto |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existem documentos |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Clicar em um documento da lista | N/A |
| Passo 3 | Observar a lista de documentos | O documento aberto aparece destacado na lista |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-004: Exibir lista compacta apenas com ícones em telas de até 760 px

| | |
|---|---|
| **ID** | CT-004 |
| **Título** | Exibir lista compacta apenas com ícones em telas de até 760 px |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-001 – Cenário: Lista compacta em telas pequenas |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existem documentos<br>- Largura da tela configurada para 760 px ou menos (janela redimensionada ou emulação de dispositivo) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Observar a lista de documentos | A lista aparece apenas com ícones |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-005: Criar documento com o título padrão "Sem título.md"

| | |
|---|---|
| **ID** | CT-005 |
| **Título** | Criar documento com o título padrão "Sem título.md" |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-002 – Cenário: Criar documento com título padrão |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Não existe um documento chamado "Sem título.md" |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Clicar em "+" | N/A |
| Passo 3 | Observar a lista de documentos | É criado um documento chamado "Sem título.md" |

| | |
|---|---|
| **Pós-Condições** | Excluir o documento "Sem título.md" criado |

---

## CT-006: Numerar o título padrão quando já existem documentos com esse nome

| | |
|---|---|
| **ID** | CT-006 |
| **Título** | Numerar o título padrão quando já existem documentos com esse nome |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-002 – Cenário: Título padrão já existente |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Já existem os documentos "Sem título.md" e "Sem título (2).md" |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Clicar em "+" | N/A |
| Passo 3 | Observar a lista de documentos | É criado um documento chamado "Sem título (3).md" |

| | |
|---|---|
| **Pós-Condições** | Excluir o documento "Sem título (3).md" criado |

---

## CT-007: Criar documento com versão inicial no histórico

| | |
|---|---|
| **ID** | CT-007 |
| **Título** | Criar documento com versão inicial no histórico |
| **Prioridade** | Média |
| **Rastreabilidade** | US-002 – Cenário: Versão inicial |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Acesso ao histórico de versões do documento (painel de versões, API ou banco de dados, conforme disponível no ambiente) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Clicar em "+" para criar um documento | N/A |
| Passo 3 | Consultar o histórico de versões do documento criado | O documento tem uma versão inicial no histórico |

| | |
|---|---|
| **Pós-Condições** | Excluir o documento criado |

---

## CT-008: Descartar o rascunho compartilhado ao criar um documento

| | |
|---|---|
| **ID** | CT-008 |
| **Título** | Descartar o rascunho compartilhado ao criar um documento |
| **Prioridade** | Média |
| **Rastreabilidade** | US-002 – Cenário: Criar descarta o rascunho |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um rascunho compartilhado com conteúdo |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | O banner de rascunho compartilhado é exibido |
| Passo 2 | Clicar em "+" para criar um documento | N/A |
| Passo 3 | Recarregar a aplicação | O banner de rascunho não é exibido; o rascunho compartilhado foi descartado |

| | |
|---|---|
| **Pós-Condições** | Excluir o documento criado |

---

## CT-009: Rejeitar criação de documento com título duplicado via API

| | |
|---|---|
| **ID** | CT-009 |
| **Título** | Rejeitar criação de documento com título duplicado via API |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-002 – Cenário: Título duplicado informado via API |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento com o título "Plano.md" |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição de criação de documento (POST /api/documents) com o título "Plano.md" | A API retorna status 409 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-010: Abrir documento pela lista carregando conteúdo, título e comentários

| | |
|---|---|
| **ID** | CT-010 |
| **Título** | Abrir documento pela lista carregando conteúdo, título e comentários |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-003 – Cenário: Abrir pela lista |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existem documentos na lista<br>- Existe um documento com conteúdo e ao menos um comentário |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Clicar no documento com conteúdo e comentários na lista | N/A |
| Passo 3 | Observar o editor | O conteúdo do documento é carregado no editor |
| Passo 4 | Observar a barra superior | O título do documento aparece na barra superior |
| Passo 5 | Observar o painel lateral | Os comentários do documento aparecem no painel lateral |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-011: Rejeitar solicitação de documento com identificador inválido

| | |
|---|---|
| **ID** | CT-011 |
| **Título** | Rejeitar solicitação de documento com identificador inválido |
| **Prioridade** | Média |
| **Rastreabilidade** | US-003 – Cenário: Identificador inválido |
| **Pré-Condições** | - API disponível em ambiente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição GET /api/documents/abc (identificador fora do formato válido) | A API retorna status 400 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-012: Retornar 404 em português ao solicitar documento inexistente

| | |
|---|---|
| **ID** | CT-012 |
| **Título** | Retornar 404 em português ao solicitar documento inexistente |
| **Prioridade** | Média |
| **Rastreabilidade** | US-003 – Cenário: Documento inexistente |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Possuir um identificador em formato válido que não corresponde a nenhum documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição GET /api/documents/{id} com o identificador inexistente | A API retorna status 404; a mensagem de erro está em português |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-013: Avisar sobre alterações não salvas ao trocar de documento

| | |
|---|---|
| **ID** | CT-013 |
| **Título** | Avisar sobre alterações não salvas ao trocar de documento |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-003 – Cenário: Alterações não salvas ao trocar de documento |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existem ao menos dois documentos<br>- Há alterações não salvas no documento atual |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação e abrir o primeiro documento | N/A |
| Passo 2 | Digitar um texto no editor sem salvar | N/A |
| Passo 3 | Clicar em outro documento da lista | O usuário é avisado sobre as alterações não salvas antes de trocar de documento |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações não salvas do primeiro documento |

---

## CT-014: Renomear documento com um título válido

| | |
|---|---|
| **ID** | CT-014 |
| **Título** | Renomear documento com um título válido |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-004 – Cenário: Renomear com sucesso |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto<br>- Não existe outro documento com o título "Documento renomeado.md" |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "✎" na barra superior | N/A |
| Passo 2 | Informar o novo título "Documento renomeado.md" e confirmar | N/A |
| Passo 3 | Observar a barra superior | O novo título é exibido na barra superior |
| Passo 4 | Observar a lista de documentos | O novo título é exibido na lista |

| | |
|---|---|
| **Pós-Condições** | Restaurar o título original do documento |

---

## CT-015: Impedir renomear documento com título vazio

| | |
|---|---|
| **ID** | CT-015 |
| **Título** | Impedir renomear documento com título vazio |
| **Prioridade** | Média |
| **Rastreabilidade** | US-004 – Cenário: Título vazio |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "✎" na barra superior | N/A |
| Passo 2 | Apagar o título atual e tentar salvar o título vazio | Vê-se a mensagem "O título é obrigatório."; o título do documento não é alterado |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-016: Rejeitar renomeação para título já existente e avisar o usuário

| | |
|---|---|
| **ID** | CT-016 |
| **Título** | Rejeitar renomeação para título já existente e avisar o usuário |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-004 – Cenário: Título já existente |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existem os documentos "Doc A.md" e "Doc B.md"<br>- "Doc A.md" está aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "✎" na barra superior | N/A |
| Passo 2 | Informar o título "Doc B.md" e confirmar | A API retorna status 409 (verificável na aba Rede do navegador); o front-end mostra um aviso claro de que o título já existe |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-017: Remover espaços no início e no fim do título ao renomear

| | |
|---|---|
| **ID** | CT-017 |
| **Título** | Remover espaços no início e no fim do título ao renomear |
| **Prioridade** | Média |
| **Rastreabilidade** | US-004 – Cenário: Espaços nas extremidades |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "✎" na barra superior | N/A |
| Passo 2 | Informar o título "   Título com espaços   " (espaços no início e no fim) e confirmar | N/A |
| Passo 3 | Observar o título exibido na barra superior e na lista | Os espaços das extremidades são removidos; o título exibido é "Título com espaços" |

| | |
|---|---|
| **Pós-Condições** | Restaurar o título original do documento |

---

## CT-018: Rejeitar título que não é texto ao renomear via API

| | |
|---|---|
| **ID** | CT-018 |
| **Título** | Rejeitar título que não é texto ao renomear via API |
| **Prioridade** | Média |
| **Rastreabilidade** | US-004 – Cenário: Título que não é texto |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento com identificador conhecido |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição de renomeação (PATCH /api/documents/{id}/title) com "title": 123 | A API retorna status 400 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-019: Excluir documento existente via API

| | |
|---|---|
| **ID** | CT-019 |
| **Título** | Excluir documento existente via API |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-005 – Cenário: Excluir documento existente |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento com identificador conhecido |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição DELETE /api/documents/{id} | A API retorna status 204 |
| Passo 2 | Enviar uma requisição GET /api/documents/{id} para o mesmo documento | A API retorna 404, confirmando que o documento foi removido |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-020: Retornar 404 ao excluir documento inexistente via API

| | |
|---|---|
| **ID** | CT-020 |
| **Título** | Retornar 404 ao excluir documento inexistente via API |
| **Prioridade** | Média |
| **Rastreabilidade** | US-005 – Cenário: Excluir documento inexistente |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Possuir um identificador em formato válido que não corresponde a nenhum documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição DELETE /api/documents/{id} com o identificador inexistente | A API retorna status 404 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-021: Pedir confirmação explícita antes de excluir, alertando que o espaço é compartilhado

| | |
|---|---|
| **ID** | CT-021 |
| **Título** | Pedir confirmação explícita antes de excluir, alertando que o espaço é compartilhado |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-005 – Cenário: Confirmação explícita |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em excluir | N/A |
| Passo 2 | Observar a janela ou aviso exibido | O front-end pede confirmação explícita antes de excluir; o aviso informa que a exclusão afeta todos os visitantes, pois o espaço é compartilhado |
| Passo 3 | Cancelar a confirmação | O documento permanece na lista |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-022: Abrir o próximo documento ou exibir estado vazio após excluir o documento aberto

| | |
|---|---|
| **ID** | CT-022 |
| **Título** | Abrir o próximo documento ou exibir estado vazio após excluir o documento aberto |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-005 – Cenário: Após excluir |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existem ao menos dois documentos<br>- Um dos documentos está aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Excluir o documento aberto e confirmar a exclusão | N/A |
| Passo 2 | Observar o editor | O editor abre o próximo documento |
| Passo 3 | Excluir e confirmar a exclusão dos demais documentos até restar apenas um, abri-lo e excluí-lo | N/A |
| Passo 4 | Observar o editor | Como não há outros documentos, é exibido um estado vazio |

| | |
|---|---|
| **Pós-Condições** | Recriar os documentos de teste excluídos |

---

## CT-023: Aplicar o estilo "Parágrafo" ao bloco atual

| | |
|---|---|
| **ID** | CT-023 |
| **Título** | Aplicar o estilo "Parágrafo" ao bloco atual |
| **Prioridade** | Média |
| **Rastreabilidade** | US-006 – Cenário: Aplicar estilo ao bloco atual (exemplo 1) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o cursor em um bloco de texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Posicionar o cursor em um bloco de texto do editor | N/A |
| Passo 2 | Escolher "Parágrafo" no seletor "Estilo do texto" | N/A |
| Passo 3 | Observar o bloco onde está o cursor | O estilo "Parágrafo" é aplicado ao bloco onde está o cursor |

| | |
|---|---|
| **Pós-Condições** | Desfazer a alteração de estilo ou descartar as alterações do documento |

---

## CT-024: Aplicar o estilo "Título 1" ao bloco atual

| | |
|---|---|
| **ID** | CT-024 |
| **Título** | Aplicar o estilo "Título 1" ao bloco atual |
| **Prioridade** | Média |
| **Rastreabilidade** | US-006 – Cenário: Aplicar estilo ao bloco atual (exemplo 2) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o cursor em um bloco de texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Posicionar o cursor em um bloco de texto do editor | N/A |
| Passo 2 | Escolher "Título 1" no seletor "Estilo do texto" | N/A |
| Passo 3 | Observar o bloco onde está o cursor | O estilo "Título 1" é aplicado ao bloco onde está o cursor |

| | |
|---|---|
| **Pós-Condições** | Desfazer a alteração de estilo ou descartar as alterações do documento |

---

## CT-025: Aplicar o estilo "Título 2" ao bloco atual

| | |
|---|---|
| **ID** | CT-025 |
| **Título** | Aplicar o estilo "Título 2" ao bloco atual |
| **Prioridade** | Média |
| **Rastreabilidade** | US-006 – Cenário: Aplicar estilo ao bloco atual (exemplo 3) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o cursor em um bloco de texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Posicionar o cursor em um bloco de texto do editor | N/A |
| Passo 2 | Escolher "Título 2" no seletor "Estilo do texto" | N/A |
| Passo 3 | Observar o bloco onde está o cursor | O estilo "Título 2" é aplicado ao bloco onde está o cursor |

| | |
|---|---|
| **Pós-Condições** | Desfazer a alteração de estilo ou descartar as alterações do documento |

---

## CT-026: Aplicar o estilo "Título 3" ao bloco atual

| | |
|---|---|
| **ID** | CT-026 |
| **Título** | Aplicar o estilo "Título 3" ao bloco atual |
| **Prioridade** | Média |
| **Rastreabilidade** | US-006 – Cenário: Aplicar estilo ao bloco atual (exemplo 4) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o cursor em um bloco de texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Posicionar o cursor em um bloco de texto do editor | N/A |
| Passo 2 | Escolher "Título 3" no seletor "Estilo do texto" | N/A |
| Passo 3 | Observar o bloco onde está o cursor | O estilo "Título 3" é aplicado ao bloco onde está o cursor |

| | |
|---|---|
| **Pós-Condições** | Desfazer a alteração de estilo ou descartar as alterações do documento |

---

## CT-027: Aplicar o estilo "Citação" ao bloco atual

| | |
|---|---|
| **ID** | CT-027 |
| **Título** | Aplicar o estilo "Citação" ao bloco atual |
| **Prioridade** | Média |
| **Rastreabilidade** | US-006 – Cenário: Aplicar estilo ao bloco atual (exemplo 5) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o cursor em um bloco de texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Posicionar o cursor em um bloco de texto do editor | N/A |
| Passo 2 | Escolher "Citação" no seletor "Estilo do texto" | N/A |
| Passo 3 | Observar o bloco onde está o cursor | O estilo "Citação" é aplicado ao bloco onde está o cursor |

| | |
|---|---|
| **Pós-Condições** | Desfazer a alteração de estilo ou descartar as alterações do documento |

---

## CT-028: Aplicar o estilo "Bloco de código" ao bloco atual

| | |
|---|---|
| **ID** | CT-028 |
| **Título** | Aplicar o estilo "Bloco de código" ao bloco atual |
| **Prioridade** | Média |
| **Rastreabilidade** | US-006 – Cenário: Aplicar estilo ao bloco atual (exemplo 6) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o cursor em um bloco de texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Posicionar o cursor em um bloco de texto do editor | N/A |
| Passo 2 | Escolher "Bloco de código" no seletor "Estilo do texto" | N/A |
| Passo 3 | Observar o bloco onde está o cursor | O estilo "Bloco de código" é aplicado ao bloco onde está o cursor |

| | |
|---|---|
| **Pós-Condições** | Desfazer a alteração de estilo ou descartar as alterações do documento |

---

## CT-029: Refletir no seletor o estilo do bloco onde está o cursor

| | |
|---|---|
| **ID** | CT-029 |
| **Título** | Refletir no seletor o estilo do bloco onde está o cursor |
| **Prioridade** | Média |
| **Rastreabilidade** | US-006 – Cenário: Seletor acompanha o cursor |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com blocos de estilos diferentes (ex.: um "Título 1" e um "Parágrafo") |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Posicionar o cursor no bloco "Título 1" | O seletor "Estilo do texto" exibe "Título 1" |
| Passo 2 | Mover o cursor para o bloco "Parágrafo" | O seletor "Estilo do texto" passa a exibir "Parágrafo" |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-030: Preservar o estilo de bloco ao salvar e reabrir o documento

| | |
|---|---|
| **ID** | CT-030 |
| **Título** | Preservar o estilo de bloco ao salvar e reabrir o documento |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-006 – Cenário: Round-trip Markdown ↔ HTML |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o cursor em um bloco de texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Aplicar o estilo "Título 2" ao bloco atual pelo seletor "Estilo do texto" | N/A |
| Passo 2 | Salvar o documento | N/A |
| Passo 3 | Reabrir o documento (recarregar a aplicação e abri-lo pela lista) | N/A |
| Passo 4 | Observar o bloco que recebeu o estilo | O estilo "Título 2" é preservado |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-031: Ligar e desligar a formatação "Negrito" por botão

| | |
|---|---|
| **ID** | CT-031 |
| **Título** | Ligar e desligar a formatação "Negrito" por botão |
| **Prioridade** | Média |
| **Rastreabilidade** | US-007 – Cenário: Liga/desliga por botão (exemplo 1) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho de texto | N/A |
| Passo 2 | Clicar no botão "Negrito" | A formatação "Negrito" é aplicada ao trecho |
| Passo 3 | Clicar novamente no botão "Negrito" | A formatação "Negrito" é removida do trecho |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-032: Ligar e desligar a formatação "Itálico" por botão

| | |
|---|---|
| **ID** | CT-032 |
| **Título** | Ligar e desligar a formatação "Itálico" por botão |
| **Prioridade** | Média |
| **Rastreabilidade** | US-007 – Cenário: Liga/desliga por botão (exemplo 2) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho de texto | N/A |
| Passo 2 | Clicar no botão "Itálico" | A formatação "Itálico" é aplicada ao trecho |
| Passo 3 | Clicar novamente no botão "Itálico" | A formatação "Itálico" é removida do trecho |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-033: Ligar e desligar a formatação "Sublinhado" por botão

| | |
|---|---|
| **ID** | CT-033 |
| **Título** | Ligar e desligar a formatação "Sublinhado" por botão |
| **Prioridade** | Média |
| **Rastreabilidade** | US-007 – Cenário: Liga/desliga por botão (exemplo 3) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho de texto | N/A |
| Passo 2 | Clicar no botão "Sublinhado" | A formatação "Sublinhado" é aplicada ao trecho |
| Passo 3 | Clicar novamente no botão "Sublinhado" | A formatação "Sublinhado" é removida do trecho |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-034: Ligar e desligar a formatação "Riscado" por botão

| | |
|---|---|
| **ID** | CT-034 |
| **Título** | Ligar e desligar a formatação "Riscado" por botão |
| **Prioridade** | Média |
| **Rastreabilidade** | US-007 – Cenário: Liga/desliga por botão (exemplo 4) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho de texto | N/A |
| Passo 2 | Clicar no botão "Riscado" | A formatação "Riscado" é aplicada ao trecho |
| Passo 3 | Clicar novamente no botão "Riscado" | A formatação "Riscado" é removida do trecho |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-035: Ligar e desligar a formatação "Grifo" por botão

| | |
|---|---|
| **ID** | CT-035 |
| **Título** | Ligar e desligar a formatação "Grifo" por botão |
| **Prioridade** | Média |
| **Rastreabilidade** | US-007 – Cenário: Liga/desliga por botão (exemplo 5) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho de texto | N/A |
| Passo 2 | Clicar no botão "Grifo" | A formatação "Grifo" é aplicada ao trecho |
| Passo 3 | Clicar novamente no botão "Grifo" | A formatação "Grifo" é removida do trecho |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-036: Ligar e desligar a formatação "Código" por botão

| | |
|---|---|
| **ID** | CT-036 |
| **Título** | Ligar e desligar a formatação "Código" por botão |
| **Prioridade** | Média |
| **Rastreabilidade** | US-007 – Cenário: Liga/desliga por botão (exemplo 6) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho de texto | N/A |
| Passo 2 | Clicar no botão "Código" | A formatação "Código" é aplicada ao trecho |
| Passo 3 | Clicar novamente no botão "Código" | A formatação "Código" é removida do trecho |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-037: Aplicar negrito e itálico por atalhos de teclado

| | |
|---|---|
| **ID** | CT-037 |
| **Título** | Aplicar negrito e itálico por atalhos de teclado |
| **Prioridade** | Média |
| **Rastreabilidade** | US-007 – Cenário: Atalhos de teclado |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho de texto | N/A |
| Passo 2 | Pressionar Ctrl+B | O trecho fica em negrito |
| Passo 3 | Pressionar Ctrl+I | O trecho fica em itálico (além do negrito) |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-038: Exibir botão de negrito ativo quando o cursor está sobre texto em negrito

| | |
|---|---|
| **ID** | CT-038 |
| **Título** | Exibir botão de negrito ativo quando o cursor está sobre texto em negrito |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-007 – Cenário: Estado ativo do botão |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com um trecho em negrito |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Posicionar o cursor sobre o texto em negrito | N/A |
| Passo 2 | Observar o botão "Negrito" na barra de ferramentas | O botão de negrito aparece ativo |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-039: Preservar sublinhado e grifo ao salvar e reabrir o documento

| | |
|---|---|
| **ID** | CT-039 |
| **Título** | Preservar sublinhado e grifo ao salvar e reabrir o documento |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-007 – Cenário: Formatos sem equivalente nativo em Markdown |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Aplicar sublinhado a um trecho e grifo a outro trecho | N/A |
| Passo 2 | Salvar o documento | N/A |
| Passo 3 | Reabrir o documento (recarregar a aplicação e abri-lo pela lista) | N/A |
| Passo 4 | Observar os dois trechos | O sublinhado e o grifo permanecem íntegros |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-040: Criar listas com marcadores, numerada e de tarefas pela barra de ferramentas

| | |
|---|---|
| **ID** | CT-040 |
| **Título** | Criar listas com marcadores, numerada e de tarefas pela barra de ferramentas |
| **Prioridade** | Média |
| **Rastreabilidade** | US-008 – Cenário: Tipos de lista na barra de ferramentas |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Usar a barra de ferramentas para criar uma lista com marcadores | Lista com marcadores criada |
| Passo 2 | Usar a barra de ferramentas para criar uma lista numerada | Lista numerada criada |
| Passo 3 | Usar a barra de ferramentas para criar uma lista de tarefas | Lista de tarefas criada |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-041: Marcar e desmarcar item de tarefa salvando o estado em Markdown

| | |
|---|---|
| **ID** | CT-041 |
| **Título** | Marcar e desmarcar item de tarefa salvando o estado em Markdown |
| **Prioridade** | Média |
| **Rastreabilidade** | US-008 – Cenário: Estado dos itens de tarefa |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com uma lista de tarefas |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Marcar um item da lista de tarefas | O item exibe caixa de seleção marcada |
| Passo 2 | Alternar para o modo Markdown ("Ver .md") | O item aparece como "- [x]" |
| Passo 3 | Voltar ao modo visual e desmarcar o item | O item exibe caixa de seleção desmarcada |
| Passo 4 | Alternar para o modo Markdown ("Ver .md") | O item aparece como "- [ ]" |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-042: Criar novo item ao pressionar Enter em item de lista com texto

| | |
|---|---|
| **ID** | CT-042 |
| **Título** | Criar novo item ao pressionar Enter em item de lista com texto |
| **Prioridade** | Média |
| **Rastreabilidade** | US-008 – Cenário: Enter em item preenchido |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com uma lista cujo item contém texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Posicionar o cursor no fim do item de lista com texto | N/A |
| Passo 2 | Pressionar Enter | Um novo item é criado na lista |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-043: Encerrar a lista ao pressionar Enter em item vazio

| | |
|---|---|
| **ID** | CT-043 |
| **Título** | Encerrar a lista ao pressionar Enter em item vazio |
| **Prioridade** | Média |
| **Rastreabilidade** | US-008 – Cenário: Enter em item vazio |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com uma lista cujo último item está vazio |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Posicionar o cursor no item de lista vazio | N/A |
| Passo 2 | Pressionar Enter | A lista é encerrada |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-044: Inserir linha horizontal no ponto do cursor

| | |
|---|---|
| **ID** | CT-044 |
| **Título** | Inserir linha horizontal no ponto do cursor |
| **Prioridade** | Média |
| **Rastreabilidade** | US-009 – Cenário: Inserir linha horizontal |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Posicionar o cursor em uma posição do texto | N/A |
| Passo 2 | Clicar no botão de linha horizontal | Uma linha horizontal é exibida visualmente no ponto do cursor |
| Passo 3 | Alternar para o modo Markdown ("Ver .md") | O Markdown resultante contém "---" |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-045: Alternar do modo visual para o texto-fonte Markdown

| | |
|---|---|
| **ID** | CT-045 |
| **Título** | Alternar do modo visual para o texto-fonte Markdown |
| **Prioridade** | Média |
| **Rastreabilidade** | US-010 – Cenário: Ir para o modo fonte |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto no modo visual |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "Ver .md" | N/A |
| Passo 2 | Observar o editor | O texto-fonte em Markdown é exibido |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-046: Voltar do modo fonte para a visualização formatada

| | |
|---|---|
| **ID** | CT-046 |
| **Título** | Voltar do modo fonte para a visualização formatada |
| **Prioridade** | Média |
| **Rastreabilidade** | US-010 – Cenário: Voltar ao modo visual |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto no modo fonte (Markdown) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar no botão de alternância de modo | N/A |
| Passo 2 | Observar o editor | A visualização formatada é exibida |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-047: Preservar alterações ao alternar entre os modos visual e Markdown

| | |
|---|---|
| **ID** | CT-047 |
| **Título** | Preservar alterações ao alternar entre os modos visual e Markdown |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-010 – Cenário: Sem perda de conteúdo |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto no modo visual |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Digitar um texto novo no modo visual | N/A |
| Passo 2 | Alternar para o modo Markdown | O texto digitado aparece no modo Markdown, sem perda de conteúdo |
| Passo 3 | Alterar o texto-fonte no modo Markdown | N/A |
| Passo 4 | Alternar para o modo visual | A alteração aparece no modo visual, sem perda de conteúdo |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-048: Desabilitar ou ocultar a barra de formatação no modo fonte

| | |
|---|---|
| **ID** | CT-048 |
| **Título** | Desabilitar ou ocultar a barra de formatação no modo fonte |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-010 – Cenário: Barra de formatação no modo fonte |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Alternar para o modo fonte ("Ver .md") | N/A |
| Passo 2 | Observar a barra de formatação | A barra de formatação fica desabilitada ou oculta |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-049: Abrir a barra de busca com foco no campo

| | |
|---|---|
| **ID** | CT-049 |
| **Título** | Abrir a barra de busca com foco no campo |
| **Prioridade** | Média |
| **Rastreabilidade** | US-011 – Cenário: Abrir a busca |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "⌕" | N/A |
| Passo 2 | Observar a barra de busca | A barra de busca é aberta com o foco no campo de busca |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-050: Exibir contagem e destacar ocorrências do termo buscado

| | |
|---|---|
| **ID** | CT-050 |
| **Título** | Exibir contagem e destacar ocorrências do termo buscado |
| **Prioridade** | Média |
| **Rastreabilidade** | US-011 – Cenário: Resultados da busca |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com um termo que aparece mais de uma vez no texto<br>- Barra de busca aberta |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Digitar o termo no campo de busca | N/A |
| Passo 2 | Observar a barra de busca e o texto do documento | A contagem de resultados é exibida; as ocorrências são destacadas no texto |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-051: Navegar para o resultado seguinte e anterior

| | |
|---|---|
| **ID** | CT-051 |
| **Título** | Navegar para o resultado seguinte e anterior |
| **Prioridade** | Média |
| **Rastreabilidade** | US-011 – Cenário: Navegar entre resultados |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com um termo que aparece várias vezes<br>- Busca realizada com esse termo |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "↓" | O editor navega para o resultado seguinte |
| Passo 2 | Clicar em "↑" | O editor navega para o resultado anterior |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-052: Fechar a barra de busca removendo os destaques

| | |
|---|---|
| **ID** | CT-052 |
| **Título** | Fechar a barra de busca removendo os destaques |
| **Prioridade** | Média |
| **Rastreabilidade** | US-011 – Cenário: Fechar a busca |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto<br>- Busca realizada com resultados destacados |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "×" na barra de busca | N/A |
| Passo 2 | Observar a barra de busca e o texto do documento | A barra de busca fecha; os destaques são removidos |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-053: Encontrar termos ignorando maiúsculas, minúsculas e acentos na busca

| | |
|---|---|
| **ID** | CT-053 |
| **Título** | Encontrar termos ignorando maiúsculas, minúsculas e acentos na busca |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-011 – Cenário: Ignorar maiúsculas, minúsculas e acentos |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto contendo a palavra "Reunião"<br>- Barra de busca aberta |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Digitar "reuniao" no campo de busca | N/A |
| Passo 2 | Observar os resultados | A palavra "Reunião" também é encontrada |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-054: Garantir que a busca não altera o conteúdo do documento

| | |
|---|---|
| **ID** | CT-054 |
| **Título** | Garantir que a busca não altera o conteúdo do documento |
| **Prioridade** | Média |
| **Rastreabilidade** | US-011 – Cenário: Busca não altera o documento |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com conteúdo conhecido |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a barra de busca e digitar um termo | N/A |
| Passo 2 | Navegar pelos resultados e fechar a barra de busca | N/A |
| Passo 3 | Comparar o conteúdo do documento com o conteúdo original | O conteúdo do documento não foi alterado; o indicador não mostra alterações pendentes |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-055: Aceitar arquivos .md, .markdown e texto simples no seletor de arquivos

| | |
|---|---|
| **ID** | CT-055 |
| **Título** | Aceitar arquivos .md, .markdown e texto simples no seletor de arquivos |
| **Prioridade** | Média |
| **Rastreabilidade** | US-012 – Cenário: Formatos aceitos |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Clicar em "Abrir .md" | N/A |
| Passo 3 | Observar o filtro de tipos do seletor de arquivos | O seletor aceita arquivos ".md", ".markdown" e texto simples |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-056: Carregar arquivo .md válido no editor sugerindo o nome como título

| | |
|---|---|
| **ID** | CT-056 |
| **Título** | Carregar arquivo .md válido no editor sugerindo o nome como título |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-012 – Cenário: Carregar o arquivo |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Arquivo "notas.md" válido (menor que 1 MB) disponível no computador<br>- Não existe documento com o título "notas.md" |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Clicar em "Abrir .md" | N/A |
| Passo 3 | Selecionar o arquivo "notas.md" | O conteúdo do arquivo é carregado no editor; o nome do arquivo ("notas.md") é sugerido como título |

| | |
|---|---|
| **Pós-Condições** | Descartar o documento carregado, caso tenha sido criado |

---

## CT-057: Recusar arquivo maior que 1 MB com mensagem sobre o limite da API

| | |
|---|---|
| **ID** | CT-057 |
| **Título** | Recusar arquivo maior que 1 MB com mensagem sobre o limite da API |
| **Prioridade** | Média |
| **Rastreabilidade** | US-012 – Cenário: Arquivo acima do limite |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Arquivo .md de tamanho maior que 1 MB disponível no computador |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Clicar em "Abrir .md" | N/A |
| Passo 3 | Selecionar o arquivo maior que 1 MB | O arquivo é recusado com uma mensagem clara sobre o limite da API |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-058: Orientar a renomear ao abrir arquivo cujo título já existe

| | |
|---|---|
| **ID** | CT-058 |
| **Título** | Orientar a renomear ao abrir arquivo cujo título já existe |
| **Prioridade** | Média |
| **Rastreabilidade** | US-012 – Cenário: Título já existente |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Arquivo "notas.md" válido (menor que 1 MB) disponível no computador<br>- Já existe um documento com o título "notas.md" |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Clicar em "Abrir .md" | N/A |
| Passo 3 | Selecionar o arquivo "notas.md" | O usuário é orientado a renomear o documento |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-059: Baixar o documento como arquivo .md com o título do documento

| | |
|---|---|
| **ID** | CT-059 |
| **Título** | Baixar o documento como arquivo .md com o título do documento |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-013 – Cenário: Baixar o arquivo |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o título "Relatório.md" |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Escolher Exportar > "Salvar .md" | N/A |
| Passo 2 | Verificar a pasta de downloads do navegador | Um arquivo é baixado com o título do documento ("Relatório.md") |

| | |
|---|---|
| **Pós-Condições** | Remover o arquivo baixado |

---

## CT-060: Baixar arquivo com conteúdo idêntico ao exibido no modo Markdown

| | |
|---|---|
| **ID** | CT-060 |
| **Título** | Baixar arquivo com conteúdo idêntico ao exibido no modo Markdown |
| **Prioridade** | Média |
| **Rastreabilidade** | US-013 – Cenário: Conteúdo idêntico ao modo Markdown |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com conteúdo formatado (títulos, listas, negrito) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Alternar para o modo Markdown ("Ver .md") e copiar ou anotar o texto exibido | N/A |
| Passo 2 | Escolher Exportar > "Salvar .md" | N/A |
| Passo 3 | Abrir o arquivo baixado em um editor de texto | O conteúdo do arquivo é idêntico ao exibido no modo Markdown |

| | |
|---|---|
| **Pós-Condições** | Remover o arquivo baixado |

---

## CT-061: Baixar arquivo .md em codificação UTF-8 com caracteres acentuados

| | |
|---|---|
| **ID** | CT-061 |
| **Título** | Baixar arquivo .md em codificação UTF-8 com caracteres acentuados |
| **Prioridade** | Média |
| **Rastreabilidade** | US-013 – Cenário: Codificação |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto contendo caracteres acentuados (ex.: "ação, coração, Reunião") |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Escolher Exportar > "Salvar .md" | N/A |
| Passo 2 | Verificar a codificação do arquivo baixado (editor de texto ou comando "file -i") | A codificação é UTF-8; os caracteres acentuados são exibidos corretamente |

| | |
|---|---|
| **Pós-Condições** | Remover o arquivo baixado |

---

## CT-062: Exportar para Word preservando todos os elementos de formatação

| | |
|---|---|
| **ID** | CT-062 |
| **Título** | Exportar para Word preservando todos os elementos de formatação |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-014 – Cenário: Preservação da formatação |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com títulos, listas, citações, código, negrito, itálico, sublinhado, riscado e grifo<br>- Microsoft Word disponível para abrir o arquivo |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Exportar o documento para Word | N/A |
| Passo 2 | Abrir o arquivo exportado no Word | O arquivo abre no Word preservando títulos, listas, citações, código, negrito, itálico, sublinhado, riscado e grifo |

| | |
|---|---|
| **Pós-Condições** | Remover o arquivo exportado |

---

## CT-063: Nomear o arquivo Word conforme o título do documento

| | |
|---|---|
| **ID** | CT-063 |
| **Título** | Nomear o arquivo Word conforme o título do documento |
| **Prioridade** | Média |
| **Rastreabilidade** | US-014 – Cenário: Nome do arquivo |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o título "Relatório.md" |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Exportar o documento para Word | N/A |
| Passo 2 | Verificar o arquivo na pasta de downloads | O nome do arquivo segue o título do documento |

| | |
|---|---|
| **Pós-Condições** | Remover o arquivo exportado |

---

## CT-064: Exportar lista de tarefas para Word com símbolos de caixa marcada e desmarcada

| | |
|---|---|
| **ID** | CT-064 |
| **Título** | Exportar lista de tarefas para Word com símbolos de caixa marcada e desmarcada |
| **Prioridade** | Média |
| **Rastreabilidade** | US-014 – Cenário: Listas de tarefas |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com uma lista de tarefas com itens marcados e desmarcados<br>- Microsoft Word disponível para abrir o arquivo |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Exportar o documento para Word | N/A |
| Passo 2 | Abrir o arquivo exportado no Word | Os itens aparecem com símbolo de caixa marcada ou desmarcada, conforme o estado de cada um |

| | |
|---|---|
| **Pós-Condições** | Remover o arquivo exportado |

---

## CT-065: Exportar para PDF mantendo a formatação e quebras de página coerentes

| | |
|---|---|
| **ID** | CT-065 |
| **Título** | Exportar para PDF mantendo a formatação e quebras de página coerentes |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-015 – Cenário: Formatação e quebras de página |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto, formatado e longo o bastante para ocupar mais de uma página |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Exportar o documento para PDF | N/A |
| Passo 2 | Abrir o PDF gerado | O PDF mantém a formatação do documento; as quebras de página são coerentes (sem cortar linhas ou blocos de forma indevida) |

| | |
|---|---|
| **Pós-Condições** | Remover o arquivo exportado |

---

## CT-066: Excluir painéis, barras e botões da interface do PDF exportado

| | |
|---|---|
| **ID** | CT-066 |
| **Título** | Excluir painéis, barras e botões da interface do PDF exportado |
| **Prioridade** | Média |
| **Rastreabilidade** | US-015 – Cenário: Interface fora do PDF |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Exportar o documento para PDF | N/A |
| Passo 2 | Abrir o PDF gerado | Painéis, barras e botões da interface não aparecem no PDF |

| | |
|---|---|
| **Pós-Condições** | Remover o arquivo exportado |

---

## CT-067: Nomear o arquivo PDF conforme o título do documento

| | |
|---|---|
| **ID** | CT-067 |
| **Título** | Nomear o arquivo PDF conforme o título do documento |
| **Prioridade** | Média |
| **Rastreabilidade** | US-015 – Cenário: Nome do arquivo |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o título "Relatório.md" |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Exportar o documento para PDF | N/A |
| Passo 2 | Verificar o arquivo na pasta de downloads | O nome do arquivo segue o título do documento |

| | |
|---|---|
| **Pós-Condições** | Remover o arquivo exportado |

---

## CT-068: Salvar o documento enviando o conteúdo à API com confirmação

| | |
|---|---|
| **ID** | CT-068 |
| **Título** | Salvar o documento enviando o conteúdo à API com confirmação |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-016 – Cenário: Salvar com confirmação |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto<br>- Navegador com ferramentas de desenvolvedor (aba Rede) disponível |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Alterar o conteúdo do documento | N/A |
| Passo 2 | Clicar em "Salvar" | O conteúdo é enviado à API (requisição de atualização com sucesso na aba Rede); é exibida uma confirmação de salvamento |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-069: Exibir indicador de estado de salvamento conforme as alterações

| | |
|---|---|
| **ID** | CT-069 |
| **Título** | Exibir indicador de estado de salvamento conforme as alterações |
| **Prioridade** | Média |
| **Rastreabilidade** | US-016 – Cenário: Indicador de estado |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto sem alterações pendentes |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Observar o indicador de estado de salvamento | O indicador exibe "Todas as alterações salvas" |
| Passo 2 | Alterar o texto do documento | O indicador exibe um estado de alterações pendentes |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-070: Rejeitar conteúdo que não é texto ao salvar via API

| | |
|---|---|
| **ID** | CT-070 |
| **Título** | Rejeitar conteúdo que não é texto ao salvar via API |
| **Prioridade** | Média |
| **Rastreabilidade** | US-016 – Cenário: Conteúdo que não é texto |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento com identificador conhecido |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição de atualização (PUT /api/documents/{id}) com "content": 123 | A API retorna status 400 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-071: Rejeitar salvamento com título duplicado sem perder o conteúdo digitado

| | |
|---|---|
| **ID** | CT-071 |
| **Título** | Rejeitar salvamento com título duplicado sem perder o conteúdo digitado |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-016 – Cenário: Título duplicado ao salvar |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existem os documentos "Doc A.md" e "Doc B.md"<br>- "Doc A.md" está aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Alterar o título de "Doc A.md" para "Doc B.md" e digitar um novo texto no conteúdo | N/A |
| Passo 2 | Clicar em "Salvar" | A API retorna status 409 |
| Passo 3 | Observar o editor | O conteúdo digitado não é perdido e permanece no editor |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-072: Remover o rascunho compartilhado ao salvar o documento

| | |
|---|---|
| **ID** | CT-072 |
| **Título** | Remover o rascunho compartilhado ao salvar o documento |
| **Prioridade** | Média |
| **Rastreabilidade** | US-016 – Cenário: Salvar remove o rascunho |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um rascunho compartilhado com conteúdo<br>- Existe um documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | O banner de rascunho compartilhado é exibido |
| Passo 2 | Abrir um documento, alterar o conteúdo e clicar em "Salvar" | N/A |
| Passo 3 | Recarregar a aplicação | O banner de rascunho não é exibido; o rascunho compartilhado foi removido |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-073: Adicionar uma versão com título, conteúdo e data a cada salvamento

| | |
|---|---|
| **ID** | CT-073 |
| **Título** | Adicionar uma versão com título, conteúdo e data a cada salvamento |
| **Prioridade** | Média |
| **Rastreabilidade** | US-017 – Cenário: Cada salvamento gera uma versão |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Acesso ao histórico de versões do documento (painel de versões, API ou banco de dados, conforme disponível no ambiente)<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Alterar o conteúdo do documento e clicar em "Salvar" | N/A |
| Passo 2 | Consultar o histórico de versões do documento | É adicionada uma nova versão com título, conteúdo e data do salvamento |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-074: Manter apenas as três versões mais recentes ao salvar

| | |
|---|---|
| **ID** | CT-074 |
| **Título** | Manter apenas as três versões mais recentes ao salvar |
| **Prioridade** | Média |
| **Rastreabilidade** | US-017 – Cenário: Retenção das três mais recentes |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Acesso ao histórico de versões do documento (painel de versões, API ou banco de dados, conforme disponível no ambiente)<br>- O documento já tem três versões no histórico |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir o documento e alterar o conteúdo | N/A |
| Passo 2 | Clicar em "Salvar" | N/A |
| Passo 3 | Consultar o histórico de versões do documento | Apenas as três versões mais recentes são mantidas; a versão mais antiga foi descartada |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-075: Exibir painel de versões com data e hora

| | |
|---|---|
| **ID** | CT-075 |
| **Título** | Exibir painel de versões com data e hora |
| **Prioridade** | Média |
| **Rastreabilidade** | US-017 – Cenário: Painel de versões |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- O documento tem versões salvas<br>- Documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir o painel de versões | N/A |
| Passo 2 | Observar a lista de versões | As versões são exibidas com data e hora |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-076: Visualizar uma versão antes de restaurá-la, criando nova versão na restauração

| | |
|---|---|
| **ID** | CT-076 |
| **Título** | Visualizar uma versão antes de restaurá-la, criando nova versão na restauração |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-017 – Cenário: Visualizar e restaurar uma versão |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- O documento tem versões salvas<br>- Painel de versões aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar uma versão no painel | É possível visualizar o conteúdo da versão antes de restaurar |
| Passo 2 | Escolher restaurar a versão selecionada | N/A |
| Passo 3 | Consultar o histórico de versões | A restauração cria uma nova versão no histórico |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-077: Expor endpoints de listagem e restauração de versões na API

| | |
|---|---|
| **ID** | CT-077 |
| **Título** | Expor endpoints de listagem e restauração de versões na API |
| **Prioridade** | Média |
| **Rastreabilidade** | US-017 – Cenário: Endpoints de versões |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento com versões salvas<br>- Rotas de versões consultadas na documentação em /api/docs |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição ao endpoint de listagem de versões do documento | A API expõe a listagem de versões (resposta com sucesso contendo as versões) |
| Passo 2 | Enviar uma requisição ao endpoint de restauração de uma das versões | A API expõe a restauração de uma versão (resposta com sucesso) |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-078: Exibir banner de rascunho com as ações "Abrir rascunho" e "Descartar"

| | |
|---|---|
| **ID** | CT-078 |
| **Título** | Exibir banner de rascunho com as ações "Abrir rascunho" e "Descartar" |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-018 – Cenário: Banner de rascunho |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um rascunho compartilhado com conteúdo |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Observar o banner exibido | O banner "Há um rascunho compartilhado disponível." é exibido, com as ações "Abrir rascunho" e "Descartar" |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-079: Não oferecer nem manter rascunho vazio ou só com espaços

| | |
|---|---|
| **ID** | CT-079 |
| **Título** | Não oferecer nem manter rascunho vazio ou só com espaços |
| **Prioridade** | Média |
| **Rastreabilidade** | US-018 – Cenário: Rascunho vazio |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um rascunho vazio ou contendo apenas espaços |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Observar a área do banner | O rascunho não é oferecido (o banner não é exibido) |
| Passo 3 | Consultar o rascunho no back-end (API ou banco de dados) | O rascunho vazio foi removido |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-080: Gravar no rascunho título, conteúdo e documento de origem

| | |
|---|---|
| **ID** | CT-080 |
| **Título** | Gravar no rascunho título, conteúdo e documento de origem |
| **Prioridade** | Média |
| **Rastreabilidade** | US-018 – Cenário: Conteúdo do rascunho |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto<br>- Acesso ao rascunho no back-end (API ou banco de dados) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Alterar o título e o conteúdo do documento e aguardar o autosalvamento | N/A |
| Passo 2 | Consultar o rascunho gravado | O rascunho guarda o título, o conteúdo e o documento de origem |

| | |
|---|---|
| **Pós-Condições** | Descartar o rascunho gerado |

---

## CT-081: Remover o rascunho ao salvar um documento ou descartá-lo

| | |
|---|---|
| **ID** | CT-081 |
| **Título** | Remover o rascunho ao salvar um documento ou descartá-lo |
| **Prioridade** | Média |
| **Rastreabilidade** | US-018 – Cenário: Remoção do rascunho |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um rascunho compartilhado com conteúdo |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação e clicar em "Descartar" no banner | O banner some; o rascunho é removido |
| Passo 2 | Alterar o conteúdo de um documento e aguardar o autosalvamento para recriar o rascunho | N/A |
| Passo 3 | Clicar em "Salvar" | O rascunho é removido |
| Passo 4 | Recarregar a aplicação | O banner de rascunho não é exibido |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-082: Informar que existe um único rascunho para todos

| | |
|---|---|
| **ID** | CT-082 |
| **Título** | Informar que existe um único rascunho para todos |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-018 – Cenário: Rascunho único |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um rascunho compartilhado com conteúdo |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Observar o banner de rascunho | A interface deixa claro que existe um único rascunho para todos os usuários |

| | |
|---|---|
| **Pós-Condições** | Descartar o rascunho, se necessário |

---

## CT-083: Enviar o rascunho à API após pausa na digitação

| | |
|---|---|
| **ID** | CT-083 |
| **Título** | Enviar o rascunho à API após pausa na digitação |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-019 – Cenário: Envio após pausa na digitação |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto<br>- Navegador com ferramentas de desenvolvedor (aba Rede) disponível |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Digitar um texto no editor | N/A |
| Passo 2 | Parar de digitar por um curto intervalo | N/A |
| Passo 3 | Observar a aba Rede | O rascunho é enviado à API (requisição de rascunho com sucesso) |

| | |
|---|---|
| **Pós-Condições** | Descartar o rascunho gerado |

---

## CT-084: Avisar de forma discreta e tentar novamente quando o autosalvamento falha

| | |
|---|---|
| **ID** | CT-084 |
| **Título** | Avisar de forma discreta e tentar novamente quando o autosalvamento falha |
| **Prioridade** | Média |
| **Rastreabilidade** | US-019 – Cenário: Falha de rede |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto<br>- Rede indisponível (ex.: modo offline nas ferramentas de desenvolvedor) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Digitar um texto no editor e parar de digitar por um curto intervalo | Vê-se um aviso discreto de falha no autosalvamento |
| Passo 2 | Restabelecer a rede e aguardar | O sistema tenta novamente e o rascunho é enviado à API |

| | |
|---|---|
| **Pós-Condições** | Descartar o rascunho gerado |

---

## CT-085: Garantir que o autosalvamento não cria versão nem altera o documento oficial

| | |
|---|---|
| **ID** | CT-085 |
| **Título** | Garantir que o autosalvamento não cria versão nem altera o documento oficial |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-019 – Cenário: Sem efeito no documento oficial |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com conteúdo e histórico de versões conhecidos |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Digitar um texto no editor e aguardar o autosalvamento do rascunho | N/A |
| Passo 2 | Consultar o histórico de versões do documento | Nenhuma versão foi criada |
| Passo 3 | Consultar o documento oficial (por API ou reabrindo-o em outra sessão) | O conteúdo do documento oficial não foi alterado |

| | |
|---|---|
| **Pós-Condições** | Descartar o rascunho gerado |

---

## CT-086: Abrir o diálogo de comentário exibindo a prévia do trecho selecionado

| | |
|---|---|
| **ID** | CT-086 |
| **Título** | Abrir o diálogo de comentário exibindo a prévia do trecho selecionado |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-020 – Cenário: Abrir o diálogo com a prévia |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho do texto | N/A |
| Passo 2 | Clicar em "Comentar seleção" | N/A |
| Passo 3 | Observar o diálogo aberto | O diálogo abre com a prévia do trecho selecionado |

| | |
|---|---|
| **Pós-Condições** | Fechar o diálogo sem enviar o comentário |

---

## CT-087: Orientar a selecionar um trecho antes de comentar

| | |
|---|---|
| **ID** | CT-087 |
| **Título** | Orientar a selecionar um trecho antes de comentar |
| **Prioridade** | Média |
| **Rastreabilidade** | US-020 – Cenário: Sem seleção |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto<br>- Nenhum trecho selecionado |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "Comentar seleção" | N/A |
| Passo 2 | Observar a resposta da aplicação | O app orienta o usuário a selecionar um trecho antes de comentar |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-088: Validar campos opcional e obrigatório e seus limites no diálogo de comentário

| | |
|---|---|
| **ID** | CT-088 |
| **Título** | Validar campos opcional e obrigatório e seus limites no diálogo de comentário |
| **Prioridade** | Média |
| **Rastreabilidade** | US-020 – Cenário: Campos e limites |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho do texto e clicar em "Comentar seleção" | N/A |
| Passo 2 | Deixar o nome em branco, preencher o comentário e enviar | O comentário é criado com o autor "Anônimo" (nome é opcional) |
| Passo 3 | Abrir novo diálogo e informar um nome com 81 caracteres | O campo aceita no máximo 80 caracteres |
| Passo 4 | Deixar o comentário vazio e tentar enviar | O envio é impedido (comentário é obrigatório) |
| Passo 5 | Informar um comentário com 2001 caracteres | O comentário é limitado a 2000 caracteres ou rejeitado por exceder o limite |

| | |
|---|---|
| **Pós-Condições** | Excluir os comentários criados |

---

## CT-089: Guardar trecho, autor, data, texto e estado ao enviar o comentário

| | |
|---|---|
| **ID** | CT-089 |
| **Título** | Guardar trecho, autor, data, texto e estado ao enviar o comentário |
| **Prioridade** | Média |
| **Rastreabilidade** | US-020 – Cenário: Dados guardados |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto<br>- Acesso aos dados do comentário (painel de comentários, API ou banco de dados) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho, clicar em "Comentar seleção", preencher nome e texto e enviar | N/A |
| Passo 2 | Consultar o comentário guardado | São guardados o trecho selecionado, o autor, a data, o texto e o estado (aberto) |

| | |
|---|---|
| **Pós-Condições** | Excluir o comentário criado |

---

## CT-090: Exibir o comentário criado no painel e atualizar a contagem

| | |
|---|---|
| **ID** | CT-090 |
| **Título** | Exibir o comentário criado no painel e atualizar a contagem |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-020 – Cenário: Painel atualizado |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto<br>- Contagem atual de comentários anotada |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho, clicar em "Comentar seleção", preencher o comentário e enviar | N/A |
| Passo 2 | Observar o painel de comentários | O comentário criado aparece no painel; a contagem é atualizada (anterior + 1) |

| | |
|---|---|
| **Pós-Condições** | Excluir o comentário criado |

---

## CT-091: Exibir campos de nome e texto ao clicar em "Responder"

| | |
|---|---|
| **ID** | CT-091 |
| **Título** | Exibir campos de nome e texto ao clicar em "Responder" |
| **Prioridade** | Média |
| **Rastreabilidade** | US-021 – Cenário: Ação de responder |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com um comentário |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "Responder" no comentário | N/A |
| Passo 2 | Observar o formulário exibido | Os campos de nome e de texto da resposta são exibidos |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-092: Exibir as respostas em ordem cronológica abaixo do comentário

| | |
|---|---|
| **ID** | CT-092 |
| **Título** | Exibir as respostas em ordem cronológica abaixo do comentário |
| **Prioridade** | Média |
| **Rastreabilidade** | US-021 – Cenário: Ordem das respostas |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um comentário com várias respostas criadas em momentos distintos |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir o documento e observar o comentário no painel | As respostas aparecem em ordem cronológica (da mais antiga para a mais recente) abaixo do comentário |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-093: Rejeitar resposta vazia

| | |
|---|---|
| **ID** | CT-093 |
| **Título** | Rejeitar resposta vazia |
| **Prioridade** | Média |
| **Rastreabilidade** | US-021 – Cenário: Resposta vazia |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com um comentário |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "Responder" no comentário | N/A |
| Passo 2 | Enviar a resposta sem preencher o texto | A resposta é rejeitada e não é adicionada ao comentário |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-094: Retornar 404 ao responder a comentário inexistente via API

| | |
|---|---|
| **ID** | CT-094 |
| **Título** | Retornar 404 ao responder a comentário inexistente via API |
| **Prioridade** | Média |
| **Rastreabilidade** | US-021 – Cenário: Comentário inexistente |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento com identificador conhecido<br>- Possuir um identificador de comentário em formato válido que não existe |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição de criação de resposta (POST /api/documents/{id}/comments/{commentId}/replies) para o comentário inexistente | A API retorna status 404 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-095: Marcar comentário como resolvido mantendo-o visível

| | |
|---|---|
| **ID** | CT-095 |
| **Título** | Marcar comentário como resolvido mantendo-o visível |
| **Prioridade** | Média |
| **Rastreabilidade** | US-022 – Cenário: Resolver sem apagar |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com um comentário aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Marcar o comentário como resolvido | N/A |
| Passo 2 | Observar o comentário no painel | O comentário continua visível com o rótulo "Resolvido" |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-096: Reabrir comentário resolvido

| | |
|---|---|
| **ID** | CT-096 |
| **Título** | Reabrir comentário resolvido |
| **Prioridade** | Média |
| **Rastreabilidade** | US-022 – Cenário: Reabrir |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com um comentário resolvido |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Reabrir o comentário | N/A |
| Passo 2 | Observar o comentário no painel | O comentário volta ao estado aberto (sem o rótulo "Resolvido") |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-097: Rejeitar valor não booleano para o estado do comentário via API

| | |
|---|---|
| **ID** | CT-097 |
| **Título** | Rejeitar valor não booleano para o estado do comentário via API |
| **Prioridade** | Média |
| **Rastreabilidade** | US-022 – Cenário: Valor não booleano |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um comentário com identificador conhecido |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição de atualização do estado do comentário com o campo de resolução com valor "sim" (texto, não booleano) | A API retorna status 400 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-098: Rolar e destacar o trecho ao clicar no comentário

| | |
|---|---|
| **ID** | CT-098 |
| **Título** | Rolar e destacar o trecho ao clicar no comentário |
| **Prioridade** | Média |
| **Rastreabilidade** | US-023 – Cenário: Ir ao trecho |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento longo com um comentário em um trecho que está fora da área visível<br>- O trecho comentado existe no texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar no comentário no painel | N/A |
| Passo 2 | Observar o editor | O editor rola até o trecho comentado; o trecho é destacado |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-099: Indicar "trecho não encontrado" quando o trecho comentado mudou

| | |
|---|---|
| **ID** | CT-099 |
| **Título** | Indicar "trecho não encontrado" quando o trecho comentado mudou |
| **Prioridade** | Média |
| **Rastreabilidade** | US-023 – Cenário: Trecho alterado ou removido |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um comentário cujo trecho foi alterado ou removido do texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar no comentário no painel | N/A |
| Passo 2 | Observar o comentário | O comentário indica "trecho não encontrado"; o histórico do comentário (texto e respostas) é mantido |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-100: Exibir filtros Todos, Abertos e Resolvidos com contagem

| | |
|---|---|
| **ID** | CT-100 |
| **Título** | Exibir filtros Todos, Abertos e Resolvidos com contagem |
| **Prioridade** | Média |
| **Rastreabilidade** | US-024 – Cenário: Filtros com contagem |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento com comentários abertos e resolvidos |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir o painel de comentários | N/A |
| Passo 2 | Observar os filtros | Os filtros "Todos", "Abertos" e "Resolvidos" são exibidos; cada filtro mostra sua contagem correta |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-101: Manter o filtro "Abertos" ao trocar de documento durante a sessão

| | |
|---|---|
| **ID** | CT-101 |
| **Título** | Manter o filtro "Abertos" ao trocar de documento durante a sessão |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-024 – Cenário: Filtro mantido na sessão |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existem ao menos dois documentos com comentários |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir o primeiro documento e selecionar o filtro "Abertos" no painel de comentários | N/A |
| Passo 2 | Abrir o segundo documento | N/A |
| Passo 3 | Observar o painel de comentários | O filtro "Abertos" continua selecionado |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-102: Fechar o painel de comentários e exibir botão flutuante para reabri-lo

| | |
|---|---|
| **ID** | CT-102 |
| **Título** | Fechar o painel de comentários e exibir botão flutuante para reabri-lo |
| **Prioridade** | Média |
| **Rastreabilidade** | US-025 – Cenário: Fechar e reabrir |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o painel de comentários aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em "×" no painel de comentários | N/A |
| Passo 2 | Observar a tela | O painel fecha; um botão flutuante para reabri-lo é exibido |
| Passo 3 | Clicar no botão flutuante | O painel de comentários é reaberto |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-103: Sobrepor o editor com o painel de comentários em telas pequenas

| | |
|---|---|
| **ID** | CT-103 |
| **Título** | Sobrepor o editor com o painel de comentários em telas pequenas |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-025 – Cenário: Telas pequenas |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto<br>- Tela pequena (janela redimensionada ou emulação de dispositivo móvel) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir o painel de comentários | N/A |
| Passo 2 | Observar o painel | O painel sobrepõe o editor |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-104: Disponibilizar a especificação OpenAPI e o Swagger UI

| | |
|---|---|
| **ID** | CT-104 |
| **Título** | Disponibilizar a especificação OpenAPI e o Swagger UI |
| **Prioridade** | Média |
| **Rastreabilidade** | US-026 – Cenário: Especificação e Swagger UI |
| **Pré-Condições** | - API disponível em ambiente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar "/api/openapi.yaml" | Recebe-se a especificação OpenAPI |
| Passo 2 | Acessar "/api/docs" | O Swagger UI é exibido |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-105: Documentar todos os endpoints existentes no OpenAPI

| | |
|---|---|
| **ID** | CT-105 |
| **Título** | Documentar todos os endpoints existentes no OpenAPI |
| **Prioridade** | Média |
| **Rastreabilidade** | US-026 – Cenário: Cobertura de endpoints |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Lista de endpoints existentes obtida do código ou do README |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir "/api/docs" | N/A |
| Passo 2 | Comparar a lista de endpoints existentes com os endpoints exibidos no Swagger UI | Todos os endpoints existentes estão descritos |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-106: Documentar os modelos Document, Comment, Reply, Draft e Error com exemplos

| | |
|---|---|
| **ID** | CT-106 |
| **Título** | Documentar os modelos Document, Comment, Reply, Draft e Error com exemplos |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-026 – Cenário: Modelos documentados |
| **Pré-Condições** | - API disponível em ambiente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir "/api/docs" e consultar a seção de modelos (schemas) | Os modelos Document, Comment, Reply, Draft e Error estão documentados, cada um com exemplo |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-107: Documentar os códigos 400, 404, 409, 413, 415 e 500 onde se aplicam

| | |
|---|---|
| **ID** | CT-107 |
| **Título** | Documentar os códigos 400, 404, 409, 413, 415 e 500 onde se aplicam |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-026 – Cenário: Códigos de resposta |
| **Pré-Condições** | - API disponível em ambiente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir "/api/docs" e consultar as respostas de cada endpoint | Os códigos 400, 404, 409, 413, 415 e 500 estão documentados nos endpoints onde se aplicam |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-108: Retornar 415 para requisição com corpo que não é application/json

| | |
|---|---|
| **ID** | CT-108 |
| **Título** | Retornar 415 para requisição com corpo que não é application/json |
| **Prioridade** | Média |
| **Rastreabilidade** | US-027 – Cenário: Erros de corpo da requisição (exemplo 1) |
| **Pré-Condições** | - API disponível em ambiente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição POST /api/documents com o cabeçalho Content-Type "text/plain" e o corpo "texto" | A API retorna status 415 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-109: Retornar 400 para requisição com JSON inválido

| | |
|---|---|
| **ID** | CT-109 |
| **Título** | Retornar 400 para requisição com JSON inválido |
| **Prioridade** | Média |
| **Rastreabilidade** | US-027 – Cenário: Erros de corpo da requisição (exemplo 2) |
| **Pré-Condições** | - API disponível em ambiente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição POST /api/documents com Content-Type "application/json" e o corpo malformado "{ title: " | A API retorna status 400 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-110: Retornar 413 para requisição com corpo acima de 1 MB

| | |
|---|---|
| **ID** | CT-110 |
| **Título** | Retornar 413 para requisição com corpo acima de 1 MB |
| **Prioridade** | Média |
| **Rastreabilidade** | US-027 – Cenário: Erros de corpo da requisição (exemplo 3) |
| **Pré-Condições** | - API disponível em ambiente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição POST /api/documents com Content-Type "application/json" e corpo JSON maior que 1 MB | A API retorna status 413 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-111: Padronizar o corpo de erro no formato { "error": "mensagem" }

| | |
|---|---|
| **ID** | CT-111 |
| **Título** | Padronizar o corpo de erro no formato { "error": "mensagem" } |
| **Prioridade** | Média |
| **Rastreabilidade** | US-027 – Cenário: Formato padronizado de erro |
| **Pré-Condições** | - API disponível em ambiente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Provocar um erro na API (ex.: GET /api/documents/{id} com identificador inexistente) | N/A |
| Passo 2 | Observar o corpo da resposta | O corpo tem o formato { "error": "mensagem" } |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-112: Retornar 400 sem erro 500 para título que não é texto

| | |
|---|---|
| **ID** | CT-112 |
| **Título** | Retornar 400 sem erro 500 para título que não é texto |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-027 – Cenário: Título que não é texto |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento com identificador conhecido |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar PUT /api/documents/{id} com "title": 123 | A API retorna status 400 e não ocorre erro 500 |
| Passo 2 | Enviar PATCH /api/documents/{id}/title com "title": 123 | A API retorna status 400 e não ocorre erro 500 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-113: Retornar 400 com mensagem específica para campos de comentário inválidos

| | |
|---|---|
| **ID** | CT-113 |
| **Título** | Retornar 400 com mensagem específica para campos de comentário inválidos |
| **Prioridade** | Média |
| **Rastreabilidade** | US-027 – Cenário: Campos de comentário ausentes ou não textuais |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento com identificador conhecido |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar a criação de comentário sem o campo "selectedText" | A API retorna status 400; a mensagem de erro é específica para o campo "selectedText" |
| Passo 2 | Enviar a criação de comentário com "text" não textual (ex.: 123) | A API retorna status 400; a mensagem de erro é específica para o campo "text" |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-114: Cobrir com teste automatizado cada caso de validação de entrada

| | |
|---|---|
| **ID** | CT-114 |
| **Título** | Cobrir com teste automatizado cada caso de validação de entrada |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-027 – Cenário: Cobertura de testes |
| **Pré-Condições** | - Repositório do projeto disponível em ambiente de teste<br>- Acesso ao repositório e à suíte de testes automatizados |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Listar os casos de validação de entrada descritos na US-027 | N/A |
| Passo 2 | Localizar na suíte automatizada um teste para cada caso | Existe um teste automatizado para cada caso (corpo não JSON, JSON inválido, corpo acima de 1 MB, formato de erro, título não textual, campos de comentário inválidos) |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-115: Editar e excluir comentário e resposta via API

| | |
|---|---|
| **ID** | CT-115 |
| **Título** | Editar e excluir comentário e resposta via API |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-028 – Cenário: Editar e excluir comentário e resposta |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento com um comentário e uma resposta, com identificadores conhecidos |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar a edição do comentário (texto alterado) | A operação é concluída com sucesso |
| Passo 2 | Enviar a edição da resposta (texto alterado) | A operação é concluída com sucesso |
| Passo 3 | Enviar a exclusão da resposta | A operação é concluída com sucesso |
| Passo 4 | Enviar a exclusão do comentário | A operação é concluída com sucesso |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-116: Retornar 404 ao editar ou excluir comentário ou resposta inexistente

| | |
|---|---|
| **ID** | CT-116 |
| **Título** | Retornar 404 ao editar ou excluir comentário ou resposta inexistente |
| **Prioridade** | Média |
| **Rastreabilidade** | US-028 – Cenário: Recursos inexistentes |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento com identificador conhecido<br>- Possuir identificadores de comentário e de resposta em formato válido que não existem |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar a edição de um comentário inexistente | A API retorna status 404 |
| Passo 2 | Enviar a exclusão de um comentário inexistente | A API retorna status 404 |
| Passo 3 | Enviar a edição de uma resposta inexistente | A API retorna status 404 |
| Passo 4 | Enviar a exclusão de uma resposta inexistente | A API retorna status 404 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-117: Documentar no OpenAPI os endpoints de edição e exclusão de comentários e respostas

| | |
|---|---|
| **ID** | CT-117 |
| **Título** | Documentar no OpenAPI os endpoints de edição e exclusão de comentários e respostas |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-028 – Cenário: Documentação |
| **Pré-Condições** | - API disponível em ambiente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir "/api/docs" e localizar os endpoints de edição e exclusão de comentários e respostas | Todos esses endpoints estão documentados no OpenAPI |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-118: Estreitar os painéis laterais em telas de até 1000 px

| | |
|---|---|
| **ID** | CT-118 |
| **Título** | Estreitar os painéis laterais em telas de até 1000 px |
| **Prioridade** | Média |
| **Rastreabilidade** | US-029 – Cenário: Telas de até 1000 px |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com o painel de comentários visível<br>- Largura da tela configurada em 1000 px (janela redimensionada ou emulação de dispositivo) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Observar os painéis laterais (lista de documentos e comentários) | Os painéis laterais ficam mais estreitos do que em telas largas |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-119: Exibir lista de ícones e comentários sobrepostos em telas de até 760 px

| | |
|---|---|
| **ID** | CT-119 |
| **Título** | Exibir lista de ícones e comentários sobrepostos em telas de até 760 px |
| **Prioridade** | Média |
| **Rastreabilidade** | US-029 – Cenário: Telas de até 760 px |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existem documentos com comentários<br>- Largura da tela configurada em 760 px (janela redimensionada ou emulação de dispositivo) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Observar a lista de documentos | A lista vira uma coluna de ícones |
| Passo 2 | Abrir um documento e abrir o painel de comentários | Os comentários viram um painel sobreposto ao editor |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-120: Rolar a barra de ferramentas na horizontal sem quebrar quando não couber

| | |
|---|---|
| **ID** | CT-120 |
| **Título** | Rolar a barra de ferramentas na horizontal sem quebrar quando não couber |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-029 – Cenário: Barra de ferramentas |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto<br>- Largura da tela reduzida de modo que a barra de ferramentas não caiba (ex.: 375 px) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Observar a barra de ferramentas | A barra rola na horizontal sem quebrar linha |
| Passo 2 | Rolar a barra de ferramentas horizontalmente | Todos os botões ficam acessíveis |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-121: Manter todos os controles visíveis e acessíveis em telas pequenas

| | |
|---|---|
| **ID** | CT-121 |
| **Título** | Manter todos os controles visíveis e acessíveis em telas pequenas |
| **Prioridade** | Média |
| **Rastreabilidade** | US-029 – Cenário: Controles acessíveis |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com comentários |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Configurar a largura da tela em 1000 px, 760 px e 375 px, um por vez | N/A |
| Passo 2 | Em cada largura, percorrer todos os controles da interface (barra de ferramentas, lista, painel de comentários, menus) | Nenhum controle fica cortado ou inacessível em nenhuma das larguras |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-122: Fornecer aria-label em botões e campos

| | |
|---|---|
| **ID** | CT-122 |
| **Título** | Fornecer aria-label em botões e campos |
| **Prioridade** | Média |
| **Rastreabilidade** | US-030 – Cenário: Rótulos acessíveis |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Ferramentas de desenvolvedor do navegador disponíveis |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação e inspecionar os botões e campos da interface | Botões e campos possuem "aria-label" |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-123: Exibir foco visível em todos os controles na navegação por teclado

| | |
|---|---|
| **ID** | CT-123 |
| **Título** | Exibir foco visível em todos os controles na navegação por teclado |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-030 – Cenário: Foco visível |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Navegar por todos os controles da interface usando a tecla Tab | Todos os controles exibem foco visível ao receber o foco |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-124: Fechar menu ou diálogo com Esc devolvendo o foco ao gatilho

| | |
|---|---|
| **ID** | CT-124 |
| **Título** | Fechar menu ou diálogo com Esc devolvendo o foco ao gatilho |
| **Prioridade** | Média |
| **Rastreabilidade** | US-030 – Cenário: Menus e diálogos por teclado |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir um menu (ex.: Exportar) pelo teclado | N/A |
| Passo 2 | Pressionar Esc | O menu fecha; o foco retorna ao gatilho |
| Passo 3 | Abrir o diálogo de comentário e pressionar Esc | O diálogo fecha; o foco retorna ao gatilho |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-125: Manter o foco dentro do diálogo de comentário ao navegar por Tab

| | |
|---|---|
| **ID** | CT-125 |
| **Título** | Manter o foco dentro do diálogo de comentário ao navegar por Tab |
| **Prioridade** | Média |
| **Rastreabilidade** | US-030 – Cenário: Foco preso no diálogo de comentário |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com um trecho selecionado<br>- Diálogo de comentário aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Pressionar Tab repetidamente, percorrendo todos os elementos do diálogo e além do último | O foco permanece dentro do diálogo (volta ao primeiro elemento após o último) |

| | |
|---|---|
| **Pós-Condições** | Fechar o diálogo |

---

## CT-126: Garantir contraste mínimo de 4.5:1 nos textos secundários

| | |
|---|---|
| **ID** | CT-126 |
| **Título** | Garantir contraste mínimo de 4.5:1 nos textos secundários |
| **Prioridade** | Média |
| **Rastreabilidade** | US-030 – Cenário: Contraste mínimo |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Ferramenta de medição de contraste disponível (ex.: ferramentas de desenvolvedor ou extensão de acessibilidade) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Medir o contraste dos textos secundários da interface (cinzas claros, legendas, dicas) | Todos os textos secundários têm contraste mínimo de 4.5:1 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-127: Anunciar avisos (toast) para leitores de tela via role="status"

| | |
|---|---|
| **ID** | CT-127 |
| **Título** | Anunciar avisos (toast) para leitores de tela via role="status" |
| **Prioridade** | Média |
| **Rastreabilidade** | US-030 – Cenário: Avisos anunciados |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto<br>- Leitor de tela ou ferramentas de desenvolvedor disponíveis |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Executar uma ação que exiba um aviso (ex.: clicar em "Salvar") | N/A |
| Passo 2 | Inspecionar o elemento do aviso | O aviso possui role="status" e é anunciado pelo leitor de tela |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-128: Exibir mensagem específica em português para falha de rede

| | |
|---|---|
| **ID** | CT-128 |
| **Título** | Exibir mensagem específica em português para falha de rede |
| **Prioridade** | Média |
| **Rastreabilidade** | US-031 – Cenário: Mensagens específicas (exemplo 1) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe ao menos um documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Desativar a rede (modo offline) e clicar em "Salvar" | N/A |
| Passo 2 | Observar a mensagem exibida | Vê-se uma mensagem específica de falha de rede, em português |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-129: Exibir mensagem específica em português para erro 404

| | |
|---|---|
| **ID** | CT-129 |
| **Título** | Exibir mensagem específica em português para erro 404 |
| **Prioridade** | Média |
| **Rastreabilidade** | US-031 – Cenário: Mensagens específicas (exemplo 2) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe ao menos um documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir um documento que foi excluído por outra sessão (ou acessar um documento inexistente) | N/A |
| Passo 2 | Observar a mensagem exibida | Vê-se uma mensagem específica de documento não encontrado, em português |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-130: Exibir mensagem específica em português para erro 409

| | |
|---|---|
| **ID** | CT-130 |
| **Título** | Exibir mensagem específica em português para erro 409 |
| **Prioridade** | Média |
| **Rastreabilidade** | US-031 – Cenário: Mensagens específicas (exemplo 3) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe ao menos um documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Renomear um documento para um título já usado por outro documento | N/A |
| Passo 2 | Observar a mensagem exibida | Vê-se uma mensagem específica de título já existente, em português |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-131: Exibir mensagem específica em português para erro 5xx

| | |
|---|---|
| **ID** | CT-131 |
| **Título** | Exibir mensagem específica em português para erro 5xx |
| **Prioridade** | Média |
| **Rastreabilidade** | US-031 – Cenário: Mensagens específicas (exemplo 4) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe ao menos um documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Forçar uma resposta 5xx na API (ex.: interceptando a requisição nas ferramentas de desenvolvedor) e executar uma ação | N/A |
| Passo 2 | Observar a mensagem exibida | Vê-se uma mensagem específica de erro do servidor, em português |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-132: Exibir estados de carregamento e de lista vazia

| | |
|---|---|
| **ID** | CT-132 |
| **Título** | Exibir estados de carregamento e de lista vazia |
| **Prioridade** | Média |
| **Rastreabilidade** | US-031 – Cenário: Estados de carregamento e vazio |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Possibilidade de limitar a velocidade da rede (throttling) e de ter a base sem documentos |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação com a rede lenta (throttling) | Um estado de carregamento é exibido enquanto os dados são obtidos |
| Passo 2 | Abrir a aplicação com a base sem documentos | Um estado de lista vazia é exibido |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-133: Dar retorno visual a qualquer ação executada

| | |
|---|---|
| **ID** | CT-133 |
| **Título** | Dar retorno visual a qualquer ação executada |
| **Prioridade** | Média |
| **Rastreabilidade** | US-031 – Cenário: Retorno visual |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Executar as ações principais, uma a uma: criar, salvar, renomear, excluir e comentar | Cada ação produz algum retorno visual (aviso, indicador, atualização da interface) |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-134: Executar a ação "salvar o documento" com o atalho Ctrl+S

| | |
|---|---|
| **ID** | CT-134 |
| **Título** | Executar a ação "salvar o documento" com o atalho Ctrl+S |
| **Prioridade** | Média |
| **Rastreabilidade** | US-032 – Cenário: Atalhos disponíveis (exemplo 1) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Alterar o conteúdo do documento antes de pressionar o atalho | N/A |
| Passo 2 | Pressionar "Ctrl+S" | A ação "salvar o documento" é executada |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-135: Executar a ação "abrir a busca do documento" com o atalho Ctrl+F

| | |
|---|---|
| **ID** | CT-135 |
| **Título** | Executar a ação "abrir a busca do documento" com o atalho Ctrl+F |
| **Prioridade** | Média |
| **Rastreabilidade** | US-032 – Cenário: Atalhos disponíveis (exemplo 2) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Pressionar "Ctrl+F" | A ação "abrir a busca do documento" é executada |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-136: Executar a ação "sublinhar o texto selecionado" com o atalho Ctrl+U

| | |
|---|---|
| **ID** | CT-136 |
| **Título** | Executar a ação "sublinhar o texto selecionado" com o atalho Ctrl+U |
| **Prioridade** | Média |
| **Rastreabilidade** | US-032 – Cenário: Atalhos disponíveis (exemplo 3) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Selecionar um trecho de texto antes de pressionar o atalho | N/A |
| Passo 2 | Pressionar "Ctrl+U" | A ação "sublinhar o texto selecionado" é executada |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-137: Exibir o atalho correspondente na dica dos botões

| | |
|---|---|
| **ID** | CT-137 |
| **Título** | Exibir o atalho correspondente na dica dos botões |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-032 – Cenário: Dicas nos botões |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Passar o mouse sobre um botão que possui atalho (ex.: Salvar, Negrito) | A dica exibe o atalho correspondente (ex.: Ctrl+S, Ctrl+B) |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-138: Instalar e iniciar o sistema com npm install e npm start, com porta configurável

| | |
|---|---|
| **ID** | CT-138 |
| **Título** | Instalar e iniciar o sistema com npm install e npm start, com porta configurável |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-033 – Cenário: Execução com Node 20+ |
| **Pré-Condições** | - Ambiente de teste local preparado<br>- Máquina com repositório do projeto e Node 20 ou superior instalado |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Executar "npm install" | Instalação concluída sem erros |
| Passo 2 | Executar "npm start" | O sistema inicia |
| Passo 3 | Interromper o sistema, executar "PORT=4000 npm start" (no PowerShell: $env:PORT=4000; npm start) e acessar a aplicação na porta 4000 | A aplicação responde na porta definida pela variável "PORT" |

| | |
|---|---|
| **Pós-Condições** | Interromper o sistema |

---

## CT-139: Documentar instruções para Windows/PowerShell no README

| | |
|---|---|
| **ID** | CT-139 |
| **Título** | Documentar instruções para Windows/PowerShell no README |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-033 – Cenário: Documentação para Windows |
| **Pré-Condições** | - Repositório do projeto disponível<br>- Acesso ao README do projeto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir o README do projeto e procurar a seção de instalação e execução | O README traz instruções para Windows/PowerShell |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-140: Exibir mensagem clara e encerrar com código diferente de zero em falha de inicialização

| | |
|---|---|
| **ID** | CT-140 |
| **Título** | Exibir mensagem clara e encerrar com código diferente de zero em falha de inicialização |
| **Prioridade** | Média |
| **Rastreabilidade** | US-033 – Cenário: Falha de inicialização |
| **Pré-Condições** | - Ambiente de teste local preparado<br>- Máquina com repositório do projeto e Node 20 ou superior instalado<br>- Forma de provocar falha de inicialização (ex.: porta já em uso) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Provocar uma falha de inicialização e executar "npm start" | É exibida uma mensagem clara sobre a falha |
| Passo 2 | Verificar o código de saída do processo (ex.: "echo $?") | O processo termina com código de saída diferente de zero |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-141: Popular a base com documentos de exemplo na primeira execução

| | |
|---|---|
| **ID** | CT-141 |
| **Título** | Popular a base com documentos de exemplo na primeira execução |
| **Prioridade** | Média |
| **Rastreabilidade** | US-034 – Cenário: Seed na primeira execução |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- A base não possui documentos |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Iniciar a aplicação | N/A |
| Passo 2 | Observar a lista de documentos | A base contém "Bem-vindo.md", "Reunião de equipe.md" e "Lista de tarefas.md" |
| Passo 3 | Abrir "Reunião de equipe.md" e observar o painel de comentários | O documento contém um comentário e uma resposta |
| Passo 4 | Abrir "Lista de tarefas.md" | O documento contém um checklist |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-142: Não executar o seed quando já existem documentos

| | |
|---|---|
| **ID** | CT-142 |
| **Título** | Não executar o seed quando já existem documentos |
| **Prioridade** | Média |
| **Rastreabilidade** | US-034 – Cenário: Seed só em base vazia |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Banco persistente configurado (MONGODB_URI) com documentos já existentes e sem os documentos de exemplo |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Iniciar a aplicação | N/A |
| Passo 2 | Observar a lista de documentos | O seed não é executado: os documentos de exemplo não são adicionados e os documentos existentes permanecem inalterados |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-143: Executar testes de API para as regras de negócio do README

| | |
|---|---|
| **ID** | CT-143 |
| **Título** | Executar testes de API para as regras de negócio do README |
| **Prioridade** | Média |
| **Rastreabilidade** | US-035 – Cenário: Testes de API |
| **Pré-Condições** | - Ambiente de teste local preparado<br>- Máquina com repositório do projeto e Node 20 ou superior instalado |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Executar "npm test" | São executados testes de API para todas as regras de negócio do README, incluindo título único, três versões, rascunho e comentários; a suíte conclui sem falhas |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-144: Cobrir criar, editar, comentar, exportar e recuperar rascunho nos testes de ponta a ponta

| | |
|---|---|
| **ID** | CT-144 |
| **Título** | Cobrir criar, editar, comentar, exportar e recuperar rascunho nos testes de ponta a ponta |
| **Prioridade** | Média |
| **Rastreabilidade** | US-035 – Cenário: Testes de ponta a ponta |
| **Pré-Condições** | - Repositório do projeto disponível<br>- Acesso ao código da suíte de testes de ponta a ponta |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Listar os testes de ponta a ponta existentes | N/A |
| Passo 2 | Verificar a cobertura dos fluxos | Há testes cobrindo criar, editar, comentar, exportar e recuperar rascunho |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-145: Executar a suíte automaticamente em integração contínua a cada alteração

| | |
|---|---|
| **ID** | CT-145 |
| **Título** | Executar a suíte automaticamente em integração contínua a cada alteração |
| **Prioridade** | Média |
| **Rastreabilidade** | US-035 – Cenário: Integração contínua |
| **Pré-Condições** | - Repositório do projeto disponível<br>- Repositório com pipeline de integração contínua configurado |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma alteração ao repositório (commit/push ou pull request) | N/A |
| Passo 2 | Observar o pipeline de integração contínua | A suíte de testes roda automaticamente |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-146: Responder 200 na rota de saúde quando aplicação e banco respondem

| | |
|---|---|
| **ID** | CT-146 |
| **Título** | Responder 200 na rota de saúde quando aplicação e banco respondem |
| **Prioridade** | Média |
| **Rastreabilidade** | US-036 – Cenário: Rota de saúde |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Aplicação e banco de dados em funcionamento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição GET /api/health | A API retorna status 200 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-147: Registrar erros 5xx com rota, método e identificador de requisição

| | |
|---|---|
| **ID** | CT-147 |
| **Título** | Registrar erros 5xx com rota, método e identificador de requisição |
| **Prioridade** | Média |
| **Rastreabilidade** | US-036 – Cenário: Registro de erros 5xx |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Acesso aos logs da aplicação<br>- Forma de provocar um erro 5xx (ex.: falha forçada em ambiente de teste) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Provocar um erro 5xx na API | A API retorna uma resposta 5xx |
| Passo 2 | Consultar os logs da aplicação | O erro é registrado com rota, método e identificador de requisição |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-148: Usar o banco informado por MONGODB_URI

| | |
|---|---|
| **ID** | CT-148 |
| **Título** | Usar o banco informado por MONGODB_URI |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-037 – Cenário: Banco persistente |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Variável "MONGODB_URI" definida apontando para um MongoDB persistente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Iniciar a aplicação | N/A |
| Passo 2 | Criar um documento | N/A |
| Passo 3 | Reiniciar a aplicação | N/A |
| Passo 4 | Observar a lista de documentos e consultar o banco informado | Ela usa o banco informado: o documento criado permanece após a reinicialização e está presente no banco |

| | |
|---|---|
| **Pós-Condições** | Excluir o documento criado |

---

## CT-149: Manter o modo em memória sem MONGODB_URI

| | |
|---|---|
| **ID** | CT-149 |
| **Título** | Manter o modo em memória sem MONGODB_URI |
| **Prioridade** | Média |
| **Rastreabilidade** | US-037 – Cenário: Modo demonstração |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Variável "MONGODB_URI" não definida |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Iniciar a aplicação | A aplicação inicia em modo em memória (demonstração) |
| Passo 2 | Criar um documento e reiniciar a aplicação | N/A |
| Passo 3 | Observar a lista de documentos | O documento criado não existe mais (dados em memória) |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-150: Não duplicar o seed quando o banco já está populado

| | |
|---|---|
| **ID** | CT-150 |
| **Título** | Não duplicar o seed quando o banco já está populado |
| **Prioridade** | Média |
| **Rastreabilidade** | US-037 – Cenário: Seed sem duplicação |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Banco persistente já populado com os documentos de exemplo |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Iniciar a aplicação | N/A |
| Passo 2 | Observar a lista de documentos | O seed não duplica dados: cada documento de exemplo aparece uma única vez |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-151: Documentar a configuração de persistência no README

| | |
|---|---|
| **ID** | CT-151 |
| **Título** | Documentar a configuração de persistência no README |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-037 – Cenário: Documentação |
| **Pré-Condições** | - Repositório do projeto disponível<br>- Acesso ao README do projeto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir o README e procurar a configuração de MongoDB persistente | O README documenta a configuração (variável "MONGODB_URI" e modo demonstração) |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-152: Obter o nome do autor da conta ao entrar por e-mail ou SSO

| | |
|---|---|
| **ID** | CT-152 |
| **Título** | Obter o nome do autor da conta ao entrar por e-mail ou SSO |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-038 – Cenário: Login |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe uma conta de usuário válida (e-mail ou SSO)<br>- Existe um documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Entrar na aplicação por e-mail ou SSO | N/A |
| Passo 2 | Abrir o diálogo de comentário e criar um comentário | O nome do autor vem da conta; não há campo livre para informar o nome |

| | |
|---|---|
| **Pós-Condições** | Excluir o comentário criado |

---

## CT-153: Conceder acesso somente leitura a visitante não autenticado

| | |
|---|---|
| **ID** | CT-153 |
| **Título** | Conceder acesso somente leitura a visitante não autenticado |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-038 – Cenário: Visitante não autenticado |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Acesso de visitantes habilitado na configuração<br>- Existe um documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação sem fazer login e abrir um documento | O documento é exibido |
| Passo 2 | Tentar editar e salvar o documento | O visitante tem acesso somente leitura: a edição e o salvamento não são permitidos |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-154: Negar edição e exclusão de comentário de outro autor

| | |
|---|---|
| **ID** | CT-154 |
| **Título** | Negar edição e exclusão de comentário de outro autor |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-038 – Cenário: Edição e exclusão de comentários |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um comentário criado pelo usuário A<br>- Existe um usuário B autenticado, diferente de A |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Entrar como usuário B e tentar editar o comentário do usuário A | A ação é negada |
| Passo 2 | Tentar excluir o comentário do usuário A | A ação é negada |
| Passo 3 | Entrar como usuário A e editar e excluir o próprio comentário | O autor do comentário consegue editá-lo e excluí-lo |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-155: Permitir ao papel "leitor" apenas: ver

| | |
|---|---|
| **ID** | CT-155 |
| **Título** | Permitir ao papel "leitor" apenas: ver |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-039 – Cenário: Papéis (exemplo 1) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento<br>- Existe um usuário com o papel "leitor" atribuído a esse documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Entrar com o usuário com papel "leitor" | N/A |
| Passo 2 | Abrir o documento | O usuário consegue ver o documento |
| Passo 3 | Tentar comentar | A ação é negada |
| Passo 4 | Tentar editar | A ação é negada |

| | |
|---|---|
| **Pós-Condições** | Excluir comentários ou restaurar o conteúdo alterado durante o teste |

---

## CT-156: Permitir ao papel "comentarista" apenas: ver e comentar

| | |
|---|---|
| **ID** | CT-156 |
| **Título** | Permitir ao papel "comentarista" apenas: ver e comentar |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-039 – Cenário: Papéis (exemplo 2) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento<br>- Existe um usuário com o papel "comentarista" atribuído a esse documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Entrar com o usuário com papel "comentarista" | N/A |
| Passo 2 | Abrir o documento | O usuário consegue ver o documento |
| Passo 3 | Criar um comentário | O comentário é criado |
| Passo 4 | Tentar editar o conteúdo do documento | A ação é negada |

| | |
|---|---|
| **Pós-Condições** | Excluir comentários ou restaurar o conteúdo alterado durante o teste |

---

## CT-157: Permitir ao papel "editor" apenas: ver, comentar e editar

| | |
|---|---|
| **ID** | CT-157 |
| **Título** | Permitir ao papel "editor" apenas: ver, comentar e editar |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-039 – Cenário: Papéis (exemplo 3) |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento<br>- Existe um usuário com o papel "editor" atribuído a esse documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Entrar com o usuário com papel "editor" | N/A |
| Passo 2 | Abrir o documento | O usuário consegue ver o documento |
| Passo 3 | Criar um comentário | O comentário é criado |
| Passo 4 | Editar e salvar o conteúdo do documento | A edição é salva com sucesso |

| | |
|---|---|
| **Pós-Condições** | Excluir comentários ou restaurar o conteúdo alterado durante o teste |

---

## CT-158: Respeitar o papel atribuído ao acessar o link de compartilhamento

| | |
|---|---|
| **ID** | CT-158 |
| **Título** | Respeitar o papel atribuído ao acessar o link de compartilhamento |
| **Prioridade** | Média |
| **Rastreabilidade** | US-039 – Cenário: Link de compartilhamento |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento com link de compartilhamento gerado e papel atribuído ao link (ex.: "leitor") |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Acessar o link de compartilhamento | O documento é aberto |
| Passo 2 | Tentar executar uma ação acima do papel atribuído (ex.: editar) | O acesso respeita o papel atribuído: a ação é negada |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-159: Retornar 403 com mensagem clara ao agir sem permissão

| | |
|---|---|
| **ID** | CT-159 |
| **Título** | Retornar 403 com mensagem clara ao agir sem permissão |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-039 – Cenário: Acesso negado |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento<br>- Usuário sem permissão de edição nesse documento |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição de edição do documento (PUT /api/documents/{id}) com o usuário sem permissão | A API retorna status 403; a mensagem de erro é clara |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-160: Rejeitar salvamento baseado em revisão desatualizada

| | |
|---|---|
| **ID** | CT-160 |
| **Título** | Rejeitar salvamento baseado em revisão desatualizada |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-040 – Cenário: Controle de versão otimista |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Existe um documento na revisão A<br>- Duas sessões de usuário disponíveis |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Na sessão 1, obter o documento (revisão A: updatedAt ou número de revisão) | N/A |
| Passo 2 | Na sessão 2, alterar e salvar o documento (revisão B) | N/A |
| Passo 3 | Na sessão 1, tentar salvar o documento com base na revisão A | A API retorna status 409 |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-161: Oferecer opções de resolução quando ocorre conflito ao salvar

| | |
|---|---|
| **ID** | CT-161 |
| **Título** | Oferecer opções de resolução quando ocorre conflito ao salvar |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-040 – Cenário: Resolução do conflito |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto em duas sessões<br>- Uma sessão já salvou uma alteração, gerando conflito na outra |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Na sessão desatualizada, alterar o conteúdo e clicar em "Salvar" | N/A |
| Passo 2 | Observar a interface | O front-end oferece as opções "ver diferenças", "manter a minha" e "usar a mais recente" |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-162: Documentar que hoje o último a salvar vence sem aviso

| | |
|---|---|
| **ID** | CT-162 |
| **Título** | Documentar que hoje o último a salvar vence sem aviso |
| **Prioridade** | Média |
| **Rastreabilidade** | US-040 – Cenário: Situação atual |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto em duas sessões |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Na sessão 1, alterar o conteúdo e salvar | N/A |
| Passo 2 | Na sessão 2, alterar o conteúdo e salvar | N/A |
| Passo 3 | Recarregar o documento | Hoje o último a salvar vence sem aviso: prevalece o conteúdo da sessão 2 e nenhum aviso de conflito é exibido |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-163: Sincronizar em segundos alterações simultâneas sem sobrescrever

| | |
|---|---|
| **ID** | CT-163 |
| **Título** | Sincronizar em segundos alterações simultâneas sem sobrescrever |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-041 – Cenário: Alterações simultâneas |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento<br>- Duas ou mais sessões de usuário disponíveis |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir o mesmo documento nas duas sessões | N/A |
| Passo 2 | Em cada sessão, digitar um texto diferente em pontos distintos do documento | N/A |
| Passo 3 | Observar o documento em ambas as sessões | As alterações aparecem para todas as pessoas em segundos; nenhuma sobrescreve a outra |

| | |
|---|---|
| **Pós-Condições** | Descartar as alterações do documento |

---

## CT-164: Exibir indicadores de presença e cursores dos outros usuários

| | |
|---|---|
| **ID** | CT-164 |
| **Título** | Exibir indicadores de presença e cursores dos outros usuários |
| **Prioridade** | Média |
| **Rastreabilidade** | US-041 – Cenário: Presença |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento<br>- Duas ou mais sessões de usuário disponíveis |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir o mesmo documento nas duas sessões | N/A |
| Passo 2 | Observar os indicadores de presença e mover o cursor em uma das sessões | Indicadores de presença mostram quem está no documento; os cursores uns dos outros são visíveis |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-165: Retornar 429 ao exceder o limite de requisições de escrita

| | |
|---|---|
| **ID** | CT-165 |
| **Título** | Retornar 429 ao exceder o limite de requisições de escrita |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-042 – Cenário: Limite de requisições |
| **Pré-Condições** | - API disponível em ambiente de teste<br>- Limite de requisições de escrita conhecido (conforme configuração) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar requisições de escrita (ex.: POST /api/documents) a partir de um mesmo IP até exceder o limite | N/A |
| Passo 2 | Enviar uma nova requisição de escrita | A API retorna status 429 |

| | |
|---|---|
| **Pós-Condições** | Aguardar a janela do limite expirar e excluir os documentos criados |

---

## CT-166: Sanitizar HTML malicioso presente no Markdown ao renderizar

| | |
|---|---|
| **ID** | CT-166 |
| **Título** | Sanitizar HTML malicioso presente no Markdown ao renderizar |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-042 – Cenário: Sanitização de HTML |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento cujo Markdown contém HTML malicioso (ex.: <script>alert(1)</script> e <img src=x onerror=alert(1)>) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir o documento | N/A |
| Passo 2 | Observar a renderização e o DOM do documento | O HTML resultante é sanitizado: nenhum script é executado e os elementos maliciosos são removidos ou neutralizados |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-167: Exibir comentário com marcação HTML como texto, nunca como HTML

| | |
|---|---|
| **ID** | CT-167 |
| **Título** | Exibir comentário com marcação HTML como texto, nunca como HTML |
| **Prioridade** | Alta |
| **Rastreabilidade** | US-042 – Cenário: Comentários como texto |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Existe um documento aberto com texto |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Criar um comentário com o texto "<b>negrito</b><img src=x onerror=alert(1)>" | N/A |
| Passo 2 | Observar o comentário no painel | A marcação aparece como texto literal, nunca interpretada como HTML; nenhum script é executado |

| | |
|---|---|
| **Pós-Condições** | Excluir o comentário criado |

---

## CT-168: Incluir cabeçalhos CSP e X-Content-Type-Options nas respostas

| | |
|---|---|
| **ID** | CT-168 |
| **Título** | Incluir cabeçalhos CSP e X-Content-Type-Options nas respostas |
| **Prioridade** | Média |
| **Rastreabilidade** | US-042 – Cenário: Cabeçalhos de segurança |
| **Pré-Condições** | - API disponível em ambiente de teste |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Enviar uma requisição à aplicação e inspecionar os cabeçalhos da resposta | A resposta traz Content-Security-Policy e X-Content-Type-Options (nosniff) configurados |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-169: Aplicar limite de tamanho de título e de quantidade de comentários por documento

| | |
|---|---|
| **ID** | CT-169 |
| **Título** | Aplicar limite de tamanho de título e de quantidade de comentários por documento |
| **Prioridade** | Média |
| **Rastreabilidade** | US-042 – Cenário: Limites de tamanho e quantidade |
| **Pré-Condições** | - Aplicação disponível em ambiente de teste<br>- Limites de tamanho de título e de quantidade de comentários conhecidos (conforme configuração) |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Tentar salvar um documento com título acima do limite de tamanho | O título é rejeitado |
| Passo 2 | Criar comentários em um mesmo documento até exceder o limite de quantidade | Há limite de quantidade de comentários por documento: o comentário excedente é rejeitado |

| | |
|---|---|
| **Pós-Condições** | Excluir os comentários criados |

---
