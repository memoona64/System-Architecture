<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>System Design Notes – Complete Beginner Guide</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #e2e8f0;
      --heading: #38bdf8;
      --accent: #22d3ee;
      --border: #334155;
      --highlight: #fbbf24;
      --success: #4ade80;
      --muted: #94a3b8;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.7;
      padding: 20px;
      max-width: 1000px;
      margin: 0 auto;
    }

    header {
      text-align: center;
      padding: 40px 20px 30px;
      border-bottom: 2px solid var(--border);
      margin-bottom: 40px;
    }

    header h1 {
      font-size: 2.4rem;
      color: var(--heading);
      margin-bottom: 10px;
    }

    header p {
      color: var(--muted);
      font-size: 1.1rem;
    }

    nav {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px 25px;
      margin-bottom: 40px;
    }

    nav h2 {
      color: var(--accent);
      margin-bottom: 12px;
      font-size: 1.3rem;
    }

    nav ol {
      padding-left: 20px;
    }

    nav li {
      margin: 6px 0;
    }

    nav a {
      color: var(--text);
      text-decoration: none;
    }

    nav a:hover {
      color: var(--accent);
    }

    section {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 28px 30px;
      margin-bottom: 30px;
    }

    h2 {
      color: var(--heading);
      font-size: 1.6rem;
      margin-bottom: 18px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--border);
    }

    h3 {
      color: var(--accent);
      font-size: 1.25rem;
      margin: 22px 0 12px;
    }

    p, li {
      margin-bottom: 10px;
    }

    ul, ol {
      padding-left: 22px;
      margin-bottom: 15px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin: 18px 0;
      font-size: 0.95rem;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 10px 12px;
      text-align: left;
    }

    th {
      background: #0f172a;
      color: var(--accent);
    }

    tr:nth-child(even) {
      background: #1a2436;
    }

    .note {
      background: #1e3a5f;
      border-left: 4px solid var(--accent);
      padding: 12px 16px;
      margin: 16px 0;
      border-radius: 0 8px 8px 0;
    }

    .warning {
      background: #3b2f1e;
      border-left: 4px solid var(--highlight);
      padding: 12px 16px;
      margin: 16px 0;
      border-radius: 0 8px 8px 0;
    }

    .tip {
      background: #14352a;
      border-left: 4px solid var(--success);
      padding: 12px 16px;
      margin: 16px 0;
      border-radius: 0 8px 8px 0;
    }

    code {
      background: #0f172a;
      padding: 2px 6px;
      border-radius: 4px;
      font-size: 0.9em;
    }

    footer {
      text-align: center;
      padding: 30px;
      color: var(--muted);
      font-size: 0.95rem;
    }

    @media (max-width: 600px) {
      body {
        padding: 12px;
      }
      header h1 {
        font-size: 1.8rem;
      }
      section {
        padding: 20px;
      }
    }
  </style>
</head>
<body>

<header>
  <h1>System Design Notes</h1>
  <p>Complete Beginner-Friendly Guide • Detailed Explanations with Why</p>
</header>

<nav>
  <h2>Table of Contents</h2>
  <ol>
    <li><a href="#what">What is System Design?</a></li>
    <li><a href="#goals">Core Goals of Any System</a></li>
    <li><a href="#scalability">Scalability – How Systems Grow</a></li>
    <li><a href="#availability">Availability & Reliability</a></li>
    <li><a href="#cap">CAP Theorem</a></li>
    <li><a href="#styles">Common Architecture Styles</a></li>
    <li><a href="#blocks">Main Building Blocks</a></li>
    <li><a href="#databases">Databases</a></li>
    <li><a href="#communication">Communication Between Services</a></li>
    <li><a href="#patterns">Important Design Patterns</a></li>
    <li><a href="#approach">How to Approach a System Design Problem</a></li>
    <li><a href="#guide">Quick Decision Guide</a></li>
    <li><a href="#advice">Final Advice for Beginners</a></li>
  </ol>
</nav>

<!-- 1. What is System Design -->
<section id="what">
  <h2>1. What is System Design?</h2>
  <p><strong>System Design</strong> is the process of deciding how a software system should be structured so that it can handle real-world usage — many users, large amounts of data, failures, and future growth.</p>
  
  <p>It answers questions like:</p>
  <ul>
    <li>How will the system handle 1 user versus 1 million users?</li>
    <li>What happens when one part of the system crashes?</li>
    <li>Where should data be stored?</li>
    <li>How should different parts of the system communicate?</li>
    <li>How do we keep the system fast and available?</li>
  </ul>

  <h3>Two Levels of System Design</h3>
  <table>
    <tr>
      <th>Level</th>
      <th>Focus</th>
      <th>Why it matters</th>
    </tr>
    <tr>
      <td><strong>High-Level Design (HLD)</strong></td>
      <td>Big picture – major components and how they connect</td>
      <td>Helps everyone understand the overall plan and discuss trade-offs</td>
    </tr>
    <tr>
      <td><strong>Low-Level Design (LLD)</strong></td>
      <td>Detailed design of classes, methods, APIs, and data structures</td>
      <td>Needed when developers start writing actual code</td>
    </tr>
  </table>

  <div class="tip">
    <strong>Beginner Tip:</strong> Focus on High-Level Design first. A bad high-level design cannot be saved by good code.
  </div>
</section>

<!-- 2. Core Goals -->
<section id="goals">
  <h2>2. Core Goals of Any System</h2>
  <p>Every serious system tries to achieve these five goals:</p>

  <table>
    <tr>
      <th>Goal</th>
      <th>Simple Meaning</th>
      <th>Real-Life Analogy</th>
      <th>Why it matters</th>
    </tr>
    <tr>
      <td><strong>Scalability</strong></td>
      <td>Can handle growth in users/data/traffic</td>
      <td>A road that can be widened</td>
      <td>A system that works for 1,000 users but collapses at 100,000 is not useful</td>
    </tr>
    <tr>
      <td><strong>Availability</strong></td>
      <td>System is up and reachable most of the time</td>
      <td>A shop that almost never closes</td>
      <td>Users expect services to be available; downtime causes loss of trust and money</td>
    </tr>
    <tr>
      <td><strong>Reliability</strong></td>
      <td>System works correctly even when things fail</td>
      <td>A car that still drives safely with one damaged tire</td>
      <td>Hardware fails, networks break, bugs happen — the system must survive</td>
    </tr>
    <tr>
      <td><strong>Performance</strong></td>
      <td>Responds quickly and handles many requests</td>
      <td>Fast service at a restaurant</td>
      <td>Users leave slow applications</td>
    </tr>
    <tr>
      <td><strong>Maintainability</strong></td>
      <td>Easy to understand, change, and fix</td>
      <td>A house with clear wiring</td>
      <td>Most of the cost of software is in maintaining it over years</td>
    </tr>
  </table>

  <div class="warning">
    <strong>Important Truth:</strong> You cannot maximize all five at the same time. Improving one often hurts another. System Design is the art of making the right trade-offs.
  </div>
</section>

<!-- 3. Scalability -->
<section id="scalability">
  <h2>3. Scalability – How Systems Grow</h2>

  <h3>Vertical Scaling (Scale Up)</h3>
  <ul>
    <li>Make the same machine stronger (more CPU, RAM, disk)</li>
    <li><strong>Pros:</strong> Simple, little code change needed</li>
    <li><strong>Cons:</strong> Has physical and cost limits, single point of failure, becomes very expensive</li>
  </ul>

  <h3>Horizontal Scaling (Scale Out)</h3>
  <ul>
    <li>Add more machines and distribute the work</li>
    <li><strong>Pros:</strong> Can grow almost without limit, better fault tolerance, cost grows more linearly</li>
    <li><strong>Cons:</strong> More complex (requires distributing work, handling consistency, networking)</li>
  </ul>

  <div class="note">
    <strong>Key Insight:</strong> Almost every large modern system (Google, Netflix, Amazon, Meta) relies mainly on <strong>horizontal scaling</strong>.
  </div>
</section>

<!-- 4. Availability -->
<section id="availability">
  <h2>4. Availability & Reliability</h2>

  <h3>Availability (The "Nines")</h3>
  <table>
    <tr>
      <th>Availability</th>
      <th>Downtime per Year</th>
      <th>Common Name</th>
    </tr>
    <tr><td>99%</td><td>3.65 days</td><td>Two nines</td></tr>
    <tr><td>99.9%</td><td>8.76 hours</td><td>Three nines</td></tr>
    <tr><td>99.99%</td><td>52.56 minutes</td><td>Four nines</td></tr>
    <tr><td>99.999%</td><td>5.26 minutes</td><td>Five nines</td></tr>
  </table>

  <h3>How We Improve Availability</h3>
  <table>
    <tr>
      <th>Technique</th>
      <th>What it does</th>
      <th>Why we use it</th>
    </tr>
    <tr>
      <td><strong>Redundancy</strong></td>
      <td>Keep extra copies of important components</td>
      <td>If one fails, another can take over</td>
    </tr>
    <tr>
      <td><strong>Failover</strong></td>
      <td>Automatically switch to a healthy copy</td>
      <td>Manual switching is too slow</td>
    </tr>
    <tr>
      <td><strong>Health Checks</strong></td>
      <td>Continuously test if a service is alive</td>
      <td>You need to detect failures quickly</td>
    </tr>
    <tr>
      <td><strong>Graceful Degradation</strong></td>
      <td>Keep partial functionality when something fails</td>
      <td>Partial service is better than complete failure</td>
    </tr>
  </table>

  <div class="note">
    <strong>Availability</strong> = "Is the system up?" <br>
    <strong>Reliability</strong> = "Is the system giving correct results while it is up?"
  </div>
</section>

<!-- 5. CAP Theorem -->
<section id="cap">
  <h2>5. CAP Theorem</h2>
  <p>In a distributed system (multiple machines), you can only fully guarantee <strong>two</strong> of these three:</p>
  <ul>
    <li><strong>C</strong>onsistency → Every user sees the latest data</li>
    <li><strong>A</strong>vailability → Every request gets a response</li>
    <li><strong>P</strong>artition Tolerance → System works even when network between machines breaks</li>
  </ul>

  <div class="warning">
    <strong>Why Partition Tolerance is required:</strong> Networks <em>do</em> fail. You cannot ignore this reality.
  </div>

  <h3>Practical Choices</h3>
  <table>
    <tr>
      <th>Choice</th>
      <th>What you prefer</th>
      <th>What you sacrifice</th>
      <th>Typical Use Cases</th>
    </tr>
    <tr>
      <td><strong>CP</strong></td>
      <td>Correct data</td>
      <td>Availability during network issues</td>
      <td>Banking, inventory systems</td>
    </tr>
    <tr>
      <td><strong>AP</strong></td>
      <td>System stays up</td>
      <td>Strong consistency (data may be slightly old)</td>
      <td>Social media, feeds, shopping carts</td>
    </tr>
  </table>

  <p>Many modern systems choose <strong>AP + Eventual Consistency</strong> (data becomes consistent after some time if no new updates occur).</p>
</section>

<!-- 6. Architecture Styles -->
<section id="styles">
  <h2>6. Common Architecture Styles</h2>

  <table>
    <tr>
      <th>Style</th>
      <th>Simple Explanation</th>
      <th>Best When</th>
      <th>Main Weakness</th>
    </tr>
    <tr>
      <td><strong>Monolith</strong></td>
      <td>Everything in one application</td>
      <td>Starting out, small team</td>
      <td>Hard to scale parts independently</td>
    </tr>
    <tr>
      <td><strong>Layered (N-tier)</strong></td>
      <td>UI → Business Logic → Database</td>
      <td>Traditional business apps</td>
      <td>Can become rigid</td>
    </tr>
    <tr>
      <td><strong>Microservices</strong></td>
      <td>Many small independent services</td>
      <td>Large teams, complex domains</td>
      <td>High operational complexity</td>
    </tr>
    <tr>
      <td><strong>Event-Driven</strong></td>
      <td>Services communicate via events</td>
      <td>Real-time & async workflows</td>
      <td>Harder to debug</td>
    </tr>
    <tr>
      <td><strong>Serverless</strong></td>
      <td>Cloud runs small functions for you</td>
      <td>Variable traffic, simple backends</td>
      <td>Cold starts, vendor lock-in</td>
    </tr>
    <tr>
      <td><strong>CQRS</strong></td>
      <td>Separate models for reading and writing</td>
      <td>Very different read/write needs</td>
      <td>Extra complexity</td>
    </tr>
    <tr>
      <td><strong>Event Sourcing</strong></td>
      <td>Store every change as an event</td>
      <td>Need full history/audit</td>
      <td>More complex storage & queries</td>
    </tr>
  </table>

  <div class="tip">
    <strong>Beginner Recommendation:</strong> Start with a <strong>Modular Monolith</strong> (one application, cleanly divided into modules). Move to microservices only when you have clear reasons.
  </div>
</section>

<!-- 7. Building Blocks -->
<section id="blocks">
  <h2>7. Main Building Blocks of a System</h2>

  <table>
    <tr>
      <th>Component</th>
      <th>Responsibility</th>
      <th>Why it exists</th>
      <th>Common Examples</th>
    </tr>
    <tr>
      <td><strong>Load Balancer</strong></td>
      <td>Distributes traffic across servers</td>
      <td>Prevents overload + improves availability</td>
      <td>Nginx, HAProxy, AWS ALB</td>
    </tr>
    <tr>
      <td><strong>Application Server</strong></td>
      <td>Runs your business logic</td>
      <td>Executes the actual application code</td>
      <td>Node.js, Spring Boot, Go</td>
    </tr>
    <tr>
      <td><strong>Database</strong></td>
      <td>Permanent data storage</td>
      <td>Stores data reliably</td>
      <td>PostgreSQL, MySQL, MongoDB</td>
    </tr>
    <tr>
      <td><strong>Cache</strong></td>
      <td>Extremely fast temporary storage</td>
      <td>Databases are relatively slow</td>
      <td>Redis, Memcached</td>
    </tr>
    <tr>
      <td><strong>CDN</strong></td>
      <td>Serves static files close to users</td>
      <td>Reduces latency for images, CSS, JS</td>
      <td>Cloudflare, CloudFront</td>
    </tr>
    <tr>
      <td><strong>Message Queue</strong></td>
      <td>Asynchronous communication</td>
      <td>Absorbs traffic spikes + decouples services</td>
      <td>Kafka, RabbitMQ, SQS</td>
    </tr>
    <tr>
      <td><strong>Object Storage</strong></td>
      <td>Stores large files</td>
      <td>Cheap and highly scalable</td>
      <td>Amazon S3</td>
    </tr>
    <tr>
      <td><strong>API Gateway</strong></td>
      <td>Single entry point for clients</td>
      <td>Handles auth, rate limiting, routing</td>
      <td>Kong, AWS API Gateway</td>
    </tr>
  </table>
</section>

<!-- 8. Databases -->
<section id="databases">
  <h2>8. Databases</h2>

  <h3>SQL vs NoSQL</h3>
  <table>
    <tr>
      <th>Type</th>
      <th>Strengths</th>
      <th>Weaknesses</th>
      <th>Best For</th>
    </tr>
    <tr>
      <td><strong>SQL (Relational)</strong></td>
      <td>Strong consistency, complex queries, transactions</td>
      <td>Harder to scale horizontally</td>
      <td>Structured data, money, strong relationships</td>
    </tr>
    <tr>
      <td><strong>NoSQL</strong></td>
      <td>Easy horizontal scaling, flexible schema</td>
      <td>Weaker consistency, limited complex queries</td>
      <td>Large scale, flexible data, high traffic</td>
    </tr>
  </table>

  <h3>Important Techniques</h3>
  <ul>
    <li><strong>Replication</strong> → Copies of data on multiple machines (improves availability and read scaling)</li>
    <li><strong>Sharding</strong> → Splits data across multiple databases (improves write scaling)</li>
    <li><strong>Indexing</strong> → Makes reads fast (at the cost of slightly slower writes)</li>
    <li><strong>Caching</strong> → Avoids hitting the database for frequent data</li>
  </ul>
</section>

<!-- 9. Communication -->
<section id="communication">
  <h2>9. Communication Between Services</h2>

  <table>
    <tr>
      <th>Style</th>
      <th>How it works</th>
      <th>Pros</th>
      <th>Cons</th>
    </tr>
    <tr>
      <td><strong>Synchronous</strong> (REST, gRPC)</td>
      <td>Caller waits for response</td>
      <td>Simple to understand</td>
      <td>Caller is blocked, risk of cascading failures</td>
    </tr>
    <tr>
      <td><strong>Asynchronous</strong> (Message Queues / Events)</td>
      <td>Caller sends message and continues</td>
      <td>Better resilience and scalability</td>
      <td>Harder to track full request flow</td>
    </tr>
  </table>

  <div class="tip">
    <strong>Rule of Thumb:</strong> Prefer asynchronous communication when the caller does not need an immediate response.
  </div>
</section>

<!-- 10. Patterns -->
<section id="patterns">
  <h2>10. Important Design Patterns</h2>

  <table>
    <tr>
      <th>Pattern</th>
      <th>What it solves</th>
      <th>Why it is useful</th>
    </tr>
    <tr>
      <td><strong>Cache-Aside</strong></td>
      <td>How to use cache correctly</td>
      <td>Most common and flexible caching approach</td>
    </tr>
    <tr>
      <td><strong>Circuit Breaker</strong></td>
      <td>Prevents repeated calls to a failing service</td>
      <td>Stops cascading failures</td>
    </tr>
    <tr>
      <td><strong>Retry with Backoff</strong></td>
      <td>Handles temporary failures</td>
      <td>Avoids overwhelming a recovering service</td>
    </tr>
    <tr>
      <td><strong>Rate Limiting</strong></td>
      <td>Controls how many requests a user can make</td>
      <td>Protects system from overload or abuse</td>
    </tr>
    <tr>
      <td><strong>Bulkhead</strong></td>
      <td>Isolates resources</td>
      <td>One failure does not bring down everything</td>
    </tr>
    <tr>
      <td><strong>Saga</strong></td>
      <td>Manages distributed transactions</td>
      <td>Avoids slow and brittle two-phase commits</td>
    </tr>
    <tr>
      <td><strong>CQRS</strong></td>
      <td>Separates read and write concerns</td>
      <td>Allows independent optimization</td>
    </tr>
    <tr>
      <td><strong>Event Sourcing</strong></td>
      <td>Stores changes instead of final state</td>
      <td>Provides full audit trail and history</td>
    </tr>
  </table>
</section>

<!-- 11. Approach -->
<section id="approach">
  <h2>11. How to Approach a System Design Problem</h2>

  <ol>
    <li>
      <strong>Clarify Requirements</strong><br>
      Functional requirements (what the system should do) + Non-functional requirements (scale, latency, availability).<br>
      Ask questions about users, traffic, consistency needs, etc.
    </li>
    <li>
      <strong>Estimate Scale</strong> (Back-of-the-envelope)<br>
      Daily Active Users, Requests per second, Storage growth, Read/Write ratio.
    </li>
    <li>
      <strong>Draw High-Level Design</strong><br>
      Major components and data flow.
    </li>
    <li>
      <strong>Identify Bottlenecks</strong><br>
      Where will the system struggle first?
    </li>
    <li>
      <strong>Add Scalability & Reliability</strong><br>
      Caching, Load Balancing, Replication, Sharding, Queues.
    </li>
    <li>
      <strong>Discuss Trade-offs</strong><br>
      Why did you choose one approach over another?
    </li>
    <li>
      <strong>Think About Failures</strong><br>
      What happens if the database goes down? What happens if the cache fails? What happens during network issues?
    </li>
  </ol>
</section>

<!-- 12. Decision Guide -->
<section id="guide">
  <h2>12. Quick Decision Guide</h2>

  <table>
    <tr>
      <th>Situation</th>
      <th>Recommended Starting Point</th>
    </tr>
    <tr>
      <td>New project, small team</td>
      <td>Modular Monolith</td>
    </tr>
    <tr>
      <td>Need to scale reads</td>
      <td>Caching + Read Replicas</td>
    </tr>
    <tr>
      <td>Need to scale writes</td>
      <td>Sharding</td>
    </tr>
    <tr>
      <td>High and variable traffic</td>
      <td>Horizontal Scaling + Load Balancer</td>
    </tr>
    <tr>
      <td>Strong consistency required (e.g. money)</td>
      <td>SQL + CP system</td>
    </tr>
    <tr>
      <td>High availability, can accept slight delay</td>
      <td>NoSQL + AP system</td>
    </tr>
    <tr>
      <td>Real-time notifications or feeds</td>
      <td>Event-Driven + Message Queue</td>
    </tr>
    <tr>
      <td>Complex queries and reports</td>
      <td>CQRS (separate read models)</td>
    </tr>
    <tr>
      <td>Full audit history needed</td>
      <td>Event Sourcing</td>
    </tr>
  </table>
</section>

<!-- 13. Final Advice -->
<section id="advice">
  <h2>13. Final Advice for Beginners</h2>

  <ol>
    <li>Always start simple.</li>
    <li>Measure and find the real bottleneck before optimizing.</li>
    <li>Design for failure — assume things will break.</li>
    <li>Prefer boring, proven technology over new shiny tools.</li>
    <li>Learn by designing real systems (URL Shortener, Twitter, WhatsApp, YouTube, Uber, etc.).</li>
  </ol>

  <div class="note">
    System Design is not about memorizing patterns. It is about understanding forces (scalability, consistency, complexity, cost, team size) and making deliberate trade-offs.
  </div>
</section>

<footer>
  Happy Learning! • Made for complete beginners
</footer>

</body>
</html>
