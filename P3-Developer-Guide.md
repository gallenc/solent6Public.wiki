# Project Plan

<table>
<tr>
<th>Task ID</td>
<th>Description</td>
<th>Status</td>
<th>Task Owner</td>
</tr>

<tr>
<td colspan="4">Sprint1</td>
</tr>

<tr>
<td>1</td>
<td>Create System Design</td>
<td color="green">Done</td>
<td>James</td>
</tr>

<tr>
<td>2</td>
<td>Create Project Plan</td>
<td color="green">Done</td>
<td>All</td>
</tr>

<tr>
<td>3</td>
<td>Create Presentation</td>
<td color="green">Done</td>
<td>All</td>
</tr>

<tr>
<td>4</td>
<td>Initial Research</td>
<td color="green">Done</td>
<td>All</td>
</tr>

<tr>
<td>5</td>
<td>Creating Wiki</td>
<td color="green">Done</td>
<td>Raimund</td>
</tr>

<tr>
<td colspan="4">Sprint2</td>
</tr>

<tr>
<td>6</td>
<td>Send Messages to a JMS Queue</td>
<td color="green">Done</td>
<td>Aaron</td>
</tr>

<tr>
<td>7</td>
<td>Rx Messages From a JMS Queue</td>
<td color="green">Done</td>
<td>Aaron</td>
</tr>

<tr>
<td>8</td>
<td>Create Test Plan</td>
<td color="orange">In Progress</td>
<td>James</td>
</tr>

<tr>
<td>9</td>
<td>Create Unit Tests</td>
<td color="orange">In Progress</td>
<td>Aaron</td>
</tr>

<tr>
<td>10</td>
<td>Finalise Project Plan</td>
<td color="orange">In Progress</td>
<td>All</td>
</tr>

<tr>
<td>11</td>
<td>Create CSV Reader Class</td>
<td color="green">Done</td>
<td>James</td>
</tr>

<tr>
<td>12</td>
<td>Create CSV Reader Unit Tests</td>
<td color="orange">In Progress</td>
<td>James</td>
</tr>

<tr>
<td>13</td>
<td>Add Wiki</td>
<td color="green">Done</td>
<td>Raimund</td>
</tr>

<tr>
<td colspan="4">Sprint3</td>
</tr>

<tr>
<td>14</td>
<td>Execute Test Plan</td>
<td color="red">To Do</td>
<td>-</td>
</tr>

<tr>
<td>15</td>
<td>Finalise Documentation</td>
<td color="red">To Do</td>
<td>-</td>
</tr>

<tr>
<td>16</td>
<td>Integrate System</td>
<td color="red">To Do</td>
<td>-</td>
</tr>

<tr>
<td>17</td>
<td>Add Wiki</td>
<td color="orange">In Progress</td>
<td>Raimund</td>
</tr>
</table>

# Functional and non-functional feature requirements
<table>
<tr>
<th>Functional</th>
<th>Non-Functional</th>
</tr>

<tr>
<td>
<li>Receive JMS message string and parse JSON
<li>Count time between entrance and departure
<li>Calculate charge 
<li>Do not need permanent storage, send full journey details to jms queue. (P6 will handle this)
<li>Store list of cars on motorway 
<li>Store current charge shcedule and rate 
<li>API To update charge schedule 
<li>Store historic schedules and rates
</td>
<td>
<li>Current Charge shcedule can be stored in memory - h2 
<li>Current list of cars can be stored in memory database - h2
<li>Charge shcedule should be loaded from file on system startup
<li>Charge schedule should save to file on system shutdown
<li>Charge schedule should update in memory via api call 
</td>
</tr>
</table>

# Test requirements
<table>
<tr>
<th>case</th>
<th>expected outcome</th>
</tr>

<tr>
<td>C1 - car entries and exits</td>
<td>Calculate time between entry and exit</td>
</tr>

<tr>
<td>C2 - car entries in but not exits</td>
<td>Missing car</td>
</tr>

<tr>
<td>C3 - car exits but never entered</td>
<td>Unauthorized car</td>
</tr>

<tr>
<td>C4 - car enters twice</td>
<td>Exception</td>
</tr>

<tr>
<td>C5 - car exits twice</td>
<td>Exception</td>
</tr>

<tr>
<td>C6 - car exceeds pay zone</td>
<td>Service calculates correct Price</td>
</tr>
</table>

# Structure
![](https://github.com/gallenc/solent6Public/blob/main/teamFolders/team3/Documentation/imgpsh_mobile_save.jpg)

# UML Diagram
![](https://github.com/gallenc/solent6Public/blob/devel/teamFolders/team3/Documentation/UML.png)

# System FlowChart
![](https://github.com/gallenc/solent6Public/blob/devel/teamFolders/team3/Documentation/SystemFlowchart.png)