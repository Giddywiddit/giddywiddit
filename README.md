<h1>
  Hi, I'm Gideon! 👋🏾 <br/>
  <a href="https://github.com/Giddywiddit">Software Engineer</a> | 
  <a href="https://www.linkedin.com/in/gideon-odutayo-4486912b2/">Computer Science & Applied Mathematics</a> | 
</h1>

<p> 
I'm a <b>Computer Science and Applied Mathematics</b> student passionate about advanced algorithms & applying <b>Artificial Intelligence</b> to develop smart, efficient, and scalable solutions. My work and studies explore the intersection of <b>Software Engineering</b>, <b>AI</b>, <b>Data Driven Systems</b> and <b>Mathematics</b> with a focus on leveraging intelligent algorithms to optimize performance, automate processes and solve real-world problems.
</p>

<h2>💡 Technical Projects:</h2>

<ul>
  <li>
    <a href="https://github.com/Giddywiddit/matchbook"><b>📈 matchbook: Limit Order Book Matching Engine (C++20)</b></a><br/>
    <em>Low-latency matching engine: p99 83 ns and 28M ops/s single-threaded with a zero-allocation hot path (price ladder, object pool, open-addressing id map). Differential and property tested with deterministic replay, validated against 268.7M real NASDAQ messages with exact execution reconciliation, and fault-injection tested: under dropped, reordered and duplicated messages, feed gaps and clock skew, the book stays correct.</em>
  </li>
  <br/>
  <li>
    <a href="https://github.com/Giddywiddit/pqc-scan"><b>🛡️ pqc-scan: Post-Quantum Cryptography Scanner (TypeScript)</b></a><br/>
    <em>Published on npm (<code>npx pqc-scan .</code>). Finds the cryptography in Python, JavaScript, TypeScript, C, C++, Rust and Go code and flags what a quantum computer could break (RSA, DSA, elliptic curves, Diffie-Hellman), so teams can plan their migration ahead of NIST's post-quantum deadlines. Beyond code, it inventories the crypto libraries in npm, PyPI, Go and Cargo lockfiles, reads TLS and SSH settings (nginx, Apache, HAProxy, Envoy, Traefik, Caddy, OpenSSH), checks which key exchange live servers actually negotiate (hybrid ML-KEM or classical, including SMTP, IMAP and Postgres via STARTTLS), and counts what real clients used from access logs. Separates test, vendored and dependency findings; outputs SARIF and a CycloneDX CBOM.</em>
  </li>
  <br/>
  <li>
    <a href="https://github.com/Giddywiddit/Payment-Retry-System"><b>💳 Event-Driven Payment Retry System (Python + FastAPI)</b></a><br/>
    <em>Backend service that processes payments and retries failed ones after 10 min, 1 hr and 24 hr before dead-lettering them. Idempotency enforced by the database, so concurrent duplicate requests create one payment; workers claim a payment atomically so a redelivered task cannot charge twice. Pluggable gateway interface. Stack: FastAPI, PostgreSQL, Redis, Celery and Docker.</em>
  </li>
  <br/>
  <li>
    <a href="https://github.com/Giddywiddit/maynooth-calendar"><b>📅 Maynooth Timetable Calendar (JavaScript + Cloudflare Workers)</b></a><br/>
    <em>Turns the Maynooth University timetable into a live calendar subscription for Google, Apple or Outlook: pick your course, untick the modules you don't take and subscribe. A daily GitHub Actions job pulls every module's classes from the public timetable API, and a Cloudflare Worker builds a personalised iCalendar feed on request. Live at <a href="https://maynooth-calendar.gidz.workers.dev">maynooth-calendar.gidz.workers.dev</a>.</em>
  </li>
  <br/>
  <li>
    <a href="https://github.com/Giddywiddit/SignalClassifierFFTML"><b>🎧 Signal Classifier using FFT & Machine Learning (Python)</b></a><br/>
    <em>Classifies noisy tones by frequency: FFT peak features and a random forest, served by a Flask API in Docker. Any number of classes, set on the command line.</em>
  </li>
</ul>

<h2>🤳🏾 Connect with me:</h2>

[<img align="left" alt="Gideon Odutayo | LinkedIn" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/linkedin.svg" />][linkedin]
[<img alt="Gideon Odutayo | Gmail" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/gmail.svg" />][gmail]

[linkedin]: https://www.linkedin.com/in/gideon-odutayo-4486912b2/
[gmail]: mailto:gideonodutayo08@gmail.com
