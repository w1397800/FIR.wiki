<img src="https://github.com/w1397800/FIR/blob/master/experiment_results/Figure11.png" alt="Example Image" width="800" height="350">

# Warehouse: 128
| Engines/Recover Phase | Build Index | Redo/Undo | Load  | sum   |
|------------------------|-------------|-----------|-------|-------|
| FIR                    | 0.245       | 0         | 0.081 | 0.326 |
| IMDB(checkpoint)       | 5.231       | 0         | 10.15 | 15.381|
| Zen                    | 6.188       | 0         | 0.075 | 6.263 |
| WBL (NVM index)        | 0           | 0         | 0.092 | 0.092 |
| WBL(DRAM index)        | 6.195       | 0         | 0.11  | 6.305 |
# Warehouse: 2048
| Engines/Recover Phase | Build Index | Redo/Undo | Load  | sum   |
|------------------------|-------------|-----------|-------|-------|
| FIR                    | 1.46        | 0         | 0.094 | 1.554 |
| Zen                    | 68.812      | 0         | 0.093 | 68.905|
| WBL (NVM index)        | 0           | 0         | 0.123 | 0.123 |
| WBL(DRAM index)        | 58.915      | 0         | 0.134 | 59.049|
