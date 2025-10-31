# Dynamic Programming — Planejamento de Consumo/Reposição de Insumos

Planejamento de compras diárias para unidades de diagnóstico (reagentes e descartáveis) usando **Programação Dinâmica (DP)**.  
O projeto implementa três abordagens: **Recursiva**, **Top-Down com Memoização** e **Bottom-Up (Iterativa)**, gerando a **política ótima de compra** e a **trajetória simulada** em CSV.

---

## 📁 Estrutura do Projeto

    .
    ├── dp_inventory_simple/
    │   ├── run.py           # script único com modelo + 3 métodos de DP + CLI
    │   ├── demands.csv      # exemplo de demanda (30 dias)
    │   ├── start.bat        # atalho para Windows (duplo clique)
    │   └── start.sh         # atalho para Linux/Mac
    └── out/
        ├── policy.csv       # (gerado) política ótima: dia × estoque → pedido q
        └── trajectory.csv   # (gerado) simulação diária seguindo a política

---

## 🧠 Como funciona (modelagem)

**Estado:** `(t, i)`  
- `t`: dia (`0..T−1`)  
- `i`: estoque no início do dia `t`

**Decisão:** `q` (quantidade a comprar no início do dia), com `0 ≤ q ≤ Q_MAX`.

**Transição:**
    
    i' = max(0, i + q − d_t)

onde `d_t` é a demanda determinística do dia `t` (sem lead time).

**Custo diário:**
    
    C(t,i,q) = K·1[q>0] + c·q + h·max(i+q−d_t, 0) + p·max(d_t−(i+q), 0)

- `K`: custo fixo do pedido  
- `c`: custo unitário  
- `h`: custo de estocagem (sobra)  
- `p`: penalidade por falta

**Objetivo:** minimizar o custo total em `T` dias.  
**Condição terminal:** `V(T,i) = 0`.

**Métodos implementados:**
- **Recursivo:** educativo, porém recomputa estados.
- **Top-Down (Memoização):** evita recomputações via cache.
- **Bottom-Up (Iterativo):** preenche a tabela de valores de `T−1` até `0`.

---

## 🚀 Uso Rápido

**1) Windows (duplo clique)**  
Execute `dp_inventory_simple/start.bat`.

**2) VS Code**  
Abra `dp_inventory_simple/run.py` e clique em **Run ▶**.

**3) Terminal**

    cd dp_inventory_simple
    python run.py

> Se `--data` não for informado e o CSV não existir, o script **gera** um `demands.csv` de exemplo automaticamente.

---

## ⚙️ Interface de Linha de Comando (CLI)

    python run.py [--data demands.csv] [--days 30] [--i0 10] \
      [--c 1.0] [--K 5.0] [--h 0.1] [--p 4.0] [--Imax 60] [--Qmax 30] \
      [--method memo] [--out out] [--test]

### Parâmetros

| Parâmetro | Descrição                                      | Padrão        |
|---|---|---|
| `--method` | `recursive` \| `memo` \| `bottomup`             | `memo`        |
| `--data`   | Caminho do CSV com demanda                      | `demands.csv` |
| `--days`   | Horizonte (dias)                                | `30`          |
| `--i0`     | Estoque inicial                                 | `10`          |
| `--c`      | Custo unitário                                  | `1.0`         |
| `--K`      | Custo fixo por pedido                           | `5.0`         |
| `--h`      | Custo de estocagem (sobra)                      | `0.1`         |
| `--p`      | Penalidade por falta                            | `4.0`         |
| `--Imax`   | Limite máximo de estoque                        | `60`          |
| `--Qmax`   | Limite máximo de compra por dia                 | `30`          |
| `--out`    | Pasta de saída                                  | `out`         |
| `--test`   | Roda os 3 métodos e valida equivalência         | desativado    |

### Exemplos

    # Rodar com padrões
    python run.py

    # Comparar métodos e checar equivalência
    python run.py --test

    # Mudar método e parâmetros
    python run.py --method bottomup --K 2 --h 0.2 --Imax 80 --Qmax 40

    # Usar seu próprio CSV
    python run.py --data meus_dados.csv --days 30 --i0 12

---

## 📑 Formato dos Dados (entrada)

Arquivo `demands.csv` pode ter:
- **Uma coluna**: `demand`
- **Duas colunas**: `day,demand`

**Exemplo:**

    day,demand
    1,6
    2,7
    3,9
    ...
    30,5

---

## 📤 Saídas (CSV)

### `out/policy.csv`
Matriz **dia (`t`) × estoque (`i`) → pedido `q`**.  
Use assim: no dia `t`, se o estoque inicial for `i`, faça o pedido `q`.

**Exemplo (ilustrativo):**

    t\i,0,1,2,3,4,5,6,7,8,9,10,...
    0,18,17,16,15,14,0,0,0,0,0,0,...
    1,26,25,0,0,0,0,0,0,0,0,0,...
    ...

### `out/trajectory.csv`
Simulação seguindo a **política ótima** a partir de `i0`.

**Colunas:**
- `day` — dia  
- `i_start` — estoque no início do dia  
- `q` — pedido aplicado  
- `demand` — demanda do dia  
- `leftover` / `shortage` — sobra/falta ao final  
- `i_next` — estoque para o próximo dia

**Exemplo (ilustrativo):**

    day,i_start,q,demand,leftover,shortage,i_next
    1,10,0,5,5,0,5
    2,5,0,2,3,0,3
    3,3,21,10,14,0,14

---

## 🧭 Como interpretar/ajustar a política

- **Mais pedidos, menores:** reduza **`K`** (custo fixo) e/ou aumente **`h`** (estocagem).  
- **Evitar qualquer falta:** aumente **`p`**.  
- **Limitar picos de estoque:** aumente **`h`** ou reduza **`Qmax`/`Imax`**.

**Fluxo prático diário:**
1. Leia o estoque do início do dia (`i`).  
2. Em `policy.csv`, na linha do dia `t` e coluna `i`, encontre `q`.  
3. Compre `q`.  
4. Ao final do dia, o estoque vira `i_next` (ou calcule `max(0, i + q − d_t)`).

---

## 🧪 Validação (equivalência dos métodos)

Execute:

    python run.py --test

**Saída esperada:** os três métodos retornam **mesmo custo** e **mesma política** (`Iguais? True`).  
Isso comprova a consistência da implementação.

---

## 🆘 Solução de Problemas

- **“can’t open file run.py”**: confirme a pasta de trabalho. Se estiver um nível acima, rode:
  
      python .\dp_inventory_simple\run.py

- **CSV não encontrado**: o script cria um `demands.csv` de exemplo se o arquivo não existir.  
- **Versão do Python**: requer **Python 3.9+**. Não há dependências externas.

---

## 📜 Licença

Uso **acadêmico/educacional**.
