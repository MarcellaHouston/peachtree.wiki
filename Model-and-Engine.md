# Storymap
<img width="3840" height="auto" alt="image" src="https://github.com/user-attachments/assets/664a9fb7-a235-4c7f-99c2-e50908787db6" />

# Engine Architecture
<img width="auto" height="auto" alt="enginearch white" src="https://github.com/user-attachments/assets/3da8e399-71a7-438a-87a9-32184f520114" />


## Components

### Client Frontend
[Backend endpoints consumed by the client](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/app.py#L148-L185) | [Goal, schedule, and suggestion routes](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/app.py#L251-L737) | [Audio-driven routes](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/app.py#L740-L1027)

The client frontend is the user-facing entry point into the system. Although the SwiftUI code is not in this repository, we can still describe its role accurately from the interface it talks to. The phone app signs users up and logs them in, sends CRUD requests for goals and task updates, uploads recorded audio for voice-driven features, and renders the structured JSON responses that come back from the backend. In that sense, the frontend is responsible for interaction and presentation rather than deep business logic.

If we were explaining how this block is implemented, the important point is that it does not need its own planning engine or AI engine. It can lean on normal iOS subsystems and SDKs: SwiftUI for interface state, `URLSession` for authenticated API traffic, and AVFoundation or a similar Apple audio stack for microphone capture. The architecture keeps the mobile app intentionally light. It gathers input, sends it upstream, and updates the UI based on the state the backend computes.

### Main Server Runtime
[Flask bootstrap and shared service wiring](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/app.py#L1-L24) | [Flask CLI jobs](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/app.py#L88-L138) | [Core request orchestration](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/app.py#L148-L1027)

The main server runtime is the coordinating process that turns a collection of subsystems into one application. In this project that runtime is Flask, served in deployment by Gunicorn. This layer authenticates users, validates payloads, chooses which helper library or AI use case to invoke, and combines the outputs of the SQL database, vector database, transcription flow, and LLM responses into a single API contract for the client.

Its implementation is straightforward in code but central in architecture. `app.py` constructs the Flask app, initializes shared interfaces such as the SQL database wrapper, the LLM client entry point, the ChromaDB helper, and the transcription helper, and then defines routes for each feature. Some routes are classic REST handlers, but several are orchestration-heavy pipelines. Creating a goal can trigger AI task generation and weekly schedule regeneration. Weekly recap packages historical progress into an LLM request. Goal guidance chains transcription, semantic extraction, retrieval-augmented prompting, and structured suggestions. Because all of those workflows pass through the runtime, this block is the heart of the system.

---

### Transcription Interface Library
[Transcription helper library](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/transcription/aws.py#L24-L108)

The transcription interface library is the local Python layer that makes AWS Transcribe feel like a normal application helper. Its job is to hide the details of uploading audio, starting a remote job, polling for completion, fetching the transcript, and cleaning up remote artifacts. That abstraction matters because the Flask routes should not need to know the mechanics of the AWS workflow every time they want speech-to-text.

In implementation terms, this library is the adapter between the app and the external transcription service. The routes in `app.py` write incoming audio to a temporary local file and then call functions from `transcription/aws.py`. That helper validates the file type, pushes the audio into S3, invokes AWS Transcribe, waits for the result, and returns plain text. The rest of the backend can then treat speech transcription as if it were a regular function call.

### Transcription API
[AWS Transcribe API call](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/transcription/aws.py#L75-L80)

The transcription API is the external AWS service that performs the actual speech recognition. This block exists outside the app, but it is a major feature dependency because multiple product flows begin with spoken input rather than typed text. Instead of implementing a custom speech engine, the system delegates recognition to AWS Transcribe, which is a better fit for reliability and development speed.

The concrete integration point is the `start_transcription_job` call. Once the local helper has uploaded the audio file to S3, it asks AWS to create a transcription job for that object and then checks the job until it finishes. After completion, the backend downloads the transcript JSON and extracts the final text. So while this block is external, it is tightly integrated into the request lifecycle for spoken goals, spoken reflections, and spoken guidance prompts.

---

### SQL Interface Library
[SQL interface library and CRUD helpers](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/sql_db.py#L41-L104) | [Scheduling and goal progress logic](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/sql_db.py#L195-L404)

The SQL library is the application-facing wrapper around SQLite. It is where low-level persistence becomes domain logic. Rather than scattering raw SQL throughout the Flask routes, the backend funnels storage operations through this library so that scheduling, progress tracking, snoozing, authentication lookups, and task-state transitions all happen in one place with a consistent data model.

This library does more than generic CRUD. It contains the mechanics for rebuilding weekly schedules from availability, updating cumulative completion statistics, removing a snoozed goal’s tasks from the current week, reading a user’s daily assignments, and retrieving authentication tokens and Glicko ratings. In other words, the SQL library is not just a convenience wrapper; it is the place where relational storage is translated into application behavior.

### SQL Database
[SQLite connection initialization](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/sql_db.py#L42-L47)

The database block is the actual SQLite datastore that holds the system’s durable state. This is the authoritative source of truth for users, goals, tasks, schedule snapshots, tokens, and progress counters. Whenever the frontend reloads after logging back in, whenever a goal is created, or whenever the week’s schedule is recalculated, the persisted source of truth is this database.

The connection is established directly through `sqlite3.connect("db.sqlite3", check_same_thread=False)`, followed by foreign key enforcement. That means the app is using a single lightweight embedded database file rather than a separate database server process. For this project, that is a sensible choice: it keeps deployment simple while still supporting structured queries, transactional updates, and reliable persistence on the backend instance.

---

### ChromaDB Interface Library
[ChromaDB interface library](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/chromaDB/chroma_db.py#L9-L151)

The ChromaDB library is the local semantic-memory interface used by the rest of the app. Its role is to store and retrieve talking points in a way that supports retrieval by meaning instead of retrieval by exact identifier. This is especially important for guidance-related use cases, where the system needs to surface the most relevant prior context about a user rather than simply reading the latest row from a relational table.

Implementation-wise, this library loads the embedding model, creates or opens the `talking_points` collection, writes new talking points with structured metadata, and exposes query functions that return the nearest semantically related entries. A useful detail in this implementation is that static traits are always reattached to the result set, so persistent facts about the user are not crowded out by recent conversational memories. That design makes the retrieval layer more stable and more useful to the LLM subsystem.

### Vector Database
[Persistent ChromaDB connection](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/chromaDB/chroma_db.py#L9-L9) | [Collection connection](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/chromaDB/chroma_db.py#L22-L26)

The vector database is the persistent semantic store that backs retrieval-augmented generation. Unlike SQLite, which stores structured records for exact lookup and update, this database stores embeddings and metadata so the application can ask similarity questions such as which prior talking points best match the current guidance request. That is what allows the app to personalize AI output with user history without stuffing all of that history directly into every prompt.

The actual connection happens through Chroma’s persistent client and then through the `talking_points` collection handle. Together, those objects establish a local vector store on disk and configure cosine similarity as the retrieval space. Once connected, the rest of the backend can add documents, query for nearest neighbors, and recover static traits as part of the same memory layer.

---

### LLM Interface Library
[LLMClient class and use-case configuration](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/bedrock/llm.py#L121-L229) | [LLM query, validation, and retry path](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/bedrock/llm.py#L229-L748)

The LLM interface library is the application’s AI control layer. It does not simply forward free-form prompts to a model. Instead, it defines explicit use cases such as generating tasks, generating weekly recap suggestions, extracting semantics, summarizing transcriptions, and extracting talking points. Each use case is paired with a prompt template, a schema, a model strength, and a validation policy. That structure is what makes the AI behavior predictable enough to use inside real product flows.

The implementation centers on `LLMClient`, which loads the correct prompt file, decides whether retrieval is needed, and validates the returned JSON or text shape before the rest of the application trusts it. The externalized query path is especially important because it is responsible for adding contextual information, invoking the lower-level Bedrock client, and retrying with explicit error feedback when the model returns malformed output. This means the LLM interface library behaves less like an unrestricted chatbot wrapper and more like a typed inference service tailored to the app’s features.

### LLM API
[Bedrock client constructor and model selection](https://github.com/MarcellaHouston/peachtree/blob/e77c04f531c26ebf8cfefd7803269e2ffe73f4ee/src/backend/bedrock/llm.py#L9-L29)

The LLM API block is the external model service itself, accessed through AWS Bedrock. In this project, the code selects among three Gemma 3 model variants depending on the requested use case: `google.gemma-3-4b-it`, `google.gemma-3-12b-it`, and `google.gemma-3-27b-it`. That gives the application a way to trade off latency and model strength depending on the complexity of the task.

The constructor for the low-level `_LLM` wrapper is where that model selection happens. It creates a Bedrock runtime client with `boto3`, stores the system instructions, and uses a `strength_map` to choose which Gemma model ID should be queried. The higher-level `LLMClient` then builds on top of that API connection to run structured prompting and validation. So this block is the external reasoning engine, while the interface library above it is the layer that turns that engine into product-specific behavior.
