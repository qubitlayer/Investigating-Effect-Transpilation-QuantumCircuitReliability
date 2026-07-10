# Fractional logit analysis for Multiqubit.xlsx

## Data and variables

Sheet used: `PARA CORAL`.

Rows used after removing incomplete cases: 940.

- Dependent variable: `Error`
- Control variables: `Backend`, `Name`
- Original independent variables: Qubits, TranspiledDepth, Transp.sx, Transp.rz, Transp.cz, Transp.x, Transp.measure
- Reduced independent variables: Qubits, TranspiledDepth, Transp.x

Because `Error` is bounded in [0,1] and may include boundary values, fractional logit regression was used.

## Descriptive results

`Error` mean = 0.4291; standard deviation = 0.3647; minimum = 0.0650; maximum = 1.0000.

The control variables are relevant because mean error differs across combinations of `Backend` and `Name`.

## Collinearity diagnosis

Top correlations among independent variables:

```
           var1           var2  pearson  spearman  abs_pearson  abs_spearman
         Qubits Transp.measure 1.000000  1.000000     1.000000      1.000000
      Transp.sx      Transp.cz 0.999803  0.997633     0.999803      0.997633
TranspiledDepth      Transp.sx 0.995384  0.985000     0.995384      0.985000
TranspiledDepth      Transp.rz 0.995324  0.876360     0.995324      0.876360
TranspiledDepth      Transp.cz 0.994226  0.985687     0.994226      0.985687
      Transp.sx      Transp.rz 0.988188  0.871561     0.988188      0.871561
      Transp.rz      Transp.cz 0.987606  0.859487     0.987606      0.859487
      Transp.rz       Transp.x 0.948153  0.729981     0.948153      0.729981
TranspiledDepth       Transp.x 0.918140  0.785723     0.918140      0.785723
      Transp.cz       Transp.x 0.906391  0.772172     0.906391      0.772172
```

Original VIF values:

```
       variable         VIF note
         Qubits         inf     
 Transp.measure         inf     
      Transp.sx 9271.619042     
      Transp.cz 7120.208062     
      Transp.rz  605.336564     
TranspiledDepth  596.601027     
       Transp.x   48.925112     
```

Reduction steps:

```
 step        removed                                                                           reason
    1 Transp.measure    Exact duplicate of Qubits; retained Qubits as the primary circuit-size metric
    2      Transp.cz High multicollinearity (VIF > 10); removed the most redundant high-VIF predictor
    3      Transp.sx High multicollinearity (VIF > 10); removed the most redundant high-VIF predictor
    4      Transp.rz High multicollinearity (VIF > 10); removed the most redundant high-VIF predictor
```

Reduced VIF values:

```
       variable      VIF note
       Transp.x 6.834483     
TranspiledDepth 6.821863     
         Qubits 1.075305     
```

High VIF values indicate that several metrics capture overlapping structural information. Removing a variable due to collinearity does not imply that it is conceptually irrelevant; it means that its independent statistical contribution cannot be reliably separated from related predictors in a non-penalized model.

## Hierarchical model comparison

Three fractional logit models were estimated:

1. M1: `Error ~ Backend + Name`
2. M2: `Error ~ Backend + Name + reduced independent variables`
3. M3: `Error ~ Backend + Name + reduced independent variables + interactions`

```
                           model        AIC  McFadden_R2     RMSE      MAE
                     M1_controls 502.409832     0.545067 0.050777 0.038841
M2_controls_plus_reduced_metrics 489.054585     0.563022 0.024620 0.016363
M3_controls_metrics_interactions 514.673592     0.563375 0.023828 0.015448
```

Hierarchical tests:

```
                                                          comparison   LR_stat  df_diff  p_value  delta_AIC  delta_RMSE  delta_MAE
                     M1_controls vs M2_controls_plus_reduced_metrics 19.355246      3.0 0.000231 -13.355246   -0.026157  -0.022478
M2_controls_plus_reduced_metrics vs M3_controls_metrics_interactions  0.380993     13.0 1.000000  25.619007   -0.000793  -0.000915
```

## Interpretation

The controls-only model has AIC 502.41, RMSE 0.0508, and MAE 0.0388. Adding the reduced independent variables improves the model to AIC 489.05, RMSE 0.0246, and MAE 0.0164. This indicates that circuit metrics provide additional explanatory information beyond backend and circuit type.

The interaction model has AIC 514.67, RMSE 0.0238, and MAE 0.0154. The reduced main-effects model is selected by AIC, suggesting that the added complexity of interactions is not necessary for the main interpretation.

## Conclusions

The original set of independent variables is highly redundant, so a reduced model is required for stable interpretation. The reduced metrics should be interpreted as representing the structural/transpiled profile of the circuit rather than isolated causal effects. The hierarchical comparison shows that both the experimental context (`Backend` and `Name`) and the circuit structure contribute to explaining `Error`.


