# Alfa de Cronbach — Por que é Fundamental neste Estudo

## O Problema Central: O que o Score_Total Realmente Mede?

O estudo soma 7 itens em um único número e chama isso de "sensibilidade à privacidade". Essa é uma afirmação sobre **validade de construto** — de que esses 7 itens estão todos medindo facetas de um mesmo traço latente. O alfa de Cronbach é o teste empírico padrão para essa afirmação.

Sem ele, você está assumindo que o construto existe. Com ele, você está demonstrando.

---

## O que o Alfa de Cronbach Realmente Mede

O α estima a **correlação média entre os itens** para todos os pares possíveis, ponderada pelo número de itens. Intuitivamente: se alunos que pontuam alto em `lgpd_knowledge` também tendem a pontuar alto em `privacy_concern` e em `infra_a–e`, os itens estão se movendo juntos — provavelmente compartilham uma causa comum (o traço latente "sensibilidade à privacidade"). O α quantifica com que consistência isso acontece.

A fórmula:

$$\alpha = \frac{k}{k-1} \left(1 - \frac{\sum_{i=1}^{k} \sigma^2_{i}}{\sigma^2_{total}}\right)$$

Onde `k = 7` itens, σ²ᵢ é a variância de cada item e σ²_total é a variância do escore composto. Um α alto significa que as variâncias individuais dos itens são pequenas em relação ao total — ou seja, eles covariaram fortemente entre si.

---

## O Risco Específico neste Estudo

Os 7 itens **não são obviamente homogêneos**:

| Item | O que captura |
|---|---|
| `lgpd_knowledge` | Consciência legal/regulatória |
| `infra_a–e` | Preocupações com infraestrutura técnica (5 itens) |
| `privacy_concern` | Preocupação afetiva com privacidade pessoal |

`lgpd_knowledge` é essencialmente um item de conhecimento. `privacy_concern` é atitudinal. `infra_a–e` são itens de julgamento técnico. Um aluno pode ter alto conhecimento legal e baixa preocupação pessoal, ou vice-versa. Esses itens podem facilmente representar **dois ou três fatores distintos**, não um só.

Se o α vier baixo (ex.: α < 0,65), significa que os itens não estão medindo de forma confiável a mesma coisa — e somar tudo em Score_Total é misturar grandezas incomparáveis. A ANOVA, nesse caso, testa diferenças em um número sem significado coerente.

---

## O que os Valores de α Significam

| Valor de α | Interpretação |
|---|---|
| ≥ 0,90 | Excelente — mas pode indicar redundância entre itens |
| 0,80–0,89 | Bom — padrão para pesquisa acadêmica |
| 0,70–0,79 | Aceitável |
| 0,60–0,69 | Questionável — deve ser reportado como limitação |
| < 0,60 | Fraco — o escore composto não é defensável |

Para uma monografia ou TCC, α ≥ 0,70 é o limiar convencional para afirmar que o composto é válido.

---

## O Diagnóstico Complementar: Correlação Item-Total

O α é calculado junto com as **correlações item-total** — a correlação de cada item individual com a soma dos 6 itens restantes. Isso revela se algum item específico está comprometendo a consistência. Se, por exemplo, `lgpd_knowledge` correlacionar mal com os demais (r < 0,30), as opções defensáveis são:

1. Removê-lo e recalcular o α com 6 itens, ou
2. Reportá-lo como uma dimensão separada e excluí-lo do Score_Total.

---

## Por que isso Afeta a Conclusão da ANOVA

A cadeia de validade do estudo é:

```
Itens são coerentes → Score_Total é significativo → Diferenças entre grupos
refletem diferenças reais em sensibilidade à privacidade
```

Se o primeiro elo se rompe (α baixo), o restante da cadeia falha independentemente do p-valor. Um resultado de ANOVA estatisticamente significativo sobre um composto incoerente não é evidência de nada relevante sobre sensibilidade à privacidade — é apenas evidência de que o número difere entre grupos.

Por outro lado, se o α for forte (≥ 0,75), ele **reforça substancialmente** as conclusões do estudo — é possível afirmar não apenas que "os grupos diferem", mas que "os grupos diferem em uma medida bem validada de sensibilidade à privacidade".

---

## Conclusão

O alfa de Cronbach é uma etapa de cálculo direta que valida toda a abordagem de mensuração — ou força uma revisão do composto. Sua ausência não é um esquecimento de implementação: é uma lacuna no argumento metodológico que qualquer avaliador identificaria antes de aceitar as conclusões do estudo.
