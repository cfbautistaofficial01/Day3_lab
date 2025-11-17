# Cyber Threat Analysis Workshop (Student Guide)

## Objective
You will learn how to analyze three common threats—malicious files, phishing attempts, and DDoS attacks—using real-world, public tools.

### ⚠️ IMPORTANT: SAFETY WARNING

You will be looking at examples of real threats.

* **DO NOT** click on or visit any suspicious links you find.
* **DO NOT** download or run any unknown files.
* We will use special tools or safe "hashes" (fingerprints) to analyze these threats from a safe distance.

---

## Activity 1: How to Analyze a Suspicious File with VirusTotal

**Scenario:** A user emails you a file, but you aren't sure if it's safe. You won't run the file. Instead, you'll check its "hash" (a unique digital fingerprint) against a global database of viruses.

**Tool:** **VirusTotal** (a Google-owned service that scans files against dozens of antivirus engines).

### Step-by-Step Guide:

1.  Open your web browser and go to `https://www.virustotal.com/`.
2.  On the VirusTotal homepage, click the **"SEARCH"** tab (it might also be called "URL" or "HASH").
3.  Copy and paste the following SHA-256 hash into the search bar. This hash is for a **safe test file** called EICAR, which is designed to trigger antivirus scanners without causing any harm.
    ```
    275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f
    ```
4.  Press Enter to search.

### Analysis Questions:

* **Detection:** Look at the "Detection" ratio at the top. How many security vendors (e.g., "68/71") flagged this file as malicious?
* **Names:** What are some of the names the antivirus engines give it? (You'll likely see `EICAR_Test_File` or similar).
* **Conclusion:** You've just confirmed a file is malicious *without ever opening it*. This is a fundamental skill in cybersecurity.

---

## Activity 2: How to Analyze a Phishing URL

**Scenario:** You receive an email with a link to what looks like your bank's website. You suspect it's a fake. You need to prove it by dissecting the URL.

**Tool:** Your own eyes and the **PhishTank** database.

### Step-by-Step Guide:

1.  Go to `https://phishtank.org/`. This is a free, public database of verified phishing links.
2.  Look at the "Recent Submissions" on the front page. We will analyze one that was recently reported.
3.  Find a URL that uses a "subdomain" trick. Here is a real, verified phishing example from PhishTank's database:
    ```
    [http://login.hokkoku.hhhty.com/](http://login.hokkoku.hhhty.com/)
    ```
4.  **DO NOT VISIT THIS URL.** We will only analyze the text of the link.

### Analysis Questions:

* **Who are they impersonating?**
    * The URL contains the words `login.hokkoku`. A quick search for "Hokkoku" reveals it's a real bank in Japan. The target is **Hokkoku Bank**.
* **What is the red flag (the trick)?**
    * To find the *real* domain, read the URL from right to left, starting from the `.com`.
    * The part *just before* `.com/` is the true domain: **`hhhty.com`**.
    * `login.hokkoku` is just a **subdomain** the attacker created. They are hoping you read from left to right and stop reading after `hokkoku`, thinking it's the real site. The real site is `hhhty.com`, which is likely a random, malicious domain.

---

## Activity 3: How to Observe a Live DDoS Attack

**Scenario:** A Distributed Denial of Service (DDoS) attack is when an attacker floods a server with so much junk traffic that real users can't get in. It's hard to imagine until you see it.

**Tool:** **NETSCOUT Cyber Threat Horizon** (a live, global map of DDoS attack traffic).

### Step-by-Step Guide:

1.  Open your browser and go to `https://horizon.netscout.com/`.
2.  You are now looking at a live map of real (anonymized) DDoS attacks happening across the globe. The lines show the source and destination of the attack traffic.
3.  Let the map run for 1-2 minutes.

### Analysis Questions:

* **Observe the map:** Are there any major attacks happening right now? (Indicated by large, bright lines).
* **Check the Stats:** On the left, look at the "Top Attack Sources" and "Top Attack Targets." What countries are most active in attacking and being attacked?
* **Attack Size:** Look for "Max Attack Size." This is measured in Gbps (Gigabits per second). A 10 Gbps attack is enough to take down most small businesses. How big are the attacks you're seeing?
* **Conclusion:** You are visualizing the constant, global-scale nature of cyber conflict. This isn't just a theoretical threat; it's happening every minute of every day.
