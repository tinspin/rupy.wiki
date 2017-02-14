<font color='red'><b><i>NEW</i></b></font> [Fuse](https://github.com/tinspin/fuse) is an example of ROOT on rupy.

<font color='red'><b><i>NEW</i></b></font> [BTCX Merchant](http://bt.cx/merchant) is an example of ROOT on rupy.

This requires latest [rupy](http://rupy.se/rupy.zip) in hosted mode.

***

<b>Update Nov 2016</b>: So after a week of production running I have a few pointers to how well ROOT works and a few gotchas:

- Performance is stellar. This thing can handle many tens of thousands of updates per second on AWS T2 Micro nodes over a 3 node intercontinental cluster.
- Extremely stable, not a single failure after 3 million distributed saves across the planet.
- Bandwidth is ok. (since it's free on AWS)
- Disk space used is very large, for our project ~50KB per user... you need large disks.
- You need to use tar to backup/rebuild nodes, it preserves hard links.
- The upshots from the disk space requirements are failure resistance (100% read uptime), simplicity (development and maintenance), runtime speed and scalability (globally distributed load balancing) and gzip 100x compress-ability for backup/recovery.

<b>Update Feb 2017</b>: Now you can change disk-size without stopping an instance on AWS: https://aws.amazon.com/blogs/aws/amazon-ebs-update-new-elastic-volumes-change-everything/

***

For true redundancy you need to use some custom cluster database since we [host](http://host.rupy.se) across multiple colocations!
Ordinary databases are not secure or redundant in a distributed cluster environment out of the box, but most of all:

> _Database clients don't use async HTTP; you can't scale them easily._

On the other hand modern file systems can now index (ext4) and async is becoming common place; See the entry on [FUSE](https://github.com/tinspin/rupy/wiki/Fuse) to learn more on how you can scale any [µSOA](https://github.com/tinspin/rupy/wiki/Process) cluster with async HTTP.

ROOT takes a little bit from all NoSQL databases: document, key-value and graph; It's basically a key-value (**_node_**) store (Base58-JSON) with indexing (**_sort_**) on custom fields (including full word search) and graph relationships between the nodes, both simple (**_link_**) and multiple (**_meta_**) with mirroring (**_echo_**).

The JSON objects are stored as a plain file (symbolic hard link for indexes). The simple relations and full word search are just binary files with lists of longs (the hashed Base58 key). The multiple relations are nested folders and files with plain JSON; which allows for both cross reference data and tree structures.

Simple and powerful; in line with both _NoMoore's_ and _Murphy's_ laws.

<font color='red'>_Try the current version:</font> [root.rupy.se](http://root.rupy.se)_

TODO:

  1. ~~new [async](http://root.rupy.se/code) client~~
  1. ~~_edit node_~~
  1. ~~_sort node_ text index~~
  1. ~~_link node_ relation graph~~
  1. ~~_find node_ full text search~~
  1. ~~pagination in lists~~
  1. ~~add multiple relations~~
  1. optimize full word search
  1. _drop node_ & ~~_tear meta_~~
  1. add trie to word index (move to meta?)
  1. add merkle to link index (100% write uptime consensus)

Source: [User](http://root.rupy.se/code?path=/User.java), [Root](http://root.rupy.se/code?path=/Root.java)

More example code will follow, just organizing stuff here:

Register:

```
Async.Work node = new Async.Work(event) {
	public void send(Async.Call call) throws Exception {
		call.post("/node", "Host:test.rupy.se", ("json=" + URLEncoder.encode(json, "UTF-8") + "&sort=key,mail&create").getBytes("utf-8"));
	}

	public void read(String host, String body) throws Exception {
		//System.out.println(body);

		try {
			final JSONObject user = new JSONObject(body);
			event.query().put("user", user);

			// In this example the user is linked upon creation.
			// <somekey> has to be replaced with a manually created key.
			Async.Work link = new Async.Work(event) {
				public void send(Async.Call call) throws Exception {
					call.post("/link", "Host:test.rupy.se", ("pkey=<somekey>&ckey=" + user.getString("key") + "&ptype=type&ctype=user").getBytes("utf-8"));
				}

				public void read(String host, String body) throws Exception {
					//System.out.println(body);

					if(body.length() > 1) {
						// ouch
					}

					event.reply().wakeup(true);
				}

				public void fail(String host, Exception e) throws Exception {
					e.printStackTrace();
					event.query().put("fail", e.toString() + "[" + local + "]");
					event.reply().wakeup(true);
				}
			};

			event.daemon().client().send("localhost", link, 30);
		}
		catch(Exception e) {
			event.query().put("fail", body);
			event.reply().wakeup(true);
		}
	}

	public void fail(String host, Exception e) throws Exception {
		e.printStackTrace();
		event.query().put("fail", e.toString() + "[" + local + "]");
		event.reply().wakeup(true);
	}
};

event.daemon().client().send("localhost", node, 30);
throw event;
```

Login:

```
public static class Login extends Service {
	public String path() { return "/login"; }
	public void filter(Event event) throws Event, Exception {
		event.query().parse();
			
		String mail = event.string("mail");
		String pass = event.string("pass");

		if(mail.length() > 0 && pass.length() > 0) {
			File file = new File(Root.home() + "/node/user/mail" + Root.path(mail));

			if(!file.exists()) {
				System.out.println(file);
				error(event, "Anv&auml;ndare ej funnen.");
			}

			JSONObject user = new JSONObject(Root.file(file));

			if(Deploy.hash(pass, "SHA").equals(user.getString("pass"))) {
				event.session().put("user", user);
			}
			else {
				error(event, "Fel l&ouml;senord.");
			}
		}

		event.reply().header("Location", "user");
		event.reply().code("302 Found");
	}
}
```