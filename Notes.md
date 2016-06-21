    subarea_20_p1 <- filter(dataset_polimi, Sottoarea == "Sottoarea_20", Categoria_prodotto == "Prodotto_1")

    subarea_20_p2 <- filter(dataset_polimi, Sottoarea == "Sottoarea_20", Categoria_prodotto == "Prodotto_2")

* Are these two time series white noise (or deterministic signals)?
Null hypothesis: the signal is made of independent observations.
Low p-value -> we can safely reject the null hypothesis

       Box.test(subarea_20_p1$Vendite)

* X-squared = 0.057371, df = 1, p-value = 0.8107

       Box.test(subarea_20_p2$Vendite)

* X-squared = 0.0046295, df = 1, p-value = 0.9458

#### Just for comparison:

    Box.test(rnorm(nrow(subarea_20_p1)))

* X-squared = 0.96952, df = 1, p-value = 0.3248

    Box.test(filter(dataset_polimi, Sottoarea == "Sottoarea_22", Categoria_prodotto == "Prodotto_1")$Vendite)

* X-squared = 88.688, df = 1, p-value < 2.2e-16

Box.test(filter(dataset_polimi, Sottoarea == "Sottoarea_22", Categoria_prodotto == "Prodotto_1")$Vendite)

####X-squared = 88.688, df = 1, p-value < 2.2e-16