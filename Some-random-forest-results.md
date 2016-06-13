# Dataset splitting

`data_train <- filter(dataset_polimi, anno < 2016 | giorno_anno <= 130)`

`data_test <- filter(dataset_polimi, anno==2016 & giorno_anno >130)`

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