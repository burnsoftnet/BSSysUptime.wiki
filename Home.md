Welcome to the BSSysUptime wiki!

The BurnSoft System Uptime Tool ( BSSysUptime ) is a simple console application used to calculate the uptime of the local machine or a remote machine.  It’s a simple application that uses the Windows Performance counters to get the uptime of the machine.

<table>
<tr>
<th>Switch</th>
<th>Description</th>
</tr>
<tr>
<td>/host=[machine]</td>
<td>Optional is you want to check a remote machine, otherwise it will look at local.</td>
</tr>
<tr>
<td>/copy</td>
<td>Copy the uptime results to clipboard</td>
</tr>
<tr>
<td>/only</td>
<td>Only display on the console, if not selected then it will display anyways</td>
</tr>
<tr>
<td>/nodisplay</td>
<td>Write nothing to the console</td>
</tr>
<tr>
<td>/noevent</td>
<td>Don’t write to the NT Event Log</td>
</tr>
<tr>
<td>/help or /?</td>
<td>Display help and app version</td>
</tr>
</table>