In v3.4.0, we introduced the `geopressuretemplate()` functions allowing to implement the GeoPressureR workflow. Read more about this in the GeoPressureManual.


Internally, there are no external changes to GeoPressureR code. However, we modify the structure of the `param` field (presents in both `tag` and `graph` and sometimes on its own. 

The significant change are therefore related to (1) `config.yml` file and any `Rdata` interim files.

You can upgrade a GeoPressureTemplate folder using the following functions: https://gist.github.com/Rafnuss/e7cdf02a6a123827b9de827ee3d880e6