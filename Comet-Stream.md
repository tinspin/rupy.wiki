<font color='red'><b><i>NEW</i></b></font> [Fuse](https://github.com/tinspin/fuse) is an example of Comet Stream multiplayer with C++/Unity/HTML5 on rupy.

<font color='red'><b><i>NEW</i></b></font> [Aeon Alpha](http://aeonalpha.com) is an example of Comet Stream on rupy.

You can now [stream](http://rupy.se/talk.zip) messages over HTTP with rupy.

As RFC I supply this reference implementation.

**Termination is now \n for this text based implementation.**

The message energy price performance per second of the test included above:

<i>This table is biased on the fact that most energy is lost on idle CPUs.</i>

<table><thead><th>CPU(s)</th><th>load</th><th>M/s</th><th>watt</th><th>M/j</th><th>$</th><th>M/j/$</th><th>T*</th></thead><tbody>
<tr><td>3770S(4)</td><td>0%</td><td>13.000</td><td>20</td><td>650</td><td>500</td><td>1.3</td></tr>
<tr><td>4010U(2)</td><td>7.5%</td><td>9.000</td><td>10</td><td>900</td><td>400</td><td>2.25</td></tr>
<tr><td>D510MO(2)</td><td>50%</td><td>9.000</td><td>15</td><td>600</td><td>400</td><td>1.5</td></tr>
<tr><td>NEO(4)</td><td>150%</td><td>13.000</td><td>2</td><td><font color='red'><i>6.500</i></font></td><td>10</td><td><b>650</b></td><td>60C</td></tr>
<tr><td>ONE(4)</td><td>200%</td><td>13.000</td><td>2.5 </td><td><font color='red'><i>5.200</i></font></td><td>10</td><td>520</td><td>70C</td></tr>
<tr><td>RPi3(4)</td><td>130%</td><td>13.000</td><td>2 </td><td><font color='red'><i>6.500</i></font></td><td>50</td><td>130</td><td>60C</td></tr>
<tr><td>RPi2(4)</td><td>200%</td><td>6.500</td><td>1.5 </td><td><font color='red'><i>4.333</i></font></td><td>30</td><td>144.4</td></tr>
<tr><td>RPi1(1)</td><td>100%</td><td>1.000</td><td>2 </td><td>500</td><td>35</td><td>14.2</td></tr></tbody></table>

`*` With same small heatsink, no case.

You can try it quickly by going to this flash demo:

<blockquote>Flash: <a href='http://talk.rupy.se/stream.html'>stream</a> (see code below) (server is in Helsingborg, Sweden)</blockquote>

Or right-clicking these two links and opening them in different tabs/windows/devices (so you can see the stream in real-time):

<blockquote>HTTP | <a href='http://talk.rupy.se/pull?name=one'>one</a> | &lt; "hello" | <a href='http://talk.rupy.se/push?name=two&message=hello%3Cbr%3E'>two</a> | <font color='red'> - <del>Chrome doesn't render without a html tag now.</del> Now it does again.</font></blockquote>

<blockquote>event-stream | <a href='http://talk.rupy.se/event.html'>one</a> | &lt; "hello" | <a href='http://talk.rupy.se/push?name=two&message=hello%3Cbr%3E'>two</a> |</blockquote>

<blockquote>You will then send "hello" from <i>two</i> to <i>one</i>. <br>
Reloading <i>two</i> will resend the message.<br>
You can play around with more windows <br>
and <i>name=<a href='http://talk.rupy.se/pull?name=three'>three</a>&message=<a href='http://talk.rupy.se/push?name=four&message=hi%3Cbr%3E'>hi</a></i> values.</blockquote>

<blockquote>If it doesn't work, try later, somebody else might <br>
be trying it at the same time.</blockquote>

<blockquote>IE doesen't render until a certain amount is <br>
received, so hold down F5 in <i>two</i> for a while.</blockquote>

This code allows you to receive dynamic chunks with other languages: [C#](https://github.com/tinspin/fuse/blob/master/src/Fuse.cs) [C++](https://github.com/tinspin/fuse/blob/master/src/Fuse.cpp)