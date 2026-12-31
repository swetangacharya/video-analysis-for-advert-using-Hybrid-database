---
layout: default
title: Scene analysis for Dynamic Advertisement 
description: Analyze sample video file and generate the metadata to decide where and what type of (according to scene mood) Advert can be inserted.
---

### Ad break suitability, shorts candidates and ad categories from video, using free models like Qwen

**Goal:** take a short clip, split it into scenes, and have a free AI model score each scene for  
(a) ad break suitability, (b) shorts potential and (c) ad categories.  
Then load the results into existing Neo4j graph and vector DB.   

**Principle:** code finds the candidate boundaries (accurate timestamps); the model judges them (meaning).  
Do not ask the model to invent timestamps: vision models are unreliable at precise timecodes.   

**Pipeline Overview**:  
![Alt text](images/overview_chart.png)


