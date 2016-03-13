<font color='red'><b><i>NEW</i></b></font> [Fuse](https://github.com/tinspin/fuse) is an example of Comet Stream multiplayer with Unity/HTML5 on rupy.

<font color='red'><b><i>NEW</i></b></font> [Aeon Alpha](http://aeonalpha.com) is an example of Comet Stream on rupy.

You can now [stream](http://rupy.se/talk.zip) messages over HTTP with rupy.

As RFC I supply this reference implementation.

**Termination is now \n for this text based implementation.**

The message energy price performance per second of the test included above:

<i>This table is biased on the fact that most energy is lost on idle CPUs.</i>

<i>With the OPi 1, Intel is done on the server side, because the idle power of 1x 3770S can idle power 20x OPi 1; which can deliver >500.000 messages per second at the same 65W TDP, which the 3770S will never be able to match, not even with assembler. Now just imagine assembler on the ARM, Game Over.</i>

<i>Peak oil and Moore's violation can be helped with distributed low energy computing.</i>

<table><thead><th>CPU (cores)</th><th>load</th><th>m./s</th><th>watt</th><th>m./j</th><th>$</th><th>m./j/$</th><th>t.*</th></thead><tbody>
<tr><td>3770S (4)</td><td>0%</td><td>13.000</td><td>20</td><td>650</td><td>500</td><td>1.3</td></tr>
<tr><td>4010U (2)</td><td>7.5%</td><td>9.000</td><td>10</td><td>900</td><td>400</td><td>2.25</td></tr>
<tr><td>D510MO (2)</td><td>50%</td><td>9.000</td><td>15</td><td>600</td><td>400</td><td>1.5</td></tr>
<tr><td>OPi 1 (4)</td><td>200%</td><td>13.000</td><td>2.5 </td><td><font color='red'><i>5.200</i></font></td><td>10</td><td><b>520</b></td><td>70C</td></tr>
<tr><td>RPi 3 (4)</td><td>130%</td><td>13.000</td><td>2 </td><td><font color='red'><b><i>6.500</i></b></font></td><td>60</td><td>108.3</td><td>60C</td></tr>
<tr><td>RPi 2 (4)</td><td>200%</td><td>6.500</td><td>1.5 </td><td><font color='red'><i>4.333</i></font></td><td>30</td><td>216.6</td></tr>
<tr><td>RPi 1 (1)</td><td>100%</td><td>1.000</td><td>2 </td><td>500</td><td>35</td><td>14.2</td></tr></tbody></table>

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

This code allows you to receive dynamic chunks with C#:
```
//using UnityEngine; // policy
using System;
using System.Net;
using System.Net.Sockets;
using System.Collections.Generic;
using System.Threading;
using System.Text;

/* A real-time comet stream plugin for rupy.
 * For unity policy check, uncomment lines with: // policy
 * For usage scroll down to main() method.
 */
public class Stream {
	public string host = "talk.rupy.se";
	public int port = 80;
	
	private Queue<string> queue;
	private Socket pull, push;
	
	private class State {
		public Socket socket = null;
		public const int size = 32768;
		public byte[] data = new byte[size];
	}

	public Stream(String name) {
		queue = new Queue<string>();

		bool policy = true;
		
		//policy = Security.PrefetchSocketPolicy(host, port); // policy
		
		if(!policy)
			throw new Exception("Policy (" + host + ":" + port + ") failed.");

		IPAddress address = Dns.Resolve(host).AddressList[0];
		IPEndPoint remote = new IPEndPoint(address, port);
		
		push = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
		pull = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
		
		push.Connect(remote);
		pull.Connect(remote);
		
		String data = "GET /pull?name=" + name + " HTTP/1.1\r\n"
				    + "Host: " + host + "\r\n"
					+ "Head: less\r\n\r\n"; // enables TCP no delay
					
		pull.Send(Encoding.ASCII.GetBytes(data));
		
		State state = new State();
		state.socket = pull;
		
		pull.BeginReceive(state.data, 0, State.size, 0, new AsyncCallback(Callback), state);
	}
	
	public void Send(String message) {
		byte[] data = new byte[64];
		String text = "POST /push HTTP/1.1\r\n"
				    + "Host: " + host + "\r\n"
					+ "Head: less\r\n\r\n" // enables TCP no delay
					+ message;
		
		push.Send(Encoding.ASCII.GetBytes(text));
		push.Receive(data);
	}
	
	public string[] Receive() {
		lock(queue) {
			if(queue.Count > 0) {
				string[] messages = new string[queue.Count];
				
				for(int i = 0; i < messages.Length; i++) {
					messages[i] = queue.Dequeue();
				}
				
				return messages;
			}
		}
		
		return null;
	}
	
	private void Callback(IAsyncResult ar) {
		try {
			State state = (State) ar.AsyncState;
			int read = state.socket.EndReceive(ar);
			
			if(read > 0) {
				String text = Encoding.ASCII.GetString(state.data, 0, read);
				String[] split = text.Split(new string[] { "\r\n" }, StringSplitOptions.None);

				if(!split[0].StartsWith("HTTP")) {
					String[] messages = split[1].Split('\n');

					lock(queue) {
						for(int i = 0; i < messages.Length; i++) {
							if(messages[i].Length > 0) {
								queue.Enqueue(messages[i]);
							}
						}
					}
				}
				
				state.socket.BeginReceive(state.data, 0, State.size, 0, new AsyncCallback(Callback), state);
			}
		} catch (Exception e) {
			Console.WriteLine(e.ToString());
		}
	}
	
	// ------------- EXAMPLE USAGE -------------
	
	public static void Main() {
		Stream stream = new Stream("one");
		
		// this should be replaced with MonoBehaviour.Update
		Alpha alpha = new Alpha(stream);
		Thread thread = new Thread(new ThreadStart(alpha.Beta));
		thread.Start();
		
		for(int i = 0; i < 10; i++) {
			Thread.Sleep(2000);
			stream.Send("name=two&message=hello");
		}
	}
}

// this should be replaced with MonoBehaviour.Update

public class Alpha {
	private Stream stream;
	public Alpha(Stream stream) { this.stream = stream; }
	public void Beta() {
		while(true) {
			string[] received = stream.Receive();
			
			if(received != null) {
				for(int i = 0; i < received.Length; i++) {
					Console.WriteLine("Received: " + received[i] + ".");
				}
			}
		}
	}
};
```

This code allows you to receive dynamic chunks with flash:
```
﻿package {
	import flash.display.*;
	import flash.system.*;
	import flash.errors.*;
	import flash.events.*;
	import flash.utils.*;
	import flash.text.*;
	import flash.net.*;

	public class stream extends flash.display.MovieClip {
		var host = "talk.rupy.se";
		var port = 80;
		var pull, push; // sockets
		var id = 1;
		var output;
		var first = true;
		var length = 120;
		var sleep = 20;
		var start;
		
		public function stream() {
			output = new TextField();
			output.width = 400;
			output.height = 400;
			output.multiline = true;
			
			addChild(output);
			
			output.appendText("security...");

			pull = socket(pull_data, pull_connect);
		}

		function socket(data, connect):Socket {
			try {
				var socket = new Socket();
				socket.addEventListener(IOErrorEvent.IO_ERROR, error);
				socket.addEventListener(SecurityErrorEvent.SECURITY_ERROR, error);
				socket.addEventListener(ProgressEvent.SOCKET_DATA, data); 
				socket.addEventListener(Event.CONNECT, connect);
				socket.connect(host, port);
				return socket;
			} catch(error) {
				output.appendText(error + "\n");
			}
			
			return null;
		}

		function pull_connect(event) {
			output.appendText(" done \n");
			
			start = new Date().getTime();
			
			pull.writeUTFBytes("GET /pull?name=one HTTP/1.1\r\n");
			pull.writeUTFBytes("Host: " + host + "\r\n");
			pull.writeUTFBytes("Head: less\r\n"); // enables TCP no delay
			pull.writeUTFBytes("\r\n");
			pull.flush();
			
			push = socket(push_data, push_connect);
		}

		function push_connect(event) {
			//var timer = new Timer(sleep, length);
			//timer.addEventListener(TimerEvent.TIMER, tick);
			//timer.start();
			
			tick(null);
		}
		
		function tick(event) {
			push.writeUTFBytes("POST /push HTTP/1.1\r\n");
			push.writeUTFBytes("Host: " + host + "\r\n");
				
			if(first) {
				push.writeUTFBytes("Head: less\r\n"); // tells rupy to not send any headers
				first = false;
			}
				
			push.writeUTFBytes("\r\n");
			push.writeUTFBytes("name=two&message=" + id++);
			push.flush();
		}

		function push_data(event) {
			var message = push.readUTFBytes(event.bytesLoaded);
			//output.appendText(message + "\n"); // HTTP/1.1 200 OK
			if(id <= length) {
				tick(null);
			}
			else {
				var latency = int((new Date().getTime() - start) / length);
				output.appendText("avg. packet latency " + latency + " ms.\n");
				output.scrollV+=10000;
			}
		}
		
		/* here we need to split on \n 
		 * or binary fixed length
		 */
		function pull_data(event) {
			var message = pull.readUTFBytes(event.bytesLoaded);
			var array = message.split("\r\n");
			for(var i = 1; i < array.length; i += 2) {
				output.appendText(array[i]);
				output.scrollV+=10000;
			}
		}

		function error(event) {
			output.appendText(event + "\n");
		}
	}
}
```
Tutorial:<br>
<ul><li>Create 2 new files:<br>
<ol><li><i>ActionScript</i> - Paste the code above into it and save it as stream.as.<br>
</li><li><i>Flash (AS 3.0)</i> - Edit the Class to 'stream' in the PROPERTIES PUBLISH pane on the right, save in the same folder.<br>
</li></ol></li><li>Then run Control -> Test Movie (Ctrl+Enter).