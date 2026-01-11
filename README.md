# DICE-DATA-INTER-IIT-BOOTCAMP-ML-AI

# AI DUNGEON MASTER – LANGGRAPH-BASED FANTASY STORY ENGINE

This project is an interactive AI Dungeon Master system that generates and maintains a fantasy world using multiple intelligent agents. It uses LangChain, LangGraph, and OpenRouter (GPT-4o-mini) to produce dynamic, consistent storytelling with long-term memory and evaluation mechanisms.

VIDEO RECORDING LINK- https://drive.google.com/file/d/1157QK8ytKqnTMJTOKuxxSXrI7usb29Fi/view?usp=sharing

---

## FEATURES

* Dynamic storytelling that responds to player input.
* Memory system:

  * Short-term memory remembers the last few turns.
  * Long-term memory stores full story history and summaries.
* Summarizer Agent compresses story progress into concise updates.
* World State Agent keeps track of characters, items, quests, and locations.
* Evaluator Agent measures story engagement, coherence, and logical consistency.
* Graph-based architecture using LangGraph for modular design.

---

## SYSTEM ARCHITECTURE

Player Input → Memory Load → Dungeon Master → Summarizer → World State → Evaluator → Memory Update → End

Each node has a specific purpose:

* memory_load: Loads recent and full conversation memory.
* dm: Generates the next part of the story.
* summarizer: Summarizes story progress and saves to long-term memory.
* worldstate: Updates the world’s entities and environment.
* evaluator: Scores gameplay and world consistency.
* memory_update: Stores all new context for future turns.

---

## INSTALLATION STEPS

1. Clone or copy this project into a local folder:
   git clone [https://github.com/yourusername/ai-dungeon-master.git](https://github.com/yourusername/ai-dungeon-master.git)
   cd ai-dungeon-master

2. Create and activate a virtual environment:
   python -m venv venv
   source venv/bin/activate
   (On Windows: venv\Scripts\activate)

3. Install dependencies:
   pip install langchain langgraph openai graphviz rich

Optional (for graph visualization):
sudo apt install graphviz
or brew install graphviz (on macOS)

---

## API KEY SETUP

This project uses the OpenRouter API.
Create an account at [https://openrouter.ai](https://openrouter.ai) and generate an API key.

Add it inside the script:
os.environ["OPENROUTER_API_KEY"] = "your_api_key_here"

Or export it from terminal:
export OPENROUTER_API_KEY=your_api_key_here

---

## HOW TO RUN

Run the Python script:
python ai_dm_project.py

You’ll see:
🎲 AI Dungeon Master Graph Ready!
Type 'quit' to exit.

Then interact:
You: Enter the enchanted forest.
DM: The trees whisper as Aerin steps into the moonlit path…

---

## EXAMPLE FLOW

1. Player enters a command.
2. The system retrieves short-term and long-term memory.
3. The Dungeon Master generates the next story segment.
4. The World State Agent updates all in-game data.
5. The Evaluator provides feedback on engagement and logic.
6. The Summarizer condenses key details and stores them in long memory.

---

## CODE OVERVIEW

Sections:
1–2: Model setup and memory initialization.
3: Shared GraphState definition.
4: Dungeon Master agent (story generator).
5–6: Memory and summarizer agents.
7–8: WorldState and evaluator agents.
9–10: LangGraph configuration.
11: Chat loop and user interaction.

---

## INITIAL WORLD SETUP

A default starting summary seeds the world:
“The world begins in the Kingdom of Eldoria — a realm of magic, knights, and hidden ruins.
A young sorcerer named Aerin and Commander Loran lead the charge to uncover the secrets of Velaris.”

This ensures that the world has context before the player interacts.

---

## GRAPH VISUALIZATION (OPTIONAL)

To visualize the graph:
from langgraph.graph import draw_graph
draw_graph(graph)

Or save it as an image:
dot_graph = graph.get_graph().to_graphviz()
dot_graph.render("dm_graph_visualization", format="png", cleanup=True)

---

## LONG-TERM MEMORY

* Stores both user input and AI responses.
* Automatically adds a summarized version of the story.
* Maintains continuity between gameplay sessions.

---

## FUTURE IMPROVEMENTS

* Add emotional or sentiment-based storytelling.
* Save long-term memory to a database (e.g., Chroma, SQLite, or vector DB).
* Add voice interaction (speech-to-text and TTS).
* Implement scoring feedback to adapt story difficulty.

---

## REFERENCES

* LangChain Documentation: [https://python.langchain.com](https://python.langchain.com)
* LangGraph Documentation: [https://langchain-ai.github.io/langgraph/](https://langchain-ai.github.io/langgraph/)
* OpenRouter API Docs: [https://openrouter.ai/docs](https://openrouter.ai/docs)

---


Would you like me to turn this into a downloadable file (README.txt or README.md) so you can directly add it to your project folder?
