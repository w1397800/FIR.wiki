<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Performance Data</title>
  <style>
    table {
      border-collapse: collapse;
      width: 100%;
    }

    th, td {
      border: 1px solid #dddddd;
      text-align: center;
      padding: 8px;
    }

    th {
      background-color: #f2f2f2;
    }
  </style>
</head>
<body>

<h2>Performance Data</h2>

<table>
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
    <td>1.204512</td>
    <td>1.678795</td>
    <td>1.879862</td>
    <td>2.076573</td>
    <td>2.031162</td>
    <td>1.960758</td>
  </tr>
  <tr>
    <td>FIR</td>
    <td>1.013469</td>
    <td>1.410534</td>
    <td>1.612385</td>
    <td>1.710732</td>
    <td>1.690894</td>
    <td>1.686576</td>
  </tr>
  <tr>
    <td>Zen</td>
    <td>1.020712</td>
    <td>1.47483</td>
    <td>1.670856</td>
    <td>1.723346</td>
    <td>1.700652</td>
    <td>1.693427</td>
  </tr>
  <tr>
    <td>WBL (NVM Index)</td>
    <td>0.603236</td>
    <td>0.853263</td>
    <td>0.923415</td>
    <td>0.952751</td>
    <td>0.944791</td>
    <td>0.918852</td>
  </tr>
  <tr>
    <td>DRAM-DB(Log)</td>
    <td>0.726894</td>
    <td>1.127682</td>
    <td>1.228692</td>
    <td>1.32435</td>
    <td>1.283262</td>
    <td>1.15623</td>
  </tr>
  <tr>
    <td>FIR(Full Checkpoint)</td>
    <td>0.909562</td>
    <td>1.25324</td>
    <td>1.400734</td>
    <td>1.558602</td>
    <td>1.518952</td>
    <td>1.501239</td>
  </tr>
  <tr>
    <td>WBL(DRAM Index)</td>
    <td>0.883465</td>
    <td>1.167481</td>
    <td>1.307451</td>
    <td>1.457782</td>
    <td>1.42659</td>
    <td>1.42069</td>
  </tr>
</table>

</body>
</html>
