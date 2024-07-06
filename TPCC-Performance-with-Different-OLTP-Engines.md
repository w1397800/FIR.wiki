<!DOCTYPE html>
<html lang="en">

<body>

<h2>Result Data and Image</h2>


<img src="https://github.com/w1397800/FIR/blob/master/experiment_results/Figure8a.png" alt="Example Image" width="600" height="400">

<img src="https://github.com/w1397800/FIR/blob/master/experiment_results/Figure8b.png" alt="Example Image" width="600" height="400">


<table border="1">
  <tr>
    <th>Engines/Thread No</th>
    <th>10</th>
    <th>20</th>
    <th>30</th>
    <th>40</th>
    <th>50</th>
    <th>60</th>
  </tr>
  <tr>
    <td>DRAM-DB(No Log)</td>
    <td>1204512</td>
    <td>1678795</td>
    <td>1879862</td>
    <td>2076573</td>
    <td>2031162</td>
    <td>1960758</td>
  </tr>
  <tr>
    <td>FIR</td>
    <td>1013469</td>
    <td>1410534</td>
    <td>1612385</td>
    <td>1710732</td>
    <td>1690894</td>
    <td>1686576</td>
  </tr>
  <tr>
    <td>Zen</td>
    <td>1020712</td>
    <td>1474830</td>
    <td>1670856</td>
    <td>1723346</td>
    <td>1700652</td>
    <td>1693427</td>
  </tr>
  <tr>
    <td>WBL (NVM Index)</td>
    <td>603236</td>
    <td>853263</td>
    <td>923415</td>
    <td>952751</td>
    <td>944791</td>
    <td>918852</td>
  </tr>
  <tr>
    <td>DRAM-DB(Log)</td>
    <td>726894</td>
    <td>1127682</td>
    <td>1228692</td>
    <td>1324350</td>
    <td>1283262</td>
    <td>1156230</td>
  </tr>
  <tr>
    <td>FIR(Full Checkpoint)</td>
    <td>909562</td>
    <td>1253240</td>
    <td>1400734</td>
    <td>1558602</td>
    <td>1518952</td>
    <td>1501239</td>
  </tr>
  <tr>
    <td>WBL(DRAM Index)</td>
    <td>883465</td>
    <td>1167481</td>
    <td>1307451</td>
    <td>1457782</td>
    <td>1426590</td>
    <td>1420690</td>
  </tr>
  <tr>
    <td>IACOW</td>
    <td>830538</td>
    <td>1101233</td>
    <td>1192314</td>
    <td>1327891</td>
    <td>1307043</td>
    <td>1311956</td>
  </tr>
</table>

<img src="https://github.com/w1397800/FIR/blob/master/experiment_results/Figure8c1.png" alt="Example Image" width="600" height="400">

<table border="1">
    <tr>
        <th></th>
        <th>DRAM-DB(No Log)</th>
        <th>FIR</th>
        <th>Zen</th>
        <th>WBL (NVM Idx)</th>
        <th>DRAM-DB(Log)</th>
        <th>FIR(Full Checkpoint)</th>
        <th>WBL(DRAM Inx)</th>
        <th>FIR(IACoW)</th>
    </tr>
    <tr>
        <th>avg</th>
        <td>43</td>
        <td>55</td>
        <td>56</td>
        <td>68</td>
        <td>80</td>
        <td>95</td>
        <td>62</td>
        <td>67</td>
    </tr>
    <tr>
        <th>95th</th>
        <td>52</td>
        <td>70</td>
        <td>68</td>
        <td>80</td>
        <td>111</td>
        <td>135</td>
        <td>78</td>
        <td>95</td>
    </tr>
    <tr>
        <th>99th</th>
        <td>63</td>
        <td>80</td>
        <td>78</td>
        <td>93</td>
        <td>123</td>
        <td>152</td>
        <td>90</td>
        <td>103</td>
    </tr>
    <tr>
        <th>avg</th>
        <td>8</td>
        <td>13</td>
        <td>14</td>
        <td>22</td>
        <td>30</td>
        <td>43</td>
        <td>19</td>
        <td>22</td>
    </tr>
    <tr>
        <th>95th</th>
        <td>11</td>
        <td>15</td>
        <td>16</td>
        <td>27</td>
        <td>42</td>
        <td>57</td>
        <td>25</td>
        <td>30</td>
    </tr>
    <tr>
        <th>99th</th>
        <td>15</td>
        <td>19</td>
        <td>18</td>
        <td>33</td>
        <td>50</td>
        <td>66</td>
        <td>33</td>
        <td>40</td>
    </tr>
</table>


</body>
</html>
