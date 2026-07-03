📚 Overview

RAG AI Teaching Assistant is an AI-powered educational application that converts YouTube lecture videos into an intelligent, searchable knowledge base. The system extracts audio from lectures, transcribes spoken content, generates semantic embeddings, and leverages a Retrieval-Augmented Generation (RAG) pipeline to answer context-aware student queries accurately.

Instead of manually searching through lengthy lecture videos, users can ask natural language questions and receive relevant answers grounded in the lecture content.

✨ Features
🎥 Process YouTube lecture videos.
🎙️ Extract lecture audio using FFmpeg.
📝 Transcribe speech into searchable text using Whisper.
🧠 Generate semantic embeddings using OpenAI Embeddings.
🤖 Context-aware question answering powered by Llama 3 (Ollama).
⚡ Retrieval-Augmented Generation (RAG) pipeline for accurate responses.
📖 Interactive educational assistant for efficient learning.


🛠️ Tech Stack
Programming Language
Python
AI Models
Whisper
OpenAI Embeddings
Llama 3 (Ollama)
Media Processing
FFmpeg
Libraries
Pandas
NumPy
Requests
Ollama
OpenAI API


⚙️ Workflow
Input YouTube lecture video.
Extract audio using FFmpeg.
Transcribe speech using Whisper.
Generate semantic embeddings using OpenAI Embeddings.
Retrieve relevant lecture context.
Generate context-aware responses using Llama 3 via Ollama.
Return accurate answers to student queries.

# How to use this RAG AI Teaching assistant on your own data
## Step 1 - Collect your videos
Move all your video files to the videos folder

## Step 2 - Convert to mp3
Convert all the video files to mp3 by ruunning video_to_mp3

## Step 3 - Convert mp3 to json 
Convert all the mp3 files to json by ruunning mp3_to_json

## Step 4 - Convert the json files to Vectors
Use the file preprocess_json to convert the json files to a dataframe with Embeddings and save it as a joblib pickle

## Step 5 - Prompt generation and feeding to LLM

Read the joblib file and load it into the memory. Then create a relevant prompt as per the user query and feed it to the LLM


