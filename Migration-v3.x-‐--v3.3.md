In v3.3.1, we introduced the `geopressuretemplate()` functions allowing to implement the GeoPressureR workflow. Read more about this in the [GeoPressureManual](https://raphaelnussbaumer.com/GeoPressureManual/geopressuretemplate-workflow.html).

You won't need to change anything in your GeoPressureR code. However, we modify the structure of the `param` field (presents in both `tag` and `graph`, which means that `tag` objects saved (typically in `data/interim/` won't work anymore. 

You can upgrade a GeoPressureTemplate folder using the [function provided in this gist](https://gist.github.com/Rafnuss/e7cdf02a6a123827b9de827ee3d880e6). To update to v3.3.1, you will need to change (1) `config.yml` file and any `Rdata` interim files.
