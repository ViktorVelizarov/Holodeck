# Intro

This repo describes the work I did on the Holodeck during my internship at the Trans Realities Lab. The code belongs to the lab, so I can't showcase it publicly in my profile. Instead, I wrote down this short summary to showcase what I worked on. If you want a more in-depth explanation, you can check the documentation folder, where I fully explain my process of implementing the said tasks.

## What is the Holodeck

The Holodeck is an AI-powered XR collaboration tool where multiple people can work together in the same virtual space and build a 3D scene with their voice and hand gestures. You can say something like "put a table in front of me", and an AI on the server turns that into commands that spawn, move or change objects in the scene. It's developed at the Trans Realities Lab as a way to let people easily collaborate online on creating/designing different environments.

https://github.com/user-attachments/assets/8ad09a5a-558b-4e15-b4d1-13a17b73ee4d

*A demo of the Unreal Engine version: objects are moved, spawned, and deleted with voice commands.*

The first version of the Holodeck was built in Unreal Engine, which looks great but only runs on a powerful PC. In the second half of my internship, we rebuilt it as a WebXR app that runs in the browser of a standalone headset like the Meta Quest, so no PC is needed.

![The Unreal Engine version and the WebXR version of the Holodeck](images/holodeck-versions.png)
*Left: the Unreal Engine version. Right: the WebXR version.*

## My role in the project

I was one of two student developers on the Holodeck and worked on the following features:

**Unreal Engine version**

1. [Voice-controlled object manipulation](#1-voice-controlled-object-manipulation)
2. [VR navigation and hand pointing](#2-vr-navigation-and-hand-pointing)

**WebXR version**

3. [WebXR interaction layer](#3-webxr-interaction-layer)
4. [Mesh importance system](#4-mesh-importance-system)
5. [Text-to-3D generation and mesh labelling](#5-text-to-3d-generation-and-mesh-labelling)

### 1. Voice-controlled object manipulation

**Tech used:** Unreal Engine, Node.js, VaRest plugin

The user's speech is transcribed with Whisper, and an LLM on our Node.js server turns it into structured JSON commands (SPAWN, EDIT, DELETE, UNDO, REDO) which are then sent over to Unreal Engine to be executed on objects in the VR scene. I implemented the connection between the Node server and the Unreal Engine. To do so, I created a script in Unreal Engine that receives the JSON commands array over HTTP using the VaRest plugin. The script parses the array and runs each command through its own logic: SPAWN creates an object with the given position, rotation, and scale; EDIT changes only the values that were sent and keeps the rest; and DELETE removes the object. The given commands are executed on the currently pointed-at object. UNDO and REDO reverse or repeat the whole last batch of commands, not just one.

![The voice pipeline and the Blueprint that runs the commands](images/ue-voice-pipeline.png)
*Left: showing which part of the system I worked on. Right: The Unreal Engine script

### 2. VR navigation and hand tracking

**Tech used:** Unreal Engine, Meta Quest 2

I added controller-free movement: a right-hand pinch teleports you, and a left-hand pinch rotates you in a chosen direction. For hand pointing, a line trace goes out from your index finger every frame, and the hit location and the tag of the object you point at are sent to the Node.js server. That gives the LLM context for commands like "spawn a cube here" or "delete this". I also added info widgets that float above every spawned object, containing coordinates, name, shape, and other information, and always face the user.

![Teleporting with a hand gesture](images/ue-hand-teleport.png)
*Teleporting with a hand gesture.*

### 3. Migrating the app from Unreal Engine to web

**Tech used:** TypeScript, Vite, Babylon.js, WebXR, Colyseus

I set up the WebXR project and was responsible for moving the frontend(VR scene and all of it's UI features) from Unreal Engine to the web. It's a TypeScript/Vite app built on Babylon.js. It runs in the browser of a standalone headset like the Meta Quest and connects to our server through Colyseus. On top of that, I built all the VR interaction features in the new web environment: hand tracking, gesture recognition, teleporting, object highlighting, info popups, gizmos. Making a fist locks the object, and other users in the same session see who locked it and can't interact with it. Locked objects get move, rotate and scale gizmos made for VR. Object changes are synced to everyone in the room when you let go.

https://github.com/user-attachments/assets/00477ff3-b58e-489c-b687-5e675459b843

*Locking an object and moving, rotating and scaling it with the VR gizmos.*

### 4. Mesh importance system

**Tech used:** TypeScript, Babylon.js

The Holodeck's AI on the server gets a JSON context explaining the scene and its objects so it knows what the scene looks like at any point of time and can understand commands like "put chairs around the table here". But sending it every object on every request wastes bandwidth and tokens, so there needs to be some way to only send relevant objects' information to the AI. I built a system that gives each visible object a relevance score from 0 to 1 every frame, based on how close it is, how close it is to where you're looking, and how close it is to where you're pointing. Only objects that score 0.6 or higher are sent to the AI. I also made a debug view that colors the important objects green and the rest red.

https://github.com/user-attachments/assets/d5640645-429d-4a94-82e8-c64e035ed68e

*The debug view in action: green objects get sent to the AI, red ones don't.*

### 5. Custom 3D object generation + labelling

**Tech used:** Node.js, MeshyAI API, BullMQ, Redis, MinIO, meshoptimizer, Puppeteer, Python (FastAPI), RAM++, ChromaDB, Ollama

There is a list of predefined objects for use, but users can also add custom objects to the scene just by describing them with a voice command, example, "spawn a tree in front of me". The server sends the description to MeshyAI's text-to-3D API. MeshyAI calls our webhook when the 3D model is ready. The model is then downloaded and simplified from hundreds of thousands of triangles to about 10k, so it runs smoothly on a standalone headset. Finally, it's uploaded to our MinIO file storage and swapped in for the placeholder in the VR scene.

<img width="1145" height="360" alt="image" src="https://github.com/user-attachments/assets/bc2aa2a9-c3e0-42b8-942b-15557dff6528" />
*The placeholder box while the object is generating, and the finished object.*

![Decimation log](images/meshgen-decimation-log.png)
*A 623k-triangle object from MeshyAI simplified to under 10k.*

In order for the custom objects created by users to later be reused, for example, when the user says "spawn a tree" again, there needs to be a way to label them after they're generated. I built a script that labels every new 3D model, so it can be reused. It renders each newly generated model from six sides in a headless browser and takes 6 pictures, which are then sent to a RAM++ vision model that tags what it sees in those images. The tags are saved in ChromaDB. When someone later asks to spawn an object, first the database is searched for an object with similar tags, and it is spawned if available instead of generating a new custom object.

<img width="1152" height="766" alt="image" src="https://github.com/user-attachments/assets/3d7519b6-f224-4816-bef0-971014f97cf0" />
*The labelling script renders every new 3D model from six sides.*

<img width="563" height="452" alt="image" src="https://github.com/user-attachments/assets/cd9c9771-4c03-4f4b-b5c4-631111bbd236" />
*The tags the RAM++ AI model came up with for this tree.*
