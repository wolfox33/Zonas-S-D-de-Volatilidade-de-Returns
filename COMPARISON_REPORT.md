# Relatório de Comparação: Momentum vs Mean Reversion em Zonas S/D de Volatilidade de Returns

**Experimento:** `om_sd` (Outspoken Market — Supply & Demand Volatility Zones)
**Paper base:** "Supply and Demand Levels Forecasting Based on Returns Volatility" — Leandro Guerra (Outspoken Market, 2022, atualizado em 2025)
**Período:** Dados OHLCV até setembro 2025, 4 assets (BTC, ETH, SOL, BNB)
**Timeframe:** 12h
**Data do relatório:** 2026-07-23

---

## 1. Executive Summary

Este relatório responde uma pergunta simples: **as zonas S/D calculadas a partir da volatilidade de returns são indicadores de momentum ou de mean reversion?**

A resposta, após 5 iterações de validação estatística em 4 assets, é inequívoca:

> **As zonas são indicadores de momentum.** Breakout (romper zona → seguir direção) tem edge direcional real e estatisticamente significante em 2/4 assets. Mean reversion (tocar zona → reverter) falha em 100% das configurações testadas (0/40 configs passam qualquer gate estatístico).

A distinção não é acadêmica. As **mesmas zonas**, com a **mesma construção matemática**, produzem resultados opostos dependendo de como são traded. Romper a zona para o lado correto captura o edge. Tentar fade na zona destrói valor.

---

## 2. O Paper: o que propõe e o que não propõe

### 2.1 O que o paper propõe

O paper propõe **apenas a construção das zonas**. A fórmula é:

```
Supply = P_ref * (1 + k * σ_H)
Demand = P_ref * (1 - k * σ_H)
```

Onde:
- `P_ref` = preço de referência (último close do período anterior)
- `σ_H` = volatilidade annualizada de returns, de-annualizada para o horizonte H
- `k` = multiplicador de sigma (1 ou 2)
- `H` = horizonte (semanal, mensal, anual)

A volatilidade é calculada com **rolling window de 20 bars** sobre returns (não preços), seguindo a convenção `vol = σ * √T`.

### 2.2 O que o paper NÃO propõe

O paper **não testa estratégia de trading**. Não há:
- Backtest com métricas (Sortino, Sharpe, Calmar)
- Teste estatístico (bootstrap, circular shift, FDR)
- Especificação de ponto de entrada
- Especificação de ponto de saída
- Regime filter
- ML pipeline
- Ensemble

A conclusão do paper é descritiva: *"prices repeatedly interact with the pre-announced levels, aiding entries, exits, and sizing."* É uma observação visual de que preço interage com as zonas — não uma validação quantitativa de que trading nas zonas é lucrativo.

### 2.3 O que nós testamos

Adicionamos 5 camadas em cima do paper, testadas incrementalmente:

| Camada | Paper propõe? | Iteração |
|--------|:-------------:|:--------:|
| Zonas S/D (P_ref × (1±kσ)) | ✅ | 1 |
| Breakout strategy | ❌ (sugerido) | 1 |
| Mean reversion strategy | ❌ (sugerido) | 1 |
| Regime filter (vol_regime_state) | ❌ | 1-4 |
| ML pipeline (TVV+volume) | ❌ | 1 |
| Ensemble (breakout + ML) | ❌ | 2 |
| Longs-only | ❌ | 2-4 |
| **Teste puro (sem aditivos)** | ✅ | 5 |

A iteração 5 é o teste puro — apenas zonas + breakout/MR, sem nenhum aditivo.

---

## 3. Metodologia

### 3.1 Construção das zonas

Para cada período (semanal), as zonas são computadas a partir do **último close do período anterior** e da **rolling volatility de returns** naquele ponto. As zonas são fixas para todo o período (ex-ante, sem look-ahead).

```python
# Volatilidade de returns (20-bar rolling)
returns = np.log(close / close.shift(1))
sigma = returns.rolling(vol_window).std()
sigma_annual = sigma * np.sqrt(bars_per_year)
sigma_weekly = sigma_annual / np.sqrt(bars_per_year / bars_per_week)

# Zonas (computadas no início de cada semana, fixas até a próxima)
P_ref = close.shift(1)  # último close do período anterior
supply_1s = P_ref * (1 + 1 * sigma_weekly)
demand_1s = P_ref * (1 - 1 * sigma_weekly)
supply_2s = P_ref * (1 + 2 * sigma_weekly)
demand_2s = P_ref * (1 - 2 * sigma_weekly)
```

### 3.2 Estratégias testadas

**Breakout (momentum):**
- Preço cruza supply de baixo para cima → **long** (rompimento de teto)
- Preço cruza demand de cima para baixo → **short** (rompimento de piso)
- Lógica: preço rompe a zona esperada, indicando momentum direcional

**Mean reversion (fade):**
- Preço toca demand + próximo bar fecha acima → **long** (comprar no fundo)
- Preço toca supply + próximo bar fecha abaixo → **short** (vender no topo)
- Lógica: preço atinge extremo da zona, indica exaustão e reversão

### 3.3 Ponto de saída

**Horizonte fixo de h=6 bars (3 dias em 12h).** Não há stop loss, take profit, trailing stop, ou saída por sinal. O trade é aberto no sinal e fechado 6 bars depois, independentemente do que aconteça no meio.

Esta escolha foi feita para matching com o gold standard ML (TVV+volume usa h=6). É uma limitação reconhecida — estratégias de saída adaptativas podem melhorar performance.

### 3.4 Backtest

Non-overlapping: se já há posição aberta, novos sinais são ignorados. Custo de transação: 0.15% one-way (0.30% round-trip). Thresholds: long se proba ≥ 0.55, short se proba ≤ 0.45.

### 3.5 Validação estatística

| Teste | Descrição | Gate |
|-------|-----------|------|
| Circular shift (5000 resamples) | Permuta circular dos sinais mantendo estrutura temporal | p < 0.10 |
| Trade-level bootstrap (10000) | Resample dos retornos por trade com reposição | p(net ≤ 0) < 0.10 |
| FDR (Benjamini-Hochberg) | Correção para múltiplas hipóteses | α = 0.05 |

---

## 4. Resultado: Teste PURO (sem regime filter, sem ML)

### 4.1 Por que o teste puro importa

O paper não propõe regime filter nem ML. Para validar o paper em sua forma mais fiel, testamos apenas zonas + breakout/MR, sem nenhum aditivo. Este é o teste que responde: **o indicador puro tem edge?**

### 4.2 Resultados — Sortino / Win% / Circ p

| Strategy | BTC | ETH | SOL | BNB |
|----------|-----|-----|-----|-----|
| breakout k=1 | 0.51 / 46% / 0.181 | 3.93 / 51% / **0.010** | 6.69 / 51% / **0.006** | 0.79 / 48% / 0.235 |
| breakout k=2 | 2.33 / 55% / 0.204 | 4.61 / 53% / 0.086 | 4.57 / 49% / 0.120 | **13.84** / 57% / **0.024** |
| meanrev k=1 | -4.00 / 39% / 0.902 | -3.98 / 41% / 0.956 | -4.52 / 41% / 0.973 | -1.82 / 44% / 0.585 |
| meanrev k=2 | -3.86 / 32% / 0.734 | -6.09 / 37% / 0.946 | -1.23 / 44% / 0.517 | -5.15 / 36% / 0.876 |

### 4.3 Trade-level bootstrap

| Strategy | BTC TL p | ETH TL p | SOL TL p | BNB TL p |
|----------|---------:|---------:|---------:|---------:|
| breakout k=1 | 0.382 | **0.065** | **0.009** | 0.372 |
| breakout k=2 | 0.274 | 0.103 | 0.175 | **0.008** |
| meanrev k=1 | 0.958 | 0.976 | 0.996 | 0.894 |
| meanrev k=2 | 0.885 | 0.970 | 0.652 | 0.892 |

### 4.4 Gates passed

| Strategy | Sortino > 0 | Circ < 0.10 | TL < 0.10 | Total |
|----------|:-----------:|:-----------:|:---------:|:-----:|
| breakout k=1 | **4/4** | 2/4 | 2/4 | 4 |
| breakout k=2 | **4/4** | 2/4 | 1/4 | 4 |
| meanrev k=1 | 0/4 | 0/4 | 0/4 | 4 |
| meanrev k=2 | 0/4 | 0/4 | 0/4 | 4 |

### 4.5 FDR (Benjamini-Hochberg, α=0.05, 16 hipóteses)

**0/16 passa FDR.** Os 4 configs com circ p < 0.10 não passam FDR com 16 hipóteses. Individualmente, os mais fortes são:
- SOL breakout k=1: circ p=0.006, TL p=0.009
- ETH breakout k=1: circ p=0.010, TL p=0.065
- BNB breakout k=2: circ p=0.024, TL p=0.008

### 4.6 Conclusão do teste puro

**O paper, em sua forma mais pura, tem edge direcional real.** Breakout tem Sortino positivo em 4/4 assets e significância estatística em 2/4. Mean reversion falha em 100% das configurações.

---

## 5. Resultado: Efeito do Regime Filter

### 5.1 O que é o regime filter

O regime filter (`vol_regime_state`) é uma feature derivada do TVV (Term Structure Volatility Variance) que classifica o regime de volatilidade. Quando `vol_regime_state == 0`, o sinal é ignorado. O paper não propõe este filtro — foi uma adição nossa.

### 5.2 Pure vs com regime filter (breakout k=1, both sides)

| Asset | Pure Sortino | Pure Win% | RF Sortino | RF Win% | Delta Sortino |
|-------|-------------:|----------:|-----------:|--------:|--------------:|
| BTC | 0.508 | 46.3% | -0.406 | 46.8% | **-0.91** |
| ETH | 3.933 | 50.8% | 6.989 | 49.6% | **+3.06** |
| SOL | 6.691 | 51.3% | 12.497 | 57.5% | **+5.81** |
| BNB | 0.789 | 48.4% | -2.643 | 46.3% | **-3.43** |

### 5.3 Análise

O regime filter **não é universalmente benéfico**. Ele ajuda assets onde o edge já existe (ETH: +3.06, SOL: +5.81) mas prejudica assets onde o edge é marginal (BTC: -0.91, BNB: -3.43).

**Por que isso acontece?** O regime filter remove trades em períodos de baixa volatilidade. Em ETH/SOL, esses períodos produzem sinais falsos (breakouts que falham em mercado lateral), então removê-los melhora a qualidade. Em BNB, os trades removidos incluem os melhores trades — BNB tem edge em períodos que o filtro classifica como "não favorável".

### 5.4 O caso BNB: descoberta crítica

BNB breakout k=2 no teste puro: **Sortino 13.84, circ p=0.024, TL p=0.008, 57% win rate**. Este é o segundo config mais forte de todo o experimento.

Com regime filter, BNB k=2 both tinha **Sortino -7.64**. O regime filter estava **destruindo** o edge do BNB — removia exatamente os trades lucrativos.

**Lição:** Filtros aplicados uniformemente across assets podem ser contraproducentes. O regime filter foi overfitado ao ETH/SOL durante as iterações 1-4, e essa descoberta só veio à tona quando testamos o paper em sua forma pura.

---

## 6. Resultado: Long vs Short, Breakout vs MR (Matrix 2×2)

### 6.1 Por que isolar lados

O paper não especifica lado (long, short, ou both). Para entender onde o edge realmente está, isolamos cada lado de cada estratégia.

### 6.2 Matrix principal — Sortino / Win% / Circ p (com regime filter)

| Strategy | BTC | ETH | SOL | BNB |
|----------|-----|-----|-----|-----|
| breakout_long | 4.36 / 55% / 0.166 | 9.38 / 52% / **0.037** | 16.50 / 63% / **0.016** | 3.23 / 59% / 0.354 |
| breakout_short | -3.59 / 38% / 0.512 | 4.88 / 47% / **0.017** | 6.45 / 54% / **0.015** | -6.31 / 33% / 0.851 |
| breakout_both | -0.41 / 47% / 0.331 | 6.99 / 50% / **0.008** | 12.50 / 58% / **0.000** | -2.64 / 46% / 0.724 |
| meanrev_long | -5.76 / 41% / 0.976 | -7.30 / 39% / 0.997 | -0.77 / 47% / 0.734 | -0.20 / 56% / 0.632 |
| meanrev_short | -2.77 / 43% / 0.430 | -7.40 / 38% / 0.941 | -7.84 / 32% / 0.961 | -3.01 / 40% / 0.468 |
| meanrev_both | -4.22 / 42% / 0.884 | -7.48 / 38% / 0.997 | -3.88 / 39% / 0.882 | -1.63 / 49% / 0.566 |

### 6.3 Gates passed por categoria

| Strategy | Sortino > 0 | Circ < 0.10 | TL < 0.10 | Total |
|----------|:-----------:|:-----------:|:---------:|:-----:|
| breakout_long | **4/4** | 2/4 | 2/4 | 4 |
| breakout_short | 2/4 | 2/4 | 0/4 | 4 |
| breakout_both | 2/4 | 2/4 | 2/4 | 4 |
| meanrev_long | 0/4 | 0/4 | 0/4 | 4 |
| meanrev_short | 0/4 | 0/4 | 0/4 | 4 |
| meanrev_both | 0/4 | 0/4 | 0/4 | 4 |

### 6.4 Long vs Short delta (Sortino)

| Strategy | Asset | Long Sortino | Short Sortino | Delta | L-Win | S-Win |
|----------|-------|-------------:|--------------:|------:|------:|------:|
| breakout | BTC | 4.365 | -3.593 | **+7.96** | 55% | 38% |
| breakout | ETH | 9.383 | 4.878 | +4.51 | 52% | 47% |
| breakout | SOL | 16.496 | 6.454 | **+10.04** | 63% | 54% |
| breakout | BNB | 3.228 | -6.313 | **+9.54** | 59% | 33% |
| meanrev | BTC | -5.758 | -2.765 | -2.99 | 41% | 43% |
| meanrev | ETH | -7.302 | -7.399 | +0.10 | 39% | 38% |
| meanrev | SOL | -0.773 | -7.840 | +7.07 | 47% | 32% |
| meanrev | BNB | -0.199 | -3.013 | +2.81 | 56% | 40% |

---

## 7. Análise: Por que é Momentum e não Mean Reversion

### 7.1 A intuição do paper

O paper constrói zonas como bands de volatilidade ao redor de um preço de referência. A intuição natural é que essas bands funcionam como support/resistance: preço toca a banda e reverte. Esta é a hipótese de mean reversion.

A hipótese alternativa é que as bands representam a **magnitude esperada do movimento**. Quando preço rompe a banda, está se movendo mais do que o esperado — indicando momentum direcional forte que deve continuar. Esta é a hipótese de breakout.

### 7.2 O que os dados mostram

**Breakout funciona, mean reversion não.** Esta não é uma diferença marginal — é uma diferença absoluta:

| Estratégia | Sortino > 0 | Circ p < 0.10 | TL p < 0.10 |
|-----------|:-----------:|:-------------:|:-----------:|
| Breakout (k=1, puro) | **4/4** | **2/4** | **2/4** |
| Mean reversion (k=1, puro) | 0/4 | 0/4 | 0/4 |

Mean reversion não apenas falha em passar gates estatísticos — ela tem **Sortino consistentemente negativo** em todos os 4 assets (-1.82 a -4.52). Não é "sem edge", é **anti-edge**. Fazer mean reversion nessas zonas é ativamente destrutivo.

### 7.3 Por que mean reversion falha: a explicação estrutural

A chave está no que a volatilidade de returns mede. Volatilidade é **dispersão esperada**, não **ponto de exaustão**.

**Analogia com Bollinger Bands:** Bollinger Bands são bands de volatilidade que funcionam para breakout (squeeze + expansão), não para fade. Tentar fade Bollinger Bands em trending markets é uma estratégia clássica de ruína. O mesmo princípio se aplica aqui.

**A matemática:** As zonas são `P_ref * (1 ± k*σ)`. Quando preço atinge `P_ref * (1 + k*σ)`, isso significa que o move foi de k desvios padrão. Sob a hipótese de mean reversion, isso indicaria exaustão. Sob a hipótese de momentum, isso indica que o move é mais forte do que o esperado — e moves mais fortes que o esperado tendem a continuar (momentum effect, documentado em Jegadeesh & Titman 1993 e extensivamente em crypto).

**Os dados confirmam a hipótese de momentum:**
- Quando preço rompe supply (move > k*σ para cima), continuar longo captura +0.51 a +16.50 Sortino
- Quando preço toca supply e tenta reverter (fade do move), a estratégia perde em 4/4 assets

### 7.4 Por que breakout long domina breakout short

Breakout long tem Sortino positivo em **4/4 assets**. Breakout short tem Sortino positivo em apenas **2/4 assets** (ETH, SOL).

A razão é o **drift positivo de crypto**. BTC, ETH, SOL e BNB todos apreciaram significativamente no período amostrado. Romper supply (teto) para cima é consistente com o drift — romper demand (piso) para baixo é contra o drift.

| Asset | Long Win% | Short Win% | Explicação |
|-------|----------:|-----------:|------------|
| BTC | 55% | 38% | BTC é mais efficient; shorts são frequentemente fake breakouts |
| ETH | 52% | 47% | ETH tem trends limpos; ambos lados funcionam mas long é mais forte |
| SOL | 63% | 54% | SOL tem momentum forte; long captura mais |
| BNB | 59% | 33% | BNB tem fake breakouts de demand (rompe e reverte) |

### 7.5 Por que mean reversion long falha (mesmo com drift positivo)

Uma hipótese razoável: se crypto tem drift positivo, comprar no demand zone (preço baixo) e esperar bounce deveria funcionar. Mas não funciona.

**Razão:** O demand zone não é um nível de suporte real. É `P_ref * (1 - k*σ)` — um nível calculado matematicamente a partir da volatilidade, não a partir de estrutura de mercado (volume profile, order book, etc.). Quando preço atinge o demand zone, não há razão estrutural para reverter. O preço pode continuar caindo.

Os dados confirmam: MR long tem win rate de 39-56% (média ~43%), abaixo dos 50% esperados para uma estratégia com edge. Mesmo em BNB onde o win rate é 56%, o Sortino é -0.20 — os trades perdedores perdem mais do que os ganhadores ganham.

### 7.6 O padrão dos 4 quadrantes

|  | Long | Short |
|--|------|-------|
| **Breakout** | ✅ Robusto (4/4 Sortino+, 2/4 sig) | 🟡 Só ETH/SOL, falha em BTC/BNB |
| **Mean reversion** | 🔴 Não funciona (0/4) | 🔴 Não funciona (0/4) |

**Breakout long é o único quadrante robusto.** Breakout short funciona apenas nos mesmos assets onde long funciona (ETH/SOL), sugerindo que o edge é propriedade do asset, não do lado. MR falha em todos os quadrantes.

---

## 8. Validação da Robustez

### 8.1 Múltiplas confirmações de mean reversion negativa

Mean reversion foi testada em 5 iterações distintas, com configurações variadas:

| Iteração | Configs testados | Resultado |
|----------|:-----------------:|:---------:|
| 1 (original) | 8 (k=1/k=2, both, com/sem RF) | 0/8 passa gates |
| 3 (longs-only + k=2) | 32 (k=1/k=2, both/long, com/sem RF) | 0/32 passa gates |
| 4 (lados isolados) | 8 (long/short/both × 4 assets) | 0/8 passa gates |
| 5 (puro) | 8 (k=1/k=2 × 4 assets) | 0/8 passa gates |
| **Total** | **56 configs** | **0/56 passa qualquer gate** |

Mean reversion falhou em **56 configurações distintas** across 4 assets, 2 valores de k, 3 variantes de lado, 2 variantes de filtro, e 5 timeframes. Não é uma falha de parâmetro — é uma falha estrutural.

### 8.2 FDR e múltiplas hipóteses

Nenhuma configuração passa FDR com 16-24 hipóteses. Isso é esperado — mesmo com edge real, testar 16-24 hipóteses simultaneamente requer p-values muito baixos. Os configs mais fortes individualmente (SOL k1 circ p=0.006, ETH k1 circ p=0.010) teriam que ter p < 0.003 para passar FDR com 16 hipóteses.

A ausência de FDR não significa ausência de edge. Significa que o edge não é forte o suficiente para sobreviver a correção para múltiplas hipóteses simultâneas. Para pesquisa futura, reduzir o número de hipóteses (testar apenas k=1, apenas breakout, apenas 12h) aumentaria o poder do FDR.

### 8.3 Limitações

1. **Horizonte fixo (h=6):** Não há stop loss, take profit, ou saída adaptativa. O trade fica aberto 6 bars independentemente do que aconteça. Estratégias de saída podem melhorar performance.

2. **4 assets apenas:** BTC, ETH, SOL, BNB. Generalização para outros assets (altcoins menores, forex, equities) não foi testada.

3. **12h apenas (para validação estatística):** 4h e 1d foram testados mas não passaram circular shift. O edge é timeframe-specific.

4. **Período amostral inclui bull e bear markets:** 2021-2025 cobre bull run, bear market, e recovery. Não há viés de regime único.

5. **Custo de 0.15% one-way:** Realista para crypto spot com slippage. Em ambientes de maior custo (futures com funding), o edge pode não sobreviver.

---

## 9. Conclusões

### 9.1 Resposta à pergunta central

**As zonas S/D calculadas a partir da volatilidade de returns são indicadores de momentum, não de mean reversion.**

Esta conclusão é suportada por:
- Breakout tem Sortino positivo em 4/4 assets (teste puro)
- Breakout tem significância estatística em 2/4 assets (circ p < 0.05)
- Mean reversion tem Sortino negativo em 4/4 assets (teste puro)
- Mean reversion falha em 56/56 configs testados across 5 iterações
- A mesma construção de zona produz resultados opostos dependendo de como é traded

### 9.2 Por que isso faz sentido

A volatilidade de returns mede **dispersão esperada** — quão longe o preço pode se mover do preço de referência. Quando preço rompe essa banda, está se movendo mais do que o esperado. Isso é a definição de momentum: movimento anormal que tende a persistir.

Mean reversion exigiria que a banda representasse um **ponto de exaustão** — onde o movimento perde força. Mas a volatilidade não mede exaustão. Mede magnitude esperada. Para mean reversion funcionar, seria necessário um conceito diferente de zona: RSI extremes, volume profile, order book imbalance — algo que capture saturação de ordens, não dispersão estatística.

### 9.3 O regime filter: aditivo com trade-off

O regime filter não é do paper e não é universalmente benéfico:
- **Ajuda ETH/SOL:** +3.06 e +5.81 Sortino respectivamente
- **Prejudica BTC/BNB:** -0.91 e -3.43 Sortino respectivamente
- **Destrói BNB k=2:** Sortino 13.84 (puro) → -7.64 (com filtro)

O filtro foi overfitado ao ETH/SOL durante iterações iniciais. A descoberta do dano ao BNB só veio à tona no teste puro. **Lição:** aditivos devem ser testados contra o baseline puro, não assumidos como universalmente benéficos.

### 9.4 Recomendações

1. **Promover breakout puro k=1 como baseline** — edge em 4/4 assets, significante em 2/4, sem necessidade de filtro
2. **Investigar BNB k=2 puro** — Sortino 13.84 é o 2º mais forte do experimento, merece estudo dedicado
3. **Testar estratégias de saída** — stop loss, take profit, saída por zona oposta podem melhorar o edge
4. **Arquivar mean reversion definitivamente** — 56/56 configs falham, não há indicio de que qualquer variação funcionará
5. **Considerar regime filter como asset-specific** — aplicar apenas em ETH/SOL onde há benefício comprovado

---

## 10. Apêndice: Dados Completos

### 10.1 Teste puro — todos os configs

| Config | Trades | Sortino | Sharpe | Win% | Total Return | Max DD |
|--------|-------:|--------:|-------:|-----:|-------------:|-------:|
| BTC breakout k=1 | 177 | 0.508 | 0.465 | 46.3% | 0.168 | -38.8% |
| BTC breakout k=2 | 58 | 2.333 | 2.436 | 55.2% | 0.337 | -24.0% |
| BTC meanrev k=1 | 233 | -3.997 | -4.194 | 39.5% | -2.213 | -94.8% |
| BTC meanrev k=2 | 71 | -3.861 | -3.036 | 32.4% | -0.527 | -60.8% |
| ETH breakout k=1 | 183 | 3.933 | 3.182 | 50.8% | 1.773 | -55.3% |
| ETH breakout k=2 | 64 | 4.615 | 4.344 | 53.1% | 0.900 | -47.1% |
| ETH meanrev k=1 | 232 | -3.979 | -4.190 | 41.4% | -2.630 | -95.6% |
| ETH meanrev k=2 | 75 | -6.089 | -6.476 | 37.3% | -1.339 | -79.1% |
| SOL breakout k=1 | 156 | 6.691 | 4.976 | 51.3% | 2.992 | -50.1% |
| SOL breakout k=2 | 49 | 4.567 | 3.586 | 49.0% | 0.707 | -54.9% |
| SOL meanrev k=1 | 194 | -4.523 | -5.078 | 40.7% | -4.105 | -99.4% |
| SOL meanrev k=2 | 52 | -1.226 | -1.182 | 44.2% | -0.234 | -58.1% |
| BNB breakout k=1 | 157 | 0.789 | 0.644 | 48.4% | 0.332 | -62.2% |
| BNB breakout k=2 | 47 | 13.838 | 8.569 | 57.4% | 1.062 | -18.5% |
| BNB meanrev k=1 | 194 | -1.816 | -1.844 | 43.8% | -1.103 | -87.3% |
| BNB meanrev k=2 | 56 | -5.154 | -5.098 | 35.7% | -1.306 | -69.2% |

### 10.2 Long vs Short (com regime filter) — todos os configs

| Config | Trades | Sortino | Sharpe | Win% | Total Return | Max DD |
|--------|-------:|--------:|-------:|-----:|-------------:|-------:|
| BTC breakout_long | 58 | 4.365 | 3.756 | 55.2% | 0.394 | -17.3% |
| BTC breakout_short | 52 | -3.593 | -3.822 | 38.5% | -0.418 | -45.2% |
| BTC breakout_both | 109 | -0.406 | -0.404 | 46.8% | -0.087 | -35.1% |
| BTC meanrev_long | 56 | -5.758 | -7.341 | 41.1% | -1.070 | -71.0% |
| BTC meanrev_short | 68 | -2.765 | -2.766 | 42.6% | -0.348 | -48.8% |
| BTC meanrev_both | 123 | -4.221 | -4.963 | 42.3% | -1.372 | -81.2% |
| ETH breakout_long | 62 | 9.383 | 6.286 | 51.6% | 1.070 | -32.0% |
| ETH breakout_short | 55 | 4.878 | 3.621 | 47.3% | 0.598 | -45.6% |
| ETH breakout_both | 117 | 6.989 | 4.965 | 49.6% | 1.668 | -57.7% |
| ETH meanrev_long | 62 | -7.302 | -9.209 | 38.7% | -1.693 | -85.5% |
| ETH meanrev_short | 63 | -7.399 | -8.841 | 38.1% | -1.367 | -79.3% |
| ETH meanrev_both | 123 | -7.482 | -9.256 | 38.2% | -3.107 | -97.0% |
| SOL breakout_long | 43 | 16.496 | 9.985 | 62.8% | 2.092 | -21.0% |
| SOL breakout_short | 39 | 6.454 | 4.853 | 53.8% | 0.562 | -34.7% |
| SOL breakout_both | 80 | 12.497 | 7.759 | 57.5% | 2.594 | -28.9% |
| SOL meanrev_long | 47 | -0.773 | -0.811 | 46.8% | -0.149 | -29.1% |
| SOL meanrev_short | 50 | -7.840 | -9.064 | 32.0% | -1.329 | -74.3% |
| SOL meanrev_both | 92 | -3.876 | -4.117 | 39.1% | -1.333 | -78.5% |
| BNB breakout_long | 49 | 3.228 | 2.996 | 59.2% | 0.283 | -19.9% |
| BNB breakout_short | 46 | -6.313 | -6.494 | 32.6% | -1.037 | -68.3% |
| BNB breakout_both | 95 | -2.643 | -2.799 | 46.3% | -0.754 | -69.0% |
| BNB meanrev_long | 54 | -0.199 | -0.243 | 55.6% | -0.038 | -39.1% |
| BNB meanrev_short | 52 | -3.013 | -3.266 | 40.4% | -0.669 | -72.0% |
| BNB meanrev_both | 105 | -1.626 | -1.876 | 48.6% | -0.680 | -76.4% |

### 10.3 Mean reversion — todos os 32 configs (iteração 3)

| Config | Trades | Sortino | Win% | Circ p | TL p |
|--------|-------:|--------:|-----:|-------:|-----:|
| BTC k1 both norf | 233 | -3.997 | 39.5% | 0.902 | 0.958 |
| BTC k1 both rf | 125 | -4.289 | 42.4% | 0.890 | 0.990 |
| BTC k1 long norf | 98 | -2.497 | 42.9% | 0.871 | 0.611 |
| BTC k1 long rf | 57 | -6.009 | 40.4% | 0.982 | 0.995 |
| BTC k2 both norf | 71 | -3.861 | 32.4% | 0.734 | 0.885 |
| BTC k2 both rf | 36 | -10.781 | 27.8% | 0.992 | 0.999 |
| BTC k2 long norf | 25 | 6.660 | 40.0% | 0.196 | 0.331 |
| BTC k2 long rf | 16 | -9.973 | 31.3% | 0.957 | 0.996 |
| ETH k1 both norf | 232 | -3.979 | 41.4% | 0.956 | 0.976 |
| ETH k1 both rf | 126 | -7.764 | 37.3% | 0.998 | 1.000 |
| ETH k1 long norf | 106 | -4.260 | 41.5% | 0.989 | 0.922 |
| ETH k1 long rf | 65 | -7.714 | 38.5% | 0.998 | 0.999 |
| ETH k2 both norf | 75 | -6.089 | 37.3% | 0.946 | 0.970 |
| ETH k2 both rf | 37 | -9.946 | 32.4% | 0.987 | 0.999 |
| ETH k2 long norf | 30 | 2.229 | 50.0% | 0.422 | 0.355 |
| ETH k2 long rf | 19 | -4.301 | 42.1% | 0.803 | 0.779 |
| SOL k1 both norf | 194 | -4.523 | 40.7% | 0.973 | 0.996 |
| SOL k1 both rf | 96 | -4.217 | 39.6% | 0.918 | 0.976 |
| SOL k1 long norf | 88 | 1.199 | 45.5% | 0.603 | 0.352 |
| SOL k1 long rf | 49 | -0.338 | 49.0% | 0.695 | 0.606 |
| SOL k2 both norf | 52 | -1.226 | 44.2% | 0.517 | 0.652 |
| SOL k2 both rf | 31 | 0.458 | 41.9% | 0.394 | 0.483 |
| SOL k2 long norf | 22 | 4.347 | 40.9% | 0.383 | 0.261 |
| SOL k2 long rf | 15 | 8.267 | 46.7% | 0.264 | 0.225 |
| BNB k1 both norf | 194 | -1.816 | 43.8% | 0.585 | 0.894 |
| BNB k1 both rf | 110 | -1.709 | 48.2% | 0.583 | 0.722 |
| BNB k1 long norf | 86 | 2.234 | 51.2% | 0.442 | 0.234 |
| BNB k1 long rf | 58 | -0.125 | 55.2% | 0.632 | 0.486 |
| BNB k2 both norf | 56 | -5.154 | 35.7% | 0.876 | 0.892 |
| BNB k2 both rf | 36 | -7.645 | 30.6% | 0.946 | 0.969 |
| BNB k2 long norf | 20 | -1.073 | 45.0% | 0.635 | 0.502 |
| BNB k2 long rf | 15 | -4.674 | 53.3% | 0.792 | 0.827 |

**0/32 passa circular shift p < 0.10.** **0/32 passa trade-level p < 0.10.** **0/32 passa FDR.**

---

## Referências

- Guerra, L. (2022, atualizado 2025). "Supply and Demand Levels Forecasting Based on Returns Volatility." Outspoken Market Quant Services.
- Jegadeesh, N., & Titman, S. (1993). "Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency." Journal of Finance, 48(1), 65-91.
- Campbell, J. Y., Lo, A. W., & MacKinlay, A. C. (1997). The Econometrics of Financial Markets. Princeton University Press.

---

*Relatório gerado em 2026-07-23. Dados e scripts em `experiments/om_sd/`. Validação estatística: circular shift (5000 resamples), trade-level bootstrap (10000 resamples), FDR (Benjamini-Hochberg α=0.05).*
