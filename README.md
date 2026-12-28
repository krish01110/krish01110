<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Krish Gaur, full stack and AI developer" width="100%">
</picture></p>

I'm a final-year B.Tech Computer Science student at The NorthCap University, Gurugram, graduating in 2027. I build web pages, the backends behind them, and apps that put AI to practical use.

**I'm looking for software internships in web, full stack, backend, AI or app development.** The best way to reach me is [LinkedIn](https://www.linkedin.com/in/krishgaur).

## Kaarigo

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kaarigo-dark.svg">
  <img src="assets/kaarigo-light.svg" alt="How Kaarigo works: U2-Net cuts the product out of its photo, Whisper turns the Hindi voice note into text, and Gemini, with Groq as backup, writes a listing in Hindi and English" width="100%">
</picture></p>

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kaarigo-screens-dark.png">
  <img src="assets/kaarigo-screens-light.png" alt="Three Kaarigo app screens: adding a new product with its name, price and stock; the product page with steps to add a photo, describe it by voice, set a price and go on sale; and the artisan's shop in Hindi with product photos and prices" width="100%">
</picture></p>

An app that helps artisans put their products online. They take a photo, describe the product aloud in Hindi, and get back a listing in Hindi and English. It's my final-year project, built in a team of three from a Smart India Hackathon problem statement.

- **How it works:** U2-Net removes the photo's background and Whisper turns the recording into text. Gemini then writes the listing, and the artisan reviews it before it's published.
- **When Gemini is down:** the app switches to Groq, and the photo and recording are saved either way.
- **Behind the app:** a Flutter front end and a FastAPI backend with JWT login, role-based access and PostgreSQL. Every service runs in Docker.
- **Testing:** 428 automated tests cover the backend, AI services and app.
- **My part:** the Flutter app, including login, the guided camera, voice recording, listing review and publishing. I also wrote the testing plan.

## News Digest Agent

<p><a href="https://github.com/krish01110/news-digest-agent">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/news-digest-dark.png">
    <img src="assets/news-digest-light.png" alt="News Digest home page, with a search box and the heading: Five points on today's news, each with its source" width="100%">
  </picture>
</a></p>

Type a topic and it reads the latest headlines, writes a five-point digest that links to its sources, and marks each point positive, neutral or negative. You can then ask questions about the articles it read.

- **How it works:** a LangGraph agent decides which FastAPI service to call next. Qdrant finds the relevant passages and Redis caches finished digests.
- **On the web page:** you watch each step happen live, and can switch to dark mode or Hindi. It's built with HTML, CSS and JavaScript.
- **When the agent skips a step:** fallback code finishes the digest, and the response shows which steps it had to run.
- **Which model it uses:** Gemini by default. OpenAI, Anthropic or a local Ollama model can be swapped in through settings.
- **My part:** the agent, summarizer, RAG pipeline, web page and Docker setup. I built it with Ronit Bajaj, who made the news, sentiment and gateway services.

**[See the code](https://github.com/krish01110/news-digest-agent)**

## Tools I use

<p>
  <img src="assets/tool-html5.svg" alt="HTML" height="32">
  <img src="assets/tool-css.svg" alt="CSS" height="32">
  <img src="assets/tool-javascript.svg" alt="JavaScript" height="32">
  <img src="assets/tool-react.svg" alt="React" height="32">
  <img src="assets/tool-python.svg" alt="Python" height="32">
  <img src="assets/tool-fastapi.svg" alt="FastAPI" height="32">
  <img src="assets/tool-openjdk.svg" alt="Java" height="32">
  <img src="assets/tool-springboot.svg" alt="Spring Boot" height="32">
  <img src="assets/tool-postgresql.svg" alt="PostgreSQL" height="32">
  <img src="assets/tool-redis.svg" alt="Redis" height="32">
  <img src="assets/tool-docker.svg" alt="Docker" height="32">
  <img src="assets/tool-flutter.svg" alt="Flutter" height="32">
  <img src="assets/tool-langgraph.svg" alt="LangGraph" height="32">
  <img src="assets/tool-qdrant.svg" alt="Qdrant" height="32">
  <img src="assets/tool-googlegemini.svg" alt="Gemini" height="32">
</p>
