{
  "title": "SMOI - Small Open WebUI.",
  "publishDate": "2026-11-20T23:13:00-03:00",
  "categories": ["posts"]
}

Open WebUI uses around 900mb of RAM, so I shrank it to a 20mb little guy :)

I called it **SMOI - Small Open WebUI**. [https://github.com/ribas89/smoi](https://github.com/ribas89/smoi)

![Hey little buddy](smoi.webp)

<!--more-->

**It features:**

- OpenAI-compatible API support
- Authentication via OAuth/OIDC
- Background response handling
- Persistent chat and attachments
- User and storage administration
- Multilingual interface
- WCAG accessibility features
- Thoughtfully designed visual elements
- Responsive desktop and mobile layouts
- 8pt grid system

With an OpenAI API provider and OAuth, Open WebUI is almost perfect!

**But it loves RAM too damn much.**

It comes with a lot of cool stuff that I don't use, like RAG, vector databases, knowledge bases, web search, audio features, automations, channels and evaluations.

Even after smashing the code and removing what I didn't need, I still ended up with hundreds of mb.

This wouldn't be a problem because I scale to zero, but there's this annoying frontend issue where, after the container restarts, the interface gets stuck on an error page instead of recovering properly, which is very frustrating.

I tried other frontends, but none covered everything I needed.

So I made my own!

The focus is a general audience, so I added multiple languages, adjustable font sizes, responsive layouts and WCAG accessibility improvements.

The stack is **Go, SQLite, React and Bootstrap**, deliberately chosen to keep the RAM footprint as small as possible.

**And now it sits at 20mb of RAM and 0.01% CPU.**

Just a little guy helping you chat with AI.
