![](https://pbs.twimg.com/media/CMyiLuKUwAA6l-V.jpg)

_This is simply a living method for DIY programmers aimed at eliminating latency in production._

"Your software should be agile, not your process. Your process should be "disturb as little as possible".
Either you code or you get out of the way and take responsibility for the people that code by slowing them down just enough to trust them."

### 1. Guide ###

  1. **µSOA<sup>1</sup>**: _One developer per microservice.**<sup>2</sup>**_ HTTP is the only interface between _everything_.
  1. **Agile**: You need to be able to hot-deploy _everywhere_ because you'll want to work with others remotely at high iteration speeds.
  1. **Architecture**: The developer is completely free to choose any software (languages, tools, persistence etc.) of the service.
  1. **Turnaround**: Maximum build & deploy time on _live_ is how long it takes for you to switch to the test client. (1-2 seconds)
  1. **Ownership**: The developer owns and is responsible for the service _everywhere_ at all times.
  1. **Errors**: Should be pushed from each live client to the service developers smart watch in realtime.
  1. **TDD**: Test only what makes development slip due to complexity.

### 2. Manage ###

  1. The data -producer, -consumer and developer trio have 1 minute per person remote**<sup>3</sup>** daily yester/morrow meetings.
  1. No other mandatory scheduled meetings.
  1. You should be able to work from home.
  1. If you finish quicker than expected, you own that remaining time.
  1. No documentation. _Automatic_ [API](http://sprout.rupy.se/api).

### 3. Store ###

  1. If [persistence](https://github.com/tinspin/rupy/wiki/Storage) can be a file, make it a file.
  1. If you need:
    * Index;
      * Text: use the file system.
      * Number: use memory. //TODO: Build number index for ROOT.
    * Relations; use a file- ([link](http://root.rupy.se/link)) or folder- ([meta](http://root.rupy.se/meta)) graph.
    * Full word search; [link](http://root.rupy.se/node/data/word/four)! //TODO: Make file index editable for ROOT.
  1. Your persistence should use HTTP.
  1. Synchronization of unique ids between services is either random, local or remote:
    * Random means you have large enough unique ids for collisions to be infinitely rare:
      This is _**decentralized**_.
    * Local means your service owns and distributes it's unique ids:
      This is _**distributed**_, the other services will have to store id origin.
    * Remote means your service gets the unique id from another service:
      This is _**centralized**_, allows for one unique id across a larger network of services.

### 4. Develop ###

  1. Each module describes it's own use: f.ex. if you browse to [/login](http://sprout.rupy.se/login) you should be able to login! ([model](http://rupy.se/sprout/se/rupy/sprout/Node.html), [view](https://github.com/tinspin/sprout/blob/master/res/jar/login.html) and [controller](https://github.com/tinspin/sprout/blob/master/src/se/rupy/sprout/User.java#L207))
  1. Use NIO async for:
    * Server [response](https://github.com/tinspin/rupy/wiki/Async-Response); if you have high iowait or realtime services.
    * Client [requests](https://github.com/tinspin/rupy/blob/master/src/se/rupy/http/Async.java); if you can concurrently build the response to reduce latency.
    * For top performance and speed [FUSE](https://github.com/tinspin/rupy/wiki/Fuse) both.
  1. Use the same development keyboard and OS everywhere.
  1. Use JavaScript for modularity, over; chunked body response, CORS-XHR or even XSS (careful with the cookies though).
  1. Use SVG, they work in every browser now!


### 5. Host ###

  1. Two subdomains per service, virtually hosted and distributed.
    * If you have more than _test_ and _live_ you are over engineering.
    * On same machines if project is new or only one developer.
    * Port 80 only.
  1. All services for one developer should run on many machines (for redundancy, scaling, backup) and call each other vertically (localhost).
  1. Sand-boxing is better than virtualization (share memory and CPU).
  1. All completely async, do not use legacy sync databases like MySQL, Oracle or Postgres.
  1. Increase socket memory if you [serve large files](https://github.com/tinspin/rupy/wiki/Large-Files).
  1. If it makes economical sense to use Akamai your software is probably bad.
  1. DNS Roundrobin across backbones allows for 100% uptime. But this requires a new kind of real-time distributed [persistence](https://github.com/tinspin/rupy/wiki/Storage).
  1. Install, configure, [monitor](http://monitor.rupy.se) and notify yourself; even the hardcore [stuff](http://one.rupy.se/panel).
  1. AWS is "stable" but very expensive, the credit system is frustrating and the position of the regions are bad. I now use Google Cloud: <a href="http://host.binarytask.com">host.binarytask.com</a>

### 6. Controversial ###

  1. I would stay away from HTTPS and websockets. I could argue why, but it would be a waste of time. Instead I present the solutions I built that replaces them: I hash the password with a one-time salt (<a href="https://datatracker.ietf.org/doc/html/rfc2289">RFC2289</a>) in the <a href="https://github.com/tinspin/rupy/blob/master/src/se/rupy/http/User.java">client</a> and I use simple HTTP <a href="https://github.com/tinspin/fuse/blob/master/res/play.html">comet-stream</a> for real-time data.

**<sup>1</sup>** Micro Service Oriented Architecture an evolution of [Microservices](http://martinfowler.com/articles/microservices.html) and [SOA](http://queue.acm.org/detail.cfm?id=1142065).<br>
<b><sup>2</sup></b> If two people choose the exact same tools they can work on the same service; the whole point is that nobody should have to compromise with their tools. The work should not be to configure others tools, but to design a specific product with clear separation of responsibilities between developers.<br>
<b><sup>3</sup></b> <a href='https://www.youtube.com/watch?v=5XD2kNopsUs'>Jason Fried</a>, <a href='https://weworkremotely.com'>We Work Remotely</a>, <a href='http://stet.editorially.com/articles/making-remote-teams-work/'>Mandy Brown</a>, <a href='https://remoteok.io'>remoteok.io</a>, <a href="https://about.gitlab.com/company/culture/all-remote/">gitlab/remote</a>.<br>