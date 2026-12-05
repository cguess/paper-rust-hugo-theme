+++
title = 'What is a hash, and why do leaks come with one?'
date = '2026-11-14T10:00:00-05:00'
summary = 'A fingerprint for files, and the fastest way to check that the document you got is the one that was sent.'
tags = ['verification', 'security']
+++

> [!IMPORTANT]
> Sample post. It's here to show code windows, a tip and a short explainer. Replace it with your own.

## What you heard

> "The hash matches, so the documents are authentic."

## What it actually is

A hash is a short string computed from every byte of a file. Change one comma and the hash changes completely. Two copies of the same file always give the same hash.

```console {title="~/leaks — zsh"}
# fingerprint the file you were sent
$ shasum -a 256 memo-final.pdf
9f2c41e0b7…d83a  memo-final.pdf
```

A matching hash proves your copy is identical to the one the hash was made from. It says nothing about who wrote it or whether it's true.

```python {title="check.py"}
import hashlib

def sha256(path: str) -> str:
    with open(path, "rb") as f:
        return hashlib.sha256(f.read()).hexdigest()

print(sha256("memo-final.pdf"))  # compare with the published value
```

> [!TIP]
> Ask the source where the published hash came from, and when it was posted.

## Questions to ask

- Who published the hash, and where?
- Was it posted before or after the files started circulating?
