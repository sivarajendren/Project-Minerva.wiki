### Prototyping Roadmap: Phase 2 (Voice & Curriculum MVP)

### 🎯 Goal:
To transition the Minerva system from a text-only interface to a fully functional, local voice-based tutor and integrate the core UK Curriculum Knowledge Base to validate the Curriculum Awareness feature.
☑ Scope:
(1) Voice Interface: Implement a local Speech-to-Text (STT) and Text-to-Speech (TTS) pipeline and integrate it with the Llama 3 LLM and Home Assistant.
(2) Curriculum Awareness: Ingest and test a core UK National Curriculum subset (e.g., Key Stage 2 Mathematics) into the ChromaDB vector store for RAG (Retrieval Augmented Generation).

### Week 5: Giving Minerva a Voice (Voice I/O Pipeline)

Goal:
To create a fully local, responsive, and low-latency voice interface pipeline for the child's interaction. This directly addresses the Phase 1 goal to move from a text-only interface to a voice-enabled one.
Key Tasks (Approx. 8 hours):
(2 hours) STT Implementation: Install and configure a local Speech-to-Text (STT) model (e.g., a highly quantized Whisper or similar model) on the server. The model must run on the GPU to ensure low latency and accuracy.
(2 hours) TTS Implementation: Install and configure a local Text-to-Speech (TTS) library (e.g., Coqui TTS or Piper) to generate Minerva's calm and patient voice. Select a voice model that aligns with the defined persona.
(3 hours) Voice Pipeline Integration: Bridge the STT output to the Llama 3 LLM input, and the LLM output to the TTS input. Use the Home Assistant LLM integration to manage the voice flow and system state (e.g., linking the "Listening" status to the physical device's "Breathing Light").
(1 hour) Latency Testing & Optimization: Conduct rigorous speed tests. The target latency (user speaks to Minerva speaks back) must be under 5 seconds to ensure a natural conversation flow. Focus optimization on model quantization and hardware allocation.
Milestone:
A documented, end-to-end, sub-5-second latency voice pipeline where the child can speak a complex question and Minerva responds verbally using the Socratic method, confirming the Core AI from Phase 1 is now voice-enabled.

### Week 6: The Curriculum Injection (Knowledge Base Integration)

Goal:
To successfully load a critical mass of UK National Curriculum content into the local ChromaDB to enable Minerva's core Curriculum Awareness feature.
Key Tasks (Approx. 6 hours):
(1 hour) Data Curation: Source and clean a text-based data set for a core, manageable curriculum subset (e.g., all UK Key Stage 2 Mathematics learning objectives).
(2 hours) Ingestion Pipeline: Write and execute the Python script to chunk the curriculum data, convert it into embeddings, and ingest them into the existing ChromaDB instance (an artifact from Phase 1).
(2 hours) RAG System Test: Modify the LLM's Master Prompt (Phase 1 artifact) to incorporate Retrieval Augmented Generation (RAG). Test Minerva's ability to answer a specific question that requires retrieval from the new knowledge base (e.g., "What are the four components of a balanced argument in Year 6 writing?").
(1 hour) Curriculum-to-Learning Map Test: Run a final validation session where the child interacts with a RAG-enabled topic. Confirm that the Learning Map (Working Profile) is correctly updated with the specific curriculum objective that the child needs to revisit, closing the core personalization loop.
Milestone:
A validated RAG system that confirms Minerva can retrieve information from the local UK National Curriculum knowledge base and use it to inform both the Socratic tutoring and the personalized updates to the Evolving Learning Map.

### 🏁 Success Metrics for Phase 2:
Metric 1: Voice Responsiveness: The end-to-end voice latency (STT, LLM inference, TTS) must average under 5 seconds.
Metric 2: Curriculum Recall: The RAG system must successfully retrieve the correct curriculum objective from the local ChromaDB in 90%+ of targeted tests.
Metric 3: Persona Maintenance: Minerva's voice responses must consistently adhere to the Socratic method and the positive persona defined in the Phase 1 Master Prompt.

