Migration from GeoPressureR v2 to v3

## Guiding principles

- Name more general than SOI sensors
- Focus on pressure geolocation (but allow for any likelihood map)
- Update graph into State-Space Model notations (e.g. probability -> likelihood)
- More memory efficient (store minimum graph info) while minimizing computational expense of the "slow" functions
- Shorter workflow #69
- Ease of labeling #67
- Reproducibility and long-term storage.

## Varibles and functions changes

See #55
