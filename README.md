<h1>📊 Financial Data Q&amp;A Agent with Groq LLM</h1>

<p>
This project demonstrates how to build an <b>interactive question-answering agent</b> 
over structured financial data (Excel/CSV) using <b>LangChain</b>, <b>Groq LLM</b>, 
and <b>Pandas</b>. The system allows users to query financial datasets in natural language 
and receive not only accurate analytical responses but also 
<b>business-ready polished answers</b>.
</p>

<hr>

<h2>🚀 Features</h2>
<ul>
  <li><b>Excel/CSV Data Analysis</b> – Load financial datasets into Pandas and query them in plain English.</li>
  <li><b>Groq LLM Integration</b> – Uses Groq’s <b>LLaMA-3.1 model</b> for natural language processing, reasoning, and response generation.</li>
  <li><b>LangChain Agent</b> – Employs <code>create_pandas_dataframe_agent</code> to enable reasoning directly on Pandas DataFrames.</li>
  <li><b>Dual-Step Response</b>
    <ol>
      <li><b>Raw Analysis:</b> Executes the reasoning and extracts insights.</li>
      <li><b>Beautification:</b> Refines the raw response into an <b>executive-friendly explanation</b>.</li>
    </ol>
  </li>
  <li><b>Business-Ready Outputs</b> – Ensures insights are concise, polished, and presentation-ready.</li>
</ul>

<hr>

<h2>🛠️ Tech Stack</h2>
<ul>
  <li><b>Python</b> – Data processing and orchestration.</li>
  <li><b>Pandas</b> – For structured financial data handling.</li>
  <li><b>LangChain</b> – Agent framework for reasoning on DataFrames.</li>
  <li><b>Groq LLM</b> – Large language model for analysis and natural language answers.</li>
  <li><b>LangSmith (optional)</b> – For tracing and debugging LLM interactions.</li>
  <li><b>dotenv</b> – Secure API key management.</li>
</ul>

<hr>

<h2>📂 Workflow</h2>
<ol>
  <li><b>Load Data</b> – Import financial data (Excel/CSV) into a Pandas DataFrame.</li>
  <li><b>Create Analysis Agent</b> – Connect Groq LLM with the Pandas DataFrame using LangChain’s DataFrame Agent.</li>
  <li><b>Query in Natural Language</b> – Example: <i>“Which month had the highest profit in 2014? What was the total profit?”</i></li>
  <li><b>Generate Raw Response</b> – The agent computes results directly from the dataset.</li>
  <li><b>Beautify Results</b> – A secondary LLM call rewrites the raw output into a polished <b>executive summary</b>.</li>
</ol>

<hr>

<h2>📊 Example Use Case</h2>
<p><b>Business Scenario:</b><br>
A financial analyst uploads the company’s sales and profit dataset. They ask:</p>

<blockquote>
“Which month had the highest profit in 2014? What was the total profit?”
</blockquote>

<ul>
  <li><b>Raw Output:</b> A technical breakdown with month names and numerical totals.</li>
  <li><b>Beautified Output:</b> <i>“In 2014, the company recorded its highest profit in July, with a total profit of $1.25M. This peak was primarily driven by increased sales in the European region.”</i></li>
</ul>

<hr>

<h2>🔐 Environment Variables</h2>
<p>Ensure you configure the following environment variable in a <code>.env</code> file:</p>
<ul>
  <li><code>GROQ_API_KEY</code> → Your Groq LLM API key.</li>
</ul>

<hr>

<h2>📈 Potential Extensions</h2>
<ul>
  <li>✅ Support for <b>multiple datasets</b> (merging and cross-analysis).</li>
  <li>✅ Deployment via <b>Streamlit or FastAPI</b> for interactive dashboards.</li>
  <li>✅ <b>Visualization support</b> (charts and graphs alongside textual answers).</li>
  <li>✅ Integration with <b>cloud storage</b> (Google Drive, S3, etc.) for enterprise data pipelines.</li>
</ul>

<hr>
