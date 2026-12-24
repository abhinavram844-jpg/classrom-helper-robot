# Classroom Robotic Assistant 🤖

A mobile robot designed to move around the class to **answer students' doubts, explain topics, and generate quick quizzes**, based on the CBSE curriculum. 

**Status:** Planning/Design phase 🚀📊

---

## The Problem 💻

In a large class, teachers can't provide support for every student and many students hesitate to ask questions in front of a lot of people. Doubts pile up, and students fall behind. 

## Target audience 🧑‍🧑‍🧒

- **Students:** get doubts answered on the spot, in plain English, without waiting
- **Teachers:** an extra helper in the room that answers routine questions and runs quick quizzes, so they can focus on teaching. 

## ✅ Core Features (Prototype)

1. **Doubt solving:** a student asks a question by voice, and the robot answers based on the CBSE textbook
2. **Teaching mode:** explains a topic step by step
3. **Quick quizzes:** generates short quizzes from a chapter
4. **Moves around the classroom:** goes to the student who needs help while avoiding obstacles

---

## 🧠 AI Model: Fine-Tuned Language Model

Instead of training a language model from scratch (which needs trillions of words and huge computing power), the robot will use an **existing open language model fine-tuned on the CBSE textbook**. This is transfer learning: the model already understands language, and fine-tuning teaches it the curriculum and how to explain it at the right level.

**Pipeline**
1. **Base model:** a small open language model (1–8 billion parameters), e.g. Llama, Qwen, Gemma or Phi
2. **Dataset:** thousands of question–answer pairs built from the CBSE textbook:
   - the textbook's exercise questions
   - questions written by teachers
   - questions generated with a larger AI model, then checked for correctness
3. **Fine-tuning:** using **LoRA**, which freezes the base model and trains only small added layers; trained on a GPU (e.g. Google Colab)
4. **Testing:** on held-out questions the model has never seen, measuring how many answers are correct
5. **Deployment:** the model is compressed (quantized) to run on the robot or on a computer in the classroom

**Phase 2: fine-tuning + RAG.** Fine-tuning teaches the model *how* to explain; RAG (retrieval-augmented generation) has it look up the relevant textbook section before answering, to keep facts accurate and point to the chapter and page.

---

## 🔧 Robot Hardware

| Part | Purpose |
|---|---|
| Raspberry Pi 5 | Main computer: AI, voice, vision and decisions |
| Arduino (Nano for optimizing space) | Controls the motors and reads the sensors |
| Motors + motor drivers (BTS7960)| Drive the robot around the classroom |
| Ultrasonic sensors (HC-SR04) | Obstacle avoidance |
| Camera (Pi Camera module 3/LiDAR)| Finds the student who needs help (e.g. a raised hand) |
| Microphone | Hears students' questions |
| Speaker | Speaks the answers |
| Custom body | Designed in CAD and 3D printed |

---

## 💻 Software Stack

| Part | Language | Tools |
|---|---|---|
| AI model (fine-tuning + running) | Python | Open language model, LoRA, Google Colab |
| Speech-to-text (hearing) | Python | Whisper |
| Text-to-speech (speaking) | Python | Piper |
| Vision (raised-hand detection) | Python | OpenCV, MediaPipe |
| Robot server (API) | Python | FastAPI |
| Motors + sensors | C++ | Arduino |
| Robot screen / teacher app (if used) | TypeScript | React |

---

## 🔌 Teacher Controls and API (Option)

Teachers need a way to control the robot. Options being considered:
- **Voice:** e.g. "Start a quiz on Chapter 3"
- **Touchscreen on the robot**, built with React
- **A teacher app** (remote control) on a phone or laptop, built with React

For a touchscreen or app, the robot runs a **FastAPI server** with an **API**: a fixed list of commands the app can send over Wi-Fi, for example:

| Command | What it does |
|---|---|
| `start quiz` (with chapter number) | Starts a quiz on that chapter |
| `stop` | Stops the robot |
| `go to student` | Sends the robot to a student |

```text
Teacher app  ──"start quiz, chapter 3"──►  Robot's server (FastAPI)  ──►  Robot starts the quiz
             ◄────────"quiz started"──────
```

---

## ❓ Open Questions

- Which **class and subject** to start with
- Run the model **online** (needs classroom Wi-Fi) or **offline** on the robot / a classroom computer
- **Language(s):** English, Hindi, regional languages
- How a student **calls the robot:** raising a hand, a button, or a wake word
- How the **teacher controls** the robot: voice, touchscreen or app
- **Budget** and final hardware choices

---

## 🗺️ Outline of steps

1. **High-level design (HLD):** the main parts of the system and how they connect
2. **Low-level design (LLD):** detailed components, data flow and interfaces (e.g. exact parts, pins, and messages between the Pi and Arduino)
3. **Prototype:**
   1. Build the dataset and fine-tune the model
   2. Doubt solving working on a laptop
   3. Move it onto the robot
   4. Add movement and raised-hand detection
4. **Classroom testing** and feedback
5. **Improvements:** RAG, more subjects and languages, more features 
