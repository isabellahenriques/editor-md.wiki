**Modelagem, Documentação e Execução de Testes**

Com Júlio de Lima

# Relatório de Sessão - API REST (heurística VADER)

Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)

| **Data e Hora do Início** | **Nome do Testador** | **Módulo** |
| --- | --- | --- |
| 22 de novembro de 2026 | Isabella Henriques | API REST (heurística VADER) |

**Test Charter:**

*Explore* a API REST pública (`/api/documents`, comentários, respostas e `/api/draft`)

*Com* a heurística VADER (Verbos HTTP, Autenticação, Dados, Erros e Respostas)

*Para descobrir* se os verbos aceitos e recusados batem com o contrato;


**Tamanho da Sessão:**
45 minutos de exploração + 15 minutos de relatório

**Notas\*:**

- (I) Foram exercitados os verbos GET, POST, PUT, PATCH e DELETE em documentos, comentários, respostas e rascunhos; os fluxos válidos retornaram os status e dados esperados.

- (I) A variação de dados cobriu acentos, conteúdo vazio, título padrão, duplicidade, tipos inválidos e corpo acima de 1 MB. Os erros de validação retornaram mensagens JSON explicativas com status 400, 404, 409, 413 e 415.

- (I) A API aceitou requisições sem credenciais e com um token Bearer fictício; isso corresponde ao comportamento público documentado, sem autenticação.

- (R) `DELETE` e `PUT` em `/api/documents` retornaram 404 com HTML padrão (`Cannot DELETE/PUT`) em vez de 405 com JSON e cabeçalho `Allow: GET, POST`. Os dois casos reproduziram o DEF-001.

- (I) Em 10 chamadas GET sequenciais à listagem, a latência foi de 2,6 ms a 3,9 ms, com média de 3,1 ms, abaixo do limite de 1000 ms. A medição é local e não representa teste de carga concorrente.

- (I) Foi executada uma bateria de testes variando os verbos GET, POST, PUT, PATCH, DELETE, HEAD e OPTIONS em oito formatos de rota: documentos, documento por ID, título, comentários, respostas, estado do comentário, rascunho. Os verbos documentados retornaram os status esperados; HEAD funcionou nas rotas GET.

- (R) Nas combinações de rota e verbo não suportadas, a API respondeu 404 com `text/html` e `Cannot <verbo> <rota>`, sem 405 nem cabeçalho `Allow`. Isso amplia a reprodução do DEF-001 para além de `/api/documents`.

- (R) OPTIONS retornou 200, mas nas rotas somente POST ou PATCH o cabeçalho `Allow` também anunciou GET e HEAD (por exemplo, comentários e título), embora as chamadas GET correspondentes retornem 404.

*(\*) Podem ser (I)nformações ou (R)iscos.*

**Defeitos:**

- DEF-001 — Métodos HTTP não permitidos em `/api/documents` retornam 404 HTML em vez de 405 JSON (Aberto)

**Perguntas:**

- Quando uma rota recebe um verbo HTTP não suportado, a API deve retornar 405 com uma mensagem JSON e um cabeçalho `Allow` contendo apenas os verbos aceitos?

---

Material extraído do curso Modelagem, Documentação e Execução de Testes
com Júlio de Lima. Saiba mais em www.juliodelima.com.br.
