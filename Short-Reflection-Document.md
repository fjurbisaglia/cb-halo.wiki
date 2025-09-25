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