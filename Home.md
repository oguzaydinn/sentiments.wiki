<html><head></head><body><h1>Sentiment Analysis using Linked Open Data</h1>
<h2>Project Overview</h2>
<p>This project aims to analyze sentiment in social media communities using ontology-driven natural language processing (NLP). Unlike traditional sentiment systems, this approach incorporates:</p>
<ul>
<li><strong>Community-Specific Lexicons</strong> – Capturing slang, memes, and evolving language.</li>
<li><strong>Ontology-Based Context Understanding</strong> – Detecting sarcasm, negations, and emotions.</li>
<li><strong>Multi-Platform Data Collection</strong> – Fetching discussions from Reddit, Twitter, and other communities.</li>
</ul>
<p>By analyzing public reactions to selected events (such as AI model releases, political debates, and technology announcements), the system uncovers how different communities express sentiment and react over time.</p>
<h2>Tech Stack</h2>

Component | Technology
-- | --
Language | TypeScript (Bun runtime)
Data Collection | Reddit API, Twitter API
NLP & Sentiment | Ontology (RDF + SPARQL)
Backend API | Node.js (Bun with Snoowrap)
Storage | JSON, Optional: MongoDB
Frontend | D3.js for Data Visualization


<h2>How It Works</h2>
<ol>
<li>Fetch data from Reddit and Twitter based on trending topics.</li>
<li>Analyze sentiment with NLP and ontology-based classification.</li>
<li>Compare reactions from multiple communities.</li>
<li>Visualize the results interactively in charts and tables.</li>
</ol>