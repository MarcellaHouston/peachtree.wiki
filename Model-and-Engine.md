# Storymap
<img width="3840" height="auto" alt="image" src="https://github.com/user-attachments/assets/664a9fb7-a235-4c7f-99c2-e50908787db6" />

# Engine Architecture
<img width="auto" height="auto" alt="enginearch white" src="https://github.com/user-attachments/assets/3da8e399-71a7-438a-87a9-32184f520114" />


## Components
### Client Frontend (iPhone)
- Stream voice input through the backend to the voice handler
- Send CRUD messages through the backend
- Receive CRUD messages from the backend
- Updates UI based on the state received from the backend

### Backend (Flask)
- Heart of the model
- Uses SQLite to help the UI and DB communicate
- Consults the vector database for RAG-dependent LLM requests
- Consults the LLM API and parses its output to create embedded AI systems for various goal-updating tasks
- Streams the voice input to the voice handler and forwards the transcript to the LLM API 

### Database (SQLite)
- A single centralized DBMS running on an AWS instance
- Stores user info, goal info, etc.

### Vector Database (ChromaDB)
- Analyze a query to fetch the most relevant historic records of a user for the LLM API to use
- Used for informing the LLM goal guidance
- Sentiments from voice transcription service are stored in here

### LLM API (AWS Bedrock using Google Gemma model)
- Heart of Reach's novel features
- Using information of a created class and historic user data from the vector database to guide the goal, creating actionable steps, etc.
- Make automatic micro-adjustments to user goals to make them difficult yet achievable to individual users
- Parse voice transcript information to backend to be stored for later / adjust goal
- Summarize week goal progress as weekly recaps, as well as end-of-day check-ins for modifying goal progress, etc.

### Voice Handler
- Takes audio from frontend and temporarily turns it to a .m4a audio file
- Sends audio to the transcription API for transcribing
- Forwards the transcription back to the backend

### Transcription API (AWS Transcribe)
- Transcribe user voice for later parsing via LLM API