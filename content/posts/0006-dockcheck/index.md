{
  "title": "dockcheck",
  "publishDate": "2026-11-18T23:32:50-03:00",
  "categories": ["posts"]
}

Quick heads-up before Friday: **update your NGINX and OpenJDK versions ASAP.** Some nasty CVEs just dropped.

**NGINX (HTTP/2)**

- CVE-2026-123633
- CVE-2026-123007

**OpenJDK (x86-64 / AVX-512 setups)**

- CVE-2026-114938

To make things easier, here's a tool worth checking out:

**dockcheck:** [https://github.com/mag37/dockcheck](https://github.com/mag37/dockcheck)

![dockcheck logo](dockcheck.webp)

<!--more-->

It supports selective updates and labels, and you can wrap it in your own scripts to run extra commands after an update.

Mine were already updated before I even noticed. :)

That's it. Have a good Friday 0/


**P.S.** If you updated NGINX and now your systems are throwing `400 Bad Request`, check your request header buffers.

Inside your `http {}` block, add:

```nginx
large_client_header_buffers 4 16k;
```

Reload NGINX and try again.

Not necessarily caused by the CVE patches themselves, but an update might have changed or reset your config. Found this one the hard way. ;_;
