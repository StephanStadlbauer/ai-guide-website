---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
entry: event
date: {{ .Date }}
event_date: {{ now.Format "2006-01-02" }}
location: ""
description: ""
draft: true
---

Who it is for, how to apply, deadline, contact.
