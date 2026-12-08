# Hash DoS

**What it is:** Denial of service attack exploiting predictable hash table collision behavior to degrade O(1) operations to O(n²)

## Normal Hash Table Performance

Hash tables like Go [[maps]] distribute keys across buckets using a hash function. Under normal conditions, keys spread evenly and each bucket contains few entries, providing O(1) average-case lookup and insertion:

> [!example]- Normal Distribution Across Buckets
> ```go
> // Ideal case: keys distributed across buckets
> Buckets:
> [0] → "alice"
> [1] → "bob"
> [2] → "charlie"
> [3] → "david"
> 
> // Lookup "bob": 
> hash("bob") = 1 → check bucket 1 → find immediately → O(1)
> ```

Each operation checks one bucket, examines one entry (or zero if bucket empty), and completes quickly. This is the expected behavior that makes hash tables efficient.

## The Collision Attack

An attacker exploits predictable hash functions by crafting keys that all hash to the same bucket. Instead of distribution, all keys land in a single bucket, forming a long chain:

> [!example]- All Keys Collide to Same Bucket
> ```go
> // Attack scenario: all keys hash to bucket 1
> Buckets:
> [0] → (empty)
> [1] → "key1" → "key2" → "key3" → ... → "key1000"
> [2] → (empty)
> [3] → (empty)
> 
> // Lookup "key500":
> hash("key500") = 1 → scan entire chain → check 500 entries → O(n)
> ```

When lookups become O(n), insertion performance degrades dramatically. Inserting n colliding keys requires checking progressively longer chains:

- Insert key 1: check 0 entries (O(1))
- Insert key 2: check 1 entry (O(1))  
- Insert key 3: check 2 entries (O(1))
- ...
- Insert key 1000: check 999 entries (O(n))

**Total operations: 1 + 2 + 3 + ... + 1000 = 500,000 operations (O(n²))**

Compare with normal distribution:
- 1,000 inserts across different buckets: ~1,000 operations (O(n))

The collision attack creates a 500x amplification factor, turning a fast O(n) operation into an extremely slow O(n²) operation.

## Real Attack Scenario

**Target:** Web server parsing untrusted data (JSON, form data, query parameters) into Go [[maps]].

Vulnerable code appears in many web applications:

> [!example]- Vulnerable Web Handler
> ```go
> func handler(w http.ResponseWriter, r *http.Request) {
>     var data map[string]interface{}
>     json.Unmarshal(body, &data)  // Attacker controls keys!
>     
>     // Process data - if keys collide, this becomes O(n²)
>     for k, v := range data {
>         process(k, v)
>     }
> }
> ```

**If the hash function is predictable and deterministic** (same on all servers), an attacker can:

1. **Offline computation:** Reverse-engineer the hash function (if public algorithm)
2. **Find collisions:** Compute strings that all hash to the same bucket
3. **Craft payload:** Create JSON with 10,000 colliding keys
4. **Send single request:** Small HTTP payload triggers massive work

The attack payload looks innocuous:

> [!example]- Malicious JSON Payload
> ```json
> {
>   "collide1": "x",
>   "collide2": "x",
>   "collide3": "x",
>   ...
>   "collide10000": "x"
> }
> ```

**Result:**
- Inserting 10,000 keys: O(n²) = ~50 million operations
- Server CPU pinned at 100%
- Request processing blocked (server thread busy traversing collision chain)
- Legitimate users cannot access server (denial of service)

**Amplification effect:** A small HTTP request (few kilobytes) consumes massive CPU resources. One attacker sending multiple requests can overwhelm the server.

## Historical Context: 2011 Attacks

In December 2011, security researchers published hash collision vulnerabilities affecting major programming languages, demonstrating practical denial-of-service attacks.

**Affected languages:**
- PHP
- Python  
- Ruby
- Java
- ASP.NET

All used deterministic, predictable hash functions without per-process randomization.

**Attack details:**
- Researchers published collision-finding algorithms for each language's hash function
- Demonstrated finding ~65,000 colliding strings in seconds
- Proof-of-concept attacks crashed production servers
- Attacks were trivial to execute once hash algorithms were known

**Example conceptual attack (Python pre-2012):**

> [!example]- Offline Collision Computation
> ```python
> # Python's hash function was public and deterministic
> # Attacker could precompute colliding strings offline
> 
> def find_colliding_strings(target_count):
>     """Find strings that all hash to same bucket"""
>     collisions = []
>     # Iterate through possible strings until target_count found
>     # Algorithm published in security paper
>     return collisions
> 
> # Compute once, use against any Python server
> collisions = find_colliding_strings(65536)
> 
> # Send as POST data → server spends minutes processing
> ```

**Impact and response:**

The 2011 disclosure triggered emergency patches across the industry:

- **2012:** Python 3.3 added randomized hashing with `-R` flag, later default
- **2012:** Ruby 1.9.3 added random hash seeds  
- **2012:** PHP 5.4 added `max_input_vars` limit and hash randomization
- **2012:** Java 7u6 improved HashMap implementation  
- **2012:** Go 1.0 launched with randomization built-in from day one

**Timeline significance:** Go learned from these attacks before its 1.0 release. The language included hash randomization from the start, making all Go [[maps]] resistant to precomputed collision attacks by default.

## Go's Defense: Random Hash Seed

Go's primary defense is **per-program-run hash seed randomization**. Every time a Go program starts, it generates a random seed used by all hash functions in that process:

> [!example]- Conceptual Hash Seed Usage
> ```go
> // Simplified conceptual model (not actual Go code)
> 
> // On program startup:
> var hashSeed = cryptoRandomSeed()  // Different every run
> 
> // Hash function uses seed:
> func hash(key string) uint64 {
>     return hashFunction(key, hashSeed)
> }
> ```

**How randomization protects:**

The hash function takes two inputs: `hash(key, seed)`. The seed is:
- **Random** - generated at program startup using crypto/rand
- **Secret** - not exposed to external code
- **Per-process** - each server instance has different seed
- **Changes on restart** - restarting the program generates new seed

Same key hashes to **different buckets in different program runs**:

> [!example]- Hash Varies Across Runs
> ```go
> // Program run 1 (seed=12345):
> hash("alice") → bucket 7
> hash("bob")   → bucket 2
> hash("eve")   → bucket 0
> 
> // Program run 2 (seed=67890):
> hash("alice") → bucket 3  // Different bucket!
> hash("bob")   → bucket 9  // Different bucket!
> hash("eve")   → bucket 1  // Different bucket!
> ```

**Why this prevents the attack:**

The attacker cannot precompute colliding keys because they don't know the hash seed. Without knowing the seed:

- Cannot compute `hash(key, seed)` offline
- Cannot determine which keys will collide
- Cannot craft universal payloads that work on all servers
- Each server instance requires separate reconnaissance

The attack shifts from "compute once, attack everywhere" to "must probe each server individually, slowly, and seed changes on restart."

## Secondary Defense: Randomized Iteration

Go also randomizes [[maps]] iteration order, making the same map produce different iteration sequences on each run (detailed in [[maps]] iteration section).

This provides a secondary security benefit:

**Prevents timing-based seed inference:**

An attacker might try to infer the hash seed by:
1. Sending test payloads with different keys
2. Observing response times (longer time = collision occurred)
3. Iterating to reverse-engineer the seed

Randomized iteration order makes this harder because:
- The attacker cannot observe a predictable pattern of which keys collide
- Iteration order doesn't reveal bucket structure
- Response time variations have more noise

While not the primary defense, randomized iteration adds another layer making reconnaissance more difficult.

## Why Predictable Hashing Was Vulnerable

Before the 2011 attacks, most languages used hash functions with these properties:

**Vulnerable characteristics:**
- **Deterministic:** Same input always produces same output
- **Public algorithm:** Hash function implementation was documented/open source
- **No randomization:** Same hash function across all programs and servers
- **Universal:** All Python servers worldwide used identical hashing

**Attack flow with predictable hashing:**

1. **Reverse engineer:** Attacker reads source code or documentation to understand hash function
2. **Compute collisions offline:** Using known algorithm, find keys that hash to same bucket
3. **Craft universal payload:** Create JSON/POST data with colliding keys
4. **Attack any server:** Same payload works on all servers running that language version

**Why this worked:**

> [!example]- Deterministic = Predictable = Exploitable
> ```
> Attacker knows: PHP uses MurmurHash with no seed
> 
> Offline computation:
> hash("Aa") = 5373952
> hash("BB") = 5373952  // Collision found!
> hash("C#") = 5373952  // Another!
> ... find 10,000 more ...
> 
> Attack payload: {"Aa": 1, "BB": 2, "C#": 3, ...}
> 
> Result: GUARANTEED collisions on every PHP server
> ```

The deterministic nature meant attackers could build "collision dictionaries" - lists of colliding strings that worked universally. These dictionaries were published and shared, making attacks trivial to execute.

## Limitations of Randomization

**What randomization protects against:**
- ✅ Offline precomputation attacks (attacker can't compute collisions without seed)
- ✅ Universal payloads (same attack doesn't work on different servers)
- ✅ Persistent attacks (seed changes on restart)

**What randomization does NOT prevent:**
- ❌ Real-time probing attacks (sending test requests to infer seed via timing)
- ❌ Lucky random collisions (random keys might collide by chance)
- ❌ Algorithmic complexity attacks on other operations

**Real-time probing example:**

An attacker could attempt to infer the seed through observation:

> [!example]- Probing Attack Attempt
> ```go
> // Attacker sends test requests:
> 
> Request 1: {"test1": "x"}
> Observe: 10ms response time
> 
> Request 2: {"test2": "x"}  
> Observe: 10ms response time
> 
> Request 3: {"test1": "x", "test2": "x"}
> Observe: 50ms response time ← Collision detected!
> 
> // Repeat with more keys to find collision patterns
> // Eventually might infer seed or find colliding keys
> ```

**Why probing is impractical:**

- **Many requests required:** Finding enough collisions takes thousands of requests
- **Detectable:** Rate limiting and monitoring catch reconnaissance attempts
- **Slow:** Each request takes time, making attack preparation expensive
- **Seed changes:** Restarting the server invalidates all reconnaissance work
- **Different seeds per instance:** Load balancers distribute across multiple servers with different seeds

While theoretically possible, probing attacks are orders of magnitude harder than offline precomputation and easily detected by standard security monitoring.

## Additional Defense Layers

Randomization is necessary but not sufficient. Production systems should implement multiple defense layers:

**1. Request size limits:**
- Limit number of keys in JSON/form data (e.g., max 1000 keys)
- Limit total request body size
- Reject oversized payloads before parsing

**2. Rate limiting:**
- Limit requests per IP address (e.g., 100 requests/minute)
- Limit requests per user/session
- Use exponential backoff for repeated violations

**3. Timeouts:**
- Set maximum request processing time (e.g., 30 seconds)
- Kill requests that exceed timeout
- Prevents single request monopolizing resources

**4. Monitoring and alerting:**
- Monitor CPU usage per request
- Alert on abnormally slow requests
- Track hash collision rates (if instrumented)
- Log and investigate suspicious patterns

**5. Load balancing:**
- Distribute across multiple server instances
- Each instance has different random seed
- Attacker must target each instance separately

**6. Input validation:**
- Validate data structure before parsing into map
- Limit recursion depth
- Sanitize keys to expected format

> [!example]- Layered Defense Example
> ```go
> func handler(w http.ResponseWriter, r *http.Request) {
>     // Defense 1: Request size limit
>     if r.ContentLength > 1024*1024 {  // 1MB max
>         http.Error(w, "Request too large", 413)
>         return
>     }
>     
>     // Defense 2: Timeout
>     ctx, cancel := context.WithTimeout(r.Context(), 30*time.Second)
>     defer cancel()
>     
>     // Defense 3: Limited data structure
>     var data map[string]interface{}
>     decoder := json.NewDecoder(http.MaxBytesReader(w, r.Body, 1024*1024))
>     
>     if err := decoder.Decode(&data); err != nil {
>         http.Error(w, "Invalid JSON", 400)
>         return
>     }
>     
>     // Defense 4: Key count limit
>     if len(data) > 1000 {
>         http.Error(w, "Too many keys", 400)
>         return
>     }
>     
>     // Process with context cancellation
>     select {
>     case <-ctx.Done():
>         http.Error(w, "Request timeout", 408)
>         return
>     default:
>         processData(data)
>     }
> }
> ```

These layers work together: randomization prevents precomputation, size limits bound worst-case work, timeouts prevent resource exhaustion, and rate limiting prevents repeated attacks.

## How This Relates to Go Maps

Go's [[maps]] design incorporates hash DoS protection from the language's inception:

**Built-in protections:**
- **Random seed by default:** Every Go program gets randomization automatically
- **No opt-out:** Cannot disable randomization (security by default)
- **Efficient implementation:** Randomization adds minimal overhead
- **Concurrent write detection:** Runtime detects and crashes on concurrent map writes (prevents another class of bugs)

**Design decisions:**

Go's hash randomization influenced other design choices:

1. **Randomized iteration order:** Since hash buckets are already random, iteration order is randomized to prevent code depending on it (covered in [[maps]] iteration gotchas)

2. **No ordered map in stdlib:** The standard library intentionally doesn't provide ordered maps, encouraging developers to understand that [[maps]] are unordered by design

3. **Comparable key requirement:** Only types that can be safely hashed are allowed as keys, preventing types that would be vulnerable to other attacks

**Trade-offs:**

Randomization has minimal cost but does introduce overhead:

- Hash function must accept seed parameter
- Slightly more computation per hash operation  
- Cannot rely on deterministic hashing for debugging

**Worth it for security:** The minimal performance cost (typically <1% overhead) protects all Go programs from a major class of denial-of-service attacks. Go chose "secure by default" over "fast but vulnerable."

**Why Go got this right:** By launching after the 2011 disclosures, Go incorporated lessons learned from other languages' security incidents. Hash DoS protection was baked into the language specification and runtime from version 1.0, making all Go applications resistant by default.
