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

<img src="https://github.com/w1397800/FIR/blob/master/experiment_results/Figure8c.png" alt="Example Image" width="600" height="400">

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
        <td>31</td>
        <td>140</td>
        <td>82</td>
        <td>59</td>
        <td>125</td>
        <td>96</td>
        <td>93</td>
        <td>145</td>
    </tr>
    <tr>
        <th>95th</th>
        <td>141</td>
        <td>138</td>
        <td>138</td>
        <td>141</td>
        <td>77</td>
        <td>93</td>
        <td>154</td>
        <td>71</td>
    </tr>
    <tr>
        <th>99th</th>
        <td>44</td>
        <td>138</td>
        <td>150</td>
        <td>69</td>
        <td>98</td>
        <td>35</td>
        <td>97</td>
        <td>63</td>
    </tr>
    <tr>
        <th>avg</th>
        <td>162</td>
        <td>35</td>
        <td>104</td>
        <td>92</td>
        <td>184</td>
        <td>122</td>
        <td>43</td>
        <td>147</td>
    </tr>
    <tr>
        <th>95th</th>
        <td>105</td>
        <td>93</td>
        <td>199</td>
        <td>65</td>
        <td>59</td>
        <td>119</td>
        <td>195</td>
        <td>97</td>
    </tr>
    <tr>
        <th>99th</th>
        <td>154</td>
        <td>155</td>
        <td>118</td>
        <td>87</td>
        <td>179</td>
        <td>81</td>
        <td>140</td>
        <td>34</td>
    </tr>
</table>

</body>
</html>
