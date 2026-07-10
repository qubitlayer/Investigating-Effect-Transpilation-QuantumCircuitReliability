# Fractional logit analysis for Rotation(2).xlsx

## Data and variables

Sheet used: `PARA CORAL`.
Rows used after removing incomplete cases: 1320.

- Dependent variable: `Error`
- Control variables: `Backend`, `Name`
- Original independent variables: Qubits, TranspiledDepth, Transp.rz, Transp.sx, Transp.measure
- Reduced independent variables: Qubits

Because `Error` is bounded in [0,1] and may include boundary values, fractional logit regression was used.

## Descriptive results

`Error` mean = 0.1296; standard deviation = 0.0319; minimum = 0.0711; maximum = 0.2277.

## Collinearity diagnosis

Top correlations among independent variables:

```
           var1            var2  pearson  spearman  abs_pearson  abs_spearman
         Qubits  Transp.measure 1.000000  1.000000     1.000000      1.000000
         Qubits       Transp.sx 0.995768  0.995760     0.995768      0.995760
      Transp.sx  Transp.measure 0.995768  0.995760     0.995768      0.995760
      Transp.rz       Transp.sx 0.988989  0.989194     0.988989      0.989194
         Qubits       Transp.rz 0.985279  0.984911     0.985279      0.984911
      Transp.rz  Transp.measure 0.985279  0.984911     0.985279      0.984911
         Qubits TranspiledDepth      NaN       NaN          NaN           NaN
TranspiledDepth       Transp.rz      NaN       NaN          NaN           NaN
TranspiledDepth       Transp.sx      NaN       NaN          NaN           NaN
TranspiledDepth  Transp.measure      NaN       NaN          NaN           NaN
```

Original VIF values:

```
       variable        VIF     note
TranspiledDepth        inf constant
         Qubits        inf      NaN
 Transp.measure        inf      NaN
      Transp.sx 126.330503      NaN
      Transp.rz   5.885099      NaN
```

Reduction steps:

```
 step         removed                                                                       reason
    1 TranspiledDepth                           Constant variable; no variability to explain Error
    2  Transp.measure    Exact duplicate of Qubits; retained Qubits as primary circuit-size metric
    3       Transp.sx High multicollinearity (VIF > 10); removed most redundant high-VIF predictor
    4       Transp.rz High multicollinearity (VIF > 10); removed most redundant high-VIF predictor
```

Reduced VIF values:

```
variable  VIF  note
  Qubits  1.0   NaN
```

## Hierarchical model comparison

```
                           model         AIC  McFadden_R2     RMSE      MAE
                     M1_controls 1144.639063     0.007378 0.019323 0.015772
M2_controls_plus_reduced_metrics 1144.639091     0.007378 0.019324 0.015772
M3_controls_metrics_interactions 1146.556324     0.007459 0.019037 0.015632
```

Hierarchical tests:

```
                                                          comparison   LR_stat  df_diff  p_value  delta_AIC    delta_RMSE     delta_MAE
                     M1_controls vs M2_controls_plus_reduced_metrics -0.000028        0      NaN   0.000028  3.611020e-07  2.721510e-07
M2_controls_plus_reduced_metrics vs M3_controls_metrics_interactions  0.082768        1 0.773581   1.917232 -2.870038e-04 -1.405357e-04
```

## Interpretation

The controls-only model has AIC 1144.64, RMSE 0.0193, and MAE 0.0158. Adding the reduced independent variables changes the model to AIC 1144.64, RMSE 0.0193, and MAE 0.0158. The interaction model has AIC 1146.56, RMSE 0.0190, and MAE 0.0156. The model selected by AIC is `M1_controls`.

## Conclusions

The original independent variables present substantial redundancy, so a reduced model is required for stable interpretation. The retained variables should be interpreted as representing the structural/transpiled profile of the circuit rather than isolated causal effects.


