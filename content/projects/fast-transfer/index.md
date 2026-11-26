---
title: FastTransfer
date: 2026-11-26
summary: A small tool for moving files between devices on the same Wi-Fi, started with a QR code instead of an account.
description: FastTransfer pairs a phone and a computer with a QR code, then lets both sides push and pull files directly over the local network. No cloud, no upload, no login.
tags: [python, networking, tools]
status: finished
tech: [Python, tkinter, HTTP, UDP]
source: https://github.com/nishad-prime/FastTransfer
---

This is a small tool for moving files between devices on the same Wi-Fi. The usual options want an account, an app, or a cable. This one starts with a QR code.

The computer runs a small HTTP server on the LAN. The QR code carries the address, the port, and a short access code. On the phone, that opens a page for uploading, downloading, and deleting files. The desktop side has its own client, so the same channel works in both directions. Two instances find each other with UDP broadcasts, or you can paste a link instead.

## The build

The app is Python with tkinter for the window. The protocol is deliberately boring: `GET` for the file list and downloads, `POST` or `PUT` for uploads, `DELETE` for removals. Files stream in 256 KB chunks, and a dropped upload leaves no half-written file behind.

Each launch used to generate a fresh access code. That broke every link I had already scanned, so the code now lives in the config file and a button rotates it when I want to invalidate old links.

The phone page took the most fiddling. A hidden file input opened with JavaScript worked in desktop Chrome and did nothing in a couple of in-app browsers. Making the button a real `<label for="file">` fixed it. Uploads use `POST` now, which those browsers are happier with.

Windows needed its own small pile of details: `pythonw.exe` for a shortcut without a console, a Start Menu entry, and firewall rules. On this machine the Wi-Fi is classified as a Public network, so rules that only allow Private networks were not enough.

Everything lands in one shared folder, `C:\Users\<you>\FastTransfer` on Windows and `~/FastTransfer` elsewhere. There is a webcam QR scanner too, with a paste-link fallback when there is no camera or the libraries are missing.

I wrote two small test scripts, one for the protocol between two servers and one that drives the actual window. They caught more than a few silly mistakes.

## Discoveries

A few things that took longer than they should have:

* A QR scanner often opens its own in-app browser. It looks like a browser but it is not one, and file uploads can quietly fail there.
* A machine with VPN and Hyper-V adapters announces several addresses. The discovery code keeps one device per access code and prefers the address that device advertises for itself.
* Windows asks about firewall access once, and then never again. If you click the wrong thing, you need to go find the rule. The app has a "Can't connect?" button that checks the link and offers to add the rules.
* The tool is only for trusted local networks. The access code keeps casual visitors out, but the traffic is not encrypted.

Source and release: [github.com/nishad-prime/FastTransfer](https://github.com/nishad-prime/FastTransfer), [v1.0.0](https://github.com/nishad-prime/FastTransfer/releases/tag/v1.0.0).
