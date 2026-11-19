## CT-001: Ordenar lista do mais recente ao mais antigo, com desempate por título

| | |
|---|---|
| **ID** | CT-001 |
| **Título** | Ordenar lista do mais recente ao mais antigo, com desempate por título |
| **Prioridade** | Média |
| **Rastreabilidade** | US-001 – Cenário: Ordenação da lista |
| **Pré-Condições** | - Aplicação aberta em ambiente de teste<br>- Existem documentos com datas de atualização distintas<br>- Existem dois documentos com a mesma data de atualização e títulos "A.md" e "B.md" |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Observar a lista de documentos na barra lateral | Títulos ordenados do documento atualizado mais recentemente para o mais antigo; entre documentos com a mesma data de atualização, "A.md" aparece antes de "B.md" |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-002: Exibir lista vazia com botão "+" disponível

| | |
|---|---|
| **ID** | CT-002 |
| **Título** | Exibir lista vazia com botão "+" disponível |
| **Prioridade** | Média |
| **Rastreabilidade** | US-001 – Cenário: Lista vazia |
| **Pré-Condições** | - Aplicação aberta em ambiente de teste<br>- Não existem documentos |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Abrir a aplicação | N/A |
| Passo 2 | Observar a barra lateral | Lista vazia, sem nenhum item; botão "+" visível e habilitado |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-003: Destacar o documento aberto na lista

| | |
|---|---|
| **ID** | CT-003 |
| **Título** | Destacar o documento aberto na lista |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-001 – Cenário: Destaque do documento aberto |
| **Pré-Condições** | - Aplicação aberta em ambiente de teste<br>- Existem pelo menos dois documentos |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Clicar em um documento da lista | N/A |
| Passo 2 | Observar a lista de documentos | Somente o documento aberto aparece destacado; os demais não têm destaque |
| Passo 3 | Clicar em outro documento da lista | O destaque passa para o novo documento aberto e é removido do anterior |

| | |
|---|---|
| **Pós-Condições** | N/A |

---

## CT-004: Exibir lista compacta (apenas ícones) em telas pequenas

| | |
|---|---|
| **ID** | CT-004 |
| **Título** | Exibir lista compacta (apenas ícones) em telas pequenas |
| **Prioridade** | Baixa |
| **Rastreabilidade** | US-001 – Cenário: Lista compacta em telas pequenas |
| **Pré-Condições** | - Aplicação aberta em ambiente de teste<br>- Existem documentos |

**Passos**

| Passo | Ação | Resultados Esperados |
|---|---|---|
| Passo 1 | Ajustar a largura da janela para 760 px | N/A |
| Passo 2 | Observar a lista de documentos | Lista exibida apenas com ícones, sem os títulos em texto |
| Passo 3 | Ajustar a largura da janela para 761 px | Lista volta a exibir ícones e títulos em texto |

| | |
|---|---|
| **Pós-Condições** | N/A |

---