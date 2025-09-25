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


## 📚 How we applied Chunking, Embeddings, RAG, and Prompt Engineering

The CB Halo chatbot uses a sophisticated combination of **chunking**, **embeddings**, **RAG (Retrieval-Augmented Generation)**, and **prompt engineering** to deliver accurate, real-time, and context-aware travel insurance recommendations.

Below is a detailed breakdown of how each technique was applied.

---

### 🔗 1. Embeddings + Vector Search (RAG)

We built a full semantic retrieval pipeline combining:

- 🔹 **OpenAI’s `text-embedding-3-small` model** (1536 dimensions)
- 🔹 **Google Vertex AI Matching Engine** for high-performance vector search

#### Embedding Flow:

- All documents in the Firestore collection `insurances` are preprocessed via the `toText()` function, which flattens each policy into a structured descriptive string:
  ```text
  Plan: Global Basic
  Region: Worldwide
  Medical Coverage: €100000
  Price/Day: €3.2
  Details: Coverage includes emergency evacuation, COVID-19, lost luggage...
  ```
- These strings are sent in batches (64 per call) to OpenAI's embedding API using a script in Node.js.
- The embeddings are then **upserted into Vertex AI Matching Engine** using the `upsertDatapoints()` method with unique `datapointId`s that match the Firestore document IDs.

💡 **Firestore remains the source of truth**, and only the vectors are stored in Vertex AI.

---

### 🧩 2. Chunking Strategy

While each policy is relatively short (one-paragraph description + metadata), we applied **manual chunking** by creating a consistent format in `toText()`, ensuring the embedding preserves semantic distinctions across key features:

- Plan Name
- Region
- Medical Coverage
- Price per Day
- Description

This consistent structure ensured that similar plans clustered together in the embedding space, improving the relevance of search results for vague or partially informed queries.

There was no need for automatic splitting or token-based chunking, since all documents were small and well-structured.

---

### 🧠 3. RAG (Retrieval-Augmented Generation)

Once a user provides enough information (destination region, coverage amount, trip type), the query is classified as **CASE 3**, triggering the full RAG flow:

1. The user query is embedded in real-time via OpenAI Embeddings.
2. The resulting vector is sent to Vertex AI Matching Engine (`findSimilarPlans()`).
3. The top 5 matches are retrieved from Firestore, ensuring real metadata access.
4. The results are formatted into a **context string** like:
   ```text
   Plan: Global Basic — €3.2/day — €100,000 coverage — Includes emergency, COVID-19
   Plan: EU Safe — €2.1/day — €30,000 coverage — No coverage for adventure sports
   ```

5. This context string is injected into the assistant prompt using `gpt5NanoText()` to generate the final response.

🧠 The **retrieved context is never modified** by the model — it is only used to shape the generation.

---

### ✍️ 4. Prompt Engineering

Prompt engineering played a critical role in making the assistant:

- Flexible across companies, languages, tones
- Always on-topic
- Able to handle incomplete information gracefully
- Capable of using or ignoring context depending on the state

#### 🎛 Dynamic Prompt Injection

Every interaction is personalized based on real-time Firestore settings:

```ts
botSetting(botName, tone, companySlogan, companyIndustry, companyName)
```

These settings are inserted into all prompts at runtime to customize the assistant without redeploying the code.

#### 🔒 Bot Rules

A static prompt `BOT_RULES` enforces domain control:

```txt
- Only answer questions related to the company or the travel insurance industry.
- If the user asks about something unrelated, politely redirect the conversation back to travel insurance.
- Keep answers short, friendly, and helpful.
```

These rules ensure **guardrails** that prevent hallucination or off-topic conversations.

#### 🧠 Decision-Based Prompt: `userQueryPrompt()`

This is the heart of the intelligence layer.

The assistant chooses between 3 cases:

1. **CASE 1 — Missing info**:  
   Generates a clarifying follow-up question:
   ```json
   { "reply": "Can you tell me the destination region?" }
   ```

2. **CASE 2 — Follow-up within context**:  
   Uses ARC (Active Recommendation Context) to answer follow-up queries:
   ```json
   { "reply": "Yes, the Premium plan includes sports coverage." }
   ```

3. **CASE 3 — Retrieval required**:  
   If all required fields are present or significantly changed:
   ```json
   { "query": "destination=Europe; amountCovered=30000; tripType=vacation" }
   ```

This structured logic ensures the chatbot **avoids unnecessary retrievals**, optimizes token usage, and stays natural.

---

This architecture enabled a robust, brand-flexible, context-aware chatbot that gives **accurate answers fast**, even when the user gives incomplete or vague input.





------

## 🌡️ An Example with Different Temperature Values

In CB Halo, the **temperature** parameter controls how creative or deterministic the assistant's responses are. Lower values (e.g., `0.2`) make the bot more **precise, formal, and consistent**, while higher values (e.g., `0.8–0.9`) make it **more conversational, engaging, or promotional**.

Below is a structured comparison table where the **same user message** is handled with **different temperature values**. You can fill in real examples from your own logs or tests.

---
| Temperature | Description                                | User Message         | Assistant Response                                                                                                                                                               |
|-------------|--------------------------------------------|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **0.1**     | Very safe, neutral, factual                | _I want to travel_   | _That's wonderful! To assist you better, could you please provide the destination region, the amount of coverage you are looking for, and the type of trip (e.g., vacation, business, adventure)?_ |
| **0.4**     | Neutral tone with slight friendliness      | _I want to travel_   | _That sounds wonderful! To assist you with travel insurance, could you please provide the destination region, the amount you wish to be covered, and the type of trip you are planning?_ |
| **0.7**     | Balanced: informative yet friendly         | _I want to travel_   | _That sounds exciting! To assist you better, could you please provide the destination region, the amount of coverage you are looking for, and the type of trip (e.g., vacation, business, adventure)?_ |
| **0.9**     | Very conversational, engaging, expressive  | _I want to travel_   | _Awesome! Let’s make sure your trip is fully covered 😎 Just let me know where you're headed, how much medical coverage you’d like, and what kind of trip it is – adventure, vacation, business?_ |
---

### 📌 Notes:

- All outputs use the **same prompt and context**, only temperature changes.
- This configuration is settable **live** via [cb-halo.web.app/settings](https://cb-halo.web.app/settings) under the `Temperature` field.
- The tone defined (e.g. `professional`, `friendly`) also interacts with temperature to influence output style. In this case for all the examples I used the tone "formal"

This example illustrates how **fine-tuning the temperature lets each company customize the assistant’s personality** to match their brand and audience.

```ts
// Example dynamic injection in the backend
const openaiChat = await openai.chat.completions.create({
  model: 'gpt-4o',
  temperature: config.temperature,
  ...
});
```

--- 



## 🧠 How did you use prompt engineering effectively?

Prompt engineering was a core part of the chatbot’s logic and significantly shaped the user experience. The assistant’s behavior is fully defined by a combination of structured instructions and dynamic context injection.

### 🔧 Modular Prompt Design

We structured the prompt into modular parts:

- **Bot Identity & Tone:** Injected dynamically using settings like bot name, tone, and company slogan.
- **Company Context:** Customized per deployment (industry, branding).
- **Behavioral Rules:** A fixed block of rules enforced consistently across sessions.
- **Structured Output Format:** The assistant is instructed to return either a `"reply"` or a `"query"` object, enabling clear control over the frontend behavior.

This modular approach allowed the assistant to behave differently across companies or tones **without needing separate logic branches or retraining**.

---

### 📊 Use of Cases and Decision Logic

The core of the prompt is a well-defined **decision tree** that lets the assistant self-classify user input into one of three cases:

1. **CASE 1 — Missing info:** Assistant asks for more details to recommend a plan.
2. **CASE 2 — Follow-up (ARC active):** Answers questions based on already recommended plans.
3. **CASE 3 — Ready for new retrieval (RAG):** Triggers vector search with a structured query.

Each case is explained in detail inside the prompt, ensuring the assistant understands when to ask, when to retrieve, and when to simply respond.

---

### 🧠 Active Recommendation Context (ARC)

We introduced the concept of an **Active Recommendation Context**, which helps the assistant decide when to stop searching and start conversing. As long as the user’s follow-up message does not materially change key constraints (like destination or coverage), the assistant will continue replying within the same context, without triggering unnecessary new retrievals.

This logic is **fully handled in the prompt**, making the backend function lighter and more scalable.

---

### 🧬 Real-Time Dynamic Injection

All the dynamic fields in the prompt — such as tone, bot name, company slogan, etc. — are pulled in real time from Firestore via the admin panel. This allows **live updates to assistant personality and branding** without redeploying the code.

---

### 💡 Examples of Effective Prompting

- Preventing off-topic responses (via strict rules at the top).
- Forcing JSON-only outputs, eliminating extra text and formatting errors.
- Guiding assistant to extract structured constraints like `destinationRegion`, `amountCovered`, and `tripType` from natural language.
- Allowing casual language and emojis when `temperature` is high and tone allows for it.
- Detecting when user queries require fresh product recommendations vs when to stay in the current conversation flow.

---

Overall, prompt engineering was used not just to shape **how** the assistant talks, but also **when** it acts — making the assistant capable of managing context, fallback logic, and dynamic configuration purely through its instructions.




## 🚀 What would you improve with more time or resources?

While the current version of the chatbot is fully functional and customizable, there are several areas that could be significantly improved with more time or resources:

---

### 🔄 Automatic Vector Refresh on Product Changes

Although the list of available travel insurance plans can be viewed, edited, and extended via [https://cb-halo.web.app/insurances](https://cb-halo.web.app/insurances), **the vector embeddings are not automatically updated** when plans are modified or new ones are added.

At the moment, embeddings are created in batch and pushed to Google Vertex AI Matching Engine via a script. This means that:

- Editing a product’s description or features **won’t reflect** in vector search results.
- Newly created products **won’t be considered** until a manual re-index is performed.

🔧 **Planned improvement:** Add an automatic background job or function that re-generates and syncs the vector index whenever a plan is created or updated — ensuring that vector search always reflects the latest product data in real time.

---

### 🧠 Smarter Follow-Up Handling

Currently, the assistant detects whether it should ask more questions, provide answers, or trigger a new product search. This logic is embedded in the prompt using rules and context.

However, **some edge cases still require refinement**, such as:

- Detecting subtle changes in user constraints that may or may not trigger a new query.
- Supporting more advanced fallback strategies when the search returns no results.
- Handling edge cases where users ask meta-questions (e.g., “What’s the difference between Standard and Premium?” before any plan was offered).

---

### 📊 Metrics and Analytics Dashboard

Adding a lightweight dashboard to track:

- Number of conversations
- Common user queries
- Top retrieved insurance plans
- Temperature/tone effectiveness

...would help iterate on prompt design and product positioning based on real-world usage data.

---

With these improvements, the CB Halo chatbot could evolve into a more autonomous, secure, and scalable AI assistant for travel insurance — capable of adapting in real time to content, context, and user behavior.
```