## ✅ What challenges did you face building the chatbot?

During the development of CB Halo, the most significant challenges came not from building features, but from **integrating multiple advanced AI and cloud services** into a single, coherent, deployable application. These were some of the hardest aspects:

### 🔐 1. API Key Exposure & Rotation

At one point, the OpenAI API key was accidentally committed to the public repository. Once the frontend was deployed and publicly accessible, OpenAI detected the exposed key and automatically invalidated it — causing 500 errors from the backend (Firebase Functions). This caused downtime until a new key was created and securely stored using Firebase's `functions:config:set` system. It also required cleaning up the repo and ensuring the key wasn't cached or accessible anymore.

> 🔄 Lesson learned: rotating keys, using `.env` for local testing, and storing production keys only in `functions.config()`.

---

### 🧠 2. Vertex AI Matching Engine Integration

Setting up **Google Vertex AI Matching Engine** for vector search was by far the most complex part of the stack. Despite having solid documentation, the actual process involved multiple moving parts:

- Creating and deploying a proper **index endpoint** in Vertex.
- Making sure **OpenAI embeddings** were correctly formatted and normalized.
- Matching Firestore documents with their corresponding vector entries.
- Debugging why some queries didn’t return any results despite having close matches.
- Configuring proper access, billing, and quotas in Google Cloud Console.

There were moments when everything seemed wired correctly — but the chatbot returned no relevant data. These silent failures were particularly hard to debug.

---

### 💬 3. Using OpenAI Conversations API

Instead of storing chat messages manually, I decided to use the new **OpenAI Conversations API** to handle threading, context memory, and message management.

However, this introduced new issues:

- Maintaining the thread ID correctly on the frontend and backend.
- Injecting the correct prompt context on each message while preserving previous chat history.
- Avoiding token bloat when threads grew too long.
- Handling errors when threads became invalid or corrupted.

The complexity was higher than using a plain `chat/completions` endpoint but offered more scalable, stateful conversations once set up properly.

---

### ⚙️ 4. Real-Time Configuration via Admin Panel

The settings panel at `/settings` allows updating bot behavior in real time (e.g. temperature, bot name, company tone). Making those changes propagate immediately to prompts, without breaking context or causing inconsistencies, was harder than expected.

It required:

- Dynamic prompt injection logic based on Firestore values.
- Fallback defaults when settings were missing.
- Sanitization to prevent malformed instructions.
- Full reload of configuration on each function call.

Even minor typos in settings could result in weird bot behavior. Testing all edge cases was time-consuming.


-----------

## ⚙️ How the chatbot works

The chatbot is built as a **fully serverless system** powered by Firebase Functions (backend), Angular 20 (frontend), and dynamic configuration stored in Firestore. Here’s a step-by-step breakdown of how it works under the hood:

---

### 🔁 1. Entry Point: `chatRun` Firebase Function

The main HTTP endpoint `/chatRun` is a **`v2` Firebase Function** deployed with:
- CORS enabled  
- Secret-managed OpenAI API Key (`OPENAI_API_KEY`)  
- Memory limit: 512MiB  
- Max 10 instances to avoid traffic spikes  

It only accepts `POST` requests with a JSON payload including:
- `message`: the user’s input  
- `conversationId`: optional, to continue a thread  
- `locale`: browser locale  

It instantiates `ChatEngineService` and delegates the entire chat flow to it.

---

### 💬 2. Chat Flow Management with `ChatEngineService`

This service orchestrates the interaction with the user and handles both logic and response generation:

#### ➤ a) First Turn:
- If there is **no `conversationId`**, a new conversation is created via `OpenAI.conversations.create()`.
- A **personalized welcome message** is generated using `gpt5NanoText()`, with dynamic prompt context based on Firestore settings (company name, tone, industry, etc.).
- The message is stored in the conversation thread using `addItems()`.

#### ➤ b) Continuing a Conversation:

- The full message history is retrieved with `getLastMessages()`.
- The new user message is passed through a **query classifier** (`gpt4Json()`), which:
  - Identifies the user’s **intent**
  - Extracts structured **query** information
  - Returns a fallback **reply** if the user input is ambiguous or incomplete

##### Decision Logic After Query Parsing:

1. **If a valid query is detected** and **required information is sufficient**:
   - The query is embedded using `OpenAI.embed()`
   - The embedding is sent to `Vertex AI Matching Engine` to retrieve the most relevant insurance plans
   - The top results (with metadata) are converted into a **context string**
   - This context is injected into a `gpt5NanoText()` prompt
   - The assistant reply is returned and stored in the conversation thread

2. **If the query is incomplete or vague** (e.g., “I need insurance”):
   - No vector search is performed
   - The assistant uses the fallback `reply` from the `gpt4Json()` response
   - This acts as a **clarifying question**, e.g.:
     > “Can you tell me your destination region and how many days you'll be traveling?”

3. **If the user refers to a previously recommended plan** (e.g., “is the coverage high enough?”):
   - The chatbot recognizes that context **already exists** in the thread history
   - No vector search is performed
   - The system uses the existing context to generate an answer inline

All interactions are stored with `addItems()` in the OpenAI conversation, maintaining context and continuity.

---

### 🧠 3. Semantic Search with Vertex AI Matching Engine

The `VectorSearchService` handles:
- Calling Google’s **Vertex AI Matching Engine** using the user query’s vector embedding
- Matching against a deployed index (`insurances_index_tree_v1`)
- Retrieving top K nearest plans (usually 5)
- Fetching each plan’s metadata from Firestore (`insurances` collection)

The matching plans are converted into a **context string** that includes:
- Plan name  
- Region  
- Medical coverage  
- Daily price  
- Description  

This context is embedded into the final GPT prompt.

---

### 📦 4. OpenAI Service Abstractions

The `OpenAIService2` class wraps all interactions with the [OpenAI Developer API], including:

- `createConversation()` – starts a new thread  
- `getLastMessages()` – retrieves previous messages  
- `addItems()` – appends user and assistant messages  
- `embed()` – generates vector representation of user query  
- `gpt5NanoText()` – generates plain text reply from GPT  
- `gpt4Json()` – parses user message and extracts query as structured JSON

Example output from `gpt4Json()`:
```json
{
  "query": "travel to Europe, coverage over €30,000, under 5€/day",
  "reply": "Great. Would you prefer coverage only for the EU or also worldwide?"
}
```

---

### 🧪 5. Dynamic Prompt Injection

All replies are built with **dynamically injected settings**, loaded in real time from Firestore:

- 🤖 Bot Name  
- 🏢 Company Name  
- 🧭 Company Slogan  
- 🌍 Industry  
- 🗣 Communication Tone  
- 🎛 Temperature  

This makes it possible to change the assistant's behavior and branding **without redeploying** the code. These are fetched by `SettingsService.getSettingsWithDefaults()`.

---

### 🧠 Recap Flow

```text
User Message
     ↓
ChatEngineService.handleUserMessage()
     ↓
Is First Turn?
   ↙        ↘
Yes          No
 ↓            ↓
Create        Fetch Thread
Conversation  →
Generate      Parse Query (gpt4Json)
Welcome       ↓
Message       ┌────────────────────────────────────────────────────────────┐
              │ IF:                                                      │
              │   Query is valid AND enough info => Run Vector Search    │
              │   Query is unclear => Ask follow-up using fallback reply │
              │   Query refers to known plan => Use existing context     │
              └────────────────────────────────────────────────────────────┘
     
Case: Query is valid AND enough info => Run Vector Search 
     
Build Prompt with Context (if needed)
     ↓
Generate Reply (gpt5NanoText)
     ↓
Save to Thread (OpenAI Conversation)
     ↓
Return { reply, conversationId }
```

---