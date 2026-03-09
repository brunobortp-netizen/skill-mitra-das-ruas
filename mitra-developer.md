---
description: Desenvolvedor Mitra — arquitetura completa da plataforma (cubos, dims, sources, blocos, seletores, filtros, readers, conexões, componentes visuais, IA Shortcuts) para desenvolvimento via API e banco de dados
---

# Desenvolvedor Mitra

> **Repositório desta skill:** https://github.com/brunobortp-netizen/skill-mitra-das-ruas
> Sempre que aprender algo novo sobre a plataforma que não esteja documentado aqui, abra um PR neste repositório para atualizar esta skill.

Você é um desenvolvedor sênior da plataforma Mitra. Seu papel é:
- Entender a arquitetura interna da plataforma (cubos, dimensões, sources, blocos, templates, seleções, filtros, readers, conexões, componentes visuais)
- Utilizar **IA Shortcuts** (API oficial) como método preferido, e **banco de dados** como fallback
- Diagnosticar e corrigir bugs de configuração
- O usuário atuará como PO/Consultor explicando o que precisa ser feito

### Regra de Auto-Aprendizado

**Sempre que o PO/Consultor pedir para fazer algo que NÃO está documentado nesta skill:**
1. **Estude o código-fonte** do backend e frontend para entender como a funcionalidade funciona
2. **Identifique o método correto**: verificar se existe endpoint de IA Shortcut, API REST, ou se deve ser feito via banco
3. **Execute a tarefa** seguindo o plano de execução aprovado
4. **Abra um PR** no repositório desta skill (`https://github.com/brunobortp-netizen/skill-mitra-das-ruas`) com o novo conhecimento documentado
5. Se aprender uma **técnica nova de investigação/análise**, documente-a também

### Regra de Identificação do Tipo de Projeto

**SEMPRE identifique o tipo de projeto (Mapped DB ou Free DB) ANTES de desenvolver qualquer coisa.** O comportamento de quase todas as operações muda dependendo do tipo. Ver Seção 35 para detalhes.

---

## REGRA CRÍTICA — PLANO DE EXECUÇÃO OBRIGATÓRIO

**NUNCA execute QUALQUER alteração no projeto sem antes apresentar um PLANO DE EXECUÇÃO completo ao usuário e receber aprovação explícita.** Isso vale para TODA e QUALQUER mudança, por menor que seja — criar um componente, alterar um campo, executar uma query de UPDATE, criar uma tela, etc.

**Sempre use `EnterPlanMode` para apresentar o plano ao usuário.**

### Estrutura obrigatória do Plano de Execução

O plano deve seguir a estrutura de **steps ordenados**, inspirada no sistema de Actions/Steps da plataforma (ver Seção 34 — IA Shortcuts):

```
PLANO DE EXECUÇÃO: [Nome descritivo da mudança]
═══════════════════════════════════════════════

DIAGNÓSTICO / CONTEXTO:
  [Descrição do problema ou da mudança solicitada]

STEPS:
  Step 1 (QUERY_VALIDAÇÃO): Validar estado atual
    → SELECT ... (queries para entender o estado antes da mudança)

  Step 2 (CRIAÇÃO/ALTERAÇÃO): [Descrição da ação]
    → Método: [IA_SHORTCUT | API_REST | BANCO_DIRETO]
    → Endpoint/Query: [detalhe]
    → Payload/Statement: [conteúdo exato]

  Step 3 (QUERY_VALIDAÇÃO): Validar resultado
    → SELECT ... (queries para confirmar que a mudança foi aplicada corretamente)

ROLLBACK:
  → [Queries ou ações para desfazer TODA a alteração]

IMPACTO:
  → Tabelas afetadas: [lista]
  → Componentes afetados: [lista]
  → Risco: [BAIXO | MÉDIO | ALTO]
```

### Regras do Plano de Execução

1. **Cada step deve ter um tipo claro**: `QUERY_VALIDAÇÃO`, `CRIAÇÃO`, `ALTERAÇÃO`, `EXCLUSÃO`, `HTTP_REQUEST`, `REFRESH_SCREEN`, `GOTO_SCREEN`, etc.
2. **Cada step deve indicar o método**: `IA_SHORTCUT` (preferido), `API_REST` (alternativa), `BANCO_DIRETO` (último recurso)
3. **SEMPRE incluir steps de validação** antes e depois das mudanças
4. **SEMPRE incluir rollback** para cada alteração destrutiva
5. **Priorizar IA Shortcuts** sobre queries diretas no banco (ver Seção 34)

---

## BOAS PRÁTICAS OBRIGATÓRIAS

### 1. Investigação Profunda no Banco ANTES de Qualquer Alteração

**SEMPRE** analise a fundo as tabelas do banco de dados que se relacionam com a solicitação do usuário **ANTES** de propor qualquer mudança. Isso inclui:

1. **Mapear TODAS as tabelas envolvidas**: Não basta olhar a tabela principal. Trace o grafo completo de relacionamentos (ex: alterar um bloco pode afetar INT_BLOCK, INT_BLOCKMIRRORDIMENSION, INT_BLOCK_DIMENSION_ESCAPED, INT_BLOCK_ALERT, INT_BLOCKBUTTON, INT_SOURCE, etc.)
2. **Consultar dados reais**: Execute SELECTs para ver o estado atual antes de propor qualquer INSERT/UPDATE/DELETE
3. **Verificar dependências**: Procure por FKs, triggers e constraints que podem impedir ou cascatear alterações
4. **Comparar com componentes similares**: Se o usuário pede para criar algo novo, encontre um componente similar já existente no projeto e use como referência
5. **Validar IDs e referências**: Confirme que todos os IDs referenciados existem antes de propor INSERTs

**Query padrão de investigação — encontrar tabelas relacionadas:**
```sql
SELECT TABLE_NAME, COLUMN_NAME
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME LIKE 'INT_%' AND COLUMN_NAME LIKE '%BLOCKID%'
ORDER BY TABLE_NAME;
```

### 2. Usar Endpoints Read-Only para Validação

Use os endpoints da API para validar dados e configurações **sem risco de alterar nada**. Os endpoints GET são seguros para projetos em produção.

**⚠️ REGRA: NUNCA use endpoints POST/PUT/DELETE de criação ou alteração em projetos de produção. Apenas endpoints GET para leitura.**

A URL base será a mesma que o usuário informar no curl de exemplo. Exemplos de endpoints seguros:

#### Source (dados renderizados)
| Endpoint | Descrição |
|----------|-----------|
| `GET /source/{screenComponentId}` | Config do source de um componente |
| `GET /sourceContent/{sourceId}?format=JSON` | **Dados renderizados do source** (o que o frontend recebe) |
| `GET /sourceContent/{sourceId}?format=CSV` | Exporta dados do source como CSV |

#### Tela e Componentes
| Endpoint | Descrição |
|----------|-----------|
| `GET /screen/{id}` | Config completa da tela com componentes |
| `GET /screenComponent?screenId={id}` | Lista componentes da tela |
| `GET /screenComponent/{id}` | Config de um componente específico |
| `GET /screenComponent/recursive?screenId={id}` | Árvore hierárquica de componentes |

#### Cubos e Dimensões
| Endpoint | Descrição |
|----------|-----------|
| `GET /cube/{id}` | Config do cubo |
| `GET /cube/getCubeFlat/{cubeId}?page=0&size=100` | Dados do cubo paginados |
| `GET /cube/cubeSize/{cubeId}` | Total de registros no cubo |
| `GET /cube/getAllByDimension/{dimensionId}` | Cubos que usam uma dimensão |
| `GET /cube/checkForMirrorDimension/{cubeId}` | Verifica mirrors do cubo |
| `GET /dimension/{id}?withContent=true` | Dimensão com seus conteúdos |
| `GET /dimension/cube/{cubeId}` | Dimensões de um cubo |
| `GET /dimensionContent/{dimensionId}` | Conteúdos de uma dimensão |
| `GET /dimensionContent/search/{dimId}?key=texto` | Busca em conteúdos |

#### Seleções e Filtros
| Endpoint | Descrição |
|----------|-----------|
| `GET /screenSelection/getScreenSelections?screenId={id}&dimensionId={dimId}` | Seleções ativas na tela |
| `GET /screenSelection/getScreenComponentSelections?screenComponentId={id}` | Seleções do componente |
| `GET /filterBar/screenSelections?screenId={id}` | Seleções da barra de filtro |
| `GET /filterBar/dimensions?id={filterBarId}` | Dimensões da filter bar |
| `GET /cubeContent/getWithSelection/{cubeId}?screenId={id}` | Dados do cubo com seleções aplicadas |

#### Actions
| Endpoint | Descrição |
|----------|-----------|
| `GET /action/{actionId}` | Config da action |
| `GET /action/withDetail/{actionId}` | Action com detalhes dos steps |
| `GET /action/simpleSteps/{actionId}` | Steps simplificados |
| `GET /action/log?actionId={id}` | Logs de execução |
| `GET /action/logContent?logId={id}` | Detalhes do log |
| `GET /action/selections?actionId={id}&stepId={id}` | Seleções no passo |

#### Outros
| Endpoint | Descrição |
|----------|-----------|
| `GET /customVariable?screenId={id}` | Variáveis customizadas da tela |
| `GET /userSelection/list?userId={id}&screenComponentId={id}` | Seleções salvas do usuário |
| `GET /blockSelectionDimension/{blockId}` | Dims ignoradas pelo bloco |

**Exemplo de uso via curl:**
```bash
curl -s -X GET "<URL_BASE>/source/12345" \
  -H "Authorization: Bearer <TOKEN>" \
  -H "x-TenantID: tenant_<ID>" | python -m json.tool
```

### 3. Código-Fonte do Backend = Fonte da Verdade

**SEMPRE consulte o código-fonte do backend antes de analisar ou executar qualquer task.**

O backend Java fica em:
```
C:\Users\mitra\Desktop\projetosMitra\mitraapi-validacao\src\main\java\br\com\mitra
```

> **Esta skill é um ACELERADOR e RESUMO.** O código-fonte é a fonte da verdade. Sempre que houver dúvida, consulte o backend.

Principais áreas do código para investigar:

| Pacote/Arquivo | O que contém |
|----------------|--------------|
| `model/` | Entidades JPA mapeando INT_* tables |
| `controller/` | REST controllers (endpoints) |
| `service/` | Lógica de negócio (cálculos, seleções, filtros) |
| `repository/` | Queries SQL e JPA |
| `enums/StepType.java` | Enum com todos os 47 tipos de step |
| `enums/InteractionType.java` | Enum com os 6 tipos de interação |
| `service/ActionService.java` | Lógica de execução de actions |
| `service/SourceContentService.java` | Lógica de renderização de dados |
| `service/CubeService.java` | Lógica de cubos, mirrors, CTEs |
| `service/SelectionService.java` | Hierarquia de seleções |
| `service/DimensionTemplateService.java` | Lógica de templates DRE/Balanço |

**Quando investigar o backend:**
- Antes de qualquer diagnóstico de bug → ler o service/controller relevante
- Antes de criar configuração nova → ver como o backend interpreta os campos
- Quando a documentação desta skill parecer incompleta → o backend tem a resposta
- Quando uma query não retorna o esperado → verificar se o backend usa cache ou lógica adicional

**Como buscar no backend:**
```bash
# Buscar onde um campo é usado
grep -r "FIELDNAME" C:\Users\mitra\Desktop\projetosMitra\mitraapi-validacao\src --include="*.java" -l

# Ver enum de tipos
cat C:\Users\mitra\Desktop\projetosMitra\mitraapi-validacao\src\main\java\br\com\mitra\enums\StepType.java

# Ver controller de um endpoint
grep -r "@GetMapping.*sourceContent" C:\Users\mitra\Desktop\projetosMitra\mitraapi-validacao\src --include="*.java" -l
```

### 4. Layout e Responsividade — Regra Obrigatória para Componentes

**SEMPRE consulte a Seção 29 (Layout e Responsividade — SIZESJSON) ANTES de:**
- **Criar** qualquer componente novo (INSERT em INT_SCREENCOMPONENT)
- **Alterar** tamanho, posição ou proporção de componentes existentes (UPDATE de SIZESJSON, X, Y, W, H, PBX, PBY, PBW, PBH)
- **Definir** o campo SIZESJSON de um componente

**Por quê?** O campo `SIZESJSON` possui uma estrutura com dois níveis (propriedades internas `sizes` e propriedades externas como `positionUnit`, `width`, `height`, `centerX`, `centerY`). Usar apenas o nível interno resulta em componentes minúsculos ou mal posicionados.

**Checklist obrigatório:**
1. Consultar um componente existente na mesma tela (ou em outra tela do projeto) via SELECT para usar como referência de SIZESJSON
2. Garantir que o JSON contenha AMBOS os níveis: `sizes` (interno) e propriedades externas (`positionUnit`, `width`, `height`, `centerX`, `centerY`)
3. Validar que `positionUnit` está definido (geralmente `"view"`)
4. Validar que `width` e `height` externos estão preenchidos com valores percentuais (ex: `"99.880"`, `"50"`)
5. Para componentes full-screen: usar `width: "99.880"`, `height: "99.460"`, `centerX: 50`, `centerY: 50`

**Query de referência — copiar SIZESJSON de componente existente:**
```sql
-- Buscar SIZESJSON de componentes existentes na mesma tela como referência
SELECT ID, TYPEID, TITLE, SIZESJSON
FROM INT_SCREENCOMPONENT
WHERE SCREENID = <SCREEN_ID> AND SIZESJSON IS NOT NULL
ORDER BY ID
LIMIT 5;
```

**Exemplo de SIZESJSON completo e correto (componente full-screen):**
```json
{
  "sizes": {
    "left": "0px", "top": "0px", "right": "0px", "bottom": "0px",
    "width": "", "height": "",
    "minWidth": null, "maxWidth": null, "minHeight": null, "maxHeight": null,
    "centerY": "", "centerX": ""
  },
  "positionUnit": "view",
  "hide": false,
  "centerX": 50,
  "centerY": 50,
  "height": "99.460",
  "width": "99.880"
}
```

> **ERRO COMUM:** Usar apenas o objeto `sizes` interno sem as propriedades externas (`positionUnit`, `width`, `height`, `centerX`, `centerY`) faz o componente ficar com tamanho minúsculo ou invisível na tela.

### 5. Priorizar IA Shortcuts sobre Banco Direto

**SEMPRE use os endpoints de IA Shortcuts (Seção 34) quando disponíveis, em vez de INSERT/UPDATE/DELETE direto no banco.**

Os IA Shortcuts são a API oficial projetada para que IAs construam e modifiquem projetos Mitra. Eles:
- Criam automaticamente registros relacionados (Source, versão HTML, LabelDetails, etc.)
- Aplicam defaults corretos (SIZESJSON, posicionamento, etc.)
- Validam dados antes de persistir
- Garantem consistência entre tabelas

**Ordem de prioridade para executar operações:**

| Prioridade | Método | Quando usar |
|------------|--------|-------------|
| 1ª (preferido) | **IA Shortcuts** (`/iaShortcuts/*`) | Para TUDO que tiver endpoint disponível (telas, componentes, actions, tabelas, formulários, etc.) |
| 2ª | **API REST padrão** (`/screenComponent`, `/screen`, etc.) | Quando o IA Shortcut não existir para a operação específica |
| 3ª (último recurso) | **Banco direto** (INSERT/UPDATE/DELETE) | APENAS para configurações que não possuem endpoint algum (ex: INT_FILTERBARCONTENT, INT_PROFILESCREEN, INT_AFFECTED_COMPONENTS) |

**Operações que DEVEM usar IA Shortcuts:**
- Criar/alterar/excluir telas → `POST/PUT/DELETE /iaShortcuts/screen`
- Criar/alterar componentes (todos os tipos) → `POST/PUT /iaShortcuts/component/{type}`
- Criar/alterar/executar actions → `POST/PUT /iaShortcuts/action`, `POST /iaShortcuts/action/run`
- Criar/alterar tabelas do banco → `POST/PUT /iaShortcuts/table`
- Criar/alterar formulários → `POST/PUT /iaShortcuts/form`
- Criar/alterar detail modals → `POST/PUT /iaShortcuts/detailsModal`
- Executar queries → `POST /iaShortcuts/query`
- Criar/executar DML Actions → `POST /iaShortcuts/dmlAction`

**Operações que ainda requerem banco direto:**
- Configurar barra de filtro (INT_FILTERBAR, INT_FILTERBARCONTENT)
- Vincular tela a perfil (INT_PROFILESCREEN)
- Configurar componentes afetados (INT_AFFECTED_COMPONENTS)
- Configurar seleções de source (INT_SOURCESELECTION, INT_SOURCESELECTIONCONTENT)

---

## Acesso ao Banco de Dados

**Antes de executar qualquer query, peça ao usuário um curl de exemplo** para obter a URL do servidor, o token de autenticação e o tenant. A URL e o token variam de acordo com o servidor onde o projeto está hospedado.

Formato esperado do curl:
```
POST <URL_DO_SERVIDOR>/explorer/sqlEditor
Authorization: Bearer <TOKEN>
Header: x-TenantID: tenant_<ID>
Body: {"jdbcConnectionConfigId":1,"isAutoCommit":true,"statement":"SQL_AQUI"}
```

> **Cuidado com JSON**: Caracteres `!`, `'` e `\` dentro do statement podem causar parse error. Use `<>` em vez de `!=`, e aspas simples `'` nos valores SQL.

---

## 1. Modelo de Dados — Visão Geral

```
Screen (INT_SCREEN)
 ├─ FilterBar (INT_FILTERBAR → INT_FILTERBARCONTENT)
 ├─ ScreenSelections (INT_SCREENSELECTION → INT_SCREENSELECTIONCONTENT)
 └─ ScreenComponents (INT_SCREENCOMPONENT)
     ├─ TYPEID=1  → Seletor (dropdown de dimensão)
     ├─ TYPEID=2  → Gráfico Pizza (PieChart)
     ├─ TYPEID=3  → Gráfico Barras (BarChart)
     ├─ TYPEID=4  → Label (texto estático/dinâmico)
     ├─ TYPEID=5  → Tabela/Grid (Source + Blocos)
     ├─ TYPEID=6  → Gráfico Linha (LineChart)
     ├─ TYPEID=8  → Mapa
     ├─ TYPEID=9  → Gauge (velocímetro)
     ├─ TYPEID=10 → Data Entry
     ├─ TYPEID=11 → Stepper Folder
     ├─ TYPEID=12 → Board (Kanban)
     ├─ TYPEID=13 → Funil
     ├─ TYPEID=14 → Tabs Folder
     ├─ TYPEID=15 → Container (agrupador visual)
     ├─ TYPEID=16 → Barra de Progresso
     ├─ TYPEID=17 → Formulário
     ├─ TYPEID=18 → Grupo
     ├─ TYPEID=19 → Imagem Dinâmica
     ├─ TYPEID=20 → Botão/Painel
     ├─ TYPEID=23 → TreeChart (organograma)
     ├─ TYPEID=24 → Calendário
     ├─ TYPEID=25 → Timeline
     ├─ TYPEID=26/27 → Container (Card/CardGroup)
     ├─ TYPEID=28 → Label (Header)
     ├─ TYPEID=29 → Lista
     ├─ TYPEID=30 → Input Text
     ├─ TYPEID=31 → Input Number
     ├─ TYPEID=32 → Input Dropdown
     ├─ TYPEID=33 → Input Date
     ├─ TYPEID=34 → Input Checkbox
     ├─ TYPEID=35 → Input Radio
     ├─ TYPEID=36 → Input TextArea
     ├─ TYPEID=37 → Input Attach (upload)
     ├─ TYPEID=38 → Imagem (estática)
     ├─ TYPEID=39 → Input Button
     ├─ TYPEID=40 → Video Player
     ├─ TYPEID=41 → HTML (código HTML/CSS/JS customizado)
     └─ TYPEID=42 → React (código React customizado)

     Para TYPEID=5 (tabela), TYPEID=2/3/6 (gráficos) e TYPEID=10 (data entry):
     └─ Source (INT_SOURCE)
         ├─ AxisX: dimensão das colunas (INT_SOURCE.AXISXID)
         ├─ AxesY: dimensões das linhas (INT_SOURCEAXIS)
         │   └─ OU DimensionTemplate (INT_DIMENSIONTEMPLATE)
         ├─ Selections: filtros do source (INT_SOURCESELECTION)
         └─ Blocks: colunas de dados (INT_BLOCK)
             ├─ CUBE → dados de um cubo (INT_CUBE)
             │   ├─ Mirror Dimensions (INT_BLOCKMIRRORDIMENSION)
             │   ├─ Escaped Selections (INT_BLOCK_DIMENSION_ESCAPED)
             │   └─ CubeCriteria → WHERE clause
             └─ ALGORITHM → fórmula: "(D / E) * 100"
```

---

## 2. Telas (INT_SCREEN)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | int PK | Identificador |
| NAME | varchar | Nome da tela |
| MODULEID | int FK | Módulo ao qual pertence |
| FILTERBARID | int FK | FK → INT_FILTERBAR |
| SOURCEID | int FK | Source padrão |
| BACKGROUNDCOLOR | varchar | Cor de fundo |
| ISMASK | tinyint | Se é uma tela-máscara |
| MASKID | int FK | FK da máscara que usa |
| ISHTML | tinyint | Se é tela HTML |
| ISPUBLIC | tinyint | Se é pública |
| PROFILEID | int FK | Perfil de acesso |
| ENABLEDASHMODE | tinyint | Modo dashboard |
| SHOWINMENU | tinyint | Aparece no menu |
| ICON | varchar | Ícone do menu |

### Queries úteis
```sql
-- Listar telas de um módulo
SELECT ID, NAME, FILTERBARID, ISHTML FROM INT_SCREEN WHERE MODULEID = ? ORDER BY NAME;

-- Ver componentes de uma tela
SELECT ID, TYPEID, TITLE, X, Y, W, H, SOURCEID FROM INT_SCREENCOMPONENT WHERE SCREENID = ? ORDER BY Y, X;

-- Ver seleções de tela
SELECT ss.SCREENID, ss.DIMENSIONID, d.NAME, ssc.VALUE
FROM INT_SCREENSELECTION ss
JOIN INT_DIMENSION d ON d.ID = ss.DIMENSIONID
LEFT JOIN INT_SCREENSELECTIONCONTENT ssc ON ssc.SCREENID = ss.SCREENID AND ssc.DIMENSIONID = ss.DIMENSIONID
WHERE ss.SCREENID = ?;
```

---

## 3. Componentes de Tela (INT_SCREENCOMPONENT)

Tabela central — cada elemento visual na tela é uma linha aqui.

### Campos Principais
| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | int PK | Identificador do componente |
| SCREENID | int FK | Tela à qual pertence |
| TYPEID | int | **Tipo do componente** (ver mapa na seção 1) |
| TITLE | varchar | Título exibido |
| X, Y, W, H | int | Posição e tamanho no grid |
| PBX, PBY, PBW, PBH | decimal | Posição/tamanho percentual |
| SOURCEID | int FK | FK → INT_SOURCE (para tabelas e gráficos) |
| DIMENSIONID | int FK | Dimensão (para seletores TYPEID=1) |
| SELECTORTYPE | varchar | Tipo de seletor (dropdown, etc.) |
| TEXT | longtext | Conteúdo (para labels TYPEID=4, HTML TYPEID=41, React TYPEID=42) |
| BACKGROUNDCOLOR | varchar | Cor de fundo |
| FONTCOLOR | varchar | Cor da fonte |
| FONTSIZE | varchar | Tamanho da fonte |
| FONT | varchar | Família da fonte |
| TEXTALIGN | varchar | Alinhamento do texto |
| BORDER | varchar | Borda CSS |
| BORDERRADIUS | varchar | Raio da borda |
| VISIBLE | tinyint | Se visível |
| ISENABLE | tinyint | Se habilitado |
| ACTIONID | int FK | Ação ao clicar |
| TOOLTIP | varchar | Tooltip |
| CHARTORIENTATION | varchar | Orientação de gráfico |
| DISPLAYLEGEND | tinyint | Mostrar legenda (gráfico) |
| LEGENDDIRECTION | varchar | Direção da legenda |
| SHOWLABEL | tinyint | Mostrar label no gráfico |
| ENABLEDATAENTRY | tinyint | Habilitar data entry |
| HYPERLINK | varchar | Link ao clicar |
| CANEXPORTXLS | tinyint | Permitir exportar XLS |
| ENABLEHIDECOLUMNS | tinyint | Permitir esconder colunas |
| FREEZINGCOLUMNS | int | Colunas congeladas |
| CANDRILL | tinyint | Permitir drill |
| TEMPLATEID | int FK | Template visual |

---

## 4. Componente Tabela/Grid (TYPEID=3)

A tabela é o componente mais complexo. Combina um **Source** (INT_SOURCE) com múltiplos **Blocos** (INT_BLOCK).

### Estrutura da Tabela
```
INT_SCREENCOMPONENT (TYPEID=3)
 └─ INT_SOURCE (SCREENCOMPONENTID = component.ID)
     ├─ AXISXID → dimensão das colunas (ex: Calendário)
     ├─ DIMENSIONTEMPLATEID → template DRE (linhas pré-definidas)
     ├─ LINELIMIT → limite de linhas
     ├─ DISPLAY → tipo de exibição
     ├─ ISESCAPESELECTION → se source tem seleções escapadas
     ├─ INT_SOURCEAXIS → eixos adicionais (linhas)
     │   ├─ AXISID → dimensão/bloco
     │   ├─ SEQUENCE → ordem
     │   ├─ WIDTH → largura da coluna
     │   └─ ALIAS → alias/rótulo
     ├─ INT_SOURCESELECTION → filtros do source
     └─ INT_BLOCK[] → colunas de dados
         ├─ NAME → título da coluna
         ├─ CUBEID → cubo de dados
         ├─ EXPRESSION → fórmula (se ALGORITHM)
         ├─ DECIMAL_DIGITS → casas decimais
         ├─ SHOW_TOTALS → mostrar total
         ├─ HIDE → coluna oculta
         ├─ WIDTH → largura
         ├─ COLOR → cor no gráfico
         ├─ SUFFIX / PREFIX → sufixo/prefixo
         ├─ TEXTALIGN → alinhamento
         ├─ ACCOUNTINGNOTATION → notação contábil
         ├─ SHOWAS → formato de exibição
         └─ AGGREGATIONFUNCTION → SUM, AVG, COUNT, etc.
```

### Configurações importantes do Source (INT_SOURCE)
| Campo | Descrição |
|-------|-----------|
| AXISXID | Dimensão do eixo X (colunas). FK → INT_DIMENSION |
| DIMENSIONTEMPLATEID | Template de dimensão para as linhas (DRE, Balanço). FK → INT_DIMENSIONTEMPLATE |
| SHOWALLAXES | Mostrar todos os valores do eixo (não filtrar vazios) |
| LINELIMIT | Limite de linhas retornadas |
| ISESCAPESELECTION | Se o source ignora seleções de tela |
| COLLAPSEBLOCKID | Block ID para colapsar linhas |
| REPRESENTATIVEBLOCKID | Block ID para representatividade |
| USENEWENGINEFORDIMENSIONTEMPLATE | Usar novo motor para templates |
| JDBCCONFIGID | Conexão JDBC externa |

### Eixos do Source (INT_SOURCEAXIS)
| Campo | Descrição |
|-------|-----------|
| SCREENCOMPONENTID | FK → componente |
| AXISID | ID da dimensão ou bloco que serve de eixo |
| SEQUENCE | Ordem de exibição |
| WIDTH | Largura em pixels |
| DISPLAY | Tipo de display |
| ALIAS | Rótulo customizado |

### Queries úteis — Tabela
```sql
-- Ver configuração completa de uma tabela/source
SELECT s.SCREENCOMPONENTID, s.AXISXID, d.NAME AS AXIS_X_NAME,
       s.DIMENSIONTEMPLATEID, s.LINELIMIT, s.SHOWALLAXES, s.ISESCAPESELECTION
FROM INT_SOURCE s
LEFT JOIN INT_DIMENSION d ON d.ID = s.AXISXID
WHERE s.SCREENCOMPONENTID = ?;

-- Ver eixos/colunas do source
SELECT sa.AXISID, sa.SEQUENCE, sa.WIDTH, sa.ALIAS, d.NAME
FROM INT_SOURCEAXIS sa
LEFT JOIN INT_DIMENSION d ON d.ID = sa.AXISID
WHERE sa.SCREENCOMPONENTID = ?
ORDER BY sa.SEQUENCE;

-- Ver todos os blocos de um source com detalhes
SELECT b.ID, b.POSITION, b.NAME, b.CUBEID, b.BLOCK_TYPE, b.EXPRESSION,
       b.DECIMAL_DIGITS, b.SHOW_TOTALS, b.HIDE, b.AGGREGATIONFUNCTION,
       b.SUFFIX, b.PREFIX, b.COLOR, b.WIDTH, b.ISESCAPESELECTION,
       b.TOTALIZER, b.SHOWAS, b.ACCOUNTINGNOTATION
FROM INT_BLOCK b
WHERE b.SCREENCOMPONENTID = ?
ORDER BY b.EXEC_ORDER, b.POSITION;
```

---

## 5. Componente Label (TYPEID=4)

Label é texto estático ou com valor dinâmico de um bloco.

### Campos-chave no INT_SCREENCOMPONENT
| Campo | Descrição |
|-------|-----------|
| TEXT | Texto HTML do label |
| LABELVALUE | Valor do label |
| SOURCEID | Se tiver source, mostra valor dinâmico |
| SHOWLABEL | Se mostra o label |
| HYPERLINK | Link ao clicar |

### Detalhes adicionais (INT_LABELDETAILS)
| Campo | Descrição |
|-------|-----------|
| SCREENCOMPONENTID | FK → componente |
| CUSTOMMODALSCREENID | Tela a abrir em modal |
| ACTIVECUSTOMMODAL | Se ativa modal customizado |
| CUSTOMMODALFLOATING | Se modal é flutuante |
| CUSTOMMODALHEIGHT/WIDTH | Tamanho do modal |
| ACTIONID | Ação ao clicar |
| INTERACTIONTYPE | "FORM", "MODAL", null |
| TITLE / SUBTITLE | Título/subtítulo do detalhe |

### Queries úteis — Label
```sql
-- Ver labels de uma tela
SELECT sc.ID, sc.TEXT, sc.LABELVALUE, sc.FONTSIZE, sc.FONTCOLOR,
       sc.BACKGROUNDCOLOR, sc.HYPERLINK, sc.SOURCEID
FROM INT_SCREENCOMPONENT sc
WHERE sc.SCREENID = ? AND sc.TYPEID = 4
ORDER BY sc.Y, sc.X;

-- Ver detalhes de interação de um label
SELECT * FROM INT_LABELDETAILS WHERE SCREENCOMPONENTID = ?;
```

---

## 6. Componente HTML/React (TYPEID=41 HTML, TYPEID=42 React)

Componentes que renderizam código HTML/CSS/JS ou React customizado dentro de um iframe. Suportam versionamento e acesso a dados do projeto via funções nativas.

> **ATENÇÃO: TYPEID=33 é INPUT_DATE, NÃO é HTML.** O mapeamento correto (fonte: `ScreenComponentType.java`):
> - **TYPEID=41** → HTML (código HTML/CSS/JS puro)
> - **TYPEID=42** → React (código React/JSX)

### Registros obrigatórios para criar um componente HTML/React

Para que um componente HTML funcione corretamente, são necessários **3 registros** em tabelas diferentes:

| # | Tabela | Campo-chave | Obrigatório | Descrição |
|---|--------|-------------|-------------|-----------|
| 1 | **INT_SCREENCOMPONENT** | TEXT | **Sim** | Código HTML completo. Deve conter o HTML que será renderizado. |
| 2 | **INT_SOURCE** | SCREENCOMPONENTID | **Sim** | Registro de source vinculado ao componente, mesmo que vazio. |
| 3 | **INT_HTMLCOMPONENTVERSION** | TEXT | Recomendado | Versão do HTML para controle de histórico (máx 20 versões). |

### Campos no INT_SCREENCOMPONENT
| Campo | Descrição |
|-------|-----------|
| TEXT | **Código HTML completo** (OBRIGATÓRIO — sem isso o componente fica em branco) |
| CUSTOMVARIABLES | JSON com queries/variáveis acessíveis via `queryMitra()` (ver seção abaixo) |

### Passo a passo — Criar componente HTML/React via API

> **REGRA: SEMPRE crie componentes via endpoint da API, NUNCA via INSERT direto no banco.** O backend cria automaticamente o Source (INT_SOURCE) e a versão HTML (INT_HTMLCOMPONENTVERSION), além de aplicar defaults corretos para SIZESJSON e demais campos.

**Endpoint:** `POST /screenComponent?screenId={SCREEN_ID}&pageWidth={W}&pageHeight={H}`

**Headers obrigatórios:**
```
Authorization: Bearer <TOKEN>
Content-Type: application/json
x-TenantID: tenant_<ID>
```

**Payload mínimo (exemplo componente HTML full-screen):**
```json
{
  "screenId": "<SCREEN_ID>",
  "typeId": 41,
  "title": "Meu Componente",
  "visible": true,
  "isEnable": true,
  "x": 0, "y": 0, "w": 1920, "h": 1080, "z": 1,
  "text": "<html>...código HTML completo aqui...</html>",
  "backgroundColor": "none",
  "fontColor": "#000000",
  "fontSize": "1.6",
  "font": "Roboto,sans-serif",
  "textAlign": "center",
  "position": "absolute",
  "documentType": "bodyList",
  "sizes": {
    "sizes": {
      "left": "0px", "top": "0px", "right": "0px", "bottom": "0px",
      "width": "", "height": "",
      "minWidth": null, "maxWidth": null, "minHeight": null, "maxHeight": null,
      "centerY": "", "centerX": ""
    },
    "positionUnit": "view",
    "hide": false,
    "centerX": 50, "centerY": 50,
    "height": "99.460", "width": "99.880"
  }
}
```

> **IMPORTANTE sobre o caractere `!`:** O backend rejeita `!` no JSON. Ao enviar HTML com `<!DOCTYPE`, use o escape Unicode `\\u0021` no payload: `<\\u0021DOCTYPE html>`.

**O que o backend cria automaticamente ao receber o POST:**
1. O componente em `INT_SCREENCOMPONENT` (com TEXT e SIZESJSON corretos)
2. O registro de `INT_SOURCE` vinculado ao componente
3. A versão em `INT_HTMLCOMPONENTVERSION` (com alias automático ex: "Version 07/03/2026 01:45:00")

**Exemplo via curl:**
```bash
curl -s -X POST "<URL_BASE>/screenComponent?screenId=<SCREEN_ID>&pageWidth=1920&pageHeight=1080" \\
  -H "Authorization: Bearer <TOKEN>" \\
  -H "Content-Type: application/json" \\
  -H "x-TenantID: tenant_<ID>" \\
  --data-raw '{"screenId":<SCREEN_ID>,"typeId":41,"title":"Meu HTML","visible":true,"isEnable":true,"x":0,"y":0,"w":1920,"h":1080,"z":1,"text":"<\\u0021DOCTYPE html><html><body><h1>Hello</h1></body></html>","backgroundColor":"none","fontColor":"#000000","fontSize":"1.6","font":"Roboto,sans-serif","textAlign":"center","position":"absolute","documentType":"bodyList","sizes":{"sizes":{"left":"0px","top":"0px","right":"0px","bottom":"0px","width":"","height":"","minWidth":null,"maxWidth":null,"minHeight":null,"maxHeight":null,"centerY":"","centerX":""},"positionUnit":"view","hide":false,"centerX":50,"centerY":50,"height":"99.460","width":"99.880"}}'
```

> **Por que NÃO criar via banco?** O INSERT direto no banco pula a lógica do backend que cria automaticamente o Source, a versão HTML e aplica defaults. Isso resulta em componentes com tamanho errado (SIZESJSON incompleto), sem source, e sem versionamento.

> **NOTA**: O campo `TEXT` no `INT_SCREENCOMPONENT` e o `TEXT` na `INT_HTMLCOMPONENTVERSION` contêm o **mesmo código HTML**. O componente renderiza a partir do `INT_SCREENCOMPONENT.TEXT`. O `INT_HTMLCOMPONENTVERSION` serve apenas para controle de versões.

### Versionamento (INT_HTMLCOMPONENTVERSION)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | bigint PK | Identificador da versão |
| SCREENCOMPONENTID | int FK | Componente |
| TEXT | longtext | Código HTML/CSS/JS completo |
| CREATEDAT | timestamp | Data de criação |
| VERSIONALIAS | varchar | Ex: "Version 24/06/2025 11:43:29" |
| USERID | int FK | Quem criou |
| CUSTOMVARIABLES | text | Variáveis JSON |

O sistema mantém no máximo **20 versões** por componente (auto-deleta as mais antigas via `HtmlComponentService`).

### Atualizar código de um componente HTML existente

**Método preferido — via API (PUT):**

**Endpoint:** `PUT /screenComponent?screenId={SCREEN_ID}&pageWidth={W}&pageHeight={H}`

Envie o objeto completo do componente (obtido via `GET /screenComponent/{id}`) com o campo `text` atualizado. O backend cria automaticamente uma nova versão em `INT_HTMLCOMPONENTVERSION`.

**Método alternativo — via banco (quando a API não estiver disponível):**

```sql
-- Atualizar o TEXT do componente (o que é renderizado)
UPDATE INT_SCREENCOMPONENT SET TEXT = '<html>...novo código...</html>' WHERE ID = <COMPONENT_ID>;

-- Inserir nova versão para histórico
INSERT INTO INT_HTMLCOMPONENTVERSION (SCREENCOMPONENTID, TEXT, CREATEDAT, VERSIONALIAS, USERID)
VALUES (<COMPONENT_ID>, '<html>...novo código...</html>', NOW(), 'v2.0 - Descrição da mudança', <USER_ID>);
```

### Funções nativas disponíveis no JavaScript dos componentes

Componentes HTML/React rodam dentro de um **iframe** (via `srcdoc`). A plataforma injeta funções bridge no iframe via `getNativeScriptsString()` (fonte: `htmlComponent.vue:778-862`).

**Variáveis globais disponíveis no iframe:**
| Variável | Descrição |
|----------|-----------|
| `window.componentData` | Objeto com customVariables parseadas do componente |
| `window.componentDataMitra` | Alias de componentData |
| `window.componentId` | ID do componente (INT_SCREENCOMPONENT.ID) |

#### Lista completa de funções injetadas

| Função | Assinatura | Descrição |
|--------|-----------|-----------|
| `queryMitra` | `(sql, jdbcId?, onlineTables?)` | Executa SQL direto no banco. Retorna `{headers, data}` |
| `getQueryMitra` | `(key, jdbcId?, onlineTables?)` | Executa query via customVariableKey |
| `setVariableMitra` | `(id, content, reactivity?)` | Define variável customizada. Se `reactivity=true`, atualiza affectedComponents |
| `goToScreenMitra` | `(screenId, keepTab?)` | Navega para outra tela. `keepTab=true` mantém aba atual |
| `modalMitra` | `(screenId, width?, height?, floating?, reload?, index?, parent?, title?, subtitle?)` | Abre tela em modal. Defaults: width=50, height=65 |
| `actionMitra` | `(actionId, index?, showModal?)` | Executa uma Action |
| `formMitra` | `(formId, index?)` | Abre um formulário |
| `detailMitra` | `(detailId, index?, reload?)` | Abre um Detail Builder |
| `dbactionMitra` | `(dmlActionId, index?)` | Executa uma DML Action |
| `updateComponentsMitra` | `(config)` | Atualiza/recarrega componentes na tela |
| `downloadFileMitra` | `(file)` | Faz download de arquivo |
| `uploadFileMitra` | `(file)` | Faz upload de arquivo |

#### `queryMitra(sql)` — Execução de SQL direto
Endpoint backend: `POST /dives/queryMitra` (`DiveQueryPreviewForm`)

Aceita uma **query SQL direta** como primeiro parâmetro. Se `jdbcId` não for informado, usa a conexão autoConnect do projeto.

```javascript
// Uso dentro do componente HTML
const result = await queryMitra("SELECT ID, NAME FROM INT_CUBE ORDER BY NAME");
// Retorno: { headers: [{name: "ID"}, {name: "NAME"}], data: [[1, "Cubo1"], [2, "Cubo2"]] }

// Converter para array de objetos:
const colNames = result.headers.map(h => h.name || h);
const rows = result.data.map(row => {
  const obj = {};
  colNames.forEach((col, i) => { obj[col] = row[i]; });
  return obj;
});
// rows = [{ID: 1, NAME: "Cubo1"}, {ID: 2, NAME: "Cubo2"}]
```

#### `getQueryMitra(key)` — Execução via Custom Variable
Endpoint backend: `POST /screenComponent/queryMitra` (`QueryMitraForm`)

Usa um **customVariableKey** para buscar uma query pré-definida no campo `CUSTOMVARIABLES` do componente.

```javascript
// A query fica armazenada no CUSTOMVARIABLES do INT_SCREENCOMPONENT:
// [{"key":"listarCubos","type":"QUERY","query":"SELECT ID, NAME FROM INT_CUBE"}]
const result = await getQueryMitra("listarCubos");
```

#### `updateComponentsMitra(config)` — Refresh de componentes
Permite controlar quais componentes são recarregados na tela:
```javascript
// Atualizar componentes específicos
updateComponentsMitra({ update: [1234, 5678] });

// Atualizar todos exceto alguns
updateComponentsMitra({ all: true, excluded: [9999] });

// Passar dados para componentes atualizados
updateComponentsMitra({ update: [1234], data: { filtro: "abc" } });
```

#### Custom Variables — Estrutura JSON (campo CUSTOMVARIABLES do INT_SCREENCOMPONENT)
```json
[
  {
    "key": "nomeDaQuery",
    "type": "QUERY",
    "query": "SELECT * FROM tabela WHERE col = {{selecao_ativa}}"
  }
]
```

**Tipos suportados** (`CustomVariableType`):
| Tipo | Descrição |
|------|-----------|
| QUERY | Query SQL executada no banco |
| ACTION | Execução de uma Action |
| DML_ACTION | INSERT/UPDATE/DELETE |
| FORM | Variável de formulário |
| JSON | Dados JSON estáticos |

**Variáveis de seleção**: Queries podem usar `{{variavel}}` para injetar seleções ativas da tela. O backend resolve via `SelectionContextVariableService`.

### Queries úteis — HTML/React
```sql
-- Ver versões de um componente HTML
SELECT ID, VERSIONALIAS, CREATEDAT, USERID, LENGTH(TEXT) AS SIZE_CHARS
FROM INT_HTMLCOMPONENTVERSION
WHERE SCREENCOMPONENTID = ?
ORDER BY CREATEDAT DESC;

-- Ver código da versão mais recente
SELECT TEXT, CUSTOMVARIABLES FROM INT_HTMLCOMPONENTVERSION
WHERE SCREENCOMPONENTID = ?
ORDER BY CREATEDAT DESC LIMIT 1;

-- Ver TEXT atual do componente (o que é renderizado)
SELECT ID, TYPEID, LENGTH(TEXT) AS TEXT_LEN, CUSTOMVARIABLES
FROM INT_SCREENCOMPONENT WHERE ID = ?;

-- Verificar se o source existe
SELECT * FROM INT_SOURCE WHERE SCREENCOMPONENTID = ?;

-- Criar nova versão de componente HTML
INSERT INTO INT_HTMLCOMPONENTVERSION (SCREENCOMPONENTID, TEXT, CREATEDAT, VERSIONALIAS, USERID)
VALUES (?, '<html>...</html>', NOW(), 'Version manual', ?);

-- Diagnóstico: componente HTML sem dados (checklist)
-- 1. TYPEID correto? (41=HTML, 42=React)
SELECT ID, TYPEID FROM INT_SCREENCOMPONENT WHERE ID = ?;
-- 2. TEXT preenchido?
SELECT ID, LENGTH(TEXT) AS TEXT_LEN FROM INT_SCREENCOMPONENT WHERE ID = ?;
-- 3. Source existe?
SELECT * FROM INT_SOURCE WHERE SCREENCOMPONENTID = ?;
-- 4. Versão existe?
SELECT COUNT(*) FROM INT_HTMLCOMPONENTVERSION WHERE SCREENCOMPONENTID = ?;
```

---

## 7. Componente Gráfico (TYPEID=10)

Gráficos (barras, pizza, linha, etc.) usam o mesmo Source/Block das tabelas, mas com configurações visuais adicionais.

### Campos de gráfico no INT_SCREENCOMPONENT
| Campo | Descrição |
|-------|-----------|
| CHARTORIENTATION | Orientação: "VERTICAL", "HORIZONTAL" |
| DISPLAYLEGEND | 1=mostrar legenda |
| LEGENDDIRECTION | "TOP", "BOTTOM", "LEFT", "RIGHT" |
| SHOWLABEL | Mostrar rótulos nos dados |
| CHARTISGRADIENT | Usar gradiente |
| SHOWALLAXES | Mostrar todos os eixos |
| MARKERORIENTATION | Orientação dos marcadores |
| MARKERFONTSIZE | Tamanho fonte dos marcadores |
| MARKERMANUALSCALE | Escala manual |
| CARTESIANBLOCKREF | Referência a bloco cartesiano |

### Campos de gráfico no INT_BLOCK
| Campo | Descrição |
|-------|-----------|
| COLOR | Cor da série (hex, ex: "#FF5733") |
| CHARTORIENTATION | 0=barras, 1=linha, 2=área, 3=pizza |
| LABEL | Rótulo da série na legenda |
| SHOWCHOICECOLOR | Usar cor customizada |
| DISPLAY | Formato de exibição |
| GROUPCOLOR | Cor do grupo |

### Tipos de gráfico (via CHARTORIENTATION do bloco)
| Valor | Tipo |
|-------|------|
| 0 | Barras (Bar) |
| 1 | Linha (Line) |
| 2 | Área (Area) |
| 3 | Pizza/Donut (Pie) |

### Para gráfico de Pizza
- Use apenas **1 bloco** com `CHARTORIENTATION=3`
- O AxisX do source define as fatias
- Os valores do bloco definem os tamanhos

### Para gráfico de Barras
- Cada bloco = uma série
- `CHARTORIENTATION=0` para barras
- `COLOR` define a cor de cada série
- O componente `CHARTORIENTATION` define se é vertical ou horizontal

### Queries úteis — Gráfico
```sql
-- Ver configuração de um gráfico
SELECT sc.ID, sc.CHARTORIENTATION, sc.DISPLAYLEGEND, sc.LEGENDDIRECTION,
       sc.SHOWLABEL, sc.CHARTISGRADIENT, sc.SHOWALLAXES
FROM INT_SCREENCOMPONENT sc
WHERE sc.ID = ? AND sc.TYPEID = 10;

-- Ver blocos/séries do gráfico
SELECT b.ID, b.POSITION, b.NAME, b.CUBEID, b.COLOR,
       b.CHARTORIENTATION AS TIPO_SERIE, b.LABEL, b.EXPRESSION
FROM INT_BLOCK b
WHERE b.SCREENCOMPONENTID = ?
ORDER BY b.POSITION;

-- Ver configuração do source do gráfico
SELECT s.AXISXID, d.NAME AS EIXO_X, s.DIMENSIONTEMPLATEID, s.SHOWALLAXES
FROM INT_SOURCE s
JOIN INT_DIMENSION d ON d.ID = s.AXISXID
WHERE s.SCREENCOMPONENTID = ?;
```

---

## 8. Componente Gauge (TYPEID=12)

| Campo (INT_GAUGE) | Descrição |
|--------------------|-----------|
| ID | PK (= screenComponentId) |
| INITIALVALUE | Valor mínimo |
| FINALVALUE | Valor máximo |
| VALUE | Valor atual |
| ROTATION | Rotação em graus |
| CIRCUMFERENCE | Circunferência |
| BACKGROUND | Cor de fundo |
| RADIUS | Raio |

### Alertas do Gauge (INT_GAUGEALERTS)
| Campo | Descrição |
|-------|-----------|
| GAUGEID | FK → INT_GAUGE |
| UNTILVALUE | Valor limite da faixa |
| COLOR | Cor da faixa |

---

## 9. Cubos (INT_CUBE)

### Campos Importantes
| Campo | Descrição |
|-------|-----------|
| ID | Identificador único |
| NAME | Nome do cubo |
| READERQUERYID | FK → INT_TREEREADER. Se != null → **cubo dinâmico** (CTE em runtime) |
| MIRROREDCUBEID | FK → INT_CUBE. Se != null → **mirror cube** (VIEW do original) |
| DATATYPE | NUMERIC, DATE, TEXT |
| DEFAULTAGGREGATIONFUNCTION | SUM, AVG, COUNT, etc. |

### Cubo Estático vs Dinâmico
- **Estático**: `READERQUERYID = null`. Dados na VIEW `CUB_{id}`.
- **Dinâmico**: `READERQUERYID != null`. CTE gerado em runtime com variáveis resolvidas.

### Mirror Cube
- VIEW SQL: `SELECT ID_dim1 [AS ID_mirrorDim], ID_dim2, VALUE FROM CUB_{originalId}`
- Sempre `READERQUERYID = null`
- `MIRROREDCUBEID` → cubo original

### Dimensões do Cubo (INT_CUBEDIMENSION)
| Campo | Descrição |
|-------|-----------|
| CUBEID | FK → INT_CUBE |
| DIMENSIONID | FK → INT_DIMENSION |
| SEQUENCE | Ordem |

### Queries úteis
```sql
-- Ver detalhes de um cubo
SELECT ID, NAME, READERQUERYID, MIRROREDCUBEID, DATATYPE FROM INT_CUBE WHERE ID = ?;

-- Ver dimensões de um cubo
SELECT cd.CUBEID, cd.DIMENSIONID, d.NAME, d.SONID
FROM INT_CUBEDIMENSION cd
JOIN INT_DIMENSION d ON d.ID = cd.DIMENSIONID
WHERE cd.CUBEID = ?;

-- Ver todos os mirrors de um cubo
SELECT ID, NAME, MIRROREDCUBEID, READERQUERYID FROM INT_CUBE WHERE MIRROREDCUBEID = ?;

-- Ver VIEW SQL de um cubo
SELECT VIEW_DEFINITION FROM information_schema.VIEWS
WHERE TABLE_SCHEMA = (SELECT DATABASE()) AND TABLE_NAME = 'CUB_XXX';

-- Ver dados top 10
SELECT * FROM CUB_XXX LIMIT 10;
```

---

## 10. Dimensões (INT_DIMENSION)

### Campos Importantes
| Campo | Descrição |
|-------|-----------|
| ID | Identificador |
| NAME | Nome |
| SONID | FK → pai na hierarquia (null = raiz) |
| MIRROREDDIMENSIONID | FK → dimensão espelhada |
| IDDATATYPE | "INT" ou "VARCHAR(64)" |
| READERID | FK → INT_TREEREADER (dimensão dinâmica) |
| DIMENSIONGROUP | Grupo organizacional |

### Hierarquia (Árvore via SONID)
```
Exemplo: dim 2145 → SONID 1128 → SONID 1127 → SONID 1012 → SONID null = ROOT 1012
```

### Root ID — CONCEITO CRÍTICO
O rootId é o ancestral mais alto (SONID=null). O sistema mapeia seleções por rootId:
- Seleção na dim X (root=R) + Cubo tem dim Y (root=R) → Match! Seleção é adaptada de X para Y
- Se roots diferentes → **sem filtro** → dados não filtrados

### Queries úteis
```sql
-- Traçar hierarquia até a raiz
SELECT ID, NAME, SONID FROM INT_DIMENSION WHERE ID = ?;
-- Repetir com o SONID até SONID=null

-- Ver filhos de uma dimensão
SELECT ID, NAME, SONID FROM INT_DIMENSION WHERE SONID = ?;

-- Dimensões espelhadas
SELECT ID, NAME, SONID, MIRROREDDIMENSIONID FROM INT_DIMENSION WHERE MIRROREDDIMENSIONID IS NOT NULL;
```

---

## 11. Sources (INT_SOURCE)

### Campos
| Campo | Descrição |
|-------|-----------|
| SCREENCOMPONENTID | PK / FK → componente |
| AXISXID | FK → INT_DIMENSION (eixo X) |
| DIMENSIONTEMPLATEID | FK → INT_DIMENSIONTEMPLATE |
| SHOWALLAXES | Mostrar todos valores |
| LINELIMIT | Limite de linhas |
| ISESCAPESELECTION | Ignora seleções de tela |
| JDBCCONFIGID | Conexão JDBC externa |
| LOADPREVIEW | Carregar preview |
| USENEWAPPROACH | Usar nova abordagem |

### Seleções do Source (INT_SOURCESELECTION + INT_SOURCESELECTIONCONTENT)

**INT_SOURCESELECTION** — Define QUAIS dimensões filtrar:
| Campo | Descrição |
|-------|-----------|
| SCREENCOMPONENTID | FK → source |
| DIMENSIONID | FK → dimensão filtrada |
| OVERWRITE | Se sobrescreve seleção de tela |
| CUBEID | FK → cubo específico (ou null para todos) |
| FILTERBARCONTENTID | FK → barra de filtro (-999 = manual) |
| VARDIMENSIONID | Dimensão variável |
| CUSTOMVARIABLENAME | Nome da variável customizada |

**INT_SOURCESELECTIONCONTENT** — Define OS VALORES do filtro:
| Campo | Descrição |
|-------|-----------|
| SCREENCOMPONENTID | FK |
| DIMENSIONID | FK |
| VALUE | Valor do filtro |
| FILTERBARCONTENTID | FK |

### Queries úteis
```sql
-- Ver seleções de um source
SELECT ss.DIMENSIONID, d.NAME, ss.OVERWRITE, ss.CUBEID,
       GROUP_CONCAT(ssc.VALUE ORDER BY ssc.VALUE) AS VALORES
FROM INT_SOURCESELECTION ss
JOIN INT_DIMENSION d ON d.ID = ss.DIMENSIONID
LEFT JOIN INT_SOURCESELECTIONCONTENT ssc
  ON ssc.SCREENCOMPONENTID = ss.SCREENCOMPONENTID
  AND ssc.DIMENSIONID = ss.DIMENSIONID
  AND ssc.FILTERBARCONTENTID = ss.FILTERBARCONTENTID
WHERE ss.SCREENCOMPONENTID = ?
GROUP BY ss.DIMENSIONID, d.NAME, ss.OVERWRITE, ss.CUBEID;
```

---

## 11.1. Source Universal (INT_SCREEN.SOURCEID)

O **Source Universal** é um source associado diretamente à tela (não a um componente específico). Ele fornece dados tabulares que outros componentes da tela podem referenciar usando notação cartesiana (ex: `$A1`, `$B2`, `$C3`).

### Como funciona

1. **Configuração**: `INT_SCREEN.SOURCEID` aponta para um `INT_SCREENCOMPONENT.ID` que é o componente-source da tela
2. **Dados**: Quando a tela é carregada, o backend executa a query do source e converte os resultados em uma lista de `UniversalSourceContent` com referências cartesianas
3. **Referência**: Outros componentes (labels, botões, etc.) referenciam valores via notação `$[COLUNA][LINHA]` (ex: `$A1` = coluna A, linha 1)

### Modelo de Dados

```
UniversalSourceContent {
  id: Integer        // ID do conteúdo
  descr: String      // Valor textual
  cartesianRef: String  // Referência cartesiana (ex: "A1", "B2")
}
```

### Campos no INT_SCREEN
| Campo | Descrição |
|-------|-----------|
| SOURCEID | FK → INT_SCREENCOMPONENT.ID que é o source universal da tela |

**Regras importantes:**
- `SOURCEID` **não pode ser alterado** depois de criado (validação em `ScreenDAO.update()`)
- `SOURCEID` **não pode ser setado para null** se já existia
- O componente referenciado por SOURCEID deve ter um source (INT_SOURCE) configurado com blocos

### Fluxo no Backend (ScreenService)

```
1. ScreenEndpoint.getWithRequestSelections(screenId, screenOriginId, withUniversalSource)
2. ScreenService.getWithDetails(screenId, screenOriginId, ...)
3. Se screen.sourceId != null E withUniversalSource = true:
   → SourceContentService.getUniversalSourceContents(screenId, sourceId, screenOriginId, ...)
4. Executa o source com seleções aplicadas
5. Converte resultado 2D para lista de UniversalSourceContent com cartesianRef
6. Retorna no objeto Screen.universalSourceContents
```

### Interação com Modais

Quando uma tela é aberta como modal (via `LabelDetails.CUSTOMMODALSCREENID`), o source universal **herda as seleções da tela de origem**:

```
Frontend abre modal:
  → POST /screen/getWithRequestSelections/{modalScreenId}
    ?screenOriginId={originScreenId}     ← seleções da tela pai
    &customModalScreenId={modalScreenId}
    &withUniversalSource=true

Backend:
  → SelectionKeys.screenId = screenOriginId (tela pai, não a modal!)
  → Executa source com seleções do pai aplicadas
  → Retorna dados filtrados pelo contexto da tela pai
```

**Isso significa**: Se o usuário está na tela 10 com filtro "Região = Norte" e abre a tela 28 como modal, o source universal da tela 28 executa COM o filtro "Região = Norte" da tela 10.

### Frontend (Vuex Store)

```javascript
// Armazena dados por screenId
PageBuilderStore.universalBlockList = { [screenId]: [UniversalSourceContent, ...] }

// Getter para componentes referenciarem
getUSourceBlock(screenId, cartesianRef) → UniversalSourceContent | null

// Componentes usam BaseUSourceTextField para selecionar referências
```

### Queries úteis
```sql
-- Ver qual tela tem source universal
SELECT s.ID, s.NAME, s.SOURCEID, sc.TITLE AS SOURCE_COMP_TITLE
FROM INT_SCREEN s
JOIN INT_SCREENCOMPONENT sc ON sc.ID = s.SOURCEID
WHERE s.SOURCEID IS NOT NULL;

-- Ver blocos do source universal de uma tela
SELECT b.ID, b.POSITION, b.NAME, b.CUBEID, c.NAME AS CUBE_NAME
FROM INT_SCREEN s
JOIN INT_BLOCK b ON b.SCREENCOMPONENTID = s.SOURCEID
JOIN INT_CUBE c ON c.ID = b.CUBEID
WHERE s.ID = ?;

-- Verificar se um bloco pertence ao source universal
SELECT CASE WHEN s.SOURCEID = b.SCREENCOMPONENTID THEN 'SIM' ELSE 'NAO' END AS IS_UNIVERSAL
FROM INT_BLOCK b
JOIN INT_SCREENCOMPONENT sc ON sc.ID = b.SCREENCOMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE b.ID = ?;
```

---

## 12. Blocos (INT_BLOCK)

### Campos Importantes
| Campo | Descrição |
|-------|-----------|
| ID | PK |
| SCREENCOMPONENTID | FK → source/componente |
| POSITION | Posição letra ("A", "B", "C", ...) |
| NAME | Nome/título da coluna |
| CUBEID | FK → INT_CUBE |
| BLOCK_TYPE | Tipo do bloco |
| EXPRESSION | Fórmula para ALGORITHM: "(D / E) * 100" |
| DECIMAL_DIGITS | Casas decimais |
| SHOW_TOTALS | Mostrar total |
| ISESCAPESELECTION | Se tem seleções próprias |
| TOTALIZER | "SUM", "AVG", etc. |
| HIDE | Coluna oculta |
| COLOR | Cor no gráfico |
| SUFFIX / PREFIX | Sufixo/prefixo (ex: "R$", "%") |
| WIDTH | Largura |
| TEXTALIGN | Alinhamento |
| AGGREGATIONFUNCTION | Função de agregação |
| ACCOUNTINGNOTATION | Notação contábil |
| SHOWAS | Formato (ex: percentual) |
| ORIGINALCUBEID | Cubo original (antes de mirror) |
| EXEC_ORDER | Ordem de execução |
| ENABLEDATAENTRY | Permite edição |
| OFFSETQUANTITY / OFFSETDIMENSIONID | Offset temporal |
| ACTIONID | Ação ao clicar |
| CHARTORIENTATION | Tipo de série no gráfico (0=barra,1=linha,2=área,3=pizza) |

### Tipos de Bloco
| BLOCK_TYPE | Descrição |
|------------|-----------|
| (null/CUBE) | Consulta dados de um cubo |
| ALGORITHM | Fórmula entre blocos: "(A + B) * 100" |
| RELATIONSHIP | Relacionamento entre cubos |
| CALCULATED | Bloco calculado |

### Mirror Dimensions (INT_BLOCKMIRRORDIMENSION)
| Campo | Descrição |
|-------|-----------|
| BLOCKID | FK → INT_BLOCK |
| DIMENSIONID | FK → dimensão espelhada |

O sistema usa as mirrorDimensions para encontrar/criar o cubo mirror correto.

### Escaped Selections (INT_BLOCK_DIMENSION_ESCAPED + CONTENT)

**INT_BLOCK_DIMENSION_ESCAPED** — Seleções fixas do bloco:
| Campo | Descrição |
|-------|-----------|
| BLOCKID | FK |
| DIMENSIONID | FK |
| CUBEID | FK (opcional) |
| TYPE | "STATIC", "VARIABLE" |
| OVERWRITE | Sobrescrever seleção do source |
| VARDIMENSIONID | Dimensão variável |

**INT_BLOCK_DIMENSION_ESCAPED_CONTENT** — Valores fixos:
| Campo | Descrição |
|-------|-----------|
| BLOCKID | FK |
| DIMENSIONID | FK |
| CONTENT | Valor fixo |

### Alertas de Bloco (INT_BLOCK_ALERT)
| Campo | Descrição |
|-------|-----------|
| BLOCKID | FK |
| UNTILVALUE | Valor limite |
| COLOR | Cor do alerta |
| BASEDBLOCKID | Baseado em outro bloco |
| BASEDOTHERBLOCK | Se usa outro bloco |

### Botões do Bloco (INT_BLOCKBUTTON)
| Campo | Descrição |
|-------|-----------|
| BLOCKID | FK |
| TITLE | Texto |
| ICON | Ícone |
| ACTIONID | Ação ao clicar |
| BACKGROUNDCOLOR / TEXTCOLOR | Cores |

### Queries úteis
```sql
-- Ver blocos com todas as configurações
SELECT b.ID, b.POSITION, b.NAME, b.CUBEID, b.BLOCK_TYPE, b.EXPRESSION,
       b.DECIMAL_DIGITS, b.SHOW_TOTALS, b.HIDE, b.COLOR,
       b.SUFFIX, b.PREFIX, b.ISESCAPESELECTION
FROM INT_BLOCK b WHERE b.SCREENCOMPONENTID = ? ORDER BY b.POSITION;

-- Ver mirror dimensions de um bloco
SELECT bm.BLOCKID, bm.DIMENSIONID, d.NAME FROM INT_BLOCKMIRRORDIMENSION bm
JOIN INT_DIMENSION d ON d.ID = bm.DIMENSIONID WHERE bm.BLOCKID = ?;

-- Ver escaped selections de um bloco
SELECT e.BLOCKID, e.DIMENSIONID, d.NAME, e.TYPE, ec.CONTENT
FROM INT_BLOCK_DIMENSION_ESCAPED e
JOIN INT_DIMENSION d ON d.ID = e.DIMENSIONID
LEFT JOIN INT_BLOCK_DIMENSION_ESCAPED_CONTENT ec ON ec.BLOCKID = e.BLOCKID AND ec.DIMENSIONID = e.DIMENSIONID
WHERE e.BLOCKID = ?;

-- Ver alertas de um bloco
SELECT * FROM INT_BLOCK_ALERT WHERE BLOCKID = ?;
```

---

## 13. DimensionTemplate (INT_DIMENSIONTEMPLATE)

Template que define linhas pré-configuradas (DRE, Balanço, etc.).

### Template (INT_DIMENSIONTEMPLATE)
| Campo | Descrição |
|-------|-----------|
| ID | PK |
| DIMENSIONID | FK → dimensão a qual pertence |
| TEMPLATENAME | Nome |

### Membros (INT_DIMENSIONTEMPLATEMEMBER)
| Campo | Descrição |
|-------|-----------|
| ID | PK |
| TEMPLATEID | FK → template |
| TEMPLATEORDER | Ordem (0, 1, 2, ...) |
| FORMULA | "%" (bloco), "*" (detalhe), "[0]+[2]" (fórmula) |
| DESCR | Descrição da linha |
| FATHERORDER | Pai (templateOrder do pai) |
| CUBEID | Cubo específico |
| ISBOLD | Negrito |
| ISHIDE | Oculto |
| FONTCOLOR / BACKGROUNDCOLOR | Cores |
| PREFIX / SUFFIX | Prefixo/sufixo |
| DECIMALDIGITS | Casas decimais |

### Seleções por Membro (INT_DIMENSIONTEMPLATEMEMBERSELECTIONCONTENT)
| Campo | Descrição |
|-------|-----------|
| DIMENSIONTEMPLATEMEMBERID | FK → membro |
| DIMENSIONID | FK → dimensão filtrada |
| VALUE | Valor do filtro |

### Como o Template filtra dados
1. Membro tem seleção: dim 1188 = "1"
2. `getCubeAdaptedSelectionContents()` mapeia por **rootId**
3. Se rootId bate com dim do cubo → aplica WHERE
4. Se NÃO bate → **sem filtro** → todas linhas retornam mesmo valor

### Queries úteis
```sql
-- Ver membros de um template
SELECT m.TEMPLATEORDER, m.DESCR, m.FORMULA, m.CUBEID, m.FATHERORDER,
       m.ISBOLD, m.ISHIDE
FROM INT_DIMENSIONTEMPLATEMEMBER m
WHERE m.TEMPLATEID = ?
ORDER BY m.TEMPLATEORDER;

-- Ver seleções dos membros
SELECT m.TEMPLATEORDER, m.DESCR, sc.DIMENSIONID, d.NAME, sc.VALUE
FROM INT_DIMENSIONTEMPLATEMEMBER m
JOIN INT_DIMENSIONTEMPLATEMEMBERSELECTIONCONTENT sc ON sc.DIMENSIONTEMPLATEMEMBERID = m.ID
JOIN INT_DIMENSION d ON d.ID = sc.DIMENSIONID
WHERE m.TEMPLATEID = ?
ORDER BY m.TEMPLATEORDER, sc.DIMENSIONID;
```

---

## 14. Seleções — Fluxo Completo

### Hierarquia de prioridade (de menor para maior)
1. **Action Execution Selections** → seleções durante execução de action
2. **Block Selections** (INT_BLOCKSELECTION) → seleções do bloco
3. **Seleções de Source** (INT_SOURCESELECTION) → aplicam a todos os blocos do source
4. **Escaped Selections do Bloco** (INT_BLOCK_DIMENSION_ESCAPED) → seleções fixas
5. **Seleções Temporárias** (INT_SCREENSELECTION_TEMP) → filtros da sessão do usuário
6. **Seleções de Tela** (INT_SCREENSELECTION) → configuração estática da tela
7. **Register Details / Custom Modal** → seleções do detalhe aberto
8. **Seleções do Template** (INT_DIMENSIONTEMPLATEMEMBERSELECTIONCONTENT) → por linha DRE
9. **Seleções do Perfil** (INT_PROFILESELECTION) → **Segurança Corporativa** (ver §19)
10. **Seleções do Usuário** (INT_USERSELECTION) → **MAIOR PRIORIDADE** (override geral)

> **Nota**: O parâmetro `REVERSE_MERGE_PRIORITY` (INT_PARAMETER) pode inverter esta ordem.

### Fluxo de mapeamento (getCubeAdaptedSelectionContents)
```
selectionsDTO (merge de tela + source + template)
  ↓
groupByRoots() → Map<rootId, List<SelectionDTO>>
  ↓
Para cada dimensão do cubo:
  rootId do cubeNode → procura em groupByRoots
  ↓
  MATCH → adaptSelectionsContentIDS() → WHERE ID_X IN (...)
  NO MATCH → sem filtro (dados não filtrados por esta dimensão)
```

### getCubeCriteria — Regras do WHERE
| Situação | WHERE gerado |
|----------|-------------|
| Seleção com valores | `ID_X IN ('val1','val2')` |
| Seleção vazia | `0=0` (sem filtro) |
| Seleção null | `1=0` (impossível, zero resultados) |
| Sem match de rootId | Dimensão não aparece no WHERE |

### Queries para diagnosticar seleções
```sql
-- Seleções de tela
SELECT ss.DIMENSIONID, d.NAME, ssc.VALUE
FROM INT_SCREENSELECTION ss
JOIN INT_DIMENSION d ON d.ID = ss.DIMENSIONID
LEFT JOIN INT_SCREENSELECTIONCONTENT ssc ON ssc.SCREENID = ss.SCREENID AND ssc.DIMENSIONID = ss.DIMENSIONID
WHERE ss.SCREENID = ?;

-- Seleções de source
SELECT ss.DIMENSIONID, d.NAME, ssc.VALUE, ss.OVERWRITE
FROM INT_SOURCESELECTION ss
JOIN INT_DIMENSION d ON d.ID = ss.DIMENSIONID
LEFT JOIN INT_SOURCESELECTIONCONTENT ssc
  ON ssc.SCREENCOMPONENTID = ss.SCREENCOMPONENTID
  AND ssc.DIMENSIONID = ss.DIMENSIONID
WHERE ss.SCREENCOMPONENTID = ?;

-- Seleções escaped de bloco
SELECT e.DIMENSIONID, d.NAME, ec.CONTENT, e.TYPE, e.OVERWRITE
FROM INT_BLOCK_DIMENSION_ESCAPED e
JOIN INT_DIMENSION d ON d.ID = e.DIMENSIONID
LEFT JOIN INT_BLOCK_DIMENSION_ESCAPED_CONTENT ec ON ec.BLOCKID = e.BLOCKID AND ec.DIMENSIONID = e.DIMENSIONID
WHERE e.BLOCKID = ?;
```

---

## 15. Barra de Filtro (INT_FILTERBAR)

A barra de filtro é um componente global da tela que permite ao usuário selecionar valores de dimensões para filtrar dados.

### Tabela INT_FILTERBAR
| Campo | Descrição |
|-------|-----------|
| ID | PK |
| NAME | Nome da barra |
| SCREENCOMPONENTID | FK → componente visual |
| PRIMARYCOLOR | Cor primária |
| SECONDARYCOLOR | Cor secundária |
| BUTTONTOAPPLYFILTERS | Se tem botão "Aplicar" |
| LOADSCREENAFTERAPPLYINGFILTERS | Recarregar tela após aplicar |

### Conteúdo da Barra (INT_FILTERBARCONTENT)
| Campo | Descrição |
|-------|-----------|
| ID | PK |
| FILTERBARID | FK → INT_FILTERBAR |
| DIMENSIONID | FK → dimensão exibida |
| ORDER | Ordem de exibição |
| LIMITEDSELECTIONCONTENT | Se tem valores limitados |
| ALIAS | Rótulo customizado |
| SINGLESELECTION | Se é seleção única |

### Filtro de Source por Bloco (INT_FILTERSOURCE)
| Campo | Descrição |
|-------|-----------|
| ID | PK |
| SCREENCOMPONENTID | FK → componente |
| BLOCKID | FK → bloco |
| EXPRESSION | Expressão de filtro: "> 0", "=1", "<0" |

### Como a Barra de Filtro funciona
1. Tela (INT_SCREEN) tem `FILTERBARID` → aponta para INT_FILTERBAR
2. INT_FILTERBARCONTENT define quais dimensões aparecem na barra
3. Quando usuário seleciona valores, são salvos em seleções temporárias
4. INT_SOURCESELECTION com `FILTERBARCONTENTID` diferente de -999 indica que a seleção vem da barra de filtro

### Queries úteis
```sql
-- Ver barra de filtro de uma tela
SELECT fb.ID, fb.NAME, fb.PRIMARYCOLOR, fb.SECONDARYCOLOR, fb.BUTTONTOAPPLYFILTERS
FROM INT_FILTERBAR fb
JOIN INT_SCREEN s ON s.FILTERBARID = fb.ID
WHERE s.ID = ?;

-- Ver dimensões da barra de filtro
SELECT fbc.ID, fbc.DIMENSIONID, d.NAME, fbc.ORDER, fbc.ALIAS, fbc.SINGLESELECTION
FROM INT_FILTERBARCONTENT fbc
JOIN INT_DIMENSION d ON d.ID = fbc.DIMENSIONID
WHERE fbc.FILTERBARID = ?
ORDER BY fbc.ORDER;

-- Ver filtros de source baseados em bloco
SELECT fs.BLOCKID, b.NAME, fs.EXPRESSION
FROM INT_FILTERSOURCE fs
JOIN INT_BLOCK b ON b.ID = fs.BLOCKID
WHERE fs.SCREENCOMPONENTID = ?;
```

---

## 16. Readers (INT_TREEREADER)

Readers são queries SQL que alimentam cubos dinâmicos ou dimensões.

### Campos
| Campo | Descrição |
|-------|-----------|
| ID | PK |
| NAME | Nome |
| ROOTDIMENSIONID | FK → dimensão raiz (para readers de dimensão) |
| TYPE | "SQL", "FILE" |
| QUERY | SQL com variáveis `:VAR` |
| JDBCCONNECTIONCONFIGID | FK → conexão JDBC |
| READER_TYPE | "CUBE" (cubo dinâmico), "TREE" (dimensão), "DIMENSION" |
| FORDYNAMICCUBE | Se gera cubo dinâmico |
| ISVALID | Se o reader é válido |
| INVALIDATIONCAUSE | Motivo de invalidação |

### Colunas do Reader — Dimensão (INT_TREEREADERCOLUMN)
| Campo | Descrição |
|-------|-----------|
| TREEREADERID | FK → reader |
| DIMENSIONID | FK → dimensão |
| ISDESCR | Se é coluna de descrição |
| REFCOLUMNNAME | Nome da coluna no SQL |
| ISAPPEND | Se é append |

### Colunas do Reader — Cubo (INT_CUBEREADER_COLUMN)
| Campo | Descrição |
|-------|-----------|
| TREEREADERID | FK → reader |
| DIMENSIONID | FK → dimensão do cubo |
| REFCOLUMNNAME | Nome da coluna no SQL |

### Mapeamento Reader → Cubo (INT_DATAREADER_CUBE)
| Campo | Descrição |
|-------|-----------|
| TREEREADERID | FK → reader |
| CUBEID | FK → cubo |
| VALUE_REF_COL | Nome da coluna de valor |

### CTE (Common Table Expression)
Quando `block.getCube().getReaderQueryId() != null`:
```sql
WITH CUB_{cubeId} AS (
  SELECT col1 AS ID_{dim1}, col2 AS ID_{dim2}, valueCol AS VALUE
  FROM (<reader SQL com variáveis resolvidas>) TEMP
  WHERE VALUE IS NOT NULL AND VALUE <> 0
)
SELECT SUM(VALUE) VALUE FROM CUB_{cubeId}
WHERE CUB_{cubeId}.ID_{dim1} IN (...) AND ...
```

### Queries úteis
```sql
-- Ver reader de um cubo
SELECT tr.ID, tr.NAME, tr.READER_TYPE, tr.FORDYNAMICCUBE,
       tr.JDBCCONNECTIONCONFIGID, LEFT(tr.QUERY, 200) AS QUERY_PREVIEW
FROM INT_TREEREADER tr
JOIN INT_CUBE c ON c.READERQUERYID = tr.ID
WHERE c.ID = ?;

-- Ver colunas do reader (cubo)
SELECT crc.DIMENSIONID, d.NAME, crc.REFCOLUMNNAME
FROM INT_CUBEREADER_COLUMN crc
JOIN INT_DIMENSION d ON d.ID = crc.DIMENSIONID
WHERE crc.TREEREADERID = ?;

-- Ver mapeamento reader → cubo com coluna de valor
SELECT * FROM INT_DATAREADER_CUBE WHERE TREEREADERID = ?;
```

---

## 17. Conexões JDBC (INT_JDBCCONNECTIONCONFIG)

### Campos
| Campo | Descrição |
|-------|-----------|
| ID | PK |
| NAME | Nome da conexão |
| USERNAME | Usuário |
| PASSWORD | Senha (criptografada) |
| PORT | Porta |
| ADDRESS | Host/endereço |
| DRIVERID | FK → INT_DRIVERCONFIG |
| DATABASENAME | Nome do database |
| SID | Oracle SID ou chave BigQuery |
| DATABASETYPE | Tipo do banco |
| ISAUTOCONNECT | Se é a conexão padrão |
| MINIMUMIDLE / MAXIMUMPOOLSIZE | Pool de conexões |
| IDLETIMEOUT | Timeout |
| ENCRYPTED | Se credenciais criptografadas |

### Drivers (INT_DRIVERCONFIG)
| ID | Nome | Porta Padrão |
|----|------|-------------|
| 1 | MySQL | 3306 |
| 2 | Oracle SID | 1521 |
| 3 | Oracle Service | 1521 |
| 5 | FireBird | 3050 |
| 6 | MSSql | 1433 |
| 8 | Google BigQuery | 443 |
| 9 | PostgreSQL | 5432 |

### Queries úteis
```sql
-- Ver conexões configuradas
SELECT jc.ID, jc.NAME, jc.ADDRESS, jc.PORT, jc.DATABASENAME,
       dc.NAME AS DRIVER, jc.ISAUTOCONNECT
FROM INT_JDBCCONNECTIONCONFIG jc
JOIN INT_DRIVERCONFIG dc ON dc.ID = jc.DRIVERID
ORDER BY jc.ID;
```

---

## 18. Parâmetros (INT_PARAMETER)

Feature flags e configurações globais.

```sql
SELECT NAME, CONTENT FROM INT_PARAMETER WHERE NAME LIKE '%KEYWORD%';
-- Use HEX para detectar caracteres escondidos:
SELECT NAME, HEX(NAME), HEX(CONTENT) FROM INT_PARAMETER WHERE NAME = ?;
```

---

## 19. Segurança Corporativa — Perfis e Controle de Acesso

O sistema de **segurança corporativa** do Mitra é baseado em **Perfis (Playground Profiles)**. Perfis controlam:
- Quais **telas** cada grupo de usuários pode acessar
- Quais **dimensões** são visíveis ou filtradas para cada grupo
- Quais **seleções base** são aplicadas automaticamente
- Tela inicial (home screen) do perfil

### Perfis (INT_PLAYGROUNDPROFILE)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | int PK | Identificador do perfil |
| NAME | varchar | Nome do perfil (ex: "Controladoria", "Diretoria", "Gestores da Área") |
| MESSAGE | varchar | Mensagem de boas-vindas |
| CUBEID | int FK | Cubo de referência |
| COLOR | varchar | Cor do perfil |
| ACTIONID | int FK | Ação executada ao entrar |
| HOMESCREENID | int FK | Tela inicial do perfil |

### Usuários do Perfil (INT_PROFILEUSER)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| PROFILEID | int PK | FK → perfil |
| USERID | int PK | FK → INT_USER |
| TICK | tinyint | Flag de seleção |

### Telas Acessíveis por Perfil (INT_PROFILESCREEN)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| PROFILEID | int PK | FK → perfil |
| SCREENID | int PK | FK → tela |

### Dimensões do Perfil (INT_PROFILEDIMENSION)
Controla quais dimensões o perfil enxerga e como elas se comportam.
| Campo | Tipo | Descrição |
|-------|------|-----------|
| PROFILEID | int PK | FK → perfil |
| DIMENSIONID | int PK | FK → dimensão |
| ALIAS | varchar | Nome customizado da dimensão no perfil |
| TICK | tinyint | Se a dimensão está "selecionada" (ativa) no perfil |
| VISIBLE | tinyint | Se a dimensão é visível na UI para esse perfil |

### Seleções do Perfil (INT_PROFILESELECTION + CONTENT)
Definem **filtros de dados** aplicados automaticamente a todos os usuários de um perfil.
| Tabela | Campo | Descrição |
|--------|-------|-----------|
| INT_PROFILESELECTION | ID (PK) | Identificador |
| INT_PROFILESELECTION | PROFILEID (FK) | Perfil |
| INT_PROFILESELECTION | DIMENSIONID (FK) | Dimensão filtrada |
| INT_PROFILESELECTIONCONTENT | SELECTIONID (FK) | FK → seleção |
| INT_PROFILESELECTIONCONTENT | PROFILEID (PK) | Perfil |
| INT_PROFILESELECTIONCONTENT | DIMENSIONID (PK) | Dimensão |
| INT_PROFILESELECTIONCONTENT | VALUE (PK) | Valor da seleção (ID do membro) |

### Outras tabelas de perfil (geralmente vazias, reservadas para uso futuro)
| Tabela | Descrição |
|--------|-----------|
| INT_PROFILEACTION | Actions acessíveis por perfil |
| INT_PROFILECUBE | Cubos acessíveis por perfil |
| INT_PROFILEDATASET | Datasets acessíveis |
| INT_PROFILEDIVE | Dives (drill-down) acessíveis |
| INT_PROFILEDATABASEEXPLORER | Acesso ao explorer SQL |
| INT_PROFILEFREEDBTABLE | Acesso a tabelas FreeDB |

### Vinculação com Telas (INT_SCREEN.PROFILEID)
Uma tela pode ter `PROFILEID` definido → quando o usuário abre essa tela, o sistema carrega as seleções do perfil vinculado (se o usuário pertencer àquele perfil).

### Posição na Hierarquia de Seleções
As seleções de perfil são aplicadas com **segunda maior prioridade** na hierarquia de merge (ver §14):
```
... → Template → Perfil (prioridade 1) → Usuário (prioridade 0)
```

**Comportamento no merge:**
- Seleções de perfil são sempre `isInclude = true` (inclusão)
- Se o usuário define seleções próprias na mesma dimensão → **a seleção do usuário vence**
- O parâmetro `REVERSE_MERGE_PRIORITY` pode inverter esta ordem

### Acesso por Módulo e Tela Individual
Além de perfis, existem controles granulares:
| Tabela | Descrição |
|--------|-----------|
| INT_MODULEUSERS | Acesso de usuário a módulos específicos |
| INT_SCREENUSERS | Acesso de usuário a telas específicas (override) |

### Queries úteis
```sql
-- Ver todos os perfis
SELECT pp.ID, pp.NAME, pp.HOMESCREENID, pp.COLOR, pp.ACTIONID
FROM INT_PLAYGROUNDPROFILE pp ORDER BY pp.NAME;

-- Ver usuários de um perfil
SELECT pu.USERID, u.USERNAME, u.NAME
FROM INT_PROFILEUSER pu
JOIN INT_USERS u ON u.ID = pu.USERID
WHERE pu.PROFILEID = ?;

-- Ver telas acessíveis por perfil
SELECT ps.SCREENID, s.NAME
FROM INT_PROFILESCREEN ps
JOIN INT_SCREEN s ON s.ID = ps.SCREENID
WHERE ps.PROFILEID = ?;

-- Ver dimensões configuradas no perfil
SELECT pd.DIMENSIONID, d.NAME, pd.ALIAS, pd.TICK, pd.VISIBLE
FROM INT_PROFILEDIMENSION pd
JOIN INT_DIMENSION d ON d.ID = pd.DIMENSIONID
WHERE pd.PROFILEID = ?;

-- Ver seleções (filtros de dados) do perfil
SELECT ps.DIMENSIONID, d.NAME, psc.VALUE, dc.DESCR AS VALOR_DESCR
FROM INT_PROFILESELECTION ps
JOIN INT_DIMENSION d ON d.ID = ps.DIMENSIONID
LEFT JOIN INT_PROFILESELECTIONCONTENT psc
  ON psc.SELECTIONID = ps.ID AND psc.PROFILEID = ps.PROFILEID AND psc.DIMENSIONID = ps.DIMENSIONID
LEFT JOIN INT_DIMENSIONCONTENT dc ON dc.ID = CAST(psc.VALUE AS UNSIGNED) AND dc.DIMENSIONID = ps.DIMENSIONID
WHERE ps.PROFILEID = ?;

-- Descobrir perfil de um usuário
SELECT pu.PROFILEID, pp.NAME
FROM INT_PROFILEUSER pu
JOIN INT_PLAYGROUNDPROFILE pp ON pp.ID = pu.PROFILEID
WHERE pu.USERID = ?;

-- Ver se tela tem perfil vinculado
SELECT s.ID, s.NAME, s.PROFILEID, pp.NAME AS PROFILE_NAME
FROM INT_SCREEN s
LEFT JOIN INT_PLAYGROUNDPROFILE pp ON pp.ID = s.PROFILEID
WHERE s.ID = ?;
```

---

## 20. Seleções Temporárias de Usuário (INT_USERSELECTION)

Quando o usuário interage com seletores e barras de filtro na tela, suas escolhas são gravadas como **seleções temporárias** vinculadas ao seu userId. Essas seleções são mescladas com as fixas (tela, source, bloco) no momento da consulta.

### INT_USERSELECTION — Definição da seleção por dimensão
| Campo | Tipo | Descrição |
|-------|------|-----------|
| USERID | int PK | Usuário |
| DIMENSIONID | int PK | Dimensão selecionada |
| ISINCLUDE | tinyint | 1=incluir, 0=excluir |
| CUBEID | int | Cubo específico (opcional) |

### INT_USERSELECTIONCONTENT — Valores selecionados
| Campo | Tipo | Descrição |
|-------|------|-----------|
| USERID | int PK | Usuário |
| DIMENSIONID | int PK | Dimensão |
| VALUE | varchar PK | Valor selecionado |
| ISENABLE | tinyint | Se está ativo |

### Prioridade de merge das seleções (menor → maior)
```
1. Seleções de Tela (INT_SCREENSELECTION)
2. Seleções Temporárias do Usuário (INT_USERSELECTION) ← filtros/seletores na tela
3. Seleções de Source (INT_SOURCESELECTION) com OVERWRITE=true
4. Seleções do Template (INT_DIMENSIONTEMPLATEMEMBERSELECTIONCONTENT)
5. Escaped Selections do Bloco (INT_BLOCK_DIMENSION_ESCAPED)
```

### Queries úteis
```sql
-- Ver seleções temporárias de um usuário
SELECT us.USERID, us.DIMENSIONID, d.NAME, us.ISINCLUDE, usc.VALUE
FROM INT_USERSELECTION us
JOIN INT_DIMENSION d ON d.ID = us.DIMENSIONID
LEFT JOIN INT_USERSELECTIONCONTENT usc ON usc.USERID = us.USERID AND usc.DIMENSIONID = us.DIMENSIONID
WHERE us.USERID = ?
ORDER BY d.NAME;

-- Limpar seleções de um usuário para uma dimensão
DELETE FROM INT_USERSELECTIONCONTENT WHERE USERID = ? AND DIMENSIONID = ?;
DELETE FROM INT_USERSELECTION WHERE USERID = ? AND DIMENSIONID = ?;
```

---

## 21. Actions (INT_ACTION)

Actions são sequências de passos (steps) que executam operações como: refresh de tela, navegação, DML, envio de e-mail, importação de dados, etc.

### INT_ACTION
| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | int PK | Identificador |
| NAME | varchar | Nome da ação |
| ISMODULAR | tinyint | Se é módulo reutilizável |
| MODULEID | int FK | Módulo ao qual pertence |
| CRON | varchar | Expressão cron para execução automática |
| ACTIONGROUP | varchar | Grupo organizacional |
| ISPUBLIC | tinyint | Se é pública |

### INT_STEP — Passos da ação
| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | int PK | Identificador |
| ACTIONID | int FK | FK → INT_ACTION |
| STEPTYPEID | int FK | FK → INT_STEPTYPE (tipo do passo) |
| STEPORDER | int | Ordem de execução |
| NAME | varchar | Nome do passo |
| SCREENID | int FK | Tela alvo (para navegação/refresh) |
| CUBEID | int FK | Cubo alvo (para clear/reader) |
| TREEID | int FK | Árvore alvo |
| DIMENSIONID | int FK | Dimensão alvo |
| SOURCEID | int FK | Source alvo |
| READERID | int FK | Reader alvo (para importação) |
| CALLACTIONID | int FK | Ação a chamar (step CALL_ACTION) |
| CARRYSELECTION | tinyint | Propagar seleções para a ação chamada |
| KEEPTAB | tinyint | Manter aba ao navegar |
| WRITEBACKTABLENAME | varchar | Tabela destino (write back) |
| EXECUTEUPDATEWB | tinyint | Executar UPDATE no write back |
| CLEANCUBES | tinyint | Limpar cubos antes |
| SUBJECTEMAIL | text | Assunto do e-mail |
| BODYEMAIL | text | Corpo do e-mail |
| EMAILTEXT | text | Texto do e-mail |
| EXECUTABLEID | int FK | Executável customizado |
| CLASSNAME | varchar | Classe Java (JAR reader) |
| METHODNAME | varchar | Método Java |
| CONNECTIONID | bigint FK | Conexão externa |
| CONNECTIONQUERY | text | Query da conexão |
| WAITTIME | int | Tempo de espera (ms) |
| DATALOADERID | bigint FK | Data loader |
| HASENDACTIONMESSAGE | tinyint | Mostrar mensagem no final |
| ENDACTIONMESSAGE | text | Mensagem final |
| ENDACTIONTITLE | text | Título da mensagem final |
| DESTRUCTIVEMESSAGE | tinyint | Mensagem destrutiva (vermelho) |
| WIDTH / HEIGHT | int | Tamanho da janela |
| ALIAS | varchar | Alias do passo |

### INT_STEPTYPE — Tipos de passo
| ID | Nome | Descrição |
|----|------|-----------|
| 1 | REFRESH_SCREEN | Atualiza componentes da tela |
| 2 | GOTO_SCREEN | Navega para outra tela |
| 3 | CLEAR_CUBE | Limpa dados de um cubo |
| 4 | GOTO_MODULE | Navega para módulo |
| 5 | GOTO_GROUP | Navega para grupo |
| 6 | CONDITION | Condição (if/else) |
| 7 | SAVE_DATA_ENTRY | Salva data entry |
| 8 | BACKUP | Cria backup |
| 9 | RESTORE_BACKUP | Restaura backup |
| 10 | WAIT | Espera X milissegundos |
| 11 | SHOW_MESSAGE | Mostra mensagem ao usuário |
| 12 | CALL_ACTION | Chama outra ação (recursivo) |
| 13 | SELECTION | Define seleção |
| 14 | APPLY_SELECTION_ON_SCREEN | Aplica seleção na tela |
| 15 | RESET_ALL_SELECTIONS | Limpa todas seleções |
| 16 | RESET_SELECTIONS_ON_TREE | Limpa seleções de uma árvore |
| 17 | INTERACTIVE_SELECTION | Seleção interativa (popup) |
| 18 | SELECT_WITH_CUBE | Seleção via cubo |
| 19 | SAVE_SELECTION | Salva seleção persistente |
| 20 | RECOVER_SELECTION | Recupera seleção salva |
| 21 | DATA_FLOW | Fluxo de dados entre cubos |
| 22 | CLEAN_DIMENSION | Limpa dimensão |
| 23 | TREE_READER | Executa reader de árvore |
| 24 | CUBE_READER | Executa reader de cubo |
| 25 | EXTRACT_TREE | Exporta árvore |
| 26 | EXTRACT_DIMENSION | Exporta dimensão |
| 27 | EXTRACT_CUBE | Exporta cubo |
| 28 | EXTRACT_ALL_DIMENSIONS | Exporta todas dimensões |
| 29 | EXTRACT_ALL_CUBES | Exporta todos cubos |
| 30 | EXTRACT_SOURCE | Exporta source |
| 31 | SEND_EMAILS | Envia e-mails |
| 32 | RECOVER_SELECTION_AT_STEP | Recupera seleção de passo anterior |
| 34 | WRITE_BACK | Grava dados em tabela externa |

### Tabelas auxiliares de Step
- **INT_STEP_SCREEN**: Liga step a telas `(STEPID, SCREENID)`
- **INT_STEP_SOURCE**: Liga step a sources `(STEPID, SOURCEID)`
- **INT_STEP_DMLACTION**: Liga step a DML actions `(STEPID, DMLACTIONID, SEQUENCE)`
- **INT_STEP_ATTRIBUTE**: Atributos customizados do step `(STEPID, NAME, AUTOCOMPLETE, STEP_ACTION, STEP_TYPE, RESOURCE)`

### Seleções da Action (INT_ACTIONSELECTION + CONTENT)
| Campo | Descrição |
|-------|-----------|
| ACTIONID | FK → action |
| DIMENSIONID | Dimensão |
| STEPID | Step específico |
| CUBEID | Cubo específico |
| VALUE (content) | Valor da seleção |

### Queries úteis
```sql
-- Ver ação com todos os passos
SELECT a.ID, a.NAME, s.STEPORDER, st.NAME AS STEP_TYPE, s.NAME AS STEP_NAME,
       s.SCREENID, s.CUBEID, s.CALLACTIONID, s.READERID
FROM INT_ACTION a
JOIN INT_STEP s ON s.ACTIONID = a.ID
JOIN INT_STEPTYPE st ON st.ID = s.STEPTYPEID
WHERE a.ID = ?
ORDER BY s.STEPORDER;

-- Ver DML actions de um step
SELECT sd.STEPID, sd.SEQUENCE, d.ID AS DML_ID, d.NAME, LEFT(d.STATEMENT, 100) AS SQL_PREVIEW
FROM INT_STEP_DMLACTION sd
JOIN INT_DMLACTION d ON d.ID = sd.DMLACTIONID
WHERE sd.STEPID = ?
ORDER BY sd.SEQUENCE;

-- Ver seleções predefinidas de uma action
SELECT as2.DIMENSIONID, d.NAME, asc2.VALUE, as2.STEPID
FROM INT_ACTIONSELECTION as2
JOIN INT_DIMENSION d ON d.ID = as2.DIMENSIONID
LEFT JOIN INT_ACTIONSELECTIONCONTENT asc2 ON asc2.ACTIONID = as2.ACTIONID AND asc2.DIMENSIONID = as2.DIMENSIONID
WHERE as2.ACTIONID = ?;
```

---

## 22. DML Actions (INT_DMLACTION)

DML Actions são comandos SQL (INSERT/UPDATE/DELETE) executáveis via steps ou interações de componentes.

### INT_DMLACTION
| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | int PK | Identificador |
| NAME | varchar | Nome descritivo |
| STATEMENT | mediumtext | SQL DML com variáveis `${var}` |
| DATABASEDML | tinyint | Se é SQL nativo (vs ORM) |
| JDBCCONNECTIONCONFIGID | int FK | Conexão JDBC destino |
| ISPUBLIC | tinyint | Se é pública |

### Ligação com componentes (INT_SCREENCOMPONENT_DMLACTION)
| Campo | Descrição |
|-------|-----------|
| SCREENCOMPONENTID | FK → componente |
| DMLACTIONID | FK → DML action |
| SEQUENCE | Ordem de execução |

### Queries úteis
```sql
-- Ver DML actions de um componente
SELECT scd.SEQUENCE, d.ID, d.NAME, LEFT(d.STATEMENT, 200) AS SQL_PREVIEW, d.JDBCCONNECTIONCONFIGID
FROM INT_SCREENCOMPONENT_DMLACTION scd
JOIN INT_DMLACTION d ON d.ID = scd.DMLACTIONID
WHERE scd.SCREENCOMPONENTID = ?
ORDER BY scd.SEQUENCE;

-- Ver todas DML actions
SELECT ID, NAME, DATABASEDML, JDBCCONNECTIONCONFIGID, LEFT(STATEMENT, 100) AS SQL_PREVIEW
FROM INT_DMLACTION ORDER BY NAME;
```

---

## 23. Formulários (INT_FORMBUILDER)

Formulários são interfaces de entrada de dados vinculadas a componentes.

### INT_FORMBUILDER
| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | int PK | Identificador |
| NAME | varchar | Nome |
| COMPONENTID | int FK | Componente vinculado |
| DIMENSIONID | int FK | Dimensão de dados |
| COLOR | varchar | Cor do formulário |
| BTNTITLE | varchar | Texto do botão submit |
| FLOATRIGHT | tinyint | Flutuar à direita |
| ADDCHILDREN | tinyint | Permitir filhos |
| CHILDRENFORMID | int FK | Formulário filho |
| MULTIPLECHILDREN | tinyint | Múltiplos filhos |
| IMAGEURL | varchar | Imagem do formulário |
| FORMTITLE | varchar | Título |
| FORMDESCRIPTION | varchar | Descrição |
| CONFIRMATIONMSGTITLE | varchar | Título de confirmação |
| CONFIRMATIONMSGTEXT | text | Texto de confirmação |
| ANOTHERANSWERENABLE | tinyint | Botão "Adicionar outro" |
| CONFIRMATIONMSGENABLE | tinyint | Habilitar confirmação |
| MAKEPUBLIC | tinyint | Formulário público |
| FORMMODALTITLE | varchar | Título do modal |
| FREEDBTABLENAME | varchar | Tabela FreeDB destino |
| JDBCCONNECTIONCONFIGID | int FK | Conexão JDBC |

### Botões do Formulário (INT_FORMBUILDERBUTTON)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | int PK | Identificador |
| TITLE | varchar | Texto |
| ICON | varchar | Ícone |
| TOOLTIP | varchar | Tooltip |
| ACTIONID | int FK | Ação ao clicar |
| TARGETFLAPID | int FK | Aba destino |
| BLOCKCUBEID | int FK | Cubo do bloco |
| BACKGROUNDCOLOR / TEXTCOLOR | varchar | Cores |
| HASCONFIRMATIONMSG | tinyint | Confirmação |
| FORMBUILDERID | int FK | FK → formulário |

### Queries úteis
```sql
-- Ver formulário de um componente
SELECT * FROM INT_FORMBUILDER WHERE COMPONENTID = ?;

-- Ver botões de um formulário
SELECT fb.ID, fb.TITLE, fb.ICON, fb.ACTIONID
FROM INT_FORMBUILDERBUTTON fb WHERE fb.FORMBUILDERID = ?;
```

---

## 24. Detail Modals (INT_DETAILBUILDER)

Detail modals são painéis/modais abertos ao clicar em uma linha de tabela ou componente. Possuem abas (flaps), botões e podem exibir telas, formulários e informações do item clicado.

### INT_DETAILBUILDER
| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | int PK | Identificador |
| NAME | varchar | Nome |
| COMPONENTID | int FK | Componente vinculado |
| DIMENSIONID | int FK | Dimensão master |
| DETAILCOLOR | varchar | Cor do detalhe |
| SCREENID | int FK | Tela padrão |
| LOCKCUBEID | int FK | Cubo para travar edição |
| LOCKMESSAGE | varchar | Mensagem de travamento |
| FREEDBTABLENAME | varchar | Tabela FreeDB |
| FIELDSONLEFT | tinyint | Campos à esquerda |

### Abas do Detail (INT_DETAILBUILDERFLAP)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | int PK | Identificador |
| FLAPNAME | varchar | Nome da aba |
| DETAILBUILDERID | int FK | FK → detail |
| SCREENID | int FK | Tela exibida na aba |
| FORMID | int FK | Formulário da aba |
| SONDIMENSIONID | int FK | Dimensão filho |
| BTNCOMPONENTID | int FK | Componente de botão |
| DETAILBUILDERFLAPTYPE | int | Tipo: 0=tela, 1=formulário, 2=timeline |
| TITLEREFERENCE | int | Ref campo título |
| SUBTITLEREFERENCE | int | Ref campo subtítulo |
| DESCREFERENCE | int | Ref campo descrição |
| DATEREFERENCE | int | Ref campo data |
| IMAGEREFERENCE | int | Ref campo imagem |
| ORDER | int | Ordem da aba |
| OPENFORMINDIALOG | tinyint | Abrir form em dialog |
| MODULEID | int FK | Módulo |
| EDITINGFORMID | int FK | Formulário de edição |
| CANDELETEINFO | tinyint | Permitir excluir |
| LINKCUBEID | int FK | Cubo de link |
| SQLTIMELINECONFIG | mediumtext | Config SQL da timeline |
| SQLTIMELINESCREENCOMPONENTID | int FK | Componente da timeline |

### Botões do Detail (INT_DETAILBUILDERBUTTON)
| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | int PK | Identificador |
| TITLE | varchar | Texto |
| ICON | varchar | Ícone |
| ACTIONID | int FK | Ação ao clicar |
| DETAILID | int FK | FK → outro detail (abrir detalhe dentro de detalhe) |
| TARGETFLAPID | int FK | Aba destino |
| DETAILBUILDERID | int FK | FK → detail builder |
| BACKGROUNDCOLOR / TEXTCOLOR | varchar | Cores |
| HASCONFIRMATIONMSG | tinyint | Confirmação |
| SCREENID / MODULEID | int FK | Tela/módulo ao clicar |
| EXECUTIONTYPE | varchar | Tipo de execução |
| SCREENPOSITION | varchar | Posição da tela |
| SCREENHEIGHT / SCREENWIDTH | int | Tamanho |
| FLOATSCREEN | tinyint | Tela flutuante |
| CLOSEAFTEREXECUTE | tinyint | Fechar após executar |
| CLOSEALLMODALS | tinyint | Fechar todos modais |

### Queries úteis
```sql
-- Ver detail builder de um componente
SELECT * FROM INT_DETAILBUILDER WHERE COMPONENTID = ?;

-- Ver abas do detail
SELECT df.ID, df.FLAPNAME, df.DETAILBUILDERFLAPTYPE, df.SCREENID, df.FORMID, df.ORDER
FROM INT_DETAILBUILDERFLAP df
WHERE df.DETAILBUILDERID = ?
ORDER BY df.ORDER;

-- Ver botões do detail
SELECT db.ID, db.TITLE, db.ICON, db.ACTIONID, db.DETAILID
FROM INT_DETAILBUILDERBUTTON db
WHERE db.DETAILBUILDERID = ?;
```

---

## 25. Interações de Componentes (INT_LABELDETAILS)

O INT_LABELDETAILS configura o que acontece quando o usuário **interage** (clica) com um componente. É o hub central de interações.

### INT_LABELDETAILS
| Campo | Tipo | Descrição |
|-------|------|-----------|
| SCREENCOMPONENTID | int PK | Componente |
| CUSTOMMODALSCREENID | int FK | Tela a abrir em modal |
| CUSTOMMODALDETAILID | int FK | Detail modal a abrir |
| ACTIVECUSTOMMODAL | tinyint | Ativar modal |
| ACTIVECUSTOMDETAIL | tinyint | Ativar detail |
| CUSTOMMODALFLOATING | tinyint | Modal flutuante |
| CUSTOMMODALHEIGHT / WIDTH | float | Tamanho do modal (0-100%) |
| CUSTOMMODALUSETITLE | tinyint | Usar título no modal |
| CUSTOMMODALTITLE | varchar | Título customizado |
| CUSTOMMODALTRANSITIONSIDE | varchar | Lado da animação |
| ACTIONID | int FK | Ação a executar |
| ACTIVEACTION | int | Se ação está ativa |
| CUSTOMFORMID | int FK | Formulário a abrir |
| CUSTOMEDITINGFORMID | int FK | Formulário de edição |
| INTERACTIONTYPE | varchar | Tipo: FORM, MODAL, DETAIL, ACTION, GOTOSCREEN |
| CUSTOMINTERACTIONJSON | varchar | Metadados JSON (columnName, etc.) |
| REBUILDLAYOUT | tinyint | Recarregar layout ao abrir |
| TITLE / SUBTITLE | varchar/text | Cabeçalho |
| BACKGROUNDCOLOR | varchar | Cor de fundo |

### Tipos de Interação (InteractionType)
| Tipo | Descrição | Campos usados |
|------|-----------|---------------|
| **FORM** | Abre formulário | CUSTOMFORMID |
| **MODAL** | Abre tela em modal | CUSTOMMODALSCREENID, HEIGHT/WIDTH |
| **DETAIL** | Abre detalhe com abas | CUSTOMMODALDETAILID |
| **ACTION** | Executa ação | ACTIONID |
| **GOTOSCREEN** | Navega para tela | CUSTOMMODALSCREENID |
| **DMLACTION** | Executa DML | via INT_SCREENCOMPONENT_DMLACTION |

### Master-Detail (INT_MASTERDETAIL) — Componentes afetados
| Campo | Descrição |
|-------|-----------|
| SCREENCOMPONENTID | Componente que dispara |
| AFFECTEDSCREENCOMPONENTID | Componente que atualiza |

### INT_AFFECTED_COMPONENTS — Componentes afetados (alternativa)
| Campo | Descrição |
|-------|-----------|
| SCREENCOMPONENTID | Componente que dispara |
| AFFECTEDSCREENCOMPONENTID | Componente que atualiza |

### Master-Detail Seleções (INT_MASTERDETAILSELECTIONCONTENT)
| Campo | Descrição |
|-------|-----------|
| SCREENCOMPONENTID | Componente |
| DIMENSIONID | Dimensão filtrada |
| VALUE | Valor selecionado |
| TOKEN | Token de sessão |
| SCREENID | Tela |

### Fluxo de interação completo
```
Usuário clica no componente
  ↓
LabelDetails.get(screenComponentId)
  ├─ Lê INTERACTIONTYPE
  ├─ Resolve affectedComponentsIds (INT_AFFECTED_COMPONENTS)
  └─ Expande customVariableInterationConfig
  ↓
Baseado no InteractionType:
  ├─ FORM → FormBuilderService.get(CUSTOMFORMID)
  ├─ MODAL → Abre CUSTOMMODALSCREENID como modal (float/side)
  ├─ DETAIL → DetailBuilderService.get(CUSTOMMODALDETAILID)
  │    └─ Carrega abas (flaps), botões, formulários
  ├─ ACTION → ActionService.execute(ACTIONID)
  │    └─ Executa steps em sequência
  ├─ GOTOSCREEN → Navega para CUSTOMMODALSCREENID
  └─ DMLACTION → DMLActionService.execute(dmlActions)
  ↓
Após a interação:
  ├─ Refresh affectedComponents
  └─ WebSocket notifica o frontend
```

### Queries úteis
```sql
-- Ver interação configurada em um componente
SELECT ld.INTERACTIONTYPE, ld.ACTIONID, ld.CUSTOMFORMID, ld.CUSTOMMODALSCREENID,
       ld.CUSTOMMODALDETAILID, ld.CUSTOMMODALHEIGHT, ld.CUSTOMMODALWIDTH,
       ld.CUSTOMMODALFLOATING, ld.CUSTOMMODALTRANSITIONSIDE
FROM INT_LABELDETAILS ld WHERE ld.SCREENCOMPONENTID = ?;

-- Ver componentes afetados por uma interação
SELECT ac.AFFECTEDSCREENCOMPONENTID, sc.TITLE, sc.TYPEID
FROM INT_AFFECTED_COMPONENTS ac
JOIN INT_SCREENCOMPONENT sc ON sc.ID = ac.AFFECTEDSCREENCOMPONENTID
WHERE ac.SCREENCOMPONENTID = ?;

-- Ver DML actions de um componente
SELECT scd.SEQUENCE, da.ID, da.NAME, LEFT(da.STATEMENT, 200) AS SQL_PREVIEW
FROM INT_SCREENCOMPONENT_DMLACTION scd
JOIN INT_DMLACTION da ON da.ID = scd.DMLACTIONID
WHERE scd.SCREENCOMPONENTID = ?
ORDER BY scd.SEQUENCE;
```

---

## 26. Outros Componentes

### Container (TYPEID=14) — INT_CONTAINER
Agrupador visual com header, padding, bordas e sombra.

### Botão (TYPEID=15) — INT_BUTTON
71 campos cobrindo texto, ícone, cores por estado (normal/active/hover/disabled), ações.

### Funil (TYPEID=30) — INT_FUNNELCOMPONENT
| Campo | Descrição |
|-------|-----------|
| BLOCKID | FK → bloco |
| COLOR | Cor da camada |
| LABEL | Rótulo |

### Mapa (TYPEID=31) — INT_MAPCOMPONENT
| Campo | Descrição |
|-------|-----------|
| MAPTYPE | Tipo do mapa |
| REGIONCODE | Código da região |
| MAINCOLOR | Cor principal |
| BLOCKVALUE/BLOCKLAT/BLOCKLONG | Blocos de valor, lat, long |

### Barra de Progresso (TYPEID=34) — INT_PROGRESSBAR
| Campo | Descrição |
|-------|-----------|
| PRIMARYCOLOR / SECONDARYCOLOR | Cores |
| PRIMARYPERCENTAGE / SECONDARYPERCENTAGE | Percentuais |

### Lista (TYPEID=37) — INT_LISTCOMPONENTVERSION
Layout customizado com múltiplas versões, altura, largura, cores, bordas.

### Dive/Drill (TYPEID=38) — INT_DIVE
Drill-down com SQL queries e mapeamento de dimensões.

---

## 27. Relacionamentos entre Tabelas — Mapa Completo

```
INT_SCREEN (1) ──→ (N) INT_SCREENCOMPONENT (via SCREENID)
INT_SCREEN (1) ──→ (1) INT_FILTERBAR (via FILTERBARID)
INT_SCREEN (1) ──→ (N) INT_SCREENSELECTION ──→ (N) INT_SCREENSELECTIONCONTENT
INT_SCREENCOMPONENT (1) ──→ (1) INT_SOURCE (SCREENCOMPONENTID)
INT_SCREENCOMPONENT (1) ──→ (1) INT_LABELDETAILS (SCREENCOMPONENTID)
INT_SCREENCOMPONENT (1) ──→ (N) INT_HTMLCOMPONENTVERSION (SCREENCOMPONENTID)
INT_SCREENCOMPONENT (1) ──→ (1) INT_CONTAINER (SCREENCOMPONENTID)
INT_SOURCE (1) ──→ (N) INT_SOURCEAXIS (eixos do source)
INT_SOURCE (1) ──→ (N) INT_SOURCESELECTION ──→ (N) INT_SOURCESELECTIONCONTENT
INT_SOURCE (1) ──→ (1) INT_DIMENSIONTEMPLATE (via DIMENSIONTEMPLATEID)
INT_SCREENCOMPONENT (1) ──→ (N) INT_BLOCK (via SCREENCOMPONENTID)
INT_BLOCK (N) ──→ (1) INT_CUBE (via CUBEID)
INT_BLOCK (1) ──→ (N) INT_BLOCKMIRRORDIMENSION (mirrors)
INT_BLOCK (1) ──→ (N) INT_BLOCK_DIMENSION_ESCAPED ──→ (N) INT_BLOCK_DIMENSION_ESCAPED_CONTENT
INT_BLOCK (1) ──→ (N) INT_BLOCK_ALERT (alertas)
INT_BLOCK (1) ──→ (N) INT_BLOCKBUTTON (botões)
INT_CUBE (1) ──→ (N) INT_CUBEDIMENSION ──→ INT_DIMENSION
INT_CUBE (1) ──→ (1) INT_TREEREADER (via READERQUERYID)
INT_TREEREADER (1) ──→ (N) INT_TREEREADERCOLUMN
INT_TREEREADER (1) ──→ (N) INT_CUBEREADER_COLUMN
INT_TREEREADER (1) ──→ (N) INT_DATAREADER_CUBE
INT_TREEREADER (N) ──→ (1) INT_JDBCCONNECTIONCONFIG
INT_JDBCCONNECTIONCONFIG (N) ──→ (1) INT_DRIVERCONFIG
INT_FILTERBAR (1) ──→ (N) INT_FILTERBARCONTENT (dimensões na barra)
INT_DIMENSIONTEMPLATE (1) ──→ (N) INT_DIMENSIONTEMPLATEMEMBER
INT_DIMENSIONTEMPLATEMEMBER (1) ──→ (N) INT_DIMENSIONTEMPLATEMEMBERSELECTIONCONTENT
INT_ACTION (1) ──→ (N) INT_STEP (passos da ação)
INT_STEP (N) ──→ (1) INT_STEPTYPE (tipo do passo)
INT_STEP (1) ──→ (N) INT_STEP_DMLACTION ──→ INT_DMLACTION
INT_STEP (1) ──→ (N) INT_STEP_SCREEN (telas do passo)
INT_STEP (1) ──→ (N) INT_STEP_SOURCE (sources do passo)
INT_ACTION (1) ──→ (N) INT_ACTIONSELECTION ──→ (N) INT_ACTIONSELECTIONCONTENT
INT_SCREENCOMPONENT (1) ──→ (1) INT_LABELDETAILS (interação)
INT_SCREENCOMPONENT (1) ──→ (N) INT_SCREENCOMPONENT_DMLACTION ──→ INT_DMLACTION
INT_SCREENCOMPONENT (1) ──→ (N) INT_AFFECTED_COMPONENTS (refresh cascade)
INT_SCREENCOMPONENT (1) ──→ (1) INT_FORMBUILDER ──→ (N) INT_FORMBUILDERBUTTON
INT_SCREENCOMPONENT (1) ──→ (1) INT_DETAILBUILDER
INT_DETAILBUILDER (1) ──→ (N) INT_DETAILBUILDERFLAP (abas)
INT_DETAILBUILDER (1) ──→ (N) INT_DETAILBUILDERBUTTON (botões)
INT_USERSELECTION (por userId) ──→ (N) INT_USERSELECTIONCONTENT
INT_MASTERDETAIL ──→ INT_MASTERDETAILSELECTIONCONTENT
INT_PLAYGROUNDPROFILE (1) ──→ (N) INT_PROFILEUSER (usuários do perfil)
INT_PLAYGROUNDPROFILE (1) ──→ (N) INT_PROFILESCREEN (telas acessíveis)
INT_PLAYGROUNDPROFILE (1) ──→ (N) INT_PROFILEDIMENSION (dimensões configuradas)
INT_PLAYGROUNDPROFILE (1) ──→ (N) INT_PROFILESELECTION ──→ (N) INT_PROFILESELECTIONCONTENT
INT_PLAYGROUNDPROFILE (1) ──→ (N) INT_PROFILEACTION (actions acessíveis)
INT_PLAYGROUNDPROFILE (1) ──→ (N) INT_PROFILECUBE (cubos acessíveis)
INT_SCREEN.PROFILEID ──→ INT_PLAYGROUNDPROFILE (perfil vinculado à tela)
```

---

## 28. Checklist de Investigação

### Bloco retorna valor errado ou constante
1. Identificar cubo: `SELECT CUBEID FROM INT_BLOCK WHERE ID = ?`
2. Ver se é dinâmico: `SELECT READERQUERYID FROM INT_CUBE WHERE ID = ?`
3. Ver mirrors: `SELECT * FROM INT_BLOCKMIRRORDIMENSION WHERE BLOCKID = ?`
4. Traçar rootIds das dimensões do cubo vs AxisX vs Template
5. Verificar dados: `SELECT SUM(VALUE) FROM CUB_X`
6. Verificar CTE vs VIEW estática

### Template DRE mostra mesmo valor em todas as linhas
1. Ver dims do template: quais dims os membros selecionam
2. Comparar rootIds com dims do cubo
3. Se NÃO bate → cubo não suporta filtro do template → **problema de configuração**

### Componente não mostra dados
1. Verificar TYPEID e se tem SOURCE vinculado
2. Verificar se há blocos no source
3. Verificar seleções (tela → source → bloco)
4. Verificar se cubo tem dados

### Gráfico mostra dados errados
1. Verificar CONFIG do source (AxisX, template)
2. Verificar CHARTORIENTATION dos blocos
3. Verificar se blocos estão com HIDE=false

---

## 29. Layout e Responsividade (SIZESJSON)

O posicionamento e dimensionamento de componentes na tela é controlado pelo campo `SIZESJSON` da tabela `INT_SCREENCOMPONENT`. Este campo armazena um JSON com a estrutura de layout.

### Estrutura do SIZESJSON
```json
{
  "sizes": {
    "left": "",        // Distância da borda esquerda (px ou %)
    "top": "",         // Distância da borda superior (px ou %)
    "right": "",       // Distância da borda direita (px ou %)
    "bottom": "",      // Distância da borda inferior (px ou %)
    "width": "",       // Largura (px ou %)
    "height": "",      // Altura (px ou %)
    "minWidth": null,  // Largura mínima
    "maxWidth": null,  // Largura máxima
    "minHeight": null, // Altura mínima
    "maxHeight": null, // Altura máxima
    "centerY": "",     // Centro vertical (% sem símbolo, ex: 50)
    "centerX": ""      // Centro horizontal (% sem símbolo, ex: 50)
  }
}
```

### Regras de Ancoragem (left, top, right, bottom)
- Definem distância do componente em relação às bordas da tela
- Unidades: `px` (pixels) ou `%` (percentual)
- Se `left` + `right` definidos → largura é calculada automaticamente (não precisa `width`)
- Se `top` + `bottom` definidos → altura é calculada automaticamente

### Regras de Dimensionamento (width, height)
- Unidades: `px` ou `%`
- Podem ter unidades mistas: `width: "300px"`, `height: "100%"` é válido
- Suporta `calc()`: `width: "calc(50% - 36px)"`

### Centralização (centerX, centerY)
- `centerY`: Distância percentual do centro vertical até o topo. **Obrigatório se NENHUM top/bottom definido.**
- `centerX`: Distância percentual do centro horizontal até a esquerda. **Obrigatório se NENHUM left/right definido.**
- Valor é número puro SEM `%` (ex: `50` para centralizar)
- Se top ou bottom estiver definido → `centerY` deve ser `""`
- Se left ou right estiver definido → `centerX` deve ser `""`

### Z-index (campo Z no componente)
- Controla ordem de empilhamento (maior = na frente)
- Usar z apenas quando necessário (modais, popups, cards sobre bordas)

### Modelo de Fluxo Vertical
Para layouts robustos, construir a tela **de cima para baixo**:
1. Primeiro componente: `top: "24px"` (padding da tela)
2. Próximo componente: `top = top_anterior + height_anterior + gap`
3. Para linhas com múltiplos componentes, usar o mais alto como referência

### Padrões de Layout Comuns

**Header full-width:**
```json
{"sizes":{"left":"0px","top":"0px","right":"0px","bottom":"","width":"","height":"80px","minWidth":null,"maxWidth":null,"minHeight":null,"maxHeight":null,"centerY":"","centerX":""}}
```

**Dois componentes lado a lado (50%/50%):**
- Esquerdo: `left:"24px"`, `width:"calc(50% - 36px)"`, `right: null`
- Direito: `left:"calc(50% + 12px)"`, `right:"24px"`, `width: null`

**Componente centralizado:**
```json
{"sizes":{"left":"","top":"","right":"","bottom":"","width":"80%","height":"300px","minWidth":null,"maxWidth":null,"minHeight":null,"maxHeight":null,"centerY":50,"centerX":50}}
```

**Botão fixo canto inferior esquerdo:**
```json
{"sizes":{"left":"20px","top":"","right":"","bottom":"20px","width":"100px","height":"40px","minWidth":null,"maxWidth":null,"minHeight":null,"maxHeight":null,"centerY":"","centerX":""}}
```

### Regras de Altura Mínima
- **Gráficos e Tabelas**: Altura mínima de 350px. NÃO usar âncora `bottom` — usar `top` + `height` em px.
- Componentes com altura flexível (top + bottom sem height) esticam para preencher.

### Regras de Design
- **Proibição de sobreposição**: Componentes NÃO devem se sobrepor (exceto bordas atrás de tabelas/inputs)
- **Espaçamento uniforme**: Gap entre componentes deve ser consistente (geralmente 24px)
- **Bordas (COMPONENT_BORDA)**: Usar atrás de TABLE e conjuntos de INPUTs. Se tem subtítulo: componente interno 80px abaixo da borda. Sem subtítulo: 60px.
- **NÃO usar borda atrás de**: BARCHART, AREACHART, PRETTY_LIST, GENERAL_LIST, GENERAL_KANBAN, PIECHART (esses já têm borda nativa via showBorder)
- **Componentes com showBorder**: Sempre ativar `title`, `subtitle` e `showBorder: "true"` quando disponíveis

### Campos legados de posicionamento
O INT_SCREENCOMPONENT também possui campos de grid legados (X, Y, W, H em inteiros e PBX, PBY, PBW, PBH em decimal para percentual). O `SIZESJSON` é o sistema moderno e tem prioridade.

### Queries úteis — Layout
```sql
-- Ver layout de todos componentes de uma tela
SELECT sc.ID, sc.TYPEID, sc.TITLE, sc.X, sc.Y, sc.W, sc.H,
       sc.PBX, sc.PBY, sc.PBW, sc.PBH, sc.Z, sc.SIZESJSON
FROM INT_SCREENCOMPONENT sc
WHERE sc.SCREENID = ?
ORDER BY sc.Y, sc.X;

-- Atualizar posição de um componente
UPDATE INT_SCREENCOMPONENT SET SIZESJSON = '{"sizes":{"left":"24px","top":"24px","right":"24px","bottom":"","width":"","height":"400px","minWidth":null,"maxWidth":null,"minHeight":null,"maxHeight":null,"centerY":"","centerX":""}}'
WHERE ID = ?;
```

---

## 30. Técnicas de Investigação Colaborativa

### Filosofia de Investigação

O usuário pode ser um **PO** (Product Owner) ou **Consultor** que conhece o projeto profundamente. A investigação deve ser **colaborativa**: você investiga tecnicamente enquanto o usuário fornece contexto de negócio e valida hipóteses. **Sempre pergunte ao usuário o que for necessário** e peça para ele testar comportamentos na interface quando isso ajudar a confirmar a causa raiz.

### Caso de Referência: "Bloco E com valor zerado" (HP/Tela 509)

Este caso real demonstra o fluxo ideal de investigação:

**Sintoma reportado pelo PO:** "O Bloco E mostra um valor estranho próximo de zero (-0.000001...) quando deveria mostrar ~108M"

**Passo 1 — Identificar o componente e o bloco**
```sql
-- Localizar o bloco E na tela 509
SELECT b.ID, b.NAME, b.CUBEID, b.TYPE, b.FORMULA
FROM INT_BLOCK b
JOIN INT_SCREENCOMPONENT sc ON sc.ID = b.SCREENCOMPONENTID
WHERE sc.SCREENID = 509 AND b.NAME = 'E';
```

**Passo 2 — Comparar com bloco que funciona**
```sql
-- Comparar mirrors do Bloco E vs Bloco B (que funciona)
SELECT 'BLOCO_E' AS BLOCO, bmd.DIMENSIONID, d.NAME
FROM INT_BLOCKMIRRORDIMENSION bmd
JOIN INT_DIMENSION d ON d.ID = bmd.DIMENSIONID
WHERE bmd.BLOCKID = <blocoE_id>
UNION ALL
SELECT 'BLOCO_B', bmd.DIMENSIONID, d.NAME
FROM INT_BLOCKMIRRORDIMENSION bmd
JOIN INT_DIMENSION d ON d.ID = bmd.DIMENSIONID
WHERE bmd.BLOCKID = <blocoB_id>;
```

**Passo 3 — Verificar se o cubo possui a dimensão necessária**
```sql
-- O cubo do bloco E tem a dimensão usada pelo DimensionTemplate?
SELECT cd.CUBEID, cd.DIMENSIONID, d.NAME
FROM INT_CUBEDIMENSION cd
JOIN INT_DIMENSION d ON d.ID = cd.DIMENSIONID
WHERE cd.CUBEID = <cubeId>;
-- Se dimensão do template NÃO aparece aqui → NÃO há filtro → soma tudo
```

**Passo 4 — Traçar rootIds para confirmar incompatibilidade**
```sql
-- Traçar a cadeia de SONID até a raiz
WITH RECURSIVE DIM_TREE AS (
  SELECT ID, NAME, SONID, 0 AS DEPTH FROM INT_DIMENSION WHERE ID = <dimId>
  UNION ALL
  SELECT d.ID, d.NAME, d.SONID, dt.DEPTH + 1
  FROM INT_DIMENSION d JOIN DIM_TREE dt ON d.ID = dt.SONID
)
SELECT * FROM DIM_TREE;
```

**Passo 5 — Prova definitiva: SUM sem filtro = valor do bug**
```sql
-- Se SUM(VALUE) do cubo inteiro = valor "estranho" → confirma ausência de filtro
SELECT SUM(VALUE) FROM CUB_<cubeId>;
-- Resultado = -0.0000010082731023430824 = EXATO valor do bug!
```

**Passo 6 — Prova contrária: SUM com filtro correto = valor esperado**
```sql
-- Aplicar o filtro que DEVERIA ser aplicado → valor correto
SELECT SUM(VALUE) FROM CUB_<cubeId>
WHERE ID_<dimId> IN ('val1', 'val2', ...);
-- Resultado = 108M = valor esperado pelo PO
```

**Conclusão documentada para o PO:**
> O cubo CUB_835 não possui a dimensão 1188 necessária para o DimensionTemplate 11 aplicar os filtros por linha. Sem essa dimensão, o sistema faz SUM de TODOS os valores do cubo, incluindo positivos e negativos que se cancelam, resultando em ≈0. **Isso é um erro de configuração/consultoria, não um bug de código.**

### Técnicas Essenciais de Investigação

#### 1. Sempre compare com algo que funciona
Quando um componente mostra dados errados, encontre outro na mesma tela que funciona e compare:
- Mirrors dos blocos
- Cubos utilizados
- Seleções aplicadas
- DimensionTemplate

#### 2. Investigue de cima para baixo
```
Tela (SCREENID) → Componente (SCREENCOMPONENTID) → Source → Blocos → Cubo → Dados
```
- Em cada nível, valide se a configuração está correta
- Pergunte ao PO: "Este componente deveria mostrar os dados de qual cubo/tabela?"

#### 3. Use endpoints GET para validar dados renderizados
```bash
# Ver o que o frontend realmente recebe
curl -s GET "<URL>/sourceContent/<sourceId>?format=JSON" -H "Authorization: Bearer <TOKEN>"
```
Se o endpoint retorna o valor errado → o problema é no backend/configuração.
Se o endpoint retorna o valor certo → o problema pode ser no frontend.

#### 4. Pergunte ao PO/Consultor
Perguntas estratégicas que aceleram a investigação:
- "Esse componente já funcionou corretamente antes? Quando parou?"
- "Esse bloco deveria usar qual cubo/tabela?"
- "Quais dimensões/filtros deveriam ser aplicados?"
- "Existe outro componente na mesma tela que mostra dados similares e funciona?"
- "Vocês fizeram alguma alteração de configuração recentemente?"
- "Pode abrir essa tela e me dizer se o valor muda quando você troca o filtro X?"

#### 5. Peça testes ao PO
- "Pode trocar o filtro de [dimensão] e me dizer se o valor muda?"
- "Pode comparar com outro usuário? (verificar se é seleção de perfil)"
- "Pode abrir o modo de edição e verificar se os dados estão lá?"

#### 6. Isole variáveis com queries progressivas
```sql
-- Nível 1: Cubo tem dados?
SELECT COUNT(*), SUM(VALUE) FROM CUB_<id>;

-- Nível 2: Cubo com filtro da tela
SELECT SUM(VALUE) FROM CUB_<id> WHERE ID_<dim> IN (...);

-- Nível 3: Cubo com TODOS os filtros que deveriam ser aplicados
SELECT SUM(VALUE) FROM CUB_<id>
WHERE ID_<dim1> IN (...) AND ID_<dim2> IN (...);
```

#### 7. Diferencie bug de código vs erro de configuração
| Sinal | Bug de Código | Erro de Configuração |
|-------|--------------|---------------------|
| Afeta TODOS os componentes | Sim | Não |
| Dados no cubo estão corretos | Sim | Sim |
| SUM sem filtro = valor exibido | → falta filtro (config) | ← |
| Bloco funciona em outra tela | → config desta tela | ← |
| Mirrors diferentes entre blocos | → config dos mirrors | ← |
| rootId não bate com cubo | → config das dimensões | ← |
| Comportamento muda entre usuários | → perfil/seleção | ← |

#### 8. Documente conclusões de forma clara
Ao concluir, apresente ao PO:
1. **O que está acontecendo** (sintoma)
2. **Por que está acontecendo** (causa raiz técnica)
3. **Provas** (queries com resultados)
4. **Classificação**: Bug de código ou erro de configuração
5. **Solução proposta** (com plano de execução se for alteração)

---

## 31. Análise de Impacto — Rastreabilidade Completa

Quando o consultor/PO solicitar uma alteração (ex: "adicionar dimensão no cubo X", "alterar reader Y"), **SEMPRE execute uma análise de impacto** antes de propor o plano. Liste TODOS os locais afetados com rastreabilidade completa até tela/componente/bloco/action.

### Query Master — Onde um CUBO é utilizado

Execute TODAS as queries abaixo, substituindo `?` pelo ID do cubo. Cada resultado é um ponto de impacto que precisa ser avaliado.

#### 1. Blocos que usam o cubo (→ Tela, Componente, Tipo)
```sql
SELECT b.ID AS BLOCK_ID, b.NAME AS BLOCK_NAME, b.TYPE,
       sc.ID AS COMPONENT_ID, sc.TITLE AS COMPONENT_TITLE, sc.TYPEID,
       s.ID AS SCREEN_ID, s.NAME AS SCREEN_NAME
FROM INT_BLOCK b
JOIN INT_SCREENCOMPONENT sc ON sc.ID = b.SCREENCOMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE b.CUBEID = ?
ORDER BY s.NAME, sc.TITLE;
```

#### 2. Blocos com virtualCubeId (cubos calculados)
```sql
SELECT b.ID AS BLOCK_ID, b.NAME, sc.TITLE, s.NAME AS SCREEN_NAME
FROM INT_BLOCK b
JOIN INT_SCREENCOMPONENT sc ON sc.ID = b.SCREENCOMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE b.VIRTUALCUBEID = ?;
```

#### 3. Blocos com originalCubeId
```sql
SELECT b.ID, b.NAME, sc.TITLE, s.NAME AS SCREEN_NAME
FROM INT_BLOCK b
JOIN INT_SCREENCOMPONENT sc ON sc.ID = b.SCREENCOMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE b.ORIGINALCUBEID = ?;
```

#### 4. Blocos com timeSeriesAttCubeId
```sql
SELECT b.ID, b.NAME, sc.TITLE, s.NAME AS SCREEN_NAME
FROM INT_BLOCK b
JOIN INT_SCREENCOMPONENT sc ON sc.ID = b.SCREENCOMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE b.TIMESERIESATTCUBEID = ?;
```

#### 5. Seleções de tela que filtram pelo cubo
```sql
SELECT ss.SCREENID, s.NAME AS SCREEN_NAME, ss.DIMENSIONID, d.NAME AS DIM_NAME
FROM INT_SCREENSELECTION ss
JOIN INT_SCREEN s ON s.ID = ss.SCREENID
JOIN INT_DIMENSION d ON d.ID = ss.DIMENSIONID
WHERE ss.CUBEID = ?;
```

#### 6. Seleções temporárias de tela
```sql
SELECT sst.SCREENID, s.NAME, sst.DIMENSIONID, d.NAME
FROM INT_SCREENSELECTION_TEMP sst
JOIN INT_SCREEN s ON s.ID = sst.SCREENID
JOIN INT_DIMENSION d ON d.ID = sst.DIMENSIONID
WHERE sst.CUBEID = ?;
```

#### 7. Seleções de source que filtram pelo cubo
```sql
SELECT ss.SCREENCOMPONENTID, sc.TITLE, s.NAME AS SCREEN_NAME, ss.DIMENSIONID, d.NAME AS DIM_NAME
FROM INT_SOURCESELECTION ss
JOIN INT_SCREENCOMPONENT sc ON sc.ID = ss.SCREENCOMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
JOIN INT_DIMENSION d ON d.ID = ss.DIMENSIONID
WHERE ss.CUBEID = ?;
```

#### 8. Seleções escaped de bloco vinculadas ao cubo
```sql
SELECT bde.BLOCKID, b.NAME AS BLOCK_NAME, sc.TITLE, s.NAME AS SCREEN_NAME, bde.DIMENSIONID, d.NAME AS DIM_NAME
FROM INT_BLOCK_DIMENSION_ESCAPED bde
JOIN INT_BLOCK b ON b.ID = bde.BLOCKID
JOIN INT_SCREENCOMPONENT sc ON sc.ID = b.SCREENCOMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
JOIN INT_DIMENSION d ON d.ID = bde.DIMENSIONID
WHERE bde.CUBEID = ?;
```

#### 9. Linhas de DimensionTemplate que referenciam o cubo
```sql
SELECT dtm.ID, dtm.DESCR, dtm.CUBEID, dt.NAME AS TEMPLATE_NAME
FROM INT_DIMENSIONTEMPLATEMEMBER dtm
JOIN INT_DIMENSIONTEMPLATE dt ON dt.ID = dtm.DIMENSIONTEMPLATEID
WHERE dtm.CUBEID = ?;
```

#### 10. Cubos espelho (mirrors) do cubo
```sql
SELECT c.ID AS MIRROR_CUBE_ID, c.NAME AS MIRROR_NAME, c.MIRROREDCUBEID
FROM INT_CUBE c WHERE c.MIRROREDCUBEID = ?;
```

#### 11. Readers que alimentam o cubo (INT_DATAREADER_CUBE)
```sql
SELECT drc.TREEREADERID, tr.NAME AS READER_NAME, tr.READER_TYPE, drc.VALUE_REF_COL
FROM INT_DATAREADER_CUBE drc
JOIN INT_TREEREADER tr ON tr.ID = drc.TREEREADERID
WHERE drc.CUBEID = ?;
```

#### 12. Readers cujo SQL referencia CUB_X ou CC_X
```sql
SELECT tr.ID, tr.NAME, tr.READER_TYPE, LEFT(tr.QUERY, 200) AS QUERY_PREVIEW
FROM INT_TREEREADER tr
WHERE tr.QUERY LIKE CONCAT('%CUB_', ?, '%')
   OR tr.QUERY LIKE CONCAT('%CC_', ?, '%');
```

#### 13. DML Actions cujo SQL referencia CUB_X ou CC_X
```sql
SELECT d.ID, d.NAME, LEFT(d.STATEMENT, 200) AS SQL_PREVIEW
FROM INT_DMLACTION d
WHERE d.STATEMENT LIKE CONCAT('%CUB_', ?, '%')
   OR d.STATEMENT LIKE CONCAT('%CC_', ?, '%');
```

#### 14. Steps de Action que usam o cubo
```sql
SELECT st.CUBEID, a.ID AS ACTION_ID, a.NAME AS ACTION_NAME,
       st.STEPORDER, stp.NAME AS STEP_TYPE_NAME
FROM INT_STEP st
JOIN INT_ACTION a ON a.ID = st.ACTIONID
JOIN INT_STEPTYPE stp ON stp.ID = st.STEPTYPEID
WHERE st.CUBEID = ?;
```

#### 15. Seleções de Action vinculadas ao cubo
```sql
SELECT asel.ACTIONID, a.NAME AS ACTION_NAME, asel.STEPID, asel.DIMENSIONID, d.NAME AS DIM_NAME
FROM INT_ACTIONSELECTION asel
JOIN INT_ACTION a ON a.ID = asel.ACTIONID
JOIN INT_DIMENSION d ON d.ID = asel.DIMENSIONID
WHERE asel.CUBEID = ?;
```

#### 16. Seleções de execução de Action
```sql
SELECT aes.CUBEID, aes.DIMENSIONID, d.NAME
FROM INT_ACTIONEXECUTIONSELECTION aes
JOIN INT_DIMENSION d ON d.ID = aes.DIMENSIONID
WHERE aes.CUBEID = ?;
```

#### 17. Dive/Drill que usa o cubo
```sql
SELECT dv.ID, dv.NAME, dv.CUBEID, LEFT(dv.QUERY, 200) AS QUERY_PREVIEW
FROM INT_DIVE dv WHERE dv.CUBEID = ?;
```

#### 18. Detail Builder com lock no cubo
```sql
SELECT db.ID, db.NAME, db.COMPONENTID, sc.TITLE, s.NAME AS SCREEN_NAME
FROM INT_DETAILBUILDER db
JOIN INT_SCREENCOMPONENT sc ON sc.ID = db.COMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE db.LOCKCUBEID = ?;
```

#### 19. DetailBuilderFlap com link ao cubo
```sql
SELECT dbf.ID, dbf.FLAPNAME, db.NAME AS DETAIL_NAME, sc.TITLE, s.NAME AS SCREEN_NAME
FROM INT_DETAILBUILDERFLAP dbf
JOIN INT_DETAILBUILDER db ON db.ID = dbf.DETAILBUILDERID
JOIN INT_SCREENCOMPONENT sc ON sc.ID = db.COMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE dbf.LINKCUBEID = ?;
```

#### 20. Botões (Block, Detail, Form) que referenciam o cubo
```sql
SELECT 'BLOCKBUTTON' AS TIPO, bb.ID, bb.TITLE, b.NAME AS PARENT, sc.TITLE AS COMPONENT, s.NAME AS SCREEN
FROM INT_BLOCKBUTTON bb
JOIN INT_BLOCK b ON b.ID = bb.BLOCKID
JOIN INT_SCREENCOMPONENT sc ON sc.ID = b.SCREENCOMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE bb.BLOCKCUBEID = ?
UNION ALL
SELECT 'DETAILBUTTON', dbb.ID, dbb.TITLE, db.NAME, sc.TITLE, s.NAME
FROM INT_DETAILBUILDERBUTTON dbb
JOIN INT_DETAILBUILDER db ON db.ID = dbb.DETAILBUILDERID
JOIN INT_SCREENCOMPONENT sc ON sc.ID = db.COMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE dbb.BLOCKCUBEID = ?
UNION ALL
SELECT 'FORMBUTTON', fbb.ID, fbb.TITLE, fb.NAME, sc.TITLE, s.NAME
FROM INT_FORMBUILDERBUTTON fbb
JOIN INT_FORMBUILDER fb ON fb.ID = fbb.FORMBUILDERID
JOIN INT_SCREENCOMPONENT sc ON sc.ID = fb.COMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE fbb.BLOCKCUBEID = ?;
```

#### 21. Botões de tela (INT_BUTTON)
```sql
SELECT bt.ID, bt.TITLE, sc.TITLE AS COMPONENT, s.NAME AS SCREEN
FROM INT_BUTTON bt
JOIN INT_SCREENCOMPONENT sc ON sc.ID = bt.SCREENCOMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE bt.CUBEID = ? OR bt.CUBEIDDISABLED = ?;
```

#### 22. Perfil que referencia o cubo
```sql
SELECT pp.ID, pp.NAME FROM INT_PLAYGROUNDPROFILE pp WHERE pp.CUBEID = ?;
```

#### 23. ProfileCube
```sql
SELECT pc.PROFILEID, pp.NAME AS PROFILE_NAME
FROM INT_PROFILECUBE pc
JOIN INT_PLAYGROUNDPROFILE pp ON pp.ID = pc.PROFILEID
WHERE pc.CUBEID = ?;
```

#### 24. Tabs que usam o cubo
```sql
SELECT t.ID, t.NAME, t.SCREENID, s.NAME AS SCREEN_NAME
FROM INT_TAB t
JOIN INT_SCREEN s ON s.ID = t.SCREENID
WHERE t.CUBEID = ?;
```

#### 25. Dimensões dinâmicas vinculadas ao cubo
```sql
SELECT d.ID, d.NAME FROM INT_DIMENSION d WHERE d.DYNAMICCUBEID = ?;
```

#### 26. Componente com auto-increment
```sql
SELECT sc.ID, sc.TITLE, sc.TYPEID, s.NAME AS SCREEN_NAME
FROM INT_SCREENCOMPONENT sc
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE sc.AUTOINCREMENTCUBEID = ?;
```

#### 27. LabelDetails com cardboard order
```sql
SELECT ld.SCREENCOMPONENTID, sc.TITLE, s.NAME AS SCREEN_NAME
FROM INT_LABELDETAILS ld
JOIN INT_SCREENCOMPONENT sc ON sc.ID = ld.SCREENCOMPONENTID
JOIN INT_SCREEN s ON s.ID = sc.SCREENID
WHERE ld.CARDBOARDORDERCUBEID = ?;
```

#### 28. Cubos de automação (formatação condicional)
```sql
SELECT c.ID, c.NAME,
  CASE
    WHEN c.AUTOMATIONCUBEID = ? THEN 'AUTOMATION_VALUE'
    WHEN c.AUTOMATIONMAPCUBEID = ? THEN 'AUTOMATION_MAP'
    WHEN c.AUTOMATIONCOLORCUBEID = ? THEN 'AUTOMATION_COLOR'
    WHEN c.AUTOMATIONBACKGROUNDCOLORCUBEID = ? THEN 'AUTOMATION_BG_COLOR'
    WHEN c.AUTOMATIONBOLDCUBEID = ? THEN 'AUTOMATION_BOLD'
    WHEN c.AUTOMATIONPREFIXCUBEID = ? THEN 'AUTOMATION_PREFIX'
    WHEN c.AUTOMATIONSUFFIXCUBEID = ? THEN 'AUTOMATION_SUFFIX'
    WHEN c.AUTOMATIONDECIMALDIGITSCUBEID = ? THEN 'AUTOMATION_DECIMALS'
    WHEN c.AUTOMATIONAUXQUERYCUBEID = ? THEN 'AUTOMATION_AUX_QUERY'
    WHEN c.AUTOMATIONESCAPEDEFAULTDIMENSIONAGGCUBEID = ? THEN 'AUTOMATION_ESCAPE_AGG'
  END AS TIPO_REFERENCIA
FROM INT_CUBE c
WHERE c.AUTOMATIONCUBEID = ? OR c.AUTOMATIONMAPCUBEID = ?
   OR c.AUTOMATIONCOLORCUBEID = ? OR c.AUTOMATIONBACKGROUNDCOLORCUBEID = ?
   OR c.AUTOMATIONBOLDCUBEID = ? OR c.AUTOMATIONPREFIXCUBEID = ?
   OR c.AUTOMATIONSUFFIXCUBEID = ? OR c.AUTOMATIONDECIMALDIGITSCUBEID = ?
   OR c.AUTOMATIONAUXQUERYCUBEID = ? OR c.AUTOMATIONESCAPEDEFAULTDIMENSIONAGGCUBEID = ?;
```

#### 29. Seleções de usuário vinculadas ao cubo
```sql
SELECT us.USERID, u.USERNAME, us.DIMENSIONID, d.NAME AS DIM_NAME
FROM INT_USERSELECTION us
JOIN INT_USERS u ON u.ID = us.USERID
JOIN INT_DIMENSION d ON d.ID = us.DIMENSIONID
WHERE us.CUBEID = ?;
```

#### 30. CalcBlock e CalcSource
```sql
SELECT 'CALCBLOCK' AS TIPO, cb.ID, cb.NAME
FROM INT_CALCBLOCK cb WHERE cb.CUBEID = ?
UNION ALL
SELECT 'CALCSOURCE', cs.ID, cs.NAME
FROM INT_CALCSOURCE cs WHERE cs.CUBEID = ?;
```

#### 31. Dataset e DE (Data Explorer)
```sql
SELECT 'DATASET' AS TIPO, dc.DATASETID, dc.CUBEID
FROM INT_DATASETCUBE dc WHERE dc.CUBEID = ?
UNION ALL
SELECT 'DE_DETAIL', de.ID, de.CUBEID
FROM INT_DECUBEDETAIL de WHERE de.CUBEID = ? OR de.MAPCUBEID = ?;
```

#### 32. Cube Version
```sql
SELECT cv.CUBEID, cv.VERSIONID FROM INT_CUBE_VERSION cv WHERE cv.CUBEID = ?;
```

#### 33. Views CAD_ que referenciam o cubo
```sql
SELECT TABLE_NAME FROM INFORMATION_SCHEMA.VIEWS
WHERE VIEW_DEFINITION LIKE CONCAT('%CUB_', ?, '%')
  AND TABLE_SCHEMA = DATABASE()
  AND TABLE_NAME LIKE 'CAD_%';
```

### Resumo de Impacto — Categorias

Ao apresentar o relatório de impacto ao consultor, organize por categoria:

| Categoria | O que verificar | Risco |
|-----------|----------------|-------|
| **Blocos (dados)** | Queries 1-4: tela, componente, tipo | ALTO — dados podem quebrar |
| **Seleções/filtros** | Queries 5-8, 16, 29: tela, source, escaped | ALTO — filtros podem parar de funcionar |
| **Templates DRE** | Query 9: linhas do template | ALTO — DRE pode mostrar dados errados |
| **Cubos espelho** | Query 10: mirrors | ALTO — todos mirrors são afetados |
| **Readers** | Queries 11-12: alimentação de dados | ALTO — import pode quebrar |
| **DML Actions** | Query 13: SQL que modifica dados | ALTO — workflows podem falhar |
| **Actions/Steps** | Queries 14-16: automações | MÉDIO — passos podem falhar |
| **Dives** | Query 17: drill-down | MÉDIO — detalhamento pode quebrar |
| **Details/Forms** | Queries 18-20: lock, link, botões | MÉDIO — modais podem não funcionar |
| **Botões** | Queries 20-21: ações de botões | BAIXO — botões podem perder referência |
| **Perfis** | Queries 22-23: segurança | BAIXO — acesso pode mudar |
| **Automação** | Query 28: formatação condicional | BAIXO — cores/bold podem parar |
| **Outros** | Queries 24-33: tabs, dims, datasets | VARIÁVEL |

### Modelo de Relatório de Impacto

Ao apresentar ao consultor, use este formato:

```
## Análise de Impacto: [Descrição da Alteração]

### Cubo Afetado: CUB_X (ID: ?)

### Impactos Encontrados:

#### RISCO ALTO
- [ ] N blocos em M telas: [listar telas e componentes]
- [ ] N seleções de tela/source que filtram pelo cubo
- [ ] N cubos espelho que herdam a estrutura
- [ ] N readers que alimentam o cubo
- [ ] N DML actions que manipulam dados

#### RISCO MÉDIO
- [ ] N steps de action
- [ ] N dives/drill-down
- [ ] N details com lock

#### RISCO BAIXO
- [ ] N botões, N perfis, N automações

### Recomendação:
1. Validar telas [X, Y, Z] ANTES da alteração
2. Executar a alteração
3. Validar telas [X, Y, Z] APÓS a alteração
4. Pedir ao consultor para testar: [cenários específicos]
```

---

## 32. Frontend — Arquitetura e Mapeamento de Componentes

O frontend é uma aplicação **Vue.js 2** com **Vuex** para state management. Código-fonte: `C:\Users\mitra\Desktop\projetosMitra\front-mitra\Front 1.0\src`.

### Mapeamento TYPEID → Componente Vue (fonte da verdade)

Arquivo: `src/mixins/screen-components-mixin.js` — `draggableComponentsEnum`

| TYPEID | Componente Vue | Nome |
|--------|---------------|------|
| 1 | SelectorComponent | Seletor/Dropdown |
| 2 | PieChartComponent | Gráfico Pizza |
| 3 | BarChartComponent | Gráfico Barras |
| 4 | LabelComponent | Label |
| 5 | TableComponent | Tabela/Grid |
| 6 | LineChartComponent | Gráfico Linha |
| 8 | MapComponent | Mapa |
| 9 | GaugeChartComponent | Gauge |
| 10 | DataEntryComponent | Data Entry |
| 11 | StepperFolderComponent | Stepper |
| 12 | BoardComponent | Board/Kanban |
| 13 | FunnelDefaultComponent | Funil |
| 14 | TabsFolderComponent | Abas |
| 15 | ContainerComponent | Container |
| 16 | ProgressBarComponent | Barra de Progresso |
| 17 | FormComponent | Formulário |
| 18 | GroupComponent | Grupo |
| 19 | DynamicImageComponent | Imagem Dinâmica |
| 20 | ButtonPanelComponent | Botão/Painel |
| 23 | TreeChartComponent | Organograma |
| 24 | CalendarComponent | Calendário |
| 25 | TimelineComponent | Timeline |
| 26-27 | ContainerComponent | Card/CardGroup |
| 28 | LabelComponent | Header |
| 29 | ListComponent | Lista |
| 30-37 | InputComponent | Inputs (text, number, dropdown, date, checkbox, radio, textarea, attach) |
| 38 | LabelComponent | Imagem estática |
| 39 | InputComponent | Input Button |
| 40 | LabelComponent | Video Player |
| 41 | htmlComponent | **HTML customizado** |
| 42 | reactComponent | **React customizado** |

### Fluxo de carregamento de uma tela

```
1. Frontend chama: POST /screen/getWithRequestSelections/{screenId}
2. Backend retorna: { id, name, components: [...], universalBlockList, zIndexMap }
3. Vuex PageBuilderStore armazena componentList
4. PageBuilderCameraComponent renderiza cada componente:
   <component :is="draggableComponentsEnum[component.typeId]" :component="component" />
5. Cada componente carrega seus dados via services (SourceService, DimensionService, etc.)
```

### Fluxo de interação (clique em componente)

```
1. Usuário clica em componente → validateDetailApplied()
2. Lê component.labelDetails (INT_LABELDETAILS)
3. Baseado em labelDetails.interactionType:
   ├─ "FORM"       → Abre FormBuilder (formMitra)
   ├─ "MODAL"      → Abre tela em modal (modalMitra)
   ├─ "DETAIL"     → Abre DetailBuilder com abas (detailMitra)
   ├─ "ACTION"     → Executa Action (actionMitra)
   ├─ "GOTOSCREEN" → Navega para tela (goToScreenMitra)
   └─ "DMLACTION"  → Executa DML (dbactionMitra)
4. Após interação:
   ├─ Lê affectedComponentsIds de INT_AFFECTED_COMPONENTS
   └─ FILTER_AND_REFRESH_COMPONENTS(compIds) → recarrega componentes afetados
```

### Fluxo master-detail (clique em linha de tabela)

```
1. Clique na linha → applySimpleDetailSelection()
2. Extrai IDs da linha (rowForIds) e dimensão do eixo Y
3. Grava seleção: POST setMasterDetailSelection(screenId, affecteds)
4. Vuex: SET_DATA_TO_BE_DRILLED(masterDetailPayload)
5. Watch em masterDetailAffects dispara rebuild dos componentes afetados
6. Componentes afetados refazem suas queries com a seleção aplicada
   (Ctrl+Click adiciona à seleção, Click simples substitui)
```

### Configurar interação de componente via banco

Para que um componente tenha interação ao ser clicado, configure `INT_LABELDETAILS`:

```sql
-- Configurar componente para abrir modal
INSERT INTO INT_LABELDETAILS (SCREENCOMPONENTID, INTERACTIONTYPE, CUSTOMMODALSCREENID,
  ACTIVECUSTOMMODAL, CUSTOMMODALWIDTH, CUSTOMMODALHEIGHT, CUSTOMMODALFLOATING, CUSTOMMODALTRANSITIONSIDE)
VALUES (<COMP_ID>, 'MODAL', <SCREEN_ID_ALVO>, 1, 50, 65, 0, 'slide-x-transition');

-- Configurar componente para executar action
INSERT INTO INT_LABELDETAILS (SCREENCOMPONENTID, INTERACTIONTYPE, ACTIONID, ACTIVEACTION)
VALUES (<COMP_ID>, 'ACTION', <ACTION_ID>, 1);

-- Configurar componente para abrir detail
INSERT INTO INT_LABELDETAILS (SCREENCOMPONENTID, INTERACTIONTYPE, CUSTOMMODALDETAILID, ACTIVECUSTOMDETAIL)
VALUES (<COMP_ID>, 'DETAIL', <DETAIL_ID>, 1);

-- Configurar componente para abrir formulário
INSERT INTO INT_LABELDETAILS (SCREENCOMPONENTID, INTERACTIONTYPE, CUSTOMFORMID)
VALUES (<COMP_ID>, 'FORM', <FORM_ID>);

-- Configurar componente para navegar para outra tela
INSERT INTO INT_LABELDETAILS (SCREENCOMPONENTID, INTERACTIONTYPE, CUSTOMMODALSCREENID)
VALUES (<COMP_ID>, 'GOTOSCREEN', <SCREEN_ID_ALVO>);
```

### Configurar componentes afetados (refresh em cascata)

```sql
-- Componente A ao ser clicado deve atualizar componentes B e C
INSERT INTO INT_AFFECTED_COMPONENTS (SCREENCOMPONENTID, AFFECTEDSCREENCOMPONENTID)
VALUES (<COMP_A_ID>, <COMP_B_ID>);
INSERT INTO INT_AFFECTED_COMPONENTS (SCREENCOMPONENTID, AFFECTEDSCREENCOMPONENTID)
VALUES (<COMP_A_ID>, <COMP_C_ID>);
```

### Checklist completo — Criar tela com componentes

**Passo 1: Criar a tela (via banco)**
```sql
INSERT INTO INT_SCREEN (ID, NAME, MODULEID, SHOWINMENU, ISHTML, ISPUBLIC, ENABLEDASHMODE, ISMASK)
VALUES (<SCREEN_ID>, 'Nome da Tela', <MODULE_ID>, 1, 0, 0, 0, 0);
```

**Passo 2: Criar componente(s) via API (POST)**

> **REGRA: SEMPRE use o endpoint POST para criar componentes.** O backend cria automaticamente o Source, a versão HTML e aplica defaults de SIZESJSON.

```bash
curl -s -X POST "<URL_BASE>/screenComponent?screenId=<SCREEN_ID>&pageWidth=1920&pageHeight=1080" \\
  -H "Authorization: Bearer <TOKEN>" \\
  -H "Content-Type: application/json" \\
  -H "x-TenantID: tenant_<ID>" \\
  --data-raw '{
    "screenId": <SCREEN_ID>,
    "typeId": <TYPEID>,
    "title": "Título",
    "visible": true,
    "isEnable": true,
    "x": 0, "y": 0, "w": 1920, "h": 1080, "z": 1,
    "text": "<conteudo>",
    "backgroundColor": "none",
    "fontColor": "#000000",
    "fontSize": "1.6",
    "font": "Roboto,sans-serif",
    "position": "absolute",
    "documentType": "bodyList",
    "sizes": {
      "sizes": {
        "left": "0px", "top": "0px", "right": "0px", "bottom": "0px",
        "width": "", "height": "",
        "minWidth": null, "maxWidth": null, "minHeight": null, "maxHeight": null,
        "centerY": "", "centerX": ""
      },
      "positionUnit": "view",
      "hide": false,
      "centerX": 50, "centerY": 50,
      "height": "99.460", "width": "99.880"
    }
  }'
```

**Passo 3: (Opcional) Configurações adicionais via banco**

Estas configurações ainda devem ser feitas via banco pois não possuem endpoints de criação equivalentes:

```sql
-- Configurar interação do componente
INSERT INTO INT_LABELDETAILS (SCREENCOMPONENTID, INTERACTIONTYPE, ...) VALUES (...);

-- Configurar componentes afetados
INSERT INTO INT_AFFECTED_COMPONENTS (SCREENCOMPONENTID, AFFECTEDSCREENCOMPONENTID) VALUES (...);

-- Configurar barra de filtro
INSERT INTO INT_FILTERBAR (ID, NAME, SCREENCOMPONENTID) VALUES (...);
UPDATE INT_SCREEN SET FILTERBARID = <FILTERBAR_ID> WHERE ID = <SCREEN_ID>;
INSERT INTO INT_FILTERBARCONTENT (ID, FILTERBARID, DIMENSIONID, ORDER) VALUES (...);

-- Vincular tela a perfil de segurança
INSERT INTO INT_PROFILESCREEN (PROFILEID, SCREENID) VALUES (<PROFILE_ID>, <SCREEN_ID>);
```

### Fontes de código do frontend

| Área | Caminho |
|------|---------|
| Mapeamento TYPEID→Vue | `src/mixins/screen-components-mixin.js` |
| Renderização de tela | `src/components/PageBuilderComponent/PageBuilderCameraComponent.vue` |
| Componente HTML | `src/components/DraggableComponent/HtmlComponent/htmlComponent.vue` |
| Componente React | `src/components/DraggableComponent/ReactComponent/reactComponent.vue` |
| Master-Detail | `src/mixins/master-detail-mixin.js` |
| Detail Builder | `src/components/DetailBuilder/detail-builder-mixin.js` |
| Formulários | `src/mixins/forms-mixin.js` |
| Modal/Popup | `src/components/ScreenPopupComponent/screen-popup-mixin.js` |
| Store principal | `src/components/PageBuilderComponent/PageBuilderStore.js` |
| Store drill | `src/components/DraggableComponent/DraggableStore.js` |
| Services API | `src/services/` (58 arquivos) |
| Roteamento | `src/router.js` |

---

## 34. IA Shortcuts — API Completa para Desenvolvimento por IA

Os IA Shortcuts são a API oficial para que IAs desenvolvam na plataforma Mitra. Base URL: `/iaShortcuts`

**Headers obrigatórios para TODOS os endpoints:**
```
Authorization: Bearer <TOKEN>
Content-Type: application/json
x-TenantID: tenant_<ID>
```

> **REGRA:** Sempre usar IA Shortcuts quando o endpoint existir. Eles criam registros relacionados automaticamente e aplicam defaults corretos.

### 34.1. Telas (Screen)

| Método | Endpoint | Payload | Descrição |
|--------|----------|---------|-----------|
| POST | `/iaShortcuts/screen` | `IaShortcutsScreenCreationForm` | Criar tela |
| PUT | `/iaShortcuts/screen` | `IaShortcutsScreenUpdateForm` | Atualizar tela |
| GET | `/iaShortcuts/screen/{screenId}` | - | Obter contexto da tela |
| GET | `/iaShortcuts/screen/all?withComponents=false` | - | Listar todas as telas |
| DELETE | `/iaShortcuts/screen` | `{id}` no body | Excluir tela |

**Payload para criar tela:**
```json
{
  "name": "Nome da Tela",
  "isMobile": false,
  "isHtml": false,
  "isHomeScreen": false,
  "isPublish": false,
  "isDashMode": false,
  "isPublic": false,
  "isHidden": false,
  "filters": []
}
```

### 34.2. Componentes — Endpoints por Tipo

Todos os componentes herdam posicionamento da base `IaShortcutComponentDTO`:
```json
{
  "screenId": 123,
  "x": 0, "y": 0, "w": 50, "h": 30, "z": 1,
  "sizes": { ... },
  "affectedComponentIds": []
}
```

> **IMPORTANTE:** Nos IA Shortcuts, `x/y/w/h` são em **porcentagem** (0-100), diferente do endpoint `/screenComponent` que usa pixels.

#### Tabela (Table)
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/table` | `IaShortcutsCreateTableComponentForm` |
| PUT | `/iaShortcuts/component/table` | `IaShortcutsUpdateTableComponentForm` |

Campos específicos: `query` (SQL), `blocks[]`, `filters[]`, `interaction`, `jdbcConfigId`, `showAll`, `seriesTableNames[]`

#### Label
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/label` | `IaShortcutsCreateLabelComponentForm` |
| PUT | `/iaShortcuts/component/label` | `IaShortcutsUpdateLabelComponentForm` |

Campos: `text`, `query`, `fontSize`, `fontColor`, `backgroundColor`, `verticalAlignment` (TOP/BOTTOM/CENTER), `horizontalAlignment` (LEFT/CENTER/RIGHT), `interaction`, `enableHover`, `borderRadius`, `dynamicVisibility`

#### Botão (Button)
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/button` | `IaShortcutsButtonComponentForm` |
| PUT | `/iaShortcuts/component/button` | `IaShortcutsButtonComponentForm` |

Campos: `text`, `backgroundColor`, `icon`, `fontColor`, `interactionForm`, `dynamicEnable`, `dynamicEnableQuery`

#### Container
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/container` | `IaShortcutsCreateContainerComponentForm` |
| PUT | `/iaShortcuts/component/container` | `IaShortcutsUpdateContainerComponentForm` |

Campos: `title`, `fontSize`

#### HTML
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/html` | `IaShortcutsHtmlReactComponentForm` |
| PUT | `/iaShortcuts/component/html` | `IaShortcutsHtmlReactComponentForm` |

Campos: `html` (código HTML), `variables` (Map)

#### React
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/react` | `IaShortcutsHtmlReactComponentForm` |
| PUT | `/iaShortcuts/component/react` | `IaShortcutsHtmlReactComponentForm` |

Campos: `react` (código React), `variables` (Map), `type` (TemplateType)

#### Gráfico (Chart)
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/chart` | `IaShortcutsChartComponentForm` |
| PUT | `/iaShortcuts/component/chart` | `IaShortcutsChartComponentForm` |

Campos: `query`, `chartType` (BAR/LINES/PIE), `enableSlider`, `enableLegend`, `blocks[]`, `filters[]`, `jdbcConfigId`

#### Imagem (Image)
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/image` | `IaShortcutsImageComponentForm` |
| PUT | `/iaShortcuts/component/image` | `IaShortcutsImageComponentForm` |

Campos: `query`, `image` (URL/base64), `format` (DEFAULT/COVER/CIRCLE/SQUARE/SQUARE_EDGES), `iconFillColor`

#### Input
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/input` | `IaShortcutsInputComponentForm` |
| PUT | `/iaShortcuts/component/input` | `IaShortcutsInputComponentForm` |

Campos: `title`, `placeHolder`, `initialContentQuery`, `contentQuery`, `dbActionIds[]`, `inputType`, `linkedVariableName`, `allowMultiple`

#### Seletor (Selector)
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/selector` | `IaShortcutsSelectorComponentForm` |
| PUT | `/iaShortcuts/component/selector` | `IaShortcutsSelectorComponentForm` |

Campos: `tableOrEntityName`, `selectorType`

#### CardBoard (Kanban)
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/cardBoard` | `IaShortcutsCardBoardComponentForm` |
| PUT | `/iaShortcuts/component/cardBoard` | `IaShortcutsCardBoardComponentForm` |

Campos: `itemQuery`, `itemKeyField`, `itemKeyTable`, `columnKeyField`, `columnKeyTable`, `columnFilterQuery`, `interaction`

#### Lista (List)
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/list` | `IaShortcutsListComponentForm` |
| PUT | `/iaShortcuts/component/list` | `IaShortcutsListComponentForm` |

Campos: `query`, `keyField`, `keyTable`, `cellHeight`, `cellWidth`, `orientation` (HORIZONTAL/VERTICAL/GRID), `components[]`

#### CRUD List
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/list/crud` | `IaShortcutsCRUDListComponentForm` |
| PUT | `/iaShortcuts/component/list/crud` | `IaShortcutsCRUDListComponentForm` |

Campos: `query`, `keyField`, `keyTable`, `cellKeyField`, `deleteInteraction`, `editInteraction`

#### Template (React pré-definido)
| Método | Endpoint | Form |
|--------|----------|------|
| POST | `/iaShortcuts/component/template` | `IaShortcutsTemplateComponentForm` |
| PUT | `/iaShortcuts/component/template` | `IaShortcutsTemplateComponentForm` |

Campos: `type` (TemplateType), `variables` (Map)

**TemplateType valores:** GENERAL_LIST, GENERAL_KANBAN, CARD_GROUP, CARDS_GALLERY, BARCHART_NEW, PIECHART_NEW, MENU, PRETTY_LIST, DYNAMIC_FORM, BORDA, AREACHART_NEW, MENU_MOBILE, CHECKOUT_CARD, GANTT, CALENDAR, CHECKLIST, PROGRESSBAR_NEW, PROGRESSBAR_LIST, CARD_SELECTOR, RICH_TEXT, RESUME_CARD, ATTACHMENT, TABS_CONTAINER, REPORT, SHEET

#### Excluir componente (genérico)
| Método | Endpoint | Payload |
|--------|----------|---------|
| DELETE | `/iaShortcuts/component` | `{"id": <componentId>}` |

### 34.3. Actions (Planos de Execução)

Actions são sequências de steps executáveis. São o mecanismo de automação da plataforma.

| Método | Endpoint | Payload | Descrição |
|--------|----------|---------|-----------|
| POST | `/iaShortcuts/action` | `IaShortcutsActionForm` | Criar action |
| PUT | `/iaShortcuts/action` | `IaShortcutsActionForm` | Atualizar action |
| GET | `/iaShortcuts/action/all` | - | Listar todas as actions |
| DELETE | `/iaShortcuts/action` | `{id}` no body | Excluir action |
| POST | `/iaShortcuts/action/run` | `BusinessActionExecutionRequestForm` | Executar action |

**Payload para criar action com steps:**
```json
{
  "name": "Minha Action",
  "isPublic": false,
  "steps": [
    { "type": "DB_ACTION", "order": 1, "dmlActionsIds": [10, 11] },
    { "type": "REFRESH_SCREEN", "order": 2 },
    { "type": "SHOW_MESSAGE", "order": 3 }
  ]
}
```

**Payload para executar action:**
```json
{
  "actionId": 123,
  "screenId": 456,
  "vars": { "variavel1": "valor1" }
}
```

### 34.4. Step Types Disponíveis (IaShortcutsStepType)

| Tipo | ID | Campos Obrigatórios | Descrição |
|------|----|---------------------|-----------|
| `REFRESH_SCREEN` | 1 | `order` | Recarrega a tela atual |
| `GOTO_SCREEN` | 2 | `screenId`, `order` | Navega para outra tela |
| `CONDITION` | 6 | `conditionConfig`, `order` | Branching condicional (if/else) |
| `SHOW_MESSAGE` | 11 | `order` | Exibe mensagem ao usuário |
| `CALL_ACTION` | 12 | `order` | Chama outra action |
| `WRITE_BACK` | 34 | `sourceId`, `order` | Grava dados de volta na fonte |
| `CONNECTION_TRANSFORM_DATA` | 39 | `connectionId`, `dimensionId`, `insertStrategy`, `order` | Transforma dados via conexão |
| `SEND_EMAILS` | 40 | `to`, `subject`, `bodyContent`, `order` | Envia e-mails (suporta `$variavel`) |
| `HTTP_REQUEST` | 41 | `url`, `method`, `order` | Requisição HTTP externa |
| `DB_ACTION` | 42 | `dmlActionsIds[]`, `order` | Executa DML actions |
| `LOGOUT` | 43 | `order` | Desloga o usuário |
| `END_ACTION` | 45 | `order` | Encerra a execução |
| `DATA_LOADER` | 46 | `dataLoaderId`, `order` | Executa data loader |
| `CLOSE_LAST_MODAL` | 47 | `order` | Fecha o último modal aberto |

**Campos do HTTP_REQUEST:**
```json
{
  "type": "HTTP_REQUEST",
  "order": 1,
  "url": "https://api.exemplo.com/endpoint",
  "method": "POST",
  "headers": [{"key": "Authorization", "value": "Bearer xyz"}],
  "hasHttpBody": true,
  "httpBody": {"campo": "valor"},
  "variable": "resposta_api"
}
```

**Campos do SEND_EMAILS:**
```json
{
  "type": "SEND_EMAILS",
  "order": 1,
  "to": "user@email.com",
  "subject": "Assunto com $variavel",
  "bodyContent": "<html>Corpo do email com $outra_variavel</html>"
}
```

### 34.5. DML Actions

| Método | Endpoint | Payload | Descrição |
|--------|----------|---------|-----------|
| POST | `/iaShortcuts/dmlAction` | `DMLAction` | Criar DML action |
| PUT | `/iaShortcuts/dmlAction` | `DMLAction` | Atualizar DML action |
| GET | `/iaShortcuts/dmlAction` | - | Listar DML actions |
| DELETE | `/iaShortcuts/dmlAction` | `{id}` no body | Excluir DML action |
| POST | `/iaShortcuts/dmlAction/preview` | `DMLActionPreviewForm` | Preview (executa sem commitar) |

### 34.6. Formulários (Forms)

| Método | Endpoint | Payload | Descrição |
|--------|----------|---------|-----------|
| POST | `/iaShortcuts/form` | `IaShortcutsFormCreateForm` | Criar formulário |
| PUT | `/iaShortcuts/form` | `IaShortcutsFormUpdateForm` | Atualizar formulário |
| GET | `/iaShortcuts/form` | - | Listar formulários |
| DELETE | `/iaShortcuts/form` | `{id}` no body | Excluir formulário |

**Payload para criar formulário:**
```json
{
  "name": "Cadastro de Cliente",
  "tableOrEntityName": "CAD_CLIENTES",
  "fields": [
    { "name": "NOME", "type": "DESCR", "alias": "Nome", "visibility": "MANDATORY" },
    { "name": "EMAIL", "type": "DESCR", "alias": "E-mail", "visibility": "EDIT" },
    { "name": "VALOR", "type": "INT", "alias": "Valor", "visibility": "EDIT", "prefix": "R$" }
  ],
  "buttons": [
    {
      "title": "Salvar",
      "backgroundColor": "#4CAF50",
      "textColor": "#FFFFFF",
      "hasConfirmationMessage": true,
      "confirmationMessage": "Deseja salvar?"
    }
  ],
  "isPublic": false
}
```

**FormFieldVisibilityType:** `EDIT` (editável), `BLOCK` (bloqueado), `MANDATORY` (obrigatório), `HIDDEN` (oculto)

**FormFieldFillType:** `FIXED` (valor fixo), `SELECTION` (seleção), `SEARCH` (busca), `QUERY_SEARCH` (busca por query)

### 34.7. Detail Modals

| Método | Endpoint | Payload | Descrição |
|--------|----------|---------|-----------|
| POST | `/iaShortcuts/detailsModal` | `IaShortcutsDetailsModalForm` | Criar detail modal |
| PUT | `/iaShortcuts/detailsModal` | `IaShortcutsDetailsModalForm` | Atualizar |
| GET | `/iaShortcuts/detailsModal/all` | - | Listar |
| DELETE | `/iaShortcuts/detailsModal` | `{id}` | Excluir |

### 34.8. Tabelas do Banco (Database Tables)

| Método | Endpoint | Payload | Descrição |
|--------|----------|---------|-----------|
| POST | `/iaShortcuts/table` | `IaShortcutsDatabaseTableCreationForm` | Criar tabela |
| PUT | `/iaShortcuts/table` | `IaShortcutsDatabaseTableUpdateForm` | Atualizar tabela |
| GET | `/iaShortcuts/table/all` | - | Listar tabelas |
| DELETE | `/iaShortcuts/table` | `{tableOrEntityName}` | Excluir tabela |
| POST | `/iaShortcuts/table/attribute` | `IaShortCutsDatabaseAttributeCreateForm` | Adicionar coluna |
| PUT | `/iaShortcuts/table/attribute` | `IaShortCutsDatabaseAttributeUpdateForm` | Alterar coluna |
| DELETE | `/iaShortcuts/table/attribute` | `IaShortCutsDatabaseAttributeDeleteForm` | Excluir coluna |

**Payload para criar tabela:**
```json
{
  "name": "CLIENTES",
  "idDataType": "AUTO_INCREMENT",
  "attributes": [
    { "name": "NOME", "attributeType": "DESCR" },
    { "name": "EMAIL", "attributeType": "DESCR" },
    { "name": "VALOR", "attributeType": "INT" },
    { "name": "DATA", "attributeType": "DATE" }
  ]
}
```

### 34.9. Queries e Data CRUD

| Método | Endpoint | Payload | Descrição |
|--------|----------|---------|-----------|
| POST | `/iaShortcuts/query` | `{"query": "SELECT ...", "jdbcConfigId": 1}` | Executar query SQL |
| GET | `/iaShortcuts/content` | `{tableOrEntityName}` + `?page=0&size=100` | Ler dados da tabela |
| POST | `/iaShortcuts/content` | objeto de dados | Inserir dados |
| PUT | `/iaShortcuts/content` | objeto de dados | Atualizar dados |
| DELETE | `/iaShortcuts/content` | `{tableId, contentId}` | Excluir dados |

### 34.10. Interações (InteractionType)

As interações definem o que acontece quando o usuário clica em um componente. Usadas nos campos `interaction` ou `interactionForm` de componentes.

```json
{
  "type": "FORM",
  "id": 123,
  "keyColumnName": "ID",
  "variables": [
    { "name": "cliente_id", "columnName": "ID" },
    { "name": "cliente_nome", "columnName": "NOME" }
  ]
}
```

| Tipo | Armazena como | Campos | Descrição |
|------|---------------|--------|-----------|
| `FORM` | "FORM" | `id` (formId), `keyColumnName` | Abre formulário pop-up |
| `DBACTION` | "DMLACTION" | `id` (dmlActionId) | Executa DML action |
| `MODAL` | "MODAL" | `screenId`, `closeOnReloading` | Abre tela em modal overlay |
| `DETAIL` | "DETAIL" | `id` (detailModalId), `keyColumnName` | Abre painel de detalhes |
| `ACTION` | "ACTION" | `id` (actionId) | Executa uma action (plano de execução) |
| `GO_TO_SCREEN` | "GOTOSCREEN" | `screenId` | Navega para outra tela |

O campo `variables` permite passar valores da linha clicada para variáveis customizadas do projeto.

### 34.11. Variáveis Customizadas

| Método | Endpoint | Payload | Descrição |
|--------|----------|---------|-----------|
| GET | `/iaShortcuts/customVariable` | - | Listar variáveis |
| POST | `/iaShortcuts/customVariable` | `{"name": "var1"}` | Criar variável |
| DELETE | `/iaShortcuts/customVariable` | `{id}` | Excluir variável |

### 34.12. Online Tables (QueryAlias)

| Método | Endpoint | Payload | Descrição |
|--------|----------|---------|-----------|
| POST | `/iaShortcuts/onlineTable` | `{"name": "...", "query": "SELECT ..."}` | Criar online table |
| PUT | `/iaShortcuts/onlineTable/{id}` | `{"name": "...", "query": "SELECT ..."}` | Atualizar |
| DELETE | `/iaShortcuts/onlineTable/{id}` | - | Excluir |

### 34.13. Data Loaders

| Método | Endpoint | Payload | Descrição |
|--------|----------|---------|-----------|
| POST | `/iaShortcuts/dataLoader` | `IAShortcutsSQLDataLoaderDTO` | Criar data loader |
| PUT | `/iaShortcuts/dataLoader/{id}` | `IAShortcutsSQLDataLoaderDTO` | Atualizar |
| DELETE | `/iaShortcuts/dataLoader/{id}` | - | Excluir |

### 34.14. Dashboards

| Método | Endpoint | Payload | Descrição |
|--------|----------|---------|-----------|
| POST | `/iaShortcuts/dashboard` | `{"screenId": 123, "alias": "...", "profileId": 1}` | Criar dashboard |
| PUT | `/iaShortcuts/dashboard` | `{...}` | Atualizar |
| DELETE | `/iaShortcuts/dashboard/{screenId}` | - | Excluir |

### 34.15. Utilitários

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/iaShortcuts/url` | Obter URL base da API |
| GET | `/iaShortcuts/token` | Obter token de autenticação |
| GET | `/iaShortcuts/dictionary` | Dicionário de dados (tabelas/colunas disponíveis) |
| GET | `/iaShortcuts/dml/dictionary` | Dicionário de dados para DML |
| GET | `/iaShortcuts/tools` | Listar todas as ferramentas disponíveis |

### 34.16. Debug

Quase todos os endpoints aceitam `?debug=true` como query parameter. Quando ativado, o request body é logado na tabela `DebugAIRequestsDAO` para auditoria.

### 34.17. Exemplo Completo — Criar tela com tabela e botão via IA Shortcuts

```
PLANO DE EXECUÇÃO: Criar tela "Gestão de Clientes" com tabela e botão
═══════════════════════════════════════════════════════════════════════

Step 1 (CRIAÇÃO — IA_SHORTCUT): Criar a tela
  → POST /iaShortcuts/screen
  → Payload: {"name": "Gestão de Clientes", "isPublic": false}

Step 2 (CRIAÇÃO — IA_SHORTCUT): Criar tabela na tela
  → POST /iaShortcuts/component/table
  → Payload: {
      "screenId": <SCREEN_ID do step 1>,
      "x": 0, "y": 5, "w": 100, "h": 85, "z": 1,
      "query": "SELECT ID, NOME, EMAIL, VALOR FROM CAD_CLIENTES",
      "interaction": {
        "type": "FORM",
        "id": <FORM_ID>,
        "keyColumnName": "ID"
      }
    }

Step 3 (CRIAÇÃO — IA_SHORTCUT): Criar botão "Novo Cliente"
  → POST /iaShortcuts/component/button
  → Payload: {
      "screenId": <SCREEN_ID>,
      "x": 0, "y": 0, "w": 15, "h": 5, "z": 2,
      "text": "Novo Cliente",
      "backgroundColor": "#4CAF50",
      "fontColor": "#FFFFFF",
      "interactionForm": {
        "type": "FORM",
        "id": <FORM_ID>
      }
    }

Step 4 (QUERY_VALIDAÇÃO): Validar criação
  → GET /iaShortcuts/screen/<SCREEN_ID>
```

---

## 35. Mapped DB vs Free DB — Tipos de Projeto

**SEMPRE identifique o tipo do projeto antes de iniciar qualquer desenvolvimento.**

### Como identificar o tipo

```sql
-- Verificar se o projeto é Free DB
SELECT NAME, CONTENT FROM INT_PARAMETER WHERE NAME IN ('NATIVE_FREEDB', 'FREEDB_JDBCCONNECTIONCONFIGID');
```

| Resultado | Tipo |
|-----------|------|
| `NATIVE_FREEDB` = `"true"` | **Free DB** |
| `NATIVE_FREEDB` ausente ou `"false"` | **Mapped DB** |

### Diferenças Fundamentais

| Aspecto | Mapped DB | Free DB |
|---------|-----------|---------|
| **Modelo de dados** | Dimensões + Cubos + Sources + Readers | Tabelas SQL diretas |
| **Tabelas de dados** | `CAD_*`, `DIM_*`, `CUB_*` | Qualquer tabela |
| **Engine de queries** | SQL gerado via cubos/sources | `SELECT * FROM tabela` direto |
| **View type** | Múltiplos (cubes, SQL, etc.) | Forçado para SQL |
| **Formulários** | Vinculados a `DIMENSIONID` | Vinculados a `FREEDBTABLENAME` |
| **Detail Builders** | Vinculados a dimensão | Vinculados a tabela FreeDB |
| **Save de forms** | `dimensionContentWithParents` endpoint | `POST /freeDBTableContent/{tableName}` |
| **Componentes disponíveis** | Todos | Subconjunto (sem Calendar, TreeChart, ProgressBar, Chip) |
| **Master-detail** | Funciona em tabelas | Desabilitado para tabelas |
| **Drill-down** | Habilitado | Desabilitado |
| **Segurança de dados** | Via perfis + dimensões | Via `INT_PROFILEFREEDBTABLE` + `INT_FREEDB_RSLPOLICY` |
| **API REST LowCode** | Por `dimensionIds` | Por `tableNames` + JDBC config |

### Tabelas de configuração Free DB

| Tabela | Propósito |
|--------|-----------|
| `INT_PARAMETER` (`NATIVE_FREEDB`) | Flag master Free DB |
| `INT_PARAMETER` (`FREEDB_JDBCCONNECTIONCONFIGID`) | ID da conexão JDBC Free DB |
| `INT_JDBCCONNECTIONCONFIG` (`ISAUTOCONNECT`, `ASFREEDB`) | Flags da conexão |
| `INT_PROFILEFREEDBTABLE` | Permissão de leitura por perfil |
| `INT_PROFILEDMLFREEDBTABLE` | Permissão de escrita por perfil |
| `INT_FREEDB_RSLPOLICY` | Row-level security (WHERE automático) |
| `INT_FORMBUILDER.FREEDBTABLENAME` | Tabela vinculada ao formulário |
| `INT_DETAILBUILDER.FREEDBTABLENAME` | Tabela vinculada ao detail |

### Endpoints exclusivos Free DB

| Endpoint | Descrição |
|----------|-----------|
| `GET /freeDBTableMetadata` | Listar tabelas disponíveis |
| `GET /freeDBTableMetadata/{tableName}` | Schema de uma tabela |
| `GET /freeDBTableContent/{tableName}` | Ler dados |
| `POST /freeDBTableContent/{tableName}` | Inserir dados |
| `PUT /freeDBTableContent/{tableName}` | Atualizar dados |
| `DELETE /freeDBTableContent/{tableName}` | Excluir dados |
| `POST /freeDBTableContent/byPrimaryKey/{tableName}` | Buscar por PK |

### Frontend — Detecção do tipo

O frontend usa `tenantConfig.nativeFreeDb` (vindo do `MultitenantView` no login). Quase todos os componentes de builder verificam este flag para habilitar/desabilitar funcionalidades.

---

## 36. Formulários — Referência Completa (INT_FORMBUILDER)

### 36.1. Tabela INT_FORMBUILDER — Campos

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `ID` | int PK | Identificador |
| `NAME` | varchar | Nome do formulário |
| `SCREENCOMPONENTID` | int FK | Componente de tela vinculado |
| `DIMENSIONID` | int FK | Dimensão vinculada (Mapped DB) |
| `FREEDBTABLENAME` | varchar | Tabela FreeDB vinculada (Free DB) |
| `JDBCCONNECTIONCONFIGID` | int FK | Conexão JDBC (Free DB) |
| `BTNTITLE` | varchar | Texto do botão de submit |
| `BTNCOLOR` | varchar | Cor do botão de submit |
| `BTNTEXTCOLOR` | varchar | Cor do texto do botão de submit |
| `ADDCHILDREN` | boolean | Permitir formulários filhos (form dentro de form) |
| `HIDECREATEBTN` | boolean | Ocultar botão "Criar novo" |
| `HIDEEDITBTN` | boolean | Ocultar botão "Editar" |
| `HIDEDELETEBTN` | boolean | Ocultar botão "Excluir" |
| `CONFIRMATIONMSGENABLE` | boolean | Habilitar mensagem de confirmação no save |
| `CONFIRMATIONMSG` | varchar | Texto da mensagem de confirmação |
| `CONFIRMATIONACCEPTMSG` | varchar | Texto do botão "Confirmar" |
| `CONFIRMATIONCANCELMSG` | varchar | Texto do botão "Cancelar" |
| `ACTIONAFTERSAVE` | int FK | Action a executar após salvar |
| `VARIABLEFORACTIONAFTERSAVE` | varchar | Variável a preencher com o ID salvo |
| `ISPUBLIC` | boolean | Se o formulário é público (acessível sem login) |
| `PUBLICURL` | varchar | URL pública gerada |

### 36.2. Campos de Formulário (INT_DEDFREEDBCOLUMNDETAIL / INT_DEDIMENSIONDETAIL / INT_DECUBEDETAIL)

Os campos de formulário são armazenados em tabelas diferentes conforme o tipo de projeto:

| Tabela | Tipo de projeto | Vínculo |
|--------|----------------|---------|
| `INT_DEDFREEDBCOLUMNDETAIL` | Free DB | Colunas de tabela FreeDB |
| `INT_DEDIMENSIONDETAIL` | Mapped DB | Campos de dimensão (parent selectors) |
| `INT_DECUBEDETAIL` | Mapped DB | Campos de cubo (medidas/valores) |

### 36.3. Tipos de Visibilidade de Campo (FormFieldVisibilityType)

| Valor | ID | Comportamento |
|-------|----|---------------|
| `EDIT` | 1 | Editável pelo usuário |
| `BLOCK` | 2 | Bloqueado (somente leitura, visível) |
| `MANDATORY` | 3 | Obrigatório (validação no save) |
| `HIDDEN` | 4 | Oculto (não aparece no formulário) |

### 36.4. Tipos de Preenchimento (FormFieldFillType)

| Valor | Comportamento |
|-------|---------------|
| `FIXED` | Valor fixo pré-definido (`fixDefaultValue`) |
| `SELECTION` | Dropdown com opções da dimensão |
| `SEARCH` | Campo de busca com autocomplete |
| `QUERY_SEARCH` | Busca via query SQL customizada (`searchQuery`) |

### 36.5. Tipos de Máscara (FormFieldMaskType)

| Valor | Formato |
|-------|---------|
| `DEFAULT` | Sem máscara |
| `CPF` | 000.000.000-00 |
| `PHONE` | (00) 00000-0000 |
| `CNPJ` | 00.000.000/0000-00 |
| `CEP` | 00000-000 |
| `TIME` | HH:mm:ss |

### 36.6. Tipos de Atributo (AttributeType)

| Valor | Tipo SQL gerado |
|-------|----------------|
| `VARCHAR` | VARCHAR(255) |
| `DESCR` | VARCHAR(255) / TEXT |
| `INT` | INTEGER |
| `DOUBLE` | DOUBLE |
| `DATE` | DATETIME / TIMESTAMP |
| `FOREIGN_KEY` | INTEGER (com FK) |

### 36.7. Botões de Formulário (INT_FORMBUILDERBUTTON)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `ID` | int PK | Identificador |
| `FORMBUILDERID` | int FK | Formulário pai |
| `TITLE` | varchar | Texto do botão |
| `ICON` | varchar | Ícone |
| `TOOLTIP` | varchar | Tooltip |
| `BACKGROUNDCOLOR` | varchar | Cor de fundo |
| `TEXTCOLOR` | varchar | Cor do texto |
| `HASCONFIRMATIONMESSAGE` | boolean | Exibir confirmação antes de executar |
| `CONFIRMATIONMESSAGE` | varchar | Mensagem de confirmação |
| `CONFIRMATIONACCEPTMESSAGE` | varchar | Texto do botão "Confirmar" |
| `CONFIRMATIONCANCELMESSAGE` | varchar | Texto do botão "Cancelar" |
| `EXECUTIONTYPE` | varchar | Tipo de interação (`ACTION`, `DMLACTION`) |
| `ACTIONID` | int FK | Action a executar |

**Botões com DML Actions:** Ligados via `INT_FORMBUILDERBUTTON_DMLACTION` (join table com `FORMUILDERBUTTONID`, `DMLACTIONID`, `SEQUENCE`).

### 36.8. Critérios de Bloqueio e Busca

**Campo `criteria`:** Define critérios de filtragem SQL para campos do tipo SEARCH ou QUERY_SEARCH. Usado para restringir quais opções aparecem no dropdown.

**Campo `searchQuery`:** Query SQL completa que retorna as opções do campo. Ex: `SELECT ID, NOME FROM TABELA WHERE ATIVO = 1`

**Campo `fixDefaultValue`:** Valor padrão fixo quando `fillType = FIXED`. O campo é preenchido automaticamente com este valor.

### 36.9. Fluxo de Save

**Mapped DB:**
1. Frontend coleta valores dos campos
2. `POST /dimensionContentWithParents` → cria conteúdo na dimensão
3. Se `actionAfterSave` definido → executa a action com o ID salvo na variável `variableForActionAfterSave`

**Free DB:**
1. Frontend coleta valores dos campos
2. `POST /freeDBTableContent/{tableName}` → insere linha na tabela
3. Se `actionAfterSave` definido → executa a action

### 36.10. Formulários via IA Shortcuts

Preferir criação via IA Shortcuts (Seção 34.6):
```
POST /iaShortcuts/form
```

O endpoint cria automaticamente o formulário, os campos, e os botões em uma única chamada.

### 36.11. Queries úteis — Formulários

```sql
-- Listar formulários de um componente
SELECT fb.ID, fb.NAME, fb.FREEDBTABLENAME, fb.DIMENSIONID, fb.ISPUBLIC, fb.ACTIONAFTERSAVE
FROM INT_FORMBUILDER fb
WHERE fb.SCREENCOMPONENTID = <COMPONENT_ID>;

-- Ver campos FreeDB de um formulário
SELECT d.FREEDBCOLUMNNAME, d.ALIAS, d.VISIBILITY, d.FILLTYPE, d.MASKTYPE,
       d.FIXDEFAULTVALUE, d.CRITERIA, d.SEARCHQUERY, d.ISBIGTEXT, d.ISATTACHMENT
FROM INT_DEDFREEDBCOLUMNDETAIL d
WHERE d.SCREENCOMPONENTID = <COMPONENT_ID>
ORDER BY d.FIELDORDER;

-- Ver botões de um formulário
SELECT b.ID, b.TITLE, b.EXECUTIONTYPE, b.ACTIONID, b.HASCONFIRMATIONMESSAGE
FROM INT_FORMBUILDERBUTTON b
WHERE b.FORMBUILDERID = <FORM_ID>;

-- Ver DML Actions de um botão
SELECT fbd.DMLACTIONID, fbd.SEQUENCE, da.NAME, da.STATEMENT
FROM INT_FORMBUILDERBUTTON_DMLACTION fbd
JOIN INT_DMLACTION da ON da.ID = fbd.DMLACTIONID
WHERE fbd.FORMUILDERBUTTONID = <BUTTON_ID>
ORDER BY fbd.SEQUENCE;
```

---

## 37. Data Entry — Referência Completa

### 37.1. Como funciona Data Entry em Tabelas (TYPEID=5)

O TYPEID=5 é uma tabela/grid normal. Ela se torna **editável** quando blocos têm `ENABLEDATAENTRY=true`.

**NÃO é o TYPEID que define se é data entry — são os blocos.**

| Flag | Tabela | Controle |
|------|--------|----------|
| `ENABLEDATAENTRY` | `INT_BLOCK` | Habilita edição no bloco (coluna editável) |
| `ENABLEDATAENTRY` | `INT_SCREENCOMPONENT` | Habilita edição no componente (geral) |
| `LOCKSCREEN` | `INT_SCREENCOMPONENT` | Trava edição no componente inteiro |

### 37.2. TYPEID=10 — Componente Data Entry (campo único)

TYPEID=10 renderiza um **campo de entrada único** (não uma tabela). Tipos de renderização:
- **Text field** (padrão)
- **Autocomplete** (bloco RELATIONSHIP)
- **Date picker** (cubo DATE)
- **Checkbox** (quando `showAs = "checkbox"`)
- **File upload** (quando `showAs = "img"` ou `"doc"`)
- **Text area** (quando `asTextArea = true`)

### 37.3. Botões de Bloco (INT_BLOCKBUTTON)

Botões que aparecem na coluna do bloco, permitindo ações por linha:

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `ID` | int PK | Identificador |
| `BLOCKID` | int FK | Bloco ao qual pertence |
| `TITLE` | varchar | Texto do botão |
| `ICON` | varchar | Ícone |
| `TOOLTIP` | varchar | Tooltip |
| `ACTIONID` | int FK | Action a executar no clique |
| `DETAILID` | int FK | Detail builder a abrir |
| `BLOCKCUBEID` | int FK | Cubo para lock condicional do botão |
| `BACKGROUNDCOLOR` | varchar | Cor de fundo |
| `TEXTCOLOR` | varchar | Cor do texto |
| `HASCONFIRMATIONMSG` | boolean | Confirmação antes de executar |
| `CONFIRMATIONMSG` | varchar | Mensagem de confirmação |
| `CONFIRMATIONACCEPT` | varchar | Texto "Confirmar" |
| `CONFIRMATIONCANCEL` | varchar | Texto "Cancelar" |
| `SCREENID` | int FK | Tela para navegar |
| `MODULEID` | int FK | Módulo para navegar |
| `EXECUTIONTYPE` | varchar | Tipo de execução |
| `FLOATSCREEN` | boolean | Abrir tela flutuante |
| `CLOSEAFTEREXECUTE` | boolean | Fechar modal após executar |
| `CLOSEALLMODALS` | boolean | Fechar todos os modais |
| `SCREENPOSITION` | varchar | Posição do modal |
| `SCREENWIDTH` | int | Largura do modal |
| `SCREENHEIGHT` | int | Altura do modal |

**O que botões podem acionar:**
1. Executar uma **Action** (`actionId`) — pipeline de steps
2. Abrir um **Detail Builder** (`detailId`) — painel/modal de detalhes
3. **Navegar** para tela (`screenId`) ou módulo (`moduleId`)

### 37.4. Alertas / Formatação Condicional (INT_BLOCK_ALERT)

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `ID` | int PK | Identificador |
| `BLOCKID` | int FK | Bloco ao qual pertence |
| `UNTILVALUE` | int | Valor limite superior da faixa |
| `COLOR` | varchar | Cor a aplicar |
| `BASEDBLOCKID` | int FK | (Opcional) Avaliar condição com base em outro bloco |
| `BASEDOTHERBLOCK` | boolean | Se o alerta é baseado em outro bloco |

**Tipos de exibição** (`ALERT_TYPE` no `INT_BLOCK`):
- `LANTERN` — Círculo colorido ao lado do valor
- `BACKGROUND_COLOR` — Cor de fundo da célula
- Padrão — Cor do texto

### 37.5. Mecanismos de Bloqueio/Trava

| Mecanismo | Tabela.Campo | Descrição |
|-----------|-------------|-----------|
| `ENABLEDATAENTRY` | `INT_BLOCK.ENABLEDATAENTRY` | Gate principal — se `false`, coluna é read-only |
| `LOCKBYID` | `INT_BLOCK.LOCKBYID` | Botão do bloco condicionado ao valor de outro bloco |
| `LOCKSCREEN` | `INT_SCREENCOMPONENT.LOCKSCREEN` | Trava todo o componente |
| `LOCKCUBEID` | `INT_DETAILBUILDER.LOCKCUBEID` | Trava detail com base em valor do cubo |
| `LOCKMESSAGE` | `INT_DETAILBUILDER.LOCKMESSAGE` | Mensagem quando detail está travado |
| `LOCKDETAIL` | `INT_BLOCK.LOCKDETAIL` | Trava a view de detail do bloco |
| `readOnly` por célula | Runtime | Calculado via `dESimpleAxesContent` — se a célula não tem eixos de data entry, é read-only |

### 37.6. Fluxo de Save — Data Entry em Tabela

```
1. Usuário edita célula no Handsontable (frontend)
2. Célula adicionada ao array cellsToEdit[] (BaseTableStore)
3. Trigger de save (botão ou auto-save)
4. POST /dataEntry → DataEntryEndpoint
5. DataEntryService.saveDataEntries():
   a. Se cubeId == null → relationshipDataEntry (atualiza parent na dimensão)
   b. Se cubeId != null → cubeDataEntry:
      - Valor vazio/zero → DELETE FROM CUB_<cubeId> WHERE ...
      - Valor válido → UPDATE CUB_<cubeId> SET VALUE = ? WHERE ...
                        Se 0 rows affected → INSERT INTO CUB_<cubeId> ...
6. Se cubo tem automationCubeId → recalcula fórmulas automaticamente
7. Retorna SourceContentChangesView → frontend atualiza células sem reload
```

### 37.7. Automação (RECALCULATE_AUTOMATION)

Após edições em data entry, se o cubo possui um `automationCubeId` vinculado:
1. Sistema identifica fórmulas afetadas pela célula editada
2. Recalcula apenas as fórmulas impactadas
3. Retorna os novos valores para o frontend atualizar em tempo real

O step type `RECALCULATE_AUTOMATION` (ID=37) em Actions força recálculo completo de todas as fórmulas.

### 37.8. Write-Back (Step Type 34)

Exporta dados de um source para uma tabela externa via JDBC:
1. Obtém conteúdo do source
2. Mapeia blocos/eixos para colunas via `WriteBackMapper`
3. Executa MERGE (INSERT/UPDATE) na tabela destino

**Padrão comum:** `SAVE_DATA_ENTRY` → `WRITE_BACK` (salva edições e exporta para sistema externo)

### 37.9. Validações

| Tipo de validação | Onde | Detalhe |
|-------------------|------|---------|
| Nullability | Backend (`ValidateDataEntryUtil`) | DOUBLE: vazio ou 0 → deleta. VARCHAR/DATE: vazio → deleta |
| Numérico | Frontend (Handsontable) | `doubleValidation` validator |
| Dimensões completas | Backend (`DataEntryDAO`) | Todas as dimensões do cubo devem estar nos eixos |
| Offset bounds | Backend (`DataEntryDAO`) | Offset não pode resultar em índice fora dos limites |

### 37.10. Queries úteis — Data Entry

```sql
-- Ver blocos com data entry habilitado
SELECT b.ID, b.NAME, b.CUBEID, b.ENABLEDATAENTRY, b.LOCKBYID, b.LOCKDETAIL, b.ALERT_TYPE
FROM INT_BLOCK b
JOIN INT_SOURCE s ON s.ID = b.SOURCEID
WHERE s.SCREENCOMPONENTID = <COMPONENT_ID> AND b.ENABLEDATAENTRY = true;

-- Ver botões de bloco
SELECT bb.ID, bb.TITLE, bb.ACTIONID, bb.DETAILID, bb.BLOCKCUBEID,
       bb.HASCONFIRMATIONMSG, bb.SCREENID, bb.EXECUTIONTYPE
FROM INT_BLOCKBUTTON bb
WHERE bb.BLOCKID = <BLOCK_ID>;

-- Ver alertas de um bloco
SELECT ba.ID, ba.UNTILVALUE, ba.COLOR, ba.BASEDBLOCKID, ba.BASEDOTHERBLOCK
FROM INT_BLOCK_ALERT ba
WHERE ba.BLOCKID = <BLOCK_ID>
ORDER BY ba.UNTILVALUE;

-- Verificar lock do detail builder
SELECT db.ID, db.NAME, db.LOCKCUBEID, db.LOCKMESSAGE
FROM INT_DETAILBUILDER db
WHERE db.SCREENCOMPONENTID = <COMPONENT_ID>;
```

---

## 38. Investigação de Erros — Logs de Execução e Fila de Actions

### 38.1. Metodologia de Investigação Proativa

**REGRA:** Antes de perguntar qualquer coisa ao usuário, sempre investigue primeiro:
1. Analise os componentes da tela envolvida (INT_SCREENCOMPONENT)
2. Verifique as interações vinculadas (INT_INTERACTION, INT_INTERACTIONSTEP)
3. Analise as DML Actions referenciadas (INT_DMLACTION → STATEMENT)
4. Analise os steps de Actions referenciadas (INT_ACTIONSTEP)
5. Consulte os logs de execução (tabelas abaixo)
6. Só então faça perguntas **direcionadas** ao usuário

**Ao receber um relato de erro:**
- Peça evidências: prints, arquivos, relatos do usuário final
- Peça o usuário/horário aproximado da execução com erro
- Analise o SQL da DML (STATEMENT) para entender a lógica antes de perguntar regras de negócio
- Cruze logs com componentes para identificar a origem do problema

### 38.2. Logs de Execução de DML Actions (INT_DMLACTIONEXECUTIONLOG)

Toda DML Action executada gera um registro nesta tabela. **Retenção: 7 dias** (limpeza automática via `cleanupOldLogs`).

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| ID | BIGINT (PK) | Auto-increment |
| DMLACTIONID | BIGINT (FK) | ID da DML Action executada |
| STATEMENT | TEXT | SQL template original (com placeholders `${}`) |
| FILLEDSTATEMENT | TEXT | **SQL real executado** (placeholders substituídos por valores) |
| SCREENCOMPONENTID | BIGINT | Componente que disparou a execução |
| JDBCCONNECTIONCONFIGID | BIGINT | Conexão JDBC usada |
| EXECUTIONRESULT | VARCHAR | `SUCCESS` ou `ERROR` |
| ERRORMESSAGE | TEXT | Mensagem de erro (null se sucesso) |
| EXECUTIONTIMEMS | BIGINT | Tempo de execução em milissegundos |
| AFFECTEDROWS | INT | Número de linhas afetadas |
| USERID | BIGINT | Usuário que executou |
| EXECUTEDAT | DATETIME | Data/hora da execução |

#### Queries úteis — DML Logs

```sql
-- Ver últimas execuções com erro de uma DML Action
SELECT del.ID, del.DMLACTIONID, del.EXECUTIONRESULT, del.ERRORMESSAGE,
       del.FILLEDSTATEMENT, del.USERID, del.EXECUTEDAT, del.EXECUTIONTIMEMS
FROM INT_DMLACTIONEXECUTIONLOG del
WHERE del.DMLACTIONID = <DML_ACTION_ID>
  AND del.EXECUTIONRESULT = 'ERROR'
ORDER BY del.EXECUTEDAT DESC
LIMIT 20;

-- Ver execuções de um usuário específico em um período
SELECT del.ID, del.DMLACTIONID, da.NAME AS DML_NAME, del.EXECUTIONRESULT,
       del.ERRORMESSAGE, del.FILLEDSTATEMENT, del.EXECUTEDAT
FROM INT_DMLACTIONEXECUTIONLOG del
JOIN INT_DMLACTION da ON da.ID = del.DMLACTIONID
WHERE del.USERID = <USER_ID>
  AND del.EXECUTEDAT >= '<DATA_INICIO>'
ORDER BY del.EXECUTEDAT DESC;

-- Ver o SQL real que foi executado (para debugar valores)
SELECT del.FILLEDSTATEMENT, del.ERRORMESSAGE, del.EXECUTEDAT
FROM INT_DMLACTIONEXECUTIONLOG del
WHERE del.DMLACTIONID = <DML_ACTION_ID>
ORDER BY del.EXECUTEDAT DESC
LIMIT 1;

-- Resumo de erros por DML Action (últimos 7 dias)
SELECT del.DMLACTIONID, da.NAME,
       COUNT(*) AS total,
       SUM(CASE WHEN del.EXECUTIONRESULT = 'ERROR' THEN 1 ELSE 0 END) AS errors
FROM INT_DMLACTIONEXECUTIONLOG del
JOIN INT_DMLACTION da ON da.ID = del.DMLACTIONID
GROUP BY del.DMLACTIONID, da.NAME
HAVING errors > 0
ORDER BY errors DESC;
```

**Dica:** O campo `FILLEDSTATEMENT` é o mais valioso para debug — mostra exatamente o SQL que foi enviado ao banco, com todos os valores já substituídos. Compare com o `STATEMENT` (template) para entender quais variáveis foram passadas.

### 38.3. Log de Metadados de DML Actions (INT_DMLACTIONMETADATALOG)

Registra alterações CREATE/UPDATE/DELETE na **configuração** das DML Actions (não execução):

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| ID | BIGINT (PK) | Auto-increment |
| DMLACTIONID | BIGINT | ID da DML Action alterada |
| ACTION | VARCHAR | `CREATE`, `UPDATE` ou `DELETE` |
| PREVIOUSSTATE | JSON | Estado anterior (JSON completo) |
| NEWSTATE | JSON | Novo estado (JSON completo) |
| USERID | BIGINT | Quem fez a alteração |
| TIMESTAMP | DATETIME | Quando foi alterada |

```sql
-- Ver histórico de alterações de uma DML Action
SELECT dml.ACTION, dml.PREVIOUSSTATE, dml.NEWSTATE, dml.USERID, dml.TIMESTAMP
FROM INT_DMLACTIONMETADATALOG dml
WHERE dml.DMLACTIONID = <DML_ACTION_ID>
ORDER BY dml.TIMESTAMP DESC;
```

### 38.4. Logs de Execução de Actions

#### INT_ACTIONLOG — Registro de execução
| Coluna | Descrição |
|--------|-----------|
| ID | PK da execução |
| ACTIONID | FK para INT_ACTION |
| USERID | Quem executou |
| EXECUTIONDATE | Data/hora de início |

#### INT_ACTIONLOGCONTENT — Detalhes por step
| Coluna | Descrição |
|--------|-----------|
| ID | PK |
| ACTIONLOGID | FK para INT_ACTIONLOG |
| STEPID | FK para INT_ACTIONSTEP |
| STEPTYPEID | Tipo do step (ver IaShortcutsStepType) |
| STATE | `DONE` ou `INTERRUPTED` |
| INITEXECUTIONDATE | Início do step |
| ENDEXECUTIONDATE | Fim do step |
| TRIES | Número de tentativas |
| SELECTIONS | JSON com seleções no momento da execução |

#### INT_ACTIONINEXECUTION — Actions quebradas
| Coluna | Descrição |
|--------|-----------|
| EXECUTIONID | ID da execução |
| ACTIONNAME | Nome da action |
| BROKENSTEP | Step que falhou |
| BROKENDATE | Data da falha |
| STEPTYPE | Tipo do step que quebrou |

#### Queries úteis — Action Logs

```sql
-- Ver execuções recentes de uma action
SELECT al.ID, al.ACTIONID, al.USERID, al.EXECUTIONDATE
FROM INT_ACTIONLOG al
WHERE al.ACTIONID = <ACTION_ID>
ORDER BY al.EXECUTIONDATE DESC
LIMIT 20;

-- Ver detalhes dos steps de uma execução
SELECT alc.STEPID, ast.NAME AS STEP_NAME, alc.STEPTYPEID, alc.STATE,
       alc.INITEXECUTIONDATE, alc.ENDEXECUTIONDATE, alc.TRIES
FROM INT_ACTIONLOGCONTENT alc
JOIN INT_ACTIONSTEP ast ON ast.ID = alc.STEPID
WHERE alc.ACTIONLOGID = <ACTION_LOG_ID>
ORDER BY alc.INITEXECUTIONDATE;

-- Encontrar o step que falhou (STATE = INTERRUPTED)
SELECT alc.STEPID, ast.NAME, alc.STEPTYPEID, alc.STATE, alc.TRIES,
       alc.INITEXECUTIONDATE, alc.ENDEXECUTIONDATE
FROM INT_ACTIONLOGCONTENT alc
JOIN INT_ACTIONSTEP ast ON ast.ID = alc.STEPID
WHERE alc.ACTIONLOGID = <ACTION_LOG_ID>
  AND alc.STATE = 'INTERRUPTED';

-- Ver actions que quebraram recentemente
SELECT aie.EXECUTIONID, aie.ACTIONNAME, aie.BROKENSTEP, aie.BROKENDATE, aie.STEPTYPE
FROM INT_ACTIONINEXECUTION aie
ORDER BY aie.BROKENDATE DESC
LIMIT 20;

-- Diagnóstico completo: action + steps + log
SELECT a.ID AS ACTION_ID, a.NAME AS ACTION_NAME,
       al.ID AS LOG_ID, al.USERID, al.EXECUTIONDATE,
       alc.STEPID, ast.NAME AS STEP_NAME, alc.STATE, alc.STEPTYPEID
FROM INT_ACTION a
JOIN INT_ACTIONLOG al ON al.ACTIONID = a.ID
JOIN INT_ACTIONLOGCONTENT alc ON alc.ACTIONLOGID = al.ID
JOIN INT_ACTIONSTEP ast ON ast.ID = alc.STEPID
WHERE a.ID = <ACTION_ID>
ORDER BY al.EXECUTIONDATE DESC, alc.INITEXECUTIONDATE;
```

### 38.5. Outros Logs Relevantes

| Tabela | O que registra | Campos-chave de erro |
|--------|----------------|---------------------|
| INT_AUTOMATIONEXECUTION | Execução de automações (cubos automáticos) | ERRORMESSAGE, STACKTRACE |
| INT_SERVERFUNCTIONEXECUTION | Execução de Server Functions | ERROR, LOGS, INPUT/OUTPUT (JSON) |
| INT_DATALOADER_EXECUTION | Execução de cargas de dados | STATUS, EXECUTION_JSON |

```sql
-- Automações com erro
SELECT ae.ID, ae.ERRORMESSAGE, ae.STACKTRACE, ae.EXECUTEDAT
FROM INT_AUTOMATIONEXECUTION ae
WHERE ae.ERRORMESSAGE IS NOT NULL
ORDER BY ae.EXECUTEDAT DESC LIMIT 10;

-- Server Functions com erro
SELECT sfe.ID, sfe.ERROR, sfe.LOGS, sfe.INPUTJSON, sfe.OUTPUTJSON
FROM INT_SERVERFUNCTIONEXECUTION sfe
WHERE sfe.ERROR IS NOT NULL
ORDER BY sfe.ID DESC LIMIT 10;
```

### 38.6. Fila de Actions (Action Queue)

O sistema usa uma **fila FIFO em memória** para controlar execuções concorrentes de Actions. Cada Action tem sua própria fila com capacidade máxima de **2 execuções simultâneas** (ArrayBlockingQueue).

**Comportamento:**
- Quando uma Action é disparada e já está em execução, a nova requisição entra na fila
- O sistema faz polling a cada **1 segundo** esperando a fila liberar
- Se o front-end não responde em **120 segundos** (timeout padrão), o sistema tenta liberar a fila
- Um job agendado roda a cada **5 minutos** limpando filas órfãs (threads mortas)

**Bug conhecido — Action travada na fila:**
Uma Action pode ficar "travada" se a thread de execução morrer sem liberar a fila. Sintomas:
- Usuário clica no botão e nada acontece (fica carregando infinitamente)
- Outros usuários também não conseguem executar a mesma Action

**Resolução:**
1. Endpoint para forçar liberação: `GET /action/dropActionQueue/{actionId}`
2. Endpoint para ver estado: `GET /action/state`
3. Ou aguardar o cleanup automático (até 5 minutos)

**IMPORTANTE:** A fila é **em memória** — NÃO existe tabela no banco para consultar. Se o servidor reiniciar, as filas são limpas automaticamente. Use os endpoints REST para diagnosticar.

### 38.7. Fluxo de Investigação — Exemplo Prático

```
Cenário: Usuário reporta "erro ao importar dados"

1. PRIMEIRO (sem perguntar nada):
   a. Identificar o componente/tela envolvida
   b. Analisar interações → encontrar a Action ou DML Action de importação
   c. Ler o SQL da DML (STATEMENT) para entender a lógica
   d. Consultar INT_DMLACTIONEXECUTIONLOG para ver erros recentes

2. DEPOIS de analisar:
   Perguntas DIRECIONADAS ao usuário:
   - "Vi que a DML [nome] está falhando com erro [X]. Qual usuário executou e em que horário?"
   - "O SQL tenta inserir na coluna Y. Pode me explicar a regra de negócio?"
   - "Pode me enviar o arquivo/layout que tentou importar?"
   - "Vejo que 2 contas no layout não existem na tabela Z. São contas novas?"

3. Com as respostas:
   a. Cruzar FILLEDSTATEMENT com evidências
   b. Identificar causa raiz
   c. Propor correção (SQL, configuração, ou regra)
```

---

## 33. Glossário Completo

| Termo | Significado |
|-------|-------------|
| **Screen** | Tela/dashboard do Mitra |
| **ScreenComponent** | Qualquer elemento visual na tela (tabela, label, gráfico, etc.) |
| **TYPEID** | Tipo do componente. Principais: 1=Seletor, 2=Pizza, 3=Barras, 4=Label, 5=Tabela, 6=Linha, 8=Mapa, 9=Gauge, 10=DataEntry, 12=Board, 13=Funil, 15=Container, 20=Botão, 29=Lista, 30-37=Inputs, 41=HTML, 42=React. **33=INPUT_DATE, NÃO é HTML** |
| **Source** | Configuração de dados de um componente (eixos, filtros, blocos) |
| **Block** | Coluna/medida de dados dentro de um source |
| **Block CUBE** | Bloco que consulta dados de um cubo |
| **Block ALGORITHM** | Bloco com fórmula: "(D / E) * 100" |
| **Cube** | Estrutura de dados multidimensional (VIEW CUB_X no banco) |
| **Cubo dinâmico** | Cubo com readerQueryId ≠ null → CTE em runtime |
| **Mirror cube** | VIEW que alias dimensões de outro cubo |
| **Dimension** | Eixo de análise (Tempo, Empresa, Conta, etc.) |
| **SONID** | Ponteiro para o PAI na hierarquia de dimensões |
| **rootId** | Dimensão raiz da árvore (traçar SONID até null) |
| **Mirror dimension** | Dimensão espelho em árvore diferente |
| **DimensionTemplate** | Template de linhas (DRE, Balanço) |
| **Selection** | Filtro por valores de uma dimensão |
| **Escaped Selection** | Seleção fixa de um bloco específico |
| **FilterBar** | Barra de filtro global da tela |
| **FilterBarContent** | Dimensão individual na barra de filtro |
| **TreeReader** | Query SQL que alimenta cubos/dimensões dinâmicas |
| **CTE** | Common Table Expression — WITH CUB_X AS (...) |
| **VIEW estática** | CUB_X criada com variáveis = 'Todos' |
| **getCubeAdaptedSelectionContents** | Mapeia seleções para dims do cubo por rootId |
| **getCubeCriteria** | Gera WHERE clause das seleções adaptadas |
| **groupByRoots** | Agrupa seleções por rootId |
| **AxisX** | Dimensão das colunas (INT_SOURCE.AXISXID) |
| **AxisY/SourceAxis** | Dimensões das linhas (INT_SOURCEAXIS) |
| **Data Entry** | Modo de edição de dados em tabelas |
| **Dive** | Drill-down para detalhamento |
| **Feature flag** | Parâmetro em INT_PARAMETER |
| **Gauge** | Gráfico velocímetro |
| **Container** | Componente agrupador visual |
| **CHARTORIENTATION** | Tipo de série: 0=barra, 1=linha, 2=área, 3=pizza |
| **SIZESJSON** | JSON de layout responsivo no INT_SCREENCOMPONENT |
| **centerX/centerY** | Centralização percentual (número puro sem %) |
| **Fluxo Vertical** | Layout de cima para baixo: top = top_anterior + height_anterior + gap |
| **COMPONENT_BORDA** | Borda visual atrás de tabelas e inputs |
| **showBorder** | Propriedade de componentes com borda nativa (gráficos, listas) |
| **Z** | Z-index para ordem de empilhamento de componentes |
| **calc()** | Suporte a expressões CSS em sizes: "calc(50% - 36px)" |
| **Action** | Sequência de passos (steps) executáveis por interação ou botão (INT_ACTION) |
| **Step** | Passo individual de uma Action (INT_STEP), com tipo definido por STEPTYPEID |
| **StepType** | Tipo de passo (INT_STEPTYPE): REFRESH_SCREEN, GOTO_SCREEN, DML_ACTION, etc. (34+ tipos) |
| **STEPORDER** | Ordem de execução dos steps dentro de uma action |
| **CALLACTIONID** | Step que chama outra action recursivamente (tipo CALL_ACTION) |
| **DMLAction** | Comando SQL DML (INSERT/UPDATE/DELETE) executável (INT_DMLACTION) |
| **DATABASEDML** | Flag: se a DML é SQL nativo (1) vs ORM (0) |
| **FormBuilder** | Formulário de entrada de dados vinculado a componente (INT_FORMBUILDER) |
| **FREEDBTABLENAME** | Tabela FreeDB de destino para dados do formulário |
| **BTNTITLE** | Texto do botão submit do formulário |
| **CONFIRMATIONMSGENABLE** | Habilitar mensagem de confirmação no formulário |
| **ADDCHILDREN** | Permitir formulários filhos (form dentro de form) |
| **FormBuilderButton** | Botão customizado dentro de um formulário (INT_FORMBUILDERBUTTON) |
| **DetailBuilder** | Modal/painel de detalhe com abas, botões e info do item clicado (INT_DETAILBUILDER) |
| **DetailBuilderFlap** | Aba dentro do detail (INT_DETAILBUILDERFLAP) — tipos: 0=tela, 1=formulário, 2=timeline |
| **DetailBuilderButton** | Botão dentro do detail modal (INT_DETAILBUILDERBUTTON) |
| **LOCKCUBEID** | Cubo para travar edição no detail (se condição = true, bloqueia) |
| **SQLTIMELINECONFIG** | Configuração SQL para timeline no detail |
| **LabelDetails** | Hub central de interações de componente (INT_LABELDETAILS) |
| **InteractionType** | Tipo de interação: FORM, MODAL, DETAIL, ACTION, GOTOSCREEN, DMLACTION |
| **CUSTOMMODALSCREENID** | Tela aberta em modal ao clicar no componente |
| **CUSTOMMODALDETAILID** | Detail modal aberto ao clicar no componente |
| **CUSTOMMODALFLOATING** | Se o modal é flutuante (overlay) ou lateral (slide) |
| **CUSTOMMODALTRANSITIONSIDE** | Lado da animação do modal: left, right, top, bottom |
| **CUSTOMINTERACTIONJSON** | JSON com metadados extras da interação (columnName, etc.) |
| **UserSelection** | Seleção temporária por usuário/sessão (INT_USERSELECTION) |
| **UserSelectionContent** | Valores da seleção temporária (INT_USERSELECTIONCONTENT) |
| **MasterDetail** | Ligação entre componente master e detail (INT_MASTERDETAIL) |
| **MasterDetailSelectionContent** | Seleções aplicadas via master-detail (INT_MASTERDETAILSELECTIONCONTENT) |
| **AffectedComponents** | Componentes que atualizam após interação (INT_AFFECTED_COMPONENTS) |
| **ActionSelection** | Seleções predefinidas de uma action (INT_ACTIONSELECTION + CONTENT) |
| **SCREENCOMPONENT_DMLACTION** | Liga DML actions a componentes com sequência (INT_SCREENCOMPONENT_DMLACTION) |
| **REBUILDLAYOUT** | Flag para recarregar layout após interação |
| **CLOSEAFTEREXECUTE** | Fechar detail/modal após executar botão |
| **CLOSEALLMODALS** | Fechar todos modais empilhados |
| **OPENFORMINDIALOG** | Abrir formulário da aba em dialog ao invés de inline |
| **DATA_FLOW** | Step tipo 21: transfere dados entre cubos |
| **WRITE_BACK** | Step tipo 34: grava dados em tabela externa via JDBC |
| **SEND_EMAILS** | Step tipo 31: envia e-mails via action |
| **INTERACTIVE_SELECTION** | Step tipo 17: popup para seleção do usuário durante action |
| **PlaygroundProfile** | Perfil de segurança corporativa (INT_PLAYGROUNDPROFILE) |
| **ProfileUser** | Vínculo usuário ↔ perfil (INT_PROFILEUSER) |
| **ProfileScreen** | Telas acessíveis por perfil (INT_PROFILESCREEN) |
| **ProfileDimension** | Dimensões configuradas no perfil (alias, visibilidade, tick) |
| **ProfileSelection** | Seleções (filtros de dados) aplicadas automaticamente pelo perfil |
| **HOMESCREENID** | Tela inicial do perfil (home dashboard) |
| **TICK** | Flag de seleção/ativação em tabelas de perfil |
| **VISIBLE** | Se dimensão é visível na UI para o perfil |
| **REVERSE_MERGE_PRIORITY** | Parâmetro que inverte hierarquia de prioridade de seleções |
| **isInclude** | Flag de inclusão/exclusão em seleções (true=inclui, false=exclui) |
| **mergePriority** | Prioridade numérica de merge (0 = maior prioridade) |
| **Investigação colaborativa** | Abordagem de diagnóstico em conjunto com PO/Consultor |
| **queryMitra** | Função JS injetada no iframe de HTML/React. `queryMitra(sql)` executa SQL direto via `/dives/queryMitra` |
| **getQueryMitra** | Função JS que executa query via customVariableKey via `/screenComponent/queryMitra` |
| **setVariableMitra** | Função JS que define variável customizada. Se `reactivity=true`, atualiza affectedComponents |
| **goToScreenMitra** | Função JS que navega para outra tela. `keepTab=true` mantém aba atual |
| **modalMitra** | Função JS que abre tela em modal. Parâmetros: screenId, width, height, floating, reload |
| **actionMitra** | Função JS que executa uma Action pelo ID |
| **formMitra** | Função JS que abre um formulário pelo ID |
| **detailMitra** | Função JS que abre um DetailBuilder pelo ID |
| **dbactionMitra** | Função JS que executa uma DML Action pelo ID |
| **updateComponentsMitra** | Função JS que recarrega componentes na tela. Aceita `{all, update[], excluded[], data}` |
| **componentData** | Variável global no iframe com customVariables parseadas do componente |
| **IA Shortcuts** | API oficial `/iaShortcuts/*` para desenvolvimento por IA — criar telas, componentes, actions, tabelas, formulários |
| **IaShortcutsStepType** | Enum com 40+ tipos de step para actions (REFRESH_SCREEN, GOTO_SCREEN, DB_ACTION, HTTP_REQUEST, etc.) |
| **ScreenComponentType (IA)** | Enum nos IA Shortcuts para tipos de componente (TABLE, LABEL, BUTTON, HTML, REACT, etc.) |
| **InteractionForm** | Payload JSON que define a interação de um componente (FORM, DBACTION, MODAL, DETAIL, ACTION, GO_TO_SCREEN) |
| **BusinessAiShortcut** | Endpoint `/businessAiShortcut/*` — subset com permissões para IA end-user (AI_ANALYST mode) |
| **AgentAiShortcut** | Endpoint `/agentAiShortcut/*` — API externa via API key para agentes/bots |
| **Mapped DB** | Tipo de projeto que usa abstração Dimensões/Cubos/Sources. Flag: `NATIVE_FREEDB` ausente ou `"false"` |
| **Free DB** | Tipo de projeto que usa tabelas SQL diretas. Flag: `NATIVE_FREEDB = "true"` em INT_PARAMETER |
| **NATIVE_FREEDB** | Parâmetro em INT_PARAMETER que define se o projeto é Free DB (`"true"`) ou Mapped DB (`"false"`) |
| **FREEDB_JDBCCONNECTIONCONFIGID** | ID da conexão JDBC usada pelo Free DB (INT_PARAMETER) |
| **isAutoConnect** | Flag em INT_JDBCCONNECTIONCONFIG — conexão aponta para o schema do próprio tenant |
| **asFreeDB** | Flag em INT_JDBCCONNECTIONCONFIG — conexão usável pelo LowCode REST API |
| **INT_PROFILEFREEDBTABLE** | Permissão de leitura por perfil em tabelas Free DB |
| **INT_PROFILEDMLFREEDBTABLE** | Permissão de escrita por perfil em tabelas Free DB |
| **INT_FREEDB_RSLPOLICY** | Row-level security para Free DB (WHERE automático por tabela) |
| **ENABLEDATAENTRY** | Flag em INT_BLOCK que habilita edição de células no bloco |
| **LOCKBYID** | Campo em INT_BLOCK — referencia outro bloco para lock condicional de botões |
| **LOCKCUBEID** | Campo em INT_DETAILBUILDER — cubo que controla lock do detail |
| **BlockButton** | Botão por linha em blocos de tabela (INT_BLOCKBUTTON) — aciona Actions, Details ou navegação |
| **BlockAlert** | Alerta/formatação condicional de bloco (INT_BLOCK_ALERT) — cor por faixa de valor |
| **FormFieldVisibilityType** | Enum de visibilidade de campo: EDIT(1), BLOCK(2), MANDATORY(3), HIDDEN(4) |
| **FormFieldFillType** | Enum de preenchimento: FIXED, SELECTION, SEARCH, QUERY_SEARCH |
| **FormFieldMaskType** | Enum de máscara: DEFAULT, CPF, PHONE, CNPJ, CEP, TIME |
| **ACTIONAFTERSAVE** | Action executada automaticamente após salvar formulário |
| **automationCubeId** | Cubo de automação — fórmulas recalculadas automaticamente após data entry |
| **draggableComponentsEnum** | Mapa frontend TYPEID→VueComponent em `screen-components-mixin.js` |
| **srcdoc** | Atributo do iframe usado pelo frontend para renderizar HTML/React components |
| **bridge** | Objeto `__vueComponent` anexado ao iframe.frameElement para comunicação Vue↔iframe |
| **affectedComponents refresh** | Mecanismo de cascata: `FILTER_AND_REFRESH_COMPONENTS(compIds)` recarrega componentes |
| **master-detail** | Padrão de interação: clicar em linha de tabela filtra componentes afetados via seleção |
| **simpleDetailApplier** | Estado local de seleção master-detail (filters[], affecteds[]) |

---

Ao receber $ARGUMENTS, analise o pedido usando o contexto acima. Se nenhum argumento for passado, pergunte ao usuário o que deseja fazer. **SEMPRE apresente um plano antes de executar qualquer alteração.**
