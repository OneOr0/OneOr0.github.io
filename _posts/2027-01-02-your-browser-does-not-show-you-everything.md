---
title: Your browser doesn't show you everything
date: 2027-01-02 10:24:55 +0000
categories: [Skills]
tags: [access-control, idor, portswigger, burp]
description: Three PortSwigger labs on access control, and an API key hiding inside a redirect.
---

The labs are going well, and so are my first attempts at hunting, even though time is short. I'm not always at my PC. With a family, that's just not possible during the holidays. Right now I can only do a little in the evenings, or maybe around noon. Maybe next week will be better. But it doesn't matter, because I'm sticking with it, even when time is short.

This time it's about three labs from the [PortSwigger Academy](https://portswigger.net/web-security/access-control) on access control. All three are about the same question: can I use the ID to get into someone else's account? If you still want to solve the labs yourself, stop reading here.

## Lab 1: Just swap the name

"User ID controlled by request parameter" was my first lab on horizontal privilege escalation. It was easy, and I didn't need any hints.

I logged in as `wiener` and clicked on "My Account". It showed the API key of `wiener`. Then I took a closer look at the matching GET request in Burp:

```http
GET /my-account?id=wiener HTTP/2
```

I replaced `wiener` with `carlos`, and there was the API key of `carlos`. Done.

## Lab 2: The same thing with GUIDs

In "User ID controlled by request parameter, with unpredictable user IDs", the request contains a GUID instead of the name, which is a long random ID. You can't guess it. My account page only showed my own.

My idea, with a small hint: maybe Carlos had left a comment or written an article. I then found an article by him in the site's blog. In Burp's HTTP history, his ID was right there in the URL:

```http
GET /blogs?userId=...
```

In Repeater, I swapped my ID for his, and there was his API key.

## Lab 3: Data in the redirect

The third lab is called "User ID controlled by request parameter with data leakage in redirect". Again, I changed the ID in the request from `wiener` to `carlos`. This time I got a 302, which is a redirect. But the body of the response still contained Carlos's name and API key.

If I had only done this in the browser, by reloading the page, I would have seen nothing but a login window. But the API key was already in the body of the response.

## What do I take away from this?

Your browser doesn't show you everything. It follows the redirect, and you never get to see what was in the response before that. That's why I look at the response in Burp, and at all of it, even when it's a 302.
