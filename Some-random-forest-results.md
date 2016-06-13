# Dataset splitting

`data_train <- filter(dataset_polimi, anno < 2016 | giorno_anno <= 130)`

`data_test <- filter(dataset_polimi, anno==2016 & giorno_anno >130)`

# Single Random Forest model

`rfs_model <- ranger(rfs_train,
                       formula=vendite ~ key+ zona + area + sottoarea  + prod + giorno_settimana + giorno_mese + giorno_anno + settimana_anno + mese + anno + weekend + stagione + primo_del_mese + azienda_chiusa,
                       num.trees = n, importance="impurity", write.forest = T)
  `

## num.trees = 200
* Sum of Squared Errors = 2.425329
* Mean Average Prediction Error = 1.084961
* Max Absolute Prediction Error = 15.00329

## num.trees = 400
* Sum of Squared Errors = 2.339918
* Mean Average Prediction Error = 1.066836
* Max Absolute Prediction Error = 14.7032

# Multiple Random Forest models, one for each "key"
`  rfm_model <- ranger(rfm_train,
                      formula=vendite ~ prod + giorno_settimana + giorno_mese + giorno_anno + settimana_anno + mese + anno + weekend + stagione + primo_del_mese,
                      num.trees = n, importance="impurity", write.forest = T)
`

## num.trees = 200
* Sum of Squared Errors = 2.188546
* Mean Average Prediction Error = 1.010046
* Max Absolute Prediction Error = 14.14896

## num.trees = 400
* Sum of Squared Errors = 2.187288
* Mean Average Prediction Error = 1.01425
* Max Absolute Prediction Error = 13.99973