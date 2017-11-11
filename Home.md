<!DOCTYPE html>
<html>

   <head>
   </head>
	
   <body>
      <table border = "1">
         <tr>
            <th> </th>
            <th>Baseline LBDR</th>
            <th>LBDR - Separate Regions</th>
            <th>Extended LBDR (20 routing bits)</th>
            <th>Routing Table</th>
            <th>Routers with Bypass</th>
         </tr>
         <tr rowspan = "2">
            <td>Isolation Guarantee</td>
            <td>-</td>
            <td>+</td>
            <td>+</td>
            <td>+</td>
            <td>+</td>
         </tr>
         <tr>
            <td>Avg. Connectivity (in scenario)</td>
            <td>? Adaptive</td>
            <td>? Adaptive</td>
            <td>10.21 Adaptive</td>
            <td>-</td>
            <td>-</td>
         </tr>
         <tr>
            <td>Avg. Latency (clk cycles)</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
         </tr>
         <tr>
            <td>Avg. Throughput (Mb/s)</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
         </tr>
         <tr>
            <td>Scalability</td>
            <td>+</td>
            <td>+</td>
            <td>+</td>
            <td>-</td>
            <td>- (If using Routing Tables)</td>
         </tr>
         <tr>
            <td>Non-Minimal Path Support</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>+</td>
            <td>+</td>
         </tr>
         <tr>
            <td>Requires Routing Logic Modification</td>
            <td>Not Applicable</td>
            <td>NO</td>
            <td>YES</td>
            <td>NO</td>
            <td>YES (MUXes for Bypass)</td>
         </tr>
      </table>
   </body>
	
</html>