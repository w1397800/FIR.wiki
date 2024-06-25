<img src="https://github.com/w1397800/FIR/blob/master/experiment_results/Figure11(a).png" alt="Example Image" width="1000" height="600">
<img src="https://github.com/w1397800/FIR/blob/master/experiment_results/Figure11(b).png" alt="Example Image" width="1000" height="600">

# Warehouse: 128
| Engines/Recover Phase | Build Index | Redo/Undo | Load  | sum   |
|------------------------|-------------|-----------|-------|-------|
| FIR                    | 0.282       | 0.0423    | 0.075 | 0.3993|
| IMDB(checkpoint)       | 5.516       | 1.811     | 10.115| 17.442|
| Zen                    | 6.287       | 3.228     | 0.065 | 9.58  |
| WBL (NVM index)        | 0           | 0.857     | 0.082 | 0.939 |
| WBL(DRAM index)        | 6.231       | 0.282     | 0.088 | 6.601 |
| IACoW                  | 0.156       | 0.073     | 0.075 | 0.295 |

# Warehouse: 2048
| Engines/Recover Phase | Build Index | Redo/Undo | Load  | sum   |
|------------------------|-------------|-----------|-------|-------|
| FIR                    | 1.653       | 0.124     | 0.091 | 1.868 |
| Zen                    | 70.742      | 32.763    | 0.095 | 103.6 |
| WBL (NVM index)        | 0           | 0.815     | 0.098 | 0.913 |
| WBL(DRAM index)        | 68.528      | 0.828     | 0.101 | 69.457|
| IACoW                  | 1.038       | 2.569     | 0.102 | 3.694 |
