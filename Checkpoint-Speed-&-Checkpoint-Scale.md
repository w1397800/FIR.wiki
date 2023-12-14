# Checkpoint Speed
<img src="https://github.com/w1397800/FIR/blob/master/experiment_results/Figure12a.png" alt="Example Image" width="500" height="350">
<table>
  <tr>
    <th>Engines/ZipF</th>
    <th>0</th>
    <th>0.1</th>
    <th>0.2</th>
    <th>0.3</th>
    <th>0.4</th>
    <th>0.5</th>
    <th>0.6</th>
    <th>0.7</th>
  </tr>
  <tr>
    <td>Full</td>
    <td>5.575</td>
    <td>5.629</td>
    <td>5.658</td>
    <td>5.721</td>
    <td>5.777</td>
    <td>5.812</td>
    <td>5.852</td>
    <td>5.928</td>
  </tr>
  <tr>
    <td>Incremental</td>
    <td>8.651</td>
    <td>8.761</td>
    <td>8.458</td>
    <td>8.384</td>
    <td>8.236</td>
    <td>7.863</td>
    <td>7.329</td>
    <td>6.558</td>
  </tr>
  <tr>
    <td>Cost Model</td>
    <td>5.715</td>
    <td>5.811</td>
    <td>5.795</td>
    <td>5.554</td>
    <td>5.934</td>
    <td>6.016</td>
    <td>5.923</td>
    <td>6.111</td>
  </tr>
</table>
# Checkpoint Scale
<img src="https://github.com/w1397800/FIR/blob/master/experiment_results/Figure12b.png" alt="Example Image" width="500" height="350">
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
</table>