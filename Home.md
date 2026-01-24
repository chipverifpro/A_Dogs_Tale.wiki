# Welcome...

Welcome to A Dog's Tale.  I am a lone developer creating a game.  With the advent of powerful and user-friendly game engines (like Unity), more powerful machines (like my 3 year old Macbook M1), and AIs ready to act as experts teaching how things can be done, and providing some coding help (limited reliability as of 2025 but getting better rapidly), the era of single developer games is returning.  This is a long way from a kid programming 6502 assembly language on a 64kB computer in 1982.

<b>This game is different.</b>  At its core it is a world simulation from a dog's perspecrive.  Layered on that is an Adventure Quest game.  The world is procedurally generated.  The physics engines are complex enough to appear reasonable to the player.  The 3D prefabs are downloaded from the internet or created by Generative AI and arranged algorithmically.  The quests are random variations on core quest types.  Players control one character at a time and the game handles the actions of <i>everybody else</i>.  Generative AI is leveraged to parse motivations into high level commands.  Generative AI also brings to life conversations with NPCs, which are filtered through inter-species understanding filters trading word understanding to tone and emotion cues. Vision is filtered to give a dog's partial colorblindness and limited acuity traded off for boosted motion sensing and scent visualization.

# A Dog's Tale: Wiki

Welcome to the development wiki for *A Dog's Tale*, an open-world adventure game played from the unique perspective of a dog. This wiki serves as a central hub for our design documents, technical specifications, and gameplay concepts.

## 1. Introduction

*A Dog's Tale* is a procedurally generated world simulation where players experience life through the eyes of a dog. The game combines elements of adventure, puzzle-solving, and emergent storytelling, all driven by a sophisticated AI system that models canine senses, behaviors, and social dynamics. Our goal is to create an immersive and emotionally resonant experience that captures the joy, loyalty, and instinctual nature of being a dog.

## 2. Core Gameplay Mechanics

### The Dog's Perspective

The game is designed to authentically represent a dog's unique worldview. This includes:

*   **Sensory Perception:** We simulate a dog's heightened senses of smell and hearing, as well as their unique visual capabilities. For more details, see [[Dog Vision]].
*   **Motivation:** Player actions are driven by core canine motivators such as food, play, affection, and pack loyalty. See [[What Motivates a Dog]].
*   **Communication:** Players communicate with the world through a combination of barks, body language, and a gradually expanding vocabulary of human words. See [[Dog Speech Understanding and Training]] and [[Dog-to-Dog Communication]].
*   **"Gross" is a Human Concept:** Dogs in our game do not share human aversions to dirt or waste, which opens up unique gameplay opportunities. See [[Doggy-Differences-(scientific)]].

### Sensory Systems

*   **Scent:** The scent system is a primary gameplay mechanic, allowing players to track objects, find hidden items, and navigate the world.
*   **Sound:** A detailed sound propagation system allows for stealth, alerts, and communication.
*   **Vision:** The game features a custom rendering pipeline that simulates a dog's dichromatic color vision and enhanced motion sensitivity. See [[Dog Vision]].

## 3. The Player Experience

### The Five Playable Dogs

Players can choose to play as one of five distinct dog breeds, each with their own unique abilities and stats. This allows for different playstyles and approaches to puzzles and challenges. For a detailed breakdown of each breed's strengths and weaknesses, see [[Dog-Ability-Rankings]].

### Puzzles and Quests

Puzzles in *A Dog's Tale* are designed to be solved using canine abilities. This includes scent-tracking, digging, and using each breed's unique skills to overcome obstacles. See [[Puzzles]].

### Routines and Emergent Behavior

The game's AI system allows for complex and emergent behaviors. Dogs can learn new routines, develop preferences, and interact with the world in unscripted ways. This system is designed to create a living, breathing world where every playthrough is unique. See [[Rountines,-Learning,-and-Emergent-Behavior-Plan]].

## 4. Technical Implementation

### Command and Task System

The game's AI is built on a robust command and task system that allows for complex, multi-step behaviors. This system is used to drive everything from basic navigation to complex puzzle-solving. For a complete list of implemented commands, see [[Commands-Implemented]]. A more general overview of commands is available at [[Commands-List]].

### LLM Integration

We are using a Large Language Model (LLM) to drive high-level decision-making for our NPCs and to generate dynamic, context-aware dialogue. For an example of how this system works in practice, see the [[Example-LLM-driving-Human]].  

### The Cost of AI

Worried about runtime costs and how to make this commercially viable, I've done some rough guestimates and research on API usage pricing [[AI-Service-cost-estimates]] as well as what performance we could expect on low and high end gaming computers.  TBD.

### Local models
Using Ollama for local AI options, ChatGPT compares the different available models and makes recommendations: 
[[Ollama-AI-models-analysis]]

### The Unique Perspective

For a comprehensive overview of all the elements that make this game unique, please refer to [[What-makes-A-Dog's-Perspective-unique]].

### Unexpected AI behaviors

Anybody who uses AI as much as I do has seen some odd behaviors.  I'll keep some notes here... [[AI-Hallucinations]]

### Style Guide
After the LLM interface implementation seemed to be more complex than necessary, I gave ChatGPT some new guidelines:
[[Coding-style-guidelines-update]]

***

This is what ChatGPT summarized my 2025 as in a picture during a rather interesting retrospective of my work...
![Screenshot_20251229_192835_ChatGPT](https://github.com/user-attachments/assets/3fe8ee6a-493b-4d01-b33d-f7c63c2f87a5)
