# Core Goals of Any System Design

Every system — whether it’s a small personal project or a massive application used by millions — tries to achieve these **5 core goals**.  
Good system design is about balancing these goals according to the needs of the product.

---

## 1. Scalability

**Meaning:**  
The system should be able to handle growth in users, data, or traffic without becoming slow or crashing.

### Small System Example:
- A college student builds a **Notes Sharing Website** for 200 students.
- Later the whole university (10,000 students) starts using it.
- If the system was designed with only one small server and one database, it will become very slow or crash.
- **Good design:** Use a better database + add caching (Redis) so it can handle more users without rewriting everything.

### Large System Example:
- **YouTube / Instagram**
  - Starts with thousands of users → grows to billions of users and videos.
  - They use **horizontal scaling** (thousands of servers), sharding (splitting data), CDNs, and caching.
  - When traffic increases (e.g. during a major event), they just add more servers instead of changing the whole system.

**Why it matters:**  
A system that works for 1,000 users but dies at 100,000 users is useless for a growing product.

---

## 2. Availability

**Meaning:**  
The system should be up and reachable almost all the time. Users should be able to use it whenever they want.

### Small System Example:
- A **local restaurant’s online ordering website**.
- If the website goes down during dinner time, the restaurant loses orders and money.
- Simple solution: Keep a backup server or use a cloud service (like Render, Railway, or AWS) that restarts the app automatically if it crashes.

### Large System Example:
- **WhatsApp / Gmail / Amazon**
  - These systems aim for 99.99% or higher availability (only a few minutes of downtime per year).
  - They use multiple data centers in different cities/countries.
  - If one data center fails, traffic is automatically shifted to another (failover).

**Why it matters:**  
Even a few hours of downtime can cause big financial loss and damage user trust.

---

## 3. Reliability

**Meaning:**  
The system should continue working **correctly** even when some parts fail. It should not give wrong results or lose data.

### Small System Example:
- A **small online fee payment system** for a coaching center.
- If the payment is successful but the system fails to update the student’s record, it creates big problems.
- Good design: Use database transactions so either both things happen (payment + record update) or nothing happens.

### Large System Example:
- **Banking Systems (like your bank’s app) or UPI (PhonePe, Google Pay)**
  - Money should never disappear or get doubled.
  - Even if one server crashes in the middle of a transaction, the system must remain consistent.
  - They use strong consistency, replication, and careful failure handling.

**Difference between Availability and Reliability:**
- **Availability** = Is the system up?
- **Reliability** = Is the system giving correct results while it is up?

---

## 4. Performance

**Meaning:**  
The system should respond quickly (low latency) and handle many requests at the same time (high throughput).

### Small System Example:
- A **portfolio website** or a small blog.
- If the page takes 4–5 seconds to load, visitors will leave.
- Simple improvements: Compress images, use a CDN, enable caching, and optimize database queries.

### Large System Example:
- **Google Search / Netflix / Instagram Feed**
  - Google returns results in less than 0.2 seconds even though it searches billions of pages.
  - Netflix starts playing a video very quickly because of CDNs and smart caching.
  - Instagram loads your feed fast using heavy caching and pre-loading.

**Why it matters:**  
Studies show that even 100–200ms extra delay can reduce user engagement and conversions significantly.

---

## 5. Maintainability

**Meaning:**  
The system should be easy for developers to understand, change, fix bugs, and add new features over time.

### Small System Example:
- A student builds a **Todo App** with messy code (everything in one file, no proper structure).
- After 3 months, even the student himself cannot understand the code to add a new feature.
- Better approach: Use clean structure (separate folders for routes, database, logic) even in small projects.

### Large System Example:
- **Facebook / Uber / Netflix**
  - Hundreds or thousands of engineers work on the same system.
  - If the code is messy, it becomes extremely expensive and slow to make changes.
  - They invest heavily in clean architecture, modular design, good documentation, and testing so that the system remains maintainable for years.

**Why it matters:**  
Most of the cost of software is not in building it the first time — it is in maintaining and changing it for many years.

---

## Summary Table with Real-World View

| Goal                | Small System Example                | Large System Example             | What happens if ignored?                |
|---------------------|-------------------------------------|----------------------------------|-----------------------------------------|
| **Scalability**     | College notes website               | YouTube, Instagram               | System crashes when users increase      |
| **Availability**    | Restaurant ordering website         | WhatsApp, Amazon                 | Users can’t use the service             |
| **Reliability**     | Coaching fee payment system         | Banking / UPI apps               | Wrong data or money loss                |
| **Performance**     | Personal portfolio / blog           | Google, Netflix                  | Users leave because it’s slow           |
| **Maintainability** | Student Todo app                    | Facebook, Uber                   | Very hard and expensive to make changes |

---

## Important Reality

You can **never** maximize all 5 goals at the same time.  
Improving one often hurts another.

For example:
- Making a system extremely reliable and consistent can reduce availability or performance.
- Making it highly scalable can make it more complex and harder to maintain.

**Good system design** means understanding the product’s real needs and making smart trade-offs.

---

