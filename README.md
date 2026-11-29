# Intro

This repo describes the work I did on the Holodeck during my one-year internship at the Trans Realities Lab (2025-2026). The code belongs to the lab, so I can't showcase it publicly in my profile. Instead, I wrote down this short summary to showcase what I worked on. If you want a more in-depth explanation, you can check the documentation folder, where I fully explain my process of implementing the said tasks.

## What is the Holodeck

The Holodeck is an AI-powered XR tool where multiple people can work together in the same virtual space and build a 3D scene with their voice and hand gestures. You can say something like "put a table in front of me", and an AI on the server turns that into commands that spawn, move or change objects in the scene. It's developed at the Trans Realities Lab, Design Academy Eindhoven's research lab for collaborative XR.

The first version was built in Unreal Engine, which looks great but only runs on a powerful PC. In the second half of my internship we rebuilt it as a WebXR app that runs in the browser of a standalone headset like the Meta Quest, so no PC is needed.

![The Unreal Engine version and the WebXR version of the Holodeck](images/holodeck-versions.png)

*Left: the Unreal Engine version. Right: the WebXR version.*

## My role in the project

I was one of two student developers on the Holodeck. In the Unreal Engine phase I was also the team's Scrum Master, and we started by researching and comparing text-to-3D models, speech-to-text services and databases to choose the tech for the platform. In the WebXR phase I was responsible for the VR client, while my teammate built the core 3D web engine.

I was responsible for these features:

**Unreal Engine version**

1. [Voice-controlled object manipulation](#1-voice-controlled-object-manipulation)
2. [VR navigation and hand pointing](#2-vr-navigation-and-hand-pointing)
3. [Custom meshes and materials](#3-custom-meshes-and-materials)

**WebXR version**

4. [WebXR interaction layer](#4-webxr-interaction-layer)
5. [Mesh importance system](#5-mesh-importance-system)
6. [Text-to-3D generation and mesh labelling](#6-text-to-3d-generation-and-mesh-labelling)

We worked in 3-week sprints and showed our progress to the stakeholder along the way. We used Trello (later Notion) for our tickets and worked in separate Git branches per feature.

### 1. Voice-controlled object manipulation

**Tech used:** Unreal Engine Blueprints, VaRest plugin, JSON over HTTP

The user's speech is transcribed with Whisper, and an LLM on our Node.js server turns it into JSON commands. I built the Unreal Engine side that receives these commands over HTTP and executes them. It's a Blueprint system (the lab asked for Blueprints instead of C++ so more people could work on it) that loops through a batch of commands and runs SPAWN, EDIT, DELETE, UNDO or REDO for each one. An EDIT only contains the values that change, and the Blueprint fills in the rest from the object's current transform, which keeps the LLM's job simple. Undo and redo work on whole batches, using two stacks and a list of batch sizes.

![The voice pipeline and the Blueprint that runs the commands](images/ue-voice-pipeline.png)

*Left: the voice pipeline, with my part circled. Right: the Blueprint that runs the commands.*

### 2. VR navigation and hand pointing

**Tech used:** Unreal Engine Blueprints, VR hand tracking, Meta Quest 2

I moved the Holodeck from a regular third-person Unreal project into a VR project and migrated all the existing features over. Then I added controller-free movement: a right-hand pinch teleports you, and a left-hand pinch moved left or right snap-turns you. For hand pointing, a line trace goes out from your index finger every frame, and the hit location and the tag of the object you point at are sent to the Node.js server. That gives the LLM enough context for commands like "spawn a cube here" or "delete this". I also added info widgets that float above every spawned object and always face the user.

![Teleporting with a hand gesture](images/ue-hand-teleport.png)

*Teleporting with a hand gesture.*

### 3. Custom meshes and materials

**Tech used:** Unreal Engine Blueprints, dynamic material instances, Node.js, LLM prompting

At first you could only spawn cubes. I extended the JSON commands with a mesh name, color, roughness, metalness and a texture, so a user can say something like "spawn a green pipe with a fiery texture that's shiny". In Unreal, the Blueprint loads the mesh asynchronously and gives every object its own dynamic material instance with those values, for both SPAWN and EDIT. On startup, Unreal also scans its mesh and texture folders and sends the names to the Node.js server, which adds them to the LLM prompt so the model only uses assets that actually exist.

![A SPAWN command with a custom mesh and material](images/ue-custom-mesh-command.png)

*A SPAWN command with a custom mesh and material.*

### 4. WebXR interaction layer

**Tech used:** TypeScript, Babylon.js, WebXR hand tracking, Colyseus

I built everything the user does with their hands in the VR app. A ray from the right hand highlights the object you point at, and after a second a panel with its position, rotation and scale appears next to it. Making a fist (or pulling the trigger) locks the object through the Colyseus server, and other users see who locked it. Locked objects get move, rotate and scale gizmos made for VR: they scale with distance so they always look the same size, and the move and scale handles have bigger invisible hitboxes so they're easy to grab. Changes are synced to everyone in the room when you let go. The fist is detected by comparing the hand's joint distances with a recorded template.

<img src="images/webxr-gizmo.png" alt="A locked object with the rotation gizmo and its info panel" width="600">

*A locked object with the rotation gizmo and its info panel.*

### 5. Mesh importance system

**Tech used:** TypeScript, Babylon.js

The Holodeck's AI looks at the scene to understand commands like "put a table in front of me", but sending it every object on every request wastes bandwidth and tokens. So I built a system that gives each visible object a relevance score from 0 to 1 every frame, based on how close it is, how close it is to where you're looking and how close it is to where you're pointing. Only objects that score 0.6 or higher are sent to the AI. I also made a debug view that colors the important objects green and the rest red.

![Mesh importance debug view](images/mesh-importance-debug.png)

*The debug view: green objects get sent to the AI, red ones don't.*

### 6. Text-to-3D generation and mesh labelling

**Tech used:** Node.js, MeshyAI API, BullMQ, Redis, MinIO, meshoptimizer, Puppeteer, Python (FastAPI), RAM++, ChromaDB, Ollama

This pipeline turns a text prompt into a 3D object in the shared room. Everyone in the room immediately sees a placeholder box while a worker sends the prompt to MeshyAI. When MeshyAI calls our webhook back 30-120 seconds later, the model is downloaded, simplified to about 10k triangles, uploaded to MinIO and swapped in for the placeholder. After that, a labelling job renders the mesh from six sides in headless Chromium, tags the renders with the RAM++ vision model and saves the tags and a prompt embedding in ChromaDB. When someone later asks for something similar, the saved mesh is reused instead of generating a new one.

![The placeholder box while generating, then the finished mesh](images/meshgen-placeholder-to-mesh.png)

*The placeholder box while the mesh is generating, and the finished mesh.*

![Decimation log](images/meshgen-decimation-log.png)

*A 623k-triangle mesh from MeshyAI simplified to under 10k.*
