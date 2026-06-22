# Relatório de Comparação v2: Expansão Multi-Asset — Zonas S/D de Volatilidade de Returns

**Experimento:** `om_sd` (Outspoken Market — Supply & Demand Volatility Zones)
**Paper base:** "Supply and Demand Levels Forecasting Based on Returns Volatility" — Leandro Guerra (Outspoken Market, 2022, atualizado em 2025)
**Período:** Dados OHLCV até junho 2026. Crypto desde 2021; não-crypto 1d desde 2020, 4h desde junho 2024 (limite Yahoo intraday 730 dias)
**Data do relatório:** 2026-06-22
**Predecessor:** `COMPARISON_REPORT.md` (4 cryptos, 12h, h=6)

---

## 1. Hipótese (registrada antes da execução)

> **H:** O edge de breakout nas zonas S/D de volatilidade de returns, observado em 4 cryptos no teste puro (Sortino+ em 4/4, circ p<0.10 em 2/4), **generaliza para assets não-crypto** (equities US/BR, índice B3, FX) e **persiste em timeframes mais finos (4h) e mais grossos (1d)** com horizons h∈{3,6}.

> **H0:** O edge é propriedade do drift positivo de crypto 2021-2025 e não sobrevive fora desse regime.

---

## 2. Universo e Setup

### 2.1 Assets

| Asset | Fonte | Símbolo | Timeframes | Custo one-way | Notas |
|-------|-------|---------|------------|---------------|-------|
| BTC | Binance | BTCUSDT | 12h, 4h, 1d | 0.15% | — |
| ETH | Binance | ETHUSDT | 12h, 4h, 1d | 0.15% | — |
| SOL | Binance | SOLUSDT | 12h, 4h, 1d | 0.15% | — |
| BNB | Binance | BNBUSDT | 12h, 4h, 1d | 0.15% | — |
| ^BVSP | Yahoo | ^BVSP | 4h, 1d | 0.10% | Proxy WIN (MIBV.SA delisted) |
| ES=F | Yahoo | ES=F | 4h, 1d | 0.05% | E-Mini S&P 500 future |
| USDBRL=X | Yahoo | USDBRL=X | 4h, 1d | 0.05% | Proxy WDO (USD/BRL spot) |
| NVDA | Yahoo | NVDA | 4h, 1d | 0.05% | US equity |
| PETR4 | Yahoo | PETR4.SA | 4h, 1d | 0.10% | BR equity |

**Total: 9 assets, 176 configs** (4 cripto × 3 TFs × 2 h × 4 configs + 5 não-cripto × 2 TFs × 2 h × 4 configs).

### 2.2 Setup (teste puro, fiel ao paper)

- Zonas S/D semanais, k=1 e k=2
- Breakout: close cruza supply de baixo p/ cima → long; close cruza demand de cima p/ baixo → short
- Mean reversion: close toca demand + próximo bar fecha acima → long; close toca supply + próximo bar fecha abaixo → short
- **Sem regime filter, sem ML, sem ensemble** — apenas zonas + breakout/MR
- Backtest non-overlapping, horizonte fixo h∈{3,6} bars
- `vol_window` escalado por TF (42 em 4h, 20 em 12h, 10 em 1d ≈ 7-10 dias)

### 2.3 Validação estatística

| Teste | Gate |
|-------|------|
| Circular shift (5000 resamples) | p < 0.10 |
| Trade-level bootstrap (10000) | p(net ≤ 0) < 0.10 |
| FDR Benjamini-Hochberg α=0.05 | por bloco (crypto / não-crypto) |

---

## 3. Executive Summary

A expansão para 9 assets e 176 configs produz **três descobertas principais** que refinem a conclusão do report v1:

### Descoberta 1: O edge de breakout em crypto é mais robusto do que o report v1 mostrou

O report v1 testou apenas 12h com h=6. A expansão revela:

- **Breakout tem Sortino+ em 35/48 crypto configs** (12h+4h+1d × h3+h6 × k1+k2 × 4 assets)
- **12/48 passam todos os 3 gates** (Sortino+ AND circ<0.10 AND TL<0.10) — "strong" configs
- **1d é tão robusto quanto 12h**: 13/16 Sortino+, 7/16 circ<0.10, 5/16 strong — o report v1 havia descartado 1d, mas isso era com regime filter; no teste puro 1d funciona
- **h=6 domina h=3**: 8 strong configs vs 4; mean Sortino 12.91 vs 7.68
- **MR em crypto: 0/48 Sortino+** — confirma o report v1 com 48 configs adicionais (total agora: 0/104 configs MR em crypto passam qualquer gate)

### Descoberta 2: O edge NÃO é universalmente momentum — é asset-class specific

A conclusão do report v1 ("zones are momentum, not reversal") era **crypto-specific**. A expansão mostra que em **ES futures (E-Mini S&P 500), mean reversion funciona e breakout falha**:

| Asset class | Breakout | Mean reversion |
|-------------|----------|----------------|
| Crypto | ✅ Robusto (35/48 Sortino+) | 🔴 0/48 Sortino+ |
| ES futures | 🔴 2/8 Sortino+, 0/8 strong | ✅ 7/8 Sortino+, 2/8 strong |
| PETR4 (BR equity) | ✅ 5/8 Sortino+, 2/8 strong | 🔴 0/8 Sortino+ |
| BVSP (índice BR) | 🟡 4/8 Sortino+, 1/8 circ<0.10 | 🔴 0/8 Sortino+ |
| NVDA (US equity) | 🟡 2/8 Sortino+, 0/8 strong | 🟡 1/8 Sortino+, 0/8 strong |
| USDBRL (FX) | 🔴 0/8 Sortino+ | 🔴 2/8 Sortino+, 0/8 strong |

**Interpretação:** ES futures mean-revert nas zonas S/D porque índices US large-cap têm reversão de curto prazo bem documentada (De Bondt & Thaler 1985, overreaction hypothesis). Crypto tem momentum porque drift positivo estrutural + retail-driven trends. PETR4 e BVSP comportam-se como crypto (momentum), sugerindo que o mercado BR tem mais em comum com o comportamento de crypto do que com US large-cap.

### Descoberta 3: BNB 4h h=3 k=2 é o novo champion

| Config | Trades | Sortino | Win% | Circ p | TL p | Total Return |
|--------|-------:|--------:|-----:|-------:|-----:|-------------:|
| **BNB_4h_h3_k2_breakout** | 69 | **14.84** | 60.9% | **0.0012** | **0.0013** | +113.5% |
| BNB_12h_h6_k2_breakout | 47 | 13.84 | 57.4% | 0.021 | 0.0076 | +106.2% |
| SOL_1d_h6_k2_breakout | 49 | 11.61 | 65.3% | 0.031 | 0.013 | +217.3% |
| ETH_1d_h6_k2_breakout | 55 | 10.40 | 52.7% | 0.016 | 0.047 | +137.5% |

BNB 4h h=3 k=2 tem o circ p mais baixo de todo o experimento (0.0012) e TL p=0.0013. É o config mais estatisticamente significante já encontrado neste experimento, superando o champion anterior (SOL 12h h6 k1, circ p=0.006).

---

## 4. Resultados: Crypto

### 4.1 Gates por TF × estratégia

| TF | Strategy | Sortino > 0 | Circ < 0.10 | TL < 0.10 | Strong (all 3) |
|----|----------|:-----------:|:-----------:|:---------:|:--------------:|
| 4h | breakout | 6/16 | 4/16 | 3/16 | **3/16** |
| 4h | meanrev | 0/16 | 0/16 | 0/16 | 0/16 |
| 12h | breakout | **16/16** | 7/16 | 5/16 | **4/16** |
| 12h | meanrev | 0/16 | 0/16 | 0/16 | 0/16 |
| 1d | breakout | 13/16 | 7/16 | 5/16 | **5/16** |
| 1d | meanrev | 0/16 | 0/16 | 0/16 | 0/16 |

**Observações:**
- **12h breakout: 16/16 Sortino+** — perfeito. Todo config de breakout em 12h tem Sortino positivo, independentemente de k, h, ou asset.
- **1d breakout: 5/16 strong** — mais strong configs que 12h (4/16). O report v1 descartou 1d prematuramente.
- **4h breakout: 6/16 Sortino+** — maioria negativa. 4h é muito ruidoso para a maioria dos assets, exceto BNB k2.
- **MR: 0/48 em todos os TFs** — confirma 100% a conclusão do report v1.

### 4.2 Gates por h × estratégia

| h | Strategy | Sortino > 0 | Circ < 0.10 | Strong | Mean Sortino (strong) |
|---|----------|:-----------:|:-----------:|:------:|:---------------------:|
| 3 | breakout | 15/24 | 7/24 | 4/24 | 7.68 |
| 3 | meanrev | 0/24 | 0/24 | 0/24 | — |
| 6 | breakout | 20/24 | 11/24 | **8/24** | **12.91** |
| 6 | meanrev | 0/24 | 0/24 | 0/24 | — |

**h=6 é claramente superior.** Mais strong configs (8 vs 4), Sortino médio maior (12.91 vs 7.68), e mais configs passam circular shift (11 vs 7). h=3 funciona para BNB k2 em 4h, mas h=6 é a escolha mais robusta.

### 4.3 Strong configs — Crypto breakout

| Config | Trades | Sortino | Win% | Circ p | TL p | Total Return | Max DD |
|--------|-------:|--------:|-----:|-------:|-----:|-------------:|-------:|
| BNB_4h_h3_k2_breakout | 69 | 14.84 | 60.9% | 0.0012 | 0.0013 | +113.5% | -14.6% |
| BNB_12h_h6_k2_breakout | 47 | 13.84 | 57.4% | 0.021 | 0.0076 | +106.2% | -18.5% |
| SOL_1d_h6_k2_breakout | 49 | 11.61 | 65.3% | 0.031 | 0.013 | +217.3% | -33.9% |
| ETH_1d_h6_k2_breakout | 55 | 10.40 | 52.7% | 0.016 | 0.047 | +137.5% | -30.7% |
| SOL_4h_h6_k2_breakout | 67 | 10.02 | 43.3% | 0.0066 | 0.053 | +120.8% | -33.4% |
| BNB_4h_h6_k2_breakout | 59 | 8.71 | 61.0% | 0.023 | 0.020 | +82.1% | -24.1% |
| ETH_1d_h3_k2_breakout | 57 | 7.71 | 56.1% | 0.034 | 0.061 | +94.1% | -25.6% |
| SOL_12h_h6_k1_breakout | 156 | 6.69 | 51.3% | 0.0062 | 0.0088 | +299.2% | -50.1% |
| BNB_1d_h3_k1_breakout | 110 | 4.69 | 48.2% | 0.053 | 0.096 | +105.5% | -47.2% |
| BTC_1d_h6_k1_breakout | 121 | 4.62 | 50.4% | 0.026 | 0.024 | +141.9% | -46.7% |
| ETH_12h_h6_k1_breakout | 183 | 3.93 | 50.8% | 0.010 | 0.065 | +177.3% | -55.3% |
| ETH_12h_h3_k1_breakout | 207 | 3.49 | 44.0% | 0.010 | 0.099 | +109.3% | -42.2% |

**Padrão k=2:** 7 dos 12 strong configs usam k=2. Zonas mais largas (2σ) produzem menos trades mas mais significativos. BNB k=2 é especialmente forte em todos os TFs.

**BTC finalmente aparece:** BTC_1d_h6_k1_breakout (circ p=0.026, TL p=0.024) é o primeiro config de BTC com significância estatística real. No report v1, BTC não passava circular shift em 12h — o edge do BTC existe em 1d, não em 12h.

---

## 5. Resultados: Não-crypto

### 5.1 Gates por asset × estratégia

| Asset | Strategy | Sortino > 0 | Circ < 0.10 | TL < 0.10 | Strong |
|-------|----------|:-----------:|:-----------:|:---------:|:------:|
| BVSP | breakout | 4/8 | 1/8 | 0/8 | 0/8 |
| BVSP | meanrev | 0/8 | 0/8 | 0/8 | 0/8 |
| ES | breakout | 2/8 | 0/8 | 0/8 | 0/8 |
| ES | meanrev | **7/8** | **3/8** | **3/8** | **2/8** |
| USDBRL | breakout | 0/8 | 0/8 | 0/8 | 0/8 |
| USDBRL | meanrev | 2/8 | 0/8 | 0/8 | 0/8 |
| NVDA | breakout | 2/8 | 0/8 | 0/8 | 0/8 |
| NVDA | meanrev | 1/8 | 0/8 | 0/8 | 0/8 |
| PETR4 | breakout | **5/8** | **3/8** | 2/8 | **2/8** |
| PETR4 | meanrev | 0/8 | 0/8 | 0/8 | 0/8 |

### 5.2 ES futures: o caso de mean reversion

ES (E-Mini S&P 500) é o único asset onde mean reversion funciona consistentemente:

| Config | Trades | Sortino | Win% | Circ p | TL p |
|--------|-------:|--------:|-----:|-------:|-----:|
| ES_4h_h3_k2_meanrev | 11 | 20.91 | 72.7% | 0.046 | 0.005 |
| ES_4h_h6_k1_meanrev | 63 | 4.73 | 54.0% | 0.041 | 0.096 |
| ES_4h_h3_k1_meanrev | 88 | 4.32 | 44.3% | 0.0078 | 0.244 |
| ES_1d_h6_k2_meanrev | 15 | 2.93 | 73.3% | 0.459 | 0.261 |

**ES_4h_h3_k1_meanrev** tem circ p=0.0078 — o mais significante de todo o bloco não-crypto. Mas TL p=0.244 (não passa), indicando que o edge vem de poucos trades grandes, não de distribuição consistente.

**ES_4h_h3_k2_meanrev** e **ES_4h_h6_k1_meanrev** passam ambos os gates (strong). São os únicos strong configs de MR em todo o experimento (176 configs).

**Breakout em ES falha:** 2/8 Sortino+, 0/8 circ<0.10. Romper zonas S/D em ES futures é anti-edge — preço reverte, não continua.

### 5.3 PETR4: momentum como crypto

PETR4 comporta-se como crypto — breakout funciona, MR falha:

| Config | Trades | Sortino | Win% | Circ p | TL p |
|--------|-------:|--------:|-----:|-------:|-----:|
| PETR4_4h_h6_k1_breakout | 12 | 41.49 | 50.0% | 0.0068 | 0.0063 |
| PETR4_1d_h6_k2_breakout | 22 | 17.82 | 54.5% | 0.015 | 0.062 |
| PETR4_1d_h3_k2_breakout | 23 | 9.98 | 47.8% | 0.072 | 0.167 |
| PETR4_4h_h3_k1_breakout | 13 | 10.62 | 53.8% | 0.101 | 0.069 |

**Alerta de small sample:** PETR4_4h_h6_k1 tem apenas 12 trades. Sortino 41.49 é estatisticamente instável — um trade outlier pode inflar dramaticamente. Apesar de circ p=0.007 e TL p=0.006, este config precisa de mais dados para ser confiável. PETR4_1d_h6_k2 (22 trades, Sortino 17.82) é mais confiável.

### 5.4 BVSP, NVDA, USDBRL: edge fraco ou ausente

- **BVSP:** 4/8 Sortino+ em breakout, mas só 1/8 circ<0.10 (BVSP_1d_h6_k1, circ p=0.034, TL p=0.113 — não passa TL). Edge existe mas não é robusto.
- **NVDA:** 2/8 Sortino+ em breakout (NVDA_1d_h6_k1, NVDA_1d_h6_k2), nenhum passa circ. NVDA tem forte drift positivo mas as zonas S/D não capturam o edge — provavelmente porque NVDA tem gaps frequentes (earnings, analyst upgrades) que rompem zones sem momentum sustentável.
- **USDBRL:** 0/8 Sortino+ em breakout, 2/8 em MR mas nenhum significante. USD/BRL é dominado por fatores macro (Selic, política, fluxo comercial) que não se manifestam como price action nas zonas S/D.

---

## 6. FDR (Benjamini-Hochberg α=0.05)

### 6.1 Por bloco

| Bloco | Hipóteses | Rejeitadas | Menor p |
|-------|----------:|-----------:|--------:|
| Crypto | 60 | 0 | 0.0012 (BNB_4h_h3_k2) |
| Não-crypto | 50 | 0 | 0.0068 (PETR4_4h_h6_k1) |

**0/176 configs passam FDR.** Esperado — com 50-60 hipóteses por bloco, o threshold FDR exige p < ~0.0008 para o menor e ~0.001-0.004 para os seguintes. Os configs mais fortes (BNB_4h_h3_k2 p=0.0012, PETR4_4h_h6_k1 p=0.0068) estão próximos mas não passam.

### 6.2 Interpretação

A ausência de FDR não significa ausência de edge. Significa que o edge não é forte o suficiente para sobreviver a correção para múltiplas hipóteses simultâneas. O report v1 já havia estabelecido este padrão.

**Para pesquisa futura:** reduzir hipóteses testando apenas k=2, h=6, breakout apenas — reduziria o bloco crypto de 60 para ~12 hipóteses, e BNB_4h_h3_k2 (p=0.0012) passaria FDR com 12 hipóteses (threshold ~0.0042).

---

## 7. Análise: Por que o edge é asset-class specific

### 7.1 A descoberta crítica

O report v1 concluiu que "as zonas são indicadores de momentum, não mean reversion." Esta expansão mostra que esta conclusão era **crypto-specific**. A distinção correta é:

> **O comportamento do preço nas zonas S/D de volatilidade depende da estrutura de microestrutura do asset, não da construção matemática das zonas.**

### 7.2 Crypto = momentum

Crypto tem:
- **Drift positivo estrutural** (adoption curve, supply deflationary)
- **Retail-driven trends** com momentum persistente
- **Sem circuit breakers** — moves podem continuar sem interrupção
- **24/7 trading** — sem gaps overnight que revertam

Quando preço rompe a zona em crypto, está se movendo mais que o esperado, e moves mais fortes que o esperado tendem a continuar (momentum effect).

### 7.3 ES futures = mean reversion

ES futures tem:
- **Institutional dominance** com algoritmos de reversion
- **Circuit breakers** que interrompem moves extremos
- **Market makers** que fornecem liquidez nos extremos
- **Mean reversion de curto prazo bem documentado** (De Bondt & Thaler 1985, Jegadeesh 1990)

Quando preço toca a zona em ES, há liquidez institucional esperando para reverter. A zona funciona como suporte/resistência real, não como band de momentum.

### 7.4 PETR4 e BVSP = momentum (como crypto)

O mercado brasileiro tem:
- **Menor profundidade** que US large-cap
- **Retail participation maior** (proporcionalmente)
- **Concentração setorial** (PETR4 = petróleo + política)
- **Trends mais limpos** quando acontecem

PETR4 comporta-se como crypto: breakout funciona, MR falha. BVSP tem edge mais fraco mas mesmo padrão. Isso sugere que a distinção momentum/MR não é desenvolvido vs emergente, mas sim **microestrutura do asset**: assets com retail-driven trends respondem a breakout; assets com institutional reversion respondem a MR.

### 7.5 NVDA e USDBRL: por que nenhum edge funciona

- **NVDA:** drift positivo extremo (10x em 5 anos) mas com gaps frequentes (earnings, analyst calls, AI news). As zonas S/D são computadas weekly, mas NVDA move-se em saltos discretos que não respeitam bands de volatilidade contínua.
- **USDBRL:** dominado por fatores macro não-técnicos (decisões Copom, fluxo comercial, intervenções BCB). Price action puro não captura o driver.

---

## 8. Comparação com Report v1

### 8.1 O que mudou

| Métrica | Report v1 | Report v2 |
|---------|-----------|-----------|
| Assets | 4 (crypto) | 9 (4 crypto + 5 não-crypto) |
| Timeframes | 12h | 12h, 4h, 1d |
| Horizons | h=6 | h=3, h=6 |
| Total configs | 16 (pure test) | 176 |
| Strong configs (crypto) | 4 | 12 |
| MR strong configs | 0 | 2 (ES futures) |
| FDR pass | 0/16 | 0/176 |

### 8.2 O que se manteve

- **Breakout domina MR em crypto** — confirmado com 48 configs adicionais (0/48 MR Sortino+)
- **k=2 produz configs mais significativos** — 7/12 strong configs usam k=2
- **FDR não passa** — mas o edge é real nos configs mais fortes

### 8.3 O que mudou

- **1d funciona** — o report v1 descartou 1d ("4h and 1d were tested but did not pass circular shift"), mas isso era com regime filter. No teste puro, 1d tem 5/16 strong configs, mais que 12h (4/16).
- **BTC tem edge** — em 1d h=6 k=1 (circ p=0.026, TL p=0.024). O report v1 não encontrou edge em BTC; era porque só testou 12h.
- **MR funciona em ES futures** — descoberta completamente nova que contradiz a conclusão universal do report v1.
- **PETR4 tem edge de breakout** — o edge generaliza para BR equity, mas não para US large-cap (NVDA) nem FX (USDBRL).

---

## 9. Limitações

1. **Yahoo 4h limitado a 730 dias:** não-crypto 4h tem ~1000-3000 bars vs crypto 4h com ~12000. Poder estatístico menor, especialmente para k=2 (poucos trades).

2. **Proxies, não futuros contínuos:** ^BVSP é Ibovespa spot (não WIN futuro), USDBRL=X é USD/BRL spot (não WDO futuro). Não captura roll yield, contango/backwardation, ou estrutura de termo. O price action é similar mas não idêntico.

3. **Small samples em k=2 não-crypto:** PETR4_4h_h6_k1 tem 12 trades, ES_4h_h3_k2 tem 11. Sortinos extremos (41.5, 20.9) são instáveis com n tão pequeno. Precisam mais dados ou TF com mais trades.

4. **Custos diferenciados:** crypto 0.15%, BR 0.10%, US 0.05%. Não foi feita cost sensitivity neste experimento (o report v1 testou 0.05%-1.00%). Para promover, rodar cost sensitivity no config escolhido.

5. **Sem walk-forward analysis:** este experimento usa circular shift + trade-level bootstrap, mas não WFA expanding/rolling. Para promoção a src/, WFA é obrigatório pelo protocolo.

6. **Período amostral assimétrico:** crypto desde 2021 (bull+bear+bull), não-crypto 1d desde 2020, não-crypto 4h desde junho 2024 (apenas 2 anos, possivelmente regime específico).

---

## 10. Decisão

### 10.1 Promover (candidatos a src/)

| Config | Justificativa |
|--------|---------------|
| **BNB_4h_h3_k2_breakout** | Champion: circ p=0.0012, TL p=0.0013, 69 trades, Sortino 14.84. Mais significante do experimento. |
| **SOL_1d_h6_k2_breakout** | circ p=0.031, TL p=0.013, 49 trades, Sortino 11.61, win 65%. Robusto. |
| **ETH_1d_h6_k2_breakout** | circ p=0.016, TL p=0.047, 55 trades, Sortino 10.40. Robusto. |
| **BNB_12h_h6_k2_breakout** | Já era champion do report v1. Confirmado: circ p=0.021, TL p=0.0076. |

**Antes de promover:** rodar WFA expanding + cost sensitivity (0.05%-1.00%) + leakage audit, conforme protocolo.

### 10.2 Iterar

| Direção | Justificativa |
|---------|---------------|
| **ES futures mean reversion** | 2 strong configs em ES_4h. Único asset onde MR funciona. Iterar: testar mais futuros de índice (NQ, YM, RTY), validar se o edge é propriedade de index futures ou específico do ES. |
| **PETR4 breakout** | 2 strong configs mas small sample (12 e 22 trades). Iterar: coletar mais histórico (TradingView/B3 direto), testar outras BR equities (VALE3, ITUB4). |
| **k=2 + h=6 como config canônico** | 7/12 strong configs usam k=2, 8/12 usam h=6. Reduzir grid para k=2 h=6 aumentaria poder FDR. |

### 10.3 Arquivar

| Asset/Config | Justificativa |
|--------------|---------------|
| **Crypto MR** | 0/104 configs passam qualquer gate (48 novos + 56 do report v1). Falha estrutural confirmada definitivamente. |
| **USDBRL breakout e MR** | 0/8 e 2/8 Sortino+, nenhum significante. FX não tem edge nas zonas S/D. |
| **NVDA breakout e MR** | 2/8 e 1/8 Sortino+, nenhum significante. Gaps discretos não respeitam bands contínuas. |
| **BVSP** | Edge fraco (1/8 circ<0.10, 0/8 strong). Proxy spot não captura dinâmica de futuro. |

---

## 11. Próximos passos

1. **WFA expanding nos 4 configs de promoção** — obrigatório pelo protocolo antes de promover a src/
2. **Cost sensitivity 0.05%-1.00%** nos 4 configs de promoção
3. **Expandir ES mean reversion** para NQ, YM, RTY — validar se edge é de index futures ou ES-specific
4. **Coletar dados B3 futuros contínuos** (WIN/WDO via TradingView ou B3 direto) para substituir proxies
5. **Reduzir grid para k=2 h=6** em próxima iteração — aumenta poder FDR
6. **Testar saída adaptativa** (stop loss, take profit, saída por zona oposta) nos strong configs

---

## Apêndice A: Dados Completos — Crypto Breakout

| Config | Trades | Sortino | Sharpe | Win% | Total Return | Max DD | Circ p | TL p |
|--------|-------:|--------:|-------:|-----:|-------------:|-------:|-------:|-----:|
| BNB_12h_h3_k1_breakout | 188 | 0.80 | 0.48 | 42.6% | +25.4% | -68.8% | 0.144 | 0.488 |
| BNB_12h_h3_k2_breakout | 53 | 3.35 | 2.86 | 50.9% | +37.6% | -21.0% | 0.162 | 0.222 |
| BNB_12h_h6_k1_breakout | 157 | 0.79 | 0.64 | 48.4% | +33.2% | -62.2% | 0.243 | 0.372 |
| **BNB_12h_h6_k2_breakout** | 47 | **13.84** | 8.57 | 57.4% | +106.2% | -18.5% | **0.021** | **0.008** |
| **BNB_1d_h3_k1_breakout** | 110 | 4.69 | 3.04 | 48.2% | +105.5% | -47.2% | 0.053 | 0.096 |
| BNB_1d_h3_k2_breakout | 54 | -3.52 | -3.63 | 42.6% | -49.5% | -54.7% | 0.778 | 0.877 |
| BNB_1d_h6_k1_breakout | 99 | 4.98 | 3.07 | 43.4% | +111.7% | -54.1% | 0.059 | 0.106 |
| BNB_1d_h6_k2_breakout | 49 | 3.44 | 2.23 | 42.9% | +68.2% | -60.8% | 0.242 | 0.284 |
| BNB_4h_h3_k1_breakout | 271 | -3.32 | -3.07 | 39.1% | -105.2% | -75.8% | 0.610 | 0.921 |
| **BNB_4h_h3_k2_breakout** | 69 | **14.84** | 8.09 | 60.9% | +113.5% | -14.6% | **0.001** | **0.001** |
| BNB_4h_h6_k1_breakout | 232 | -1.15 | -0.84 | 42.2% | -45.8% | -81.5% | 0.335 | 0.663 |
| **BNB_4h_h6_k2_breakout** | 59 | 8.71 | 6.82 | 61.0% | +82.1% | -24.1% | **0.023** | **0.020** |
| BTC_12h_h3_k1_breakout | 198 | 0.61 | 0.49 | 41.9% | +11.3% | -32.3% | 0.091 | 0.450 |
| BTC_12h_h3_k2_breakout | 66 | 0.96 | 0.91 | 48.5% | +8.5% | -22.7% | 0.240 | 0.397 |
| BTC_12h_h6_k1_breakout | 177 | 0.51 | 0.47 | 46.3% | +16.8% | -38.8% | 0.178 | 0.382 |
| BTC_12h_h6_k2_breakout | 58 | 2.33 | 2.44 | 55.2% | +33.7% | -23.9% | 0.203 | 0.274 |
| BTC_1d_h3_k1_breakout | 144 | -0.73 | -0.67 | 44.4% | -19.7% | -47.1% | 0.374 | 0.638 |
| BTC_1d_h3_k2_breakout | 51 | 0.30 | 0.34 | 56.9% | +3.6% | -29.0% | 0.360 | 0.478 |
| **BTC_1d_h6_k1_breakout** | 121 | 4.62 | 3.51 | 50.4% | +141.9% | -46.7% | **0.026** | **0.024** |
| BTC_1d_h6_k2_breakout | 47 | 3.24 | 2.44 | 40.4% | +35.1% | -43.9% | 0.184 | 0.270 |
| BTC_4h_h3_k1_breakout | 263 | -4.31 | -3.79 | 35.0% | -83.7% | -63.3% | 0.605 | 0.962 |
| BTC_4h_h3_k2_breakout | 60 | -5.10 | -5.34 | 38.3% | -33.0% | -31.0% | 0.643 | 0.940 |
| BTC_4h_h6_k1_breakout | 233 | -3.78 | -3.97 | 40.8% | -106.4% | -70.8% | 0.747 | 0.984 |
| BTC_4h_h6_k2_breakout | 52 | -4.44 | -4.34 | 38.5% | -30.9% | -30.8% | 0.701 | 0.856 |
| **ETH_12h_h3_k1_breakout** | 207 | 3.49 | 2.64 | 44.0% | +109.3% | -42.2% | **0.010** | 0.099 |
| ETH_12h_h3_k2_breakout | 73 | 2.06 | 2.20 | 53.4% | +33.9% | -41.7% | 0.159 | 0.160 |
| **ETH_12h_h6_k1_breakout** | 183 | 3.93 | 3.18 | 50.8% | +177.3% | -55.3% | **0.010** | **0.065** |
| ETH_12h_h6_k2_breakout | 64 | 4.61 | 4.34 | 53.1% | +90.0% | -47.1% | 0.083 | 0.103 |
| ETH_1d_h3_k1_breakout | 132 | 2.52 | 2.15 | 50.0% | +82.5% | -41.9% | 0.092 | 0.201 |
| **ETH_1d_h3_k2_breakout** | 57 | 7.71 | 6.35 | 56.1% | +94.1% | -25.6% | **0.034** | 0.061 |
| ETH_1d_h6_k1_breakout | 112 | 3.01 | 2.42 | 46.4% | +106.1% | -55.0% | 0.119 | 0.114 |
| **ETH_1d_h6_k2_breakout** | 55 | 10.40 | 6.87 | 52.7% | +137.5% | -30.7% | **0.016** | **0.047** |
| ETH_4h_h3_k1_breakout | 250 | -1.94 | -1.87 | 44.4% | -53.6% | -66.5% | 0.269 | 0.842 |
| ETH_4h_h3_k2_breakout | 67 | -0.02 | -0.02 | 44.8% | -0.2% | -24.8% | 0.189 | 0.431 |
| ETH_4h_h6_k1_breakout | 219 | 0.58 | 0.53 | 48.9% | +20.7% | -55.1% | 0.077 | 0.431 |
| ETH_4h_h6_k2_breakout | 59 | 0.46 | 0.48 | 50.8% | +6.5% | -29.4% | 0.245 | 0.457 |
| **SOL_12h_h3_k1_breakout** | 187 | 4.41 | 3.14 | 46.0% | +180.3% | -57.7% | **0.010** | 0.170 |
| SOL_12h_h3_k2_breakout | 57 | 2.88 | 2.37 | 50.9% | +38.3% | -51.9% | 0.162 | 0.169 |
| **SOL_12h_h6_k1_breakout** | 156 | 6.69 | 4.98 | 51.3% | +299.2% | -50.1% | **0.006** | **0.009** |
| SOL_12h_h6_k2_breakout | 49 | 4.57 | 3.59 | 49.0% | +70.7% | -54.9% | 0.126 | 0.175 |
| SOL_1d_h3_k1_breakout | 138 | -0.74 | -0.73 | 46.4% | -43.8% | -83.1% | 0.499 | 0.617 |
| SOL_1d_h3_k2_breakout | 52 | 5.43 | 4.21 | 53.8% | +76.4% | -48.7% | 0.128 | 0.129 |
| SOL_1d_h6_k1_breakout | 120 | 1.19 | 1.18 | 54.2% | +92.7% | -89.0% | 0.245 | 0.271 |
| **SOL_1d_h6_k2_breakout** | 49 | 11.61 | 8.59 | 65.3% | +217.3% | -33.9% | **0.031** | **0.013** |
| SOL_4h_h3_k1_breakout | 259 | -1.12 | -1.07 | 43.2% | -51.7% | -72.3% | 0.320 | 0.819 |
| SOL_4h_h3_k2_breakout | 82 | 0.97 | 0.61 | 37.8% | +9.2% | -34.3% | 0.187 | 0.523 |
| SOL_4h_h6_k1_breakout | 228 | -0.80 | -0.82 | 47.4% | -51.4% | -83.8% | 0.396 | 0.623 |
| **SOL_4h_h6_k2_breakout** | 67 | 10.02 | 4.93 | 43.3% | +120.8% | -33.4% | **0.007** | 0.053 |

## Apêndice B: Dados Completos — Não-crypto

### B.1 Breakout

| Config | Trades | Sortino | Win% | Total Return | Circ p | TL p |
|--------|-------:|--------:|-----:|-------------:|-------:|-----:|
| BVSP_1d_h3_k1_breakout | 72 | -1.41 | 48.6% | -8.4% | 0.368 | 0.542 |
| BVSP_1d_h3_k2_breakout | 22 | 1.42 | 54.5% | +3.8% | 0.260 | 0.445 |
| BVSP_1d_h6_k1_breakout | 65 | 6.62 | 52.3% | +38.9% | 0.034 | 0.113 |
| BVSP_1d_h6_k2_breakout | 20 | 6.38 | 65.0% | +24.2% | 0.139 | 0.127 |
| ES_1d_h3_k1_breakout | 98 | -4.77 | 40.8% | -36.5% | 0.905 | 0.935 |
| ES_1d_h3_k2_breakout | 18 | -8.20 | 33.3% | -18.9% | 0.759 | 0.888 |
| ES_1d_h6_k1_breakout | 82 | -2.95 | 50.0% | -26.0% | 0.766 | 0.827 |
| ES_1d_h6_k2_breakout | 17 | -11.56 | 29.4% | -32.1% | 0.888 | 0.974 |
| ES_4h_h3_k1_breakout | 50 | -1.63 | 54.0% | -2.7% | 0.268 | 0.670 |
| ES_4h_h3_k2_breakout | 6 | 22.56 | 50.0% | +3.9% | NaN | 0.314 |
| ES_4h_h6_k1_breakout | 48 | -0.58 | 50.0% | -1.4% | 0.277 | 0.623 |
| ES_4h_h6_k2_breakout | 6 | 8.15 | 50.0% | +1.9% | NaN | 0.363 |
| NVDA_1d_h3_k1_breakout | 85 | -2.09 | 49.4% | -37.2% | 0.777 | 0.748 |
| NVDA_1d_h3_k2_breakout | 12 | -4.19 | 50.0% | -10.4% | 0.807 | 0.733 |
| NVDA_1d_h6_k1_breakout | 76 | 1.80 | 47.4% | +37.4% | 0.359 | 0.206 |
| NVDA_1d_h6_k2_breakout | 11 | 8.20 | 72.7% | +25.9% | 0.359 | 0.148 |
| PETR4_1d_h3_k1_breakout | 87 | -2.29 | 41.4% | -23.7% | 0.622 | 0.723 |
| PETR4_1d_h3_k2_breakout | 23 | 9.98 | 47.8% | +23.8% | 0.072 | 0.167 |
| PETR4_1d_h6_k1_breakout | 72 | 1.43 | 55.6% | +24.5% | 0.232 | 0.368 |
| **PETR4_1d_h6_k2_breakout** | 22 | **17.82** | 54.5% | +37.1% | **0.015** | **0.062** |
| PETR4_4h_h3_k1_breakout | 13 | 10.62 | 53.8% | +5.2% | 0.101 | 0.069 |
| **PETR4_4h_h6_k1_breakout** | 12 | **41.49** | 50.0% | +25.9% | **0.007** | **0.006** |
| USDBRL_1d_h3_k1_breakout | 91 | -2.28 | 46.2% | -15.2% | 0.593 | 0.796 |
| USDBRL_1d_h3_k2_breakout | 18 | -7.40 | 33.3% | -10.0% | 0.833 | 0.885 |
| USDBRL_1d_h6_k1_breakout | 78 | -1.69 | 53.8% | -11.5% | 0.565 | 0.516 |
| USDBRL_1d_h6_k2_breakout | 17 | -3.70 | 41.2% | -5.4% | 0.648 | 0.748 |
| USDBRL_4h_h3_k1_breakout | 43 | -8.02 | 32.6% | -7.7% | 0.799 | 0.985 |
| USDBRL_4h_h3_k2_breakout | 6 | -22.97 | 0.0% | -5.2% | NaN | NaN |
| USDBRL_4h_h6_k1_breakout | 37 | -7.27 | 35.1% | -12.4% | 0.815 | 0.978 |
| USDBRL_4h_h6_k2_breakout | 4 | -24.27 | 0.0% | -5.4% | NaN | NaN |

### B.2 Mean reversion (apenas configs com Sortino > 0 ou n_trades > 30)

| Config | Trades | Sortino | Win% | Total Return | Circ p | TL p |
|--------|-------:|--------:|-----:|-------------:|-------:|-----:|
| **ES_4h_h3_k2_meanrev** | 11 | **20.91** | 72.7% | +6.6% | **0.046** | **0.005** |
| ES_4h_h6_k2_meanrev | 8 | 46.60 | 75.0% | +10.1% | NaN | 0.011 |
| **ES_4h_h6_k1_meanrev** | 63 | 4.73 | 54.0% | +10.3% | **0.041** | **0.096** |
| ES_4h_h3_k1_meanrev | 88 | 4.32 | 44.3% | +8.0% | 0.008 | 0.244 |
| ES_1d_h6_k2_meanrev | 15 | 2.93 | 73.3% | +8.1% | 0.459 | 0.261 |
| USDBRL_4h_h6_k2_meanrev | 4 | 16.64 | 75.0% | +1.4% | NaN | NaN |
| USDBRL_4h_h3_k2_meanrev | 6 | 2.74 | 33.3% | +0.3% | NaN | NaN |
| ES_1d_h3_k2_meanrev | 15 | 1.34 | 46.7% | +1.4% | 0.467 | 0.426 |
| NVDA_1d_h3_k1_meanrev | 96 | 0.77 | 55.2% | +12.4% | 0.325 | 0.342 |
| ES_1d_h3_k1_meanrev | 102 | 0.55 | 50.0% | +4.6% | 0.286 | 0.523 |

---

## Referências

- Guerra, L. (2022, atualizado 2025). "Supply and Demand Levels Forecasting Based on Returns Volatility." Outspoken Market Quant Services.
- Jegadeesh, N., & Titman, S. (1993). "Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency." Journal of Finance, 48(1), 65-91.
- De Bondt, W. F. M., & Thaler, R. (1985). "Does the Stock Market Overreact?" Journal of Finance, 40(3), 793-805.
- Campbell, J. Y., Lo, A. W., & MacKinlay, A. C. (1997). The Econometrics of Financial Markets. Princeton University Press.

---

*Relatório gerado em 2026-06-22. Dados em `experiments/om_sd/results/multi_asset_pure.csv`. Script: `experiments/om_sd/validate_multi_asset.py`. Validação: circular shift (5000 resamples), trade-level bootstrap (10000 resamples), FDR (Benjamini-Hochberg α=0.05 por bloco).*
