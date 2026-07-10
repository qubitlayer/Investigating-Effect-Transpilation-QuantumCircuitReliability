# Grover(1) fractional logit analysis

## Data and variables

The analysis used the sheet `PARA CORAL`, which contains the requested variables.

Rows used after removing incomplete cases: 140.

- Dependent variable: `Error`
- Control variable: `Backend`
- Initial independent variables: Qubits, TranspiledDepth, Transp.cz, Transp.rz, Transp.sx, Transp.x, Transp.measure
- Reduced independent variables: Qubits, Transp.x, Transp.measure

Since `Error` is a bounded discrepancy measure in [0,1] and may include meaningful boundary values, fractional logit regression was used.

## Descriptive results

`Error` has mean 0.8674, standard deviation 0.2286, minimum 0.2960, and maximum 1.0000. The data include 2 observations with `Error = 1`.

Descriptive statistics by backend are available in `descriptivos_error_por_backend.csv`.

## Collinearity diagnosis

The independent variables are highly correlated. The largest associations were:

```
           var1      var2  pearson  spearman  abs_pearson  abs_spearman
      Transp.cz Transp.sx 0.999930  0.989714     0.999930      0.989714
TranspiledDepth Transp.cz 0.999848  0.993767     0.999848      0.993767
TranspiledDepth Transp.sx 0.999844  0.995486     0.999844      0.995486
      Transp.rz Transp.sx 0.999530  0.999953     0.999530      0.999953
      Transp.cz Transp.rz 0.999415  0.989667     0.999415      0.989667
TranspiledDepth Transp.rz 0.998922  0.995439     0.998922      0.995439
      Transp.cz  Transp.x 0.976557  0.983653     0.976557      0.983653
      Transp.rz  Transp.x 0.975946  0.973465     0.975946      0.973465
      Transp.sx  Transp.x 0.974296  0.973511     0.974296      0.973511
TranspiledDepth  Transp.x 0.974012  0.978022     0.974012      0.978022
```

The original VIF values were:

```
       variable           VIF note
      Transp.sx 199750.224967     
      Transp.cz 114688.775622     
TranspiledDepth  61171.813030     
      Transp.rz   9103.262985     
       Transp.x    397.851998     
         Qubits     42.251644     
 Transp.measure      2.169428     
```

The reduction steps were:

```
 step         removed           reason
    1       Transp.sx Highest VIF > 10
    2       Transp.cz Highest VIF > 10
    3 TranspiledDepth Highest VIF > 10
    4       Transp.rz Highest VIF > 10
```

The reduced VIF values were:

```
      variable      VIF note
        Qubits 3.428773     
      Transp.x 2.854381     
Transp.measure 1.370194     
```

The model was reduced to `Qubits`, `Transp.x`, and `Transp.measure`. This does not mean that the removed metrics are conceptually irrelevant; rather, their information is strongly redundant with retained metrics in this dataset.

## Hierarchical model comparison

Three fractional logit models were estimated:

1. M1: `Error ~ Backend`
2. M2: `Error ~ Backend + Qubits + Transp.x + Transp.measure`
3. M3: `Error ~ Backend + Qubits + Transp.x + Transp.measure + interactions with Backend`

Model comparison:

```
                           model                                                             formula   n  df_model     logLik       AIC        BIC  McFadden_R2     RMSE      MAE
                     M1_controls                                                             Backend 140       1.0 -46.119092 96.238185 102.121470      0.00065 0.227657 0.168931
M2_controls_plus_reduced_metrics                             Backend + reduced independent variables 140       4.0 -20.874140 51.748280  66.456493      0.54768 0.022118 0.014201
M3_controls_metrics_interactions Backend + reduced independent variables + interactions with Backend 140       7.0 -20.744026 57.488052  81.021192      0.55050 0.012444 0.008668
```

## Interpretation

The controls-only model had almost no explanatory power: McFadden R² = 0.0007, with RMSE = 0.2277 and MAE = 0.1689. This indicates that `Backend` alone does not explain the observed error well.

Adding the reduced set of circuit metrics substantially improved the model. AIC decreased from 96.24 to 51.75, RMSE decreased from 0.2277 to 0.0221, and MAE decreased from 0.1689 to 0.0142. This shows that the structural characteristics of the circuit provide substantial explanatory information beyond the backend.

The interaction model obtained lower RMSE (0.0124) and MAE (0.0087) than the main-effects model, but its AIC increased to 57.49. Therefore, the interaction model offers a small predictive improvement but does not provide a better balance between fit and complexity.

## Conclusions

The best model according to AIC is the reduced main-effects model:

`Error ~ Backend + Qubits + Transp.x + Transp.measure`

The results suggest that the observed error in these Grover circuits is driven mainly by circuit size and transpiled structure rather than by backend differences alone. `Qubits` is positively associated with `Error`, while the interpretation of `Transp.x` and `Transp.measure` should be made cautiously because they are part of a correlated structural profile. The removed variables should not be considered irrelevant; they were excluded because their information overlapped too strongly with other predictors, which would make coefficient-level interpretation unstable.

## Final paragraph for scientific text in English

Because `Error` is a bounded discrepancy measure between observed and expected outputs, fractional logit regression was used to examine its association with static and transpiled Grover circuit metrics. Collinearity diagnostics revealed severe redundancy among the original predictors, especially involving `Transp.sx`, `Transp.cz`, `TranspiledDepth`, and `Transp.rz`. Therefore, a reduced specification retaining `Qubits`, `Transp.x`, and `Transp.measure` was used. The hierarchical comparison showed that the controls-only model, including only `Backend`, provided almost no explanatory power. Adding the reduced set of circuit metrics substantially improved model fit and predictive accuracy, whereas the interaction model only improved prediction errors marginally while increasing AIC. Thus, the reduced main-effects model provided the best balance between explanatory performance and parsimony. Overall, the results indicate that reliability degradation in these Grover circuits is primarily associated with circuit size and transpiled circuit structure, while backend differences play a comparatively minor role in this dataset.
