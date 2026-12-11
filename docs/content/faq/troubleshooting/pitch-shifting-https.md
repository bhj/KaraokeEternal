---
title: Why isn't pitch shifting available?
weight: 1
---

Browsers only allow the player's real-time pitch shifting in a "secure context". There are two ways to achieve this:

- If you're running the player on the same system as Karaoke Eternal Server, open the app/player using the `http://localhost` URL (include the port). This creates a secure context without needing HTTPS.
- Run Karaoke Eternal Server behind a reverse proxy. The <a href='{{< ref "docs/karaoke-eternal-server#reverse-proxy-https" >}}'>Reverse Proxy (HTTPS)</a> section of the documentation includes many examples, and they can typically be added to the same `docker compose` file you're already using.
