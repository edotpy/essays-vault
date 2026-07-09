---
title: "Raw Ingredients vs. The Recipe: sys.argv vs argparse in Python"
description: "A breakdown of what sys.argv actually is, how it differs from argparse, and when you might still reach for it directly."
pubDate: 2026-07-08
tags: ["python", "cli"]
---

If `argparse` is the tool most people reach for to handle command-line input in Python, `sys.argv` is the thing sitting quietly underneath it, doing the actual work of catching what you typed. This post breaks down what `sys.argv` really is, how it differs from `argparse`, and when you might still want to use it directly.

## What `sys.argv` Actually Is

`sys.argv` is a plain Python list of strings. Nothing more. Python fills it in automatically based on exactly what you typed at the command line — no parsing, no validation, no structure.
