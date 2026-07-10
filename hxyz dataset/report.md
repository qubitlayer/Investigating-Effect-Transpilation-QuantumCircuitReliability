# Fractional logit analysis for hxyz(1).xlsx

## Data and variables

Sheet used: `PARA CORAL`.

Rows used after removing incomplete cases: 880.

- Dependent variable: `Error`
- Control variables: `Backend`, `Name`
- Requested independent variables: Qubits, TranspiledDepth, Transp.x, Transp.rz, Transp.sx, Transp.measure
- Reduced independent variables used in the final hierarchy: Qubits, TranspiledDepth, Transp.x

`Error` is treated as a bounded discrepancy measure in [0,1], so fractional logit regression was used.

## Descriptive summary

`Error` has mean 0.2537, standard deviation 0.3675, minimum 0.0180, and maximum 0.9990.

The descriptive analysis by `Backend` and `Name` indicates that the error is not homogeneous across experimental conditions. The control variables are therefore relevant and should be included before assessing the contribution of the circuit metrics.

## Collinearity diagnosis

The independent variables show important collinearity. The most relevant Pearson/Spearman pairs are:

```
           var1           var2   pearson  spearman  abs_pearson  abs_spearman
         Qubits Transp.measure  1.000000  1.000000     1.000000      1.000000
TranspiledDepth      Transp.rz  0.907909  0.930908     0.907909      0.930908
      Transp.rz      Transp.sx  0.871309  0.811221     0.871309      0.811221
TranspiledDepth      Transp.sx  0.752618  0.764143     0.752618      0.764143
       Transp.x      Transp.sx -0.537584 -0.527620     0.537584      0.527620
       Transp.x      Transp.rz -0.253226 -0.176428     0.253226      0.176428
       Transp.x Transp.measure  0.202031  0.266312     0.202031      0.266312
         Qubits       Transp.x  0.202031  0.266312     0.202031      0.266312
         Qubits      Transp.rz  0.183425  0.136127     0.183425      0.136127
      Transp.rz Transp.measure  0.183425  0.136127     0.183425      0.136127
```

Original VIF values:

```
       variable       VIF note
         Qubits       inf     
 Transp.measure       inf     
TranspiledDepth 23.500000     
      Transp.rz 18.497340     
      Transp.sx 11.029255     
       Transp.x  6.776596     
```

Reduction steps:

```
 step        removed                                                                                                         reason
    1 Transp.measure                                                  Exact duplicate of Qubits; kept Qubits as primary size metric
    2      Transp.sx High multicollinearity (VIF > 10); selected by strongest average absolute correlation among high-VIF variables
    3      Transp.rz High multicollinearity (VIF > 10); selected by strongest average absolute correlation among high-VIF variables
```

Reduced VIF values:

```
       variable      VIF note
         Qubits 1.042553     
       Transp.x 1.042553     
TranspiledDepth 1.000000     
```

A high VIF does not mean that a variable is conceptually irrelevant. It means that its independent statistical contribution cannot be cleanly separated from the contribution of other predictors in a non-penalized model.

## Hierarchical fractional logit models

The following strategy was applied:

1. M1: only controls (`Backend + Name`)
2. M2: controls + reduced independent variables
3. M3: controls + reduced independent variables + interactions with `Backend` and `Name`

Model comparison:

```
                           model                                                       formula   n  df_model      logLik        AIC        BIC  McFadden_R2     RMSE      MAE
                     M1_controls                                                Backend + Name 880       4.0 -168.303175 346.606350 370.505960     0.626963 0.097281 0.046541
M2_controls_plus_reduced_metrics                Backend + Name + reduced independent variables 880       6.0 -144.497183 302.994366 336.453819     0.679728 0.040694 0.022854
M3_controls_metrics_interactions Backend + Name + reduced independent variables + interactions 880      11.0 -135.838219 295.676437 353.035500     0.698921 0.007948 0.005642
```

## Interpretation

The controls-only model provides the baseline effect of backend and circuit type. Adding the reduced independent variables changes the model fit from AIC 346.61 to 302.99, RMSE from 0.0973 to 0.0407, and MAE from 0.0465 to 0.0229. This indicates that the circuit metrics add relevant explanatory information beyond the control variables.

The interaction model has AIC 295.68, RMSE 0.0079, and MAE 0.0056. If the interaction model improves RMSE/MAE but increases AIC, it offers a slightly better predictive fit at the cost of substantially higher complexity. In that case, the reduced main-effects model is generally preferable for scientific interpretation, while the interaction model can be reported as a robustness check.

The model selected by AIC is the modelo con interacciones: `M3_controls_metrics_interactions`.

## Conclusions

The results suggest that the observed error is related both to the control variables (`Backend` and `Name`) and to the structural profile of the circuit. However, the original independent variables are highly redundant, so the reduced specification is more appropriate for interpretation. The retained variables should be interpreted as representing the circuit's structural/transpiled profile, not as isolated causal effects.

exity.
