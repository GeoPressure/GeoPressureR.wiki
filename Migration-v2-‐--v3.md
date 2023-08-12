This is a guide to migrate your code from GeoPressureR v2 to v3

## Guiding principles

- Name more general than SOI sensors: e.g., use `tag` instead of `pam`
- Focus the workflow on pressure sensor (but still allows for acceleration or light data)
- Update the notion of graph into State-Space Model notations (e.g. probability -> likelihood)
- More memory efficient (store minimum graph info) while minimizing computational expense of the "slow" functions
- Shorter workflow #69
- Ease of labeling #67
- Reproducibility and long-term storage with `param`.
- Use of S3 class object with print and plot generic function.

## Varibles and functions name changes

⚠️ See #55 for details on the functions named change

## Update your package



Script to convert label file
https://gist.github.com/Rafnuss/caffd26b01d87faee2783cea8fc0d4ac


