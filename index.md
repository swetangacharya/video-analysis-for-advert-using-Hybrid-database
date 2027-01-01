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

**Setup-Module installation**  
install scenedetect[opencv] accelerate qwen-vl-utils[decord]
install autoawq outlines  
**Download Sample Video,load model,split video in chunk size with threshold**  
  *  Download Tears of Steel from the Blender Studio site, do not use channel data on free models due to rights issue.
  *  Cut the video accordingly so that short duration video can be used in free models to test the pipeline.
  *  Define a pydantic schema for the exact format of output we need.
  *  Load any free VLM (for ex. Qwen2.5-VL-3B-Instruct).
  *  split video in chunk of 30sec and max 60sec of size.
  *  Detect the scene boundary from module scenedetect. if scene is > 60sec make Synthetic=True



