---
publish: true
created: 2025-02-08
modified: 2026-10-15T16:16:14.554Z
published: 2026-10-15T16:16:14.554Z
tags:
  - resource
  - system-design
  - HLD
project: "[[System Design]]"
description:
author:
reference:
cover:
type: literature
---


| __Feature__              | __Encryption__               | __DS__                   |
| ------------------------ | ---------------------------- | ------------------------ |
| __Goal__                 | Confidentiality              | Authentication           |
| __Key used by sender__   | Receivers Public key         | senders private key      |
| __Key used by receiver__ | receivers private key        | senders public key       |
| __Visibility__           | hidden only receiver can see | public anyone can verify |