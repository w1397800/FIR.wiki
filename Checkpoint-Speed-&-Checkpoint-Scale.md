# Checkpoint Speed
<img src="https://github.com/w1397800/FIR/blob/master/experiment_results/Figure13a.png" alt="Example Image" width="500" height="350">

| Engines/ZipF | 0    | 0.1  | 0.2  | 0.3  | 0.4  | 0.5  | 0.6  | 0.7  | 0.8  | 0.9  |
|--------------|------|------|------|------|------|------|------|------|------|------|
| Full         | 5.575| 5.629| 5.658| 5.721| 5.777| 5.812| 5.852| 5.928| 5.951| 6.131|
| Incremental  | 8.651| 8.761| 8.458| 8.384| 8.236| 7.863| 7.329| 6.558| 5.58 | 3.656|
| Cost Model   | 5.715| 5.811| 5.795| 5.554| 5.934| 6.016| 5.923| 6.111| 5.681| 3.791|
| Cost Model   | 5.715| 5.811| 5.795| 5.554| 5.934| 6.016| 5.923| 6.111| 5.681| 3.791|
| IACoW	       | 10.517|10.672| 10.524| 10.423| 10.558| 10.597| 10.336| 10.382| 10.480| 10.568|

# Checkpoint Scale
<img src="https://github.com/w1397800/FIR/blob/master/experiment_results/Figure13b.png" alt="Example Image" width="500" height="350">
<table>
  <tr>
    <th>Engines/Tpcc Warehouse</th>
    <th>100</th>
    <th>1000</th>
    <th>2000</th>
  </tr>
  <tr>
    <td>Full</td>
    <td>0.795898438</td>
    <td>8.048828125</td>
    <td>16.89550781</td>
  </tr>
  <tr>
    <td>Incremental</td>
    <td>0.48046875</td>
    <td>4.715820313</td>
    <td>9.2890625</td>
  </tr>
  <tr>
    <td>Cost Model</td>
    <td>0.498046875</td>
    <td>4.833984375</td>
    <td>9.487304688</td>
  </tr>
  <tr>
    <td>IACoW</td>
    <td>1.2503547456</td>
    <td>12.312436210069</td>
    <td>23.293475872389</td>
  </tr>
</table>