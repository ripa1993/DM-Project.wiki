# Notes: 
* Area 20 is full of zeros
* Area 100, prod.2 is fucked up

# Dataset splitting

`data_train <- filter(dataset_polimi, anno < 2016 | giorno_anno <= 130)`

`data_test <- filter(dataset_polimi, anno==2016 & giorno_anno >130)`

 * Option 2:
 train <- filter(dataset, data <= max(data) - prediction_length)
 test <- filter(dataset, data > max(data) - prediction_length)

# Single Random Forest model

`rfs_model <- ranger(rfs_train,
                       formula=vendite ~ key+ zona + area + sottoarea  + prod + giorno_settimana + giorno_mese + giorno_anno + settimana_anno + mese + anno + weekend + stagione + primo_del_mese + azienda_chiusa,
                       num.trees = n, importance="impurity", write.forest = T)
  `

## num.trees = 200
* Mean Squared Errors = 2.425329
* Mean Average Prediction Error = 1.084961
* Max Absolute Prediction Error = 15.00329

## num.trees = 400
* Mean Squared Errors = 2.339918
* Mean Average Prediction Error = 1.066836
* Max Absolute Prediction Error = 14.7032

# Multiple Random Forest models, one for each "key"
`  rfm_model <- ranger(rfm_train,
                      formula=vendite ~ prod + giorno_settimana + giorno_mese + giorno_anno + settimana_anno + mese + anno + weekend + stagione + primo_del_mese + azienda_chiusa,
                      num.trees = n, importance="impurity", write.forest = T)
`

## num.trees = 200
* Mean Squared Errors = 2.178116
* Mean Average Prediction Error = 1.008382
* Max Absolute Prediction Error = 14.32915

## num.trees = 400
* Mean Squared Errors = 2.152131
* Mean Average Prediction Error = 1.002731
* Max Absolute Prediction Error = 14.12313

# Single XGBOOST
`xg_train <- xgb.DMatrix(model.matrix(~zona + area + sottoarea + prod + giorno_mese + giorno_settimana + giorno_anno + mese + settimana_anno + anno + weekend + stagione + key + primo_del_mese, data=data_train),
                        label=data_train$vendite, missing=NA)`

## nrounds = 45
* Mean Squared Errors = 2.823726
* Mean Average Prediction Error = 1.22933
* Max Absolute Prediction Error = 15.02525

## nrounds = 90
* Mean Squared Errors = 2.4081314682658
* Mean Average Prediction Error = 1.09154139012098
* Max Absolute Prediction Error = 14.2136256694794

# Multi XGBOOST model, one per "key"
`xg_train <- xgb.DMatrix(model.matrix(~prod + giorno_mese + giorno_settimana + giorno_anno + mese + settimana_anno + anno + weekend + stagione + primo_del_mese, data=data_train),
                        label=data_train$vendite, missing=NA)`

## nrounds = 45
* Mean Squared Errors = 2.36691093523338
* Mean Average Prediction Error = 1.01909081825159
* Max Absolute Prediction Error = 14.4696068763733

## nrounds = 90
* Mean Squared Errors = 2.53062956172964
* Mean Average Prediction Error = 1.0515953262647
* Max Absolute Prediction Error = 14.5392968654633

# Sarima (2,1,2)(1,1,1)_7 + (0,0,0)(1,1,1)_6 + (0,0,0)(1,1,0)_5

## A model for each subarea.
## Optimization method: ML-CSS:
* Mean Squared Errors: 3.054125
* Mean Average Prediction Error = 0.3843503
* Max Absolute Prediction Error = 1.570341

### Sarima with exogen input, "fake" results:
       mse      mape  max_ape
 1.931159 0.3273186 1.527561

### Sarima (1,1,1)(1,1,1)_7 + (0,0,0)(1,1,1)_6 + (0,0,0)(1,1,0)_5
### Sarima with exogen input, (1,0,2)(2,2,5)_7, CSS:
 mse       median_se  mape       max_ape
 2.843816  8190.191   0.3805046  1.61683

## Optimization method: CSS:
* Mean Squared Errors: 3.121923

