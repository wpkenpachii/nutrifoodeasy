# CLAUDE.md — NutriFood Easy (fitcalc)

## Visão Geral

Calculadora de rentabilidade para negócio de marmitas ("fitcalc"). Aplicação SPA completa em um único arquivo HTML — sem framework, sem backend, sem build step.

**Arquivo principal**: `index.html` (~47.5 KB)

---

## Stack

| Camada | Tecnologia |
|--------|-----------|
| Interface | HTML5 + CSS3 vanilla |
| Lógica | JavaScript ES6 vanilla |
| Persistência | `localStorage` (chave: `fitcalc`) |
| Fontes | Google Fonts (Fraunces, DM Mono, Plus Jakarta Sans) |
| Build | Nenhum — abrir `index.html` direto no browser |

Sem dependências externas. Funciona offline após primeira carga.

---

## Estrutura do Arquivo

O `index.html` é dividido em três blocos principais:

### 1. CSS (inline, dentro de `<style>`)

**Design tokens (variáveis CSS)**:
```css
--bg: #F0EEE6           /* fundo geral - bege */
--surface: #FAFAF6      /* cards - branco off */
--green: #1E4D0F        /* primária - verde escuro */
--green2: #2E7018       /* verde hover */
--green-light: #EAF2E3  /* verde claro - fundo de tags */
--red: #7A1A1A          /* alerta */
--amber: #6B4200        /* aviso */
```

**Componentes CSS principais**:
- `.card` — container com borda e padding
- `.result-card` / `.result-grid` — cards de resultado financeiro
- `.btn` / `.btn-primary` / `.btn-ghost` — sistema de botões
- `.modal-backdrop` / `.modal` — sistema de modais
- `.bar-chart` — gráficos de barra horizontal
- `.slider-*` — controles deslizantes estilizados
- `.pill` / `.tag` — tags coloridas de status

---

### 2. HTML (estrutura de páginas e modais)

**Header sticky**:
- Logo "fit**calc**" (Fraunces serif) em fundo verde
- Tagline "Calculadora de Marmitas"

**4 Páginas (SPA por abas)**:

| ID | Aba | Função |
|----|-----|--------|
| `#page-ing` | Ingredientes | CRUD de ingredientes com macros e preços |
| `#page-custos` | Custos | Custos variáveis por marmita + custos fixos mensais |
| `#page-montagem` | Marmita | Composição da marmita padrão com cálculo nutricional |
| `#page-cenario` | Cenário | Análise financeira com sliders e projeções |

**Bottom navigation sticky**: 4 abas com ícones emoji.

**6 Modais**:
| ID | Propósito |
|----|-----------|
| `modal-ing` | Adicionar / editar ingrediente |
| `modal-custo` | Adicionar custo variável por marmita |
| `modal-custo-fixo` | Adicionar custo fixo mensal |
| `modal-add-ing-marmita` | Adicionar ingrediente à marmita |
| `modal-save-scenario` | Salvar cenário atual |
| `modal-scenarios` | Listar e carregar cenários salvos |

---

### 3. JavaScript (inline, dentro de `<script>`)

#### Estado Global

```javascript
state = {
  ingredientes: [],           // ingredientes cadastrados
  custosVarPorMarmita: [],    // custos variáveis (embalagem, entrega, gás...)
  custosFixosMensais: [],     // custos fixos (internet, marketing...)
  marmitaIngredientes: [],    // composição da marmita padrão
  cenarios: [],               // cenários financeiros salvos
  fase: 1                     // 1 = sócios, 2 = com funcionários
}
```

#### Modelos de Dados

**Ingrediente**:
```javascript
{
  id: string,        // uid() 8 chars
  nome: string,
  cat: 'proteina' | 'carboidrato' | 'gordura' | 'legume' | 'outro',
  precoPor100g: number,
  porcaoG: number,
  prot: number,      // proteína (g)
  carb: number,      // carboidrato (g)
  gord: number       // gordura (g)
}
```

**Custo variável por marmita**:
```javascript
{ id, nome, valor, obs }
```

**Custo fixo mensal**:
```javascript
{ id, nome, valor }
```

**Ingrediente da marmita**:
```javascript
{ id, ingId, g }  // ingId = referência ao ingrediente
```

**Cenário salvo**:
```javascript
{
  id, name, date,
  qtd, preco, dias, assin,
  fase, func, salario
}
```

#### Funções Principais

**Sistema de Páginas**:
- `showPage(id)` — alterna entre as 4 abas

**Modais**:
- `openModal(id)` / `closeModal(id)`

**Ingredientes**:
- `renderIngredientes()` — lista com cards
- `openModalIng()` / `editIngrediente(id)` — abre modal
- `saveIngrediente()` — cria ou atualiza
- `deleteIngrediente(id)` — remove + cascata em marmitaIngredientes

**Custos**:
- `renderCustos()` — renderiza ambas as listas
- `saveCusto()` / `saveFixo()` — salva novo custo
- `updateCustoVar(id, val)` / `updateFixo(id, val)` — edição inline
- `deleteCustoVar(id)` / `deleteFixo(id)`

**Marmita**:
- `renderMarmitaIngSel()` — popula dropdown
- `addIngMarmita()` — adiciona ingrediente à marmita
- `renderMarmita()` — renderiza composição + calcula totais nutricionais
- `updateMarmitaG(id, val)` — edição de gramas inline
- `removeMarmitaIng(id)`

**Cenários (análise financeira)**:
- `setFase(f)` — alterna Fase 1 (sócios) / Fase 2 (funcionários)
- `calcCenario()` — recalcula todos os indicadores financeiros
- `openSaveModal()` / `saveScenario(id)` — salva cenário
- `renderScenarios()` / `loadScenario(id)` / `deleteScenario(id)`

**Utilitários**:
- `uid()` — gera ID aleatório (8 chars)
- `R(v)` — formata para Real: `R$ X,XX`
- `N(v, dec)` — formata número (locale pt-BR)
- `saveState()` — persiste estado em localStorage
- `loadState()` — restaura estado
- `initDefaults()` — popula dados padrão na primeira inicialização

---

## Análise Financeira (Página Cenário)

### Parâmetros (sliders)

| Slider | Range | Descrição |
|--------|-------|-----------|
| `sl-qtd` | 5–200 | Marmitas/dia |
| `sl-preco` | R$12–R$45 | Preço de venda |
| `sl-dias` | 15–26 | Dias trabalhados/mês |
| `sl-assin` | 0–100% | % de assinantes/plano |
| `sl-func` | 1–6 | Funcionários (Fase 2) |
| `sl-salario` | R$1.000–R$3.500 | Salário médio (Fase 2) |

### Fórmulas de Cálculo

```
marmitasMês = qtd × dias
faturamento = marmitasMês × preço

custoInsumosMês = marmitasMês × Σ(ing.precoPor100g × ing.g / 100)
totalVariável   = marmitasMês × Σ(custoVarPorMarmita)
totalFixo       = Σ(custosFixosMensais)
mãoDeObra       = (fase === 2) ? nFunc × salário × 1.35 : 0

totalCustos  = custoInsumosMês + totalVariável + totalFixo + mãoDeObra
lucroLíquido = faturamento - totalCustos
margemLíquida = lucroLíquido / faturamento × 100

custoUnitário = custoInsumos + custoVarUnit
margemContrib = preço - custoUnitário
pontoEquil    = ⌈(totalFixo + mãoDeObra) / margemContrib⌉

receitaAssinantes = marmitasMês × assin% × preço × 0.92
lucroSócio        = lucroLíquido / 3  (Fase 1)
```

### Indicadores Exibidos

- Faturamento mensal (R$)
- Lucro líquido (R$) — card em destaque
- Custo de insumos (R$)
- Custo fixo total (R$)
- Gráfico de distribuição da receita (barras horizontais %)
- Margem líquida (%) + tag: saudável / baixo / negativo
- Ponto de equilíbrio (marmitas/mês) + tag: dentro / acima do volume
- Receita estimada de assinantes (R$)
- Custo unitário total por marmita (R$)
- Lucro por sócio ÷ 3 (R$)

---

## Dados Padrão (Seed)

**Ingredientes**:
- Frango grelhado: 150g, R$3.20/100g, 31g prot
- Arroz integral: 100g, R$0.60/100g, 27g carb
- Batata-doce: 120g, R$0.80/100g, 26g carb
- Brócolis: 80g, R$0.70/100g, 3g prot
- Atum em água: 100g, R$2.50/100g, 25g prot
- Azeite de oliva: 10g, R$5.00/100g, 10g gord

**Custos variáveis**:
- Embalagem: R$1.20/marmita
- Lacre/selo: R$0.15/marmita
- Entrega média: R$1.80/marmita
- Gás (rateio): R$0.40/marmita

**Custos fixos**:
- Internet/telefone: R$120/mês
- Marketing/anúncios: R$280/mês
- Sistema/app/domínio: R$80/mês
- Reserva/imprevistos: R$200/mês

---

## Fluxo de Dados

```
Usuário interage (botão / slider / input)
        ↓
Função JS (ex: saveIngrediente, calcCenario)
        ↓
Atualiza objeto `state` em memória
        ↓
saveState() → localStorage['fitcalc']
        ↓
Função render (renderIngredientes, renderMarmita, calcCenario)
        ↓
Atualiza DOM via innerHTML
        ↓
UI reflete mudança em tempo real
```

Sliders disparam `oninput="calcCenario()"` — cálculo e atualização de DOM imediatos, sem debounce.

---

## Como Rodar

```bash
# Nenhuma instalação necessária
# Abrir diretamente no browser:
open index.html
# ou arrastar o arquivo para o browser
```

---

## Observações para Desenvolvimento

- **Editar sempre `index.html`** — toda a aplicação está neste único arquivo.
- **Ordem no arquivo**: CSS → HTML → JS (tudo inline).
- **Re-renders**: funções `render*` reconstroem o HTML via `innerHTML` a cada mudança — não há VDOM nem reconciliação.
- **IDs**: gerados por `uid()`, nunca sequenciais — não assumir ordem.
- **Cascata**: ao deletar ingrediente, `deleteIngrediente()` também remove de `marmitaIngredientes`.
- **localStorage**: serializado como JSON inteiro do `state`. Limpar localStorage apaga todos os dados do usuário.
- **Fases**: `state.fase` controla visibilidade da seção de funcionários e a fórmula de mão de obra.
- **Cálculo de calorias**: `(prot × 4) + (carb × 4) + (gord × 9)` kcal por porção.
