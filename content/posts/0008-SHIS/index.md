{
  "title": "SHIS - Self-Hosted Image Search",
  "publishDate": "2026-12-24T09:20:00-03:00",
  "categories": ["posts"]
}

I'm giving you something I actually built for myself :D

Sometimes I need to find the source of a video on the internet or check whether a photo contains sensitive information. Somehow, it's always more of a hassle than it should be.

So I decided to spend a ridiculous amount of tokens building this puppy:

![Diga SHIS](shis.webp)

<!--more-->

**It features:**

- Serve images from your own host to multiple search engines.
- Extract frames from videos and GIFs and search for them.
- Inspect EXIF metadata and visualize GPS coordinates on a map.
- Reliably remove sensitive EXIF metadata across browsers.
- Customize settings, search engines and translations through bind-mounted configuration files.
- Supported images: JPEG, PNG, GIF, WebP, BMP, TIFF, AVIF, HEIC and ICO.
- Supported videos: MP4, M4V, MOV, WebM and HLS (.m3u8).

Since SHIS is a browser-based application, I deliberately moved browser-dependent processing to the backend to minimize compatibility issues and deliver a consistent experience across browsers and search engines.

Every design decision, workflow and feature was guided by a human and tested and retested hundreds of times.

The result is a purpose-driven application with a clean, intuitive interface that focuses on doing a few things really well.

Give it a try!

[https://github.com/ribas89/SHIS](https://github.com/ribas89/SHIS)

Happy self-hosting, and Merry Christmas to you all! 🎄 \o/
