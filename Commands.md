Here is a list of all the current commands; if you see anything missing please let me know. It should also be noted that if you're not happy with these subcommands and their aliases you can remap all of them in config.yml

**`/ticket` can be substituted with `/ti` and `/tickets` can be substituted with `/tis`**

***

### `/ticket` (player) commands
<table>
  <tr>
    <th>Subcommand</th>
    <th>Alias</th>
    <th>Permission</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>create &lt;Message&gt;</td>
    <td>c</td>
    <td>tickets.user.create</td>
    <td>create a ticket with the supplied message</td>
  </tr>
  <tr>
    <td>update &lt;Index&gt; &lt;Message&gt;</td>
    <td>u</td>
    <td>tickets.user.update</td>
    <td>update the ticket at index with the supplied message</td>
  </tr>
  <tr>
    <td>close &lt;Index&gt;</td>
    <td>cl</td>
    <td>tickets.user.close</td>
    <td>close the ticket at the supplied index</td>
  </tr>
  <tr>
    <td>show &lt;Index&gt;</td>
    <td>s</td>
    <td>tickets.user.show</td>
    <td>show the ticket at the supplied index</td>
  </tr>
  <tr>
    <td>list &lt;Status&gt;</td>
    <td>l</td>
    <td>tickets.user.status</td>
    <td>lists all your current tickets with the ability to filter to a specific ticket status</td>
  </tr>
  <tr>
    <td>log &lt;Index&gt;</td>
    <td>N/A</td>
    <td>tickets.user.log</td>
    <td>show all updates and changes of the ticket at the supplied index</td>
  </tr>
</table>

***

### `/tickets` (staff) commands
<table>
  <tr>
    <th>Subcommand</th>
    <th>Alias</th>
    <th>Permission</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>show &lt;Player&gt; [Index]</td>
    <td>s</td>
    <td>tickets.staff.show</td>
    <td>show the most recent ticket by the provided player or a specific ticket at the optional index</td>
  </tr>
  <tr>
    <td>pick &lt;Player&gt; [Index]</td>
    <td>p</td>
    <td>tickets.staff.pick</td>
    <td>pick the most recent ticket by the provided player or a specific ticket at the optional index</td>
  </tr>
  <tr>
    <td>assign &lt;Staff&gt; &lt;Player&gt; [Index]</td>
    <td>a</td>
    <td>tickets.staff.assign</td>
    <td>assign the most recent ticket by the provided player or a specific ticket at the optional index to the targetted staff member</td>
  </tr>
  <tr>
    <td>done &lt;Player&gt; [Index]</td>
    <td>d</td>
    <td>tickets.staff.done</td>
    <td>done-mark the most recent ticket by the provided player or a specific ticket at the optional index</td>
  </tr>
  <tr>
    <td>yield &lt;Player&gt; [Index]</td>
    <td>y</td>
    <td>tickets.staff.yield</td>
    <td>yields the most recent ticket by the provided player or a specific ticket at the optional index</td>
  </tr>
  <tr>
    <td>note &lt;Player&gt; &lt;Index&gt; &lt;Message&gt;</td>
    <td>n</td>
    <td>tickets.staff.note</td>
    <td>adds a note to a players ticket</td>
  </tr>
  <tr>
    <td>reopen &lt;Player&gt; [Index]</td>
    <td>ro</td>
    <td>tickets.staff.reopen</td>
    <td>reopens the most recent ticket by the provided player or a specific ticket at the optional index</td>
  </tr>
  <tr>
    <td>teleport &lt;Player&gt; [Index]</td>
    <td>tp</td>
    <td>tickets.staff.teleport</td>
    <td>teleports send to the creation location of the most recent ticket by the provided player or a specific ticket at the optional index</td>
  </tr>
  <tr>
    <td>log &lt;Player&gt; [Index]</td>
    <td>N/A</td>
    <td>tickets.staff.log</td>
    <td>show all updates and changes of the most recent ticket from the supplied player or at the opional index</td>
  </tr>
   <tr>
    <td>list [Player] [Status]</td>
    <td>l</td>
    <td>tickets.staff.list</td>
    <td>lists all your current tickets with the ability to filter to a specific ticket status and player</td>
  </tr>
   <tr>
    <td>status [Player]</td>
    <td>N/A</td>
    <td>tickets.staff.list</td>
    <td>view amount the tickets that are in, optionally filtered to a person</td>
  </tr>
</table>

*** 

### `/puretickets` (per player configuration) commands
<table>
  <tr>
    <th>Subcommand</th>
    <th>Permission</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>info</td>
    <td>N/A</td>
    <td>view the version number</td>
  </tr>
  <tr>
    <td>settings [Setting] [Value]</td>
    <td>tickets.user.settings</td>
    <td>configures a setting to be on or off for the sender</td>
  </tr>
  <tr>
    <td>reload</td>
    <td>tickets.staff.reload</td>
    <td>reloads the plugin</td>
  </tr>
</table>