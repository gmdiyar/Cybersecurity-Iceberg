# Cybersecurity-Iceberg

<img src="Cyber Iceberg.png">

# Tier 1

## Phishing
Phishing is a technique designed to attack human error instead of the software. Usually this is in the form of the attack pretending to be a trustworthy employee for a big company or someone of authority. Knowing where you bank, for example, is a potential way for attackers to get you to trust them. They often use lookalike domains and webpages that actually send your credentials to them while giving you an error. This is easy to do since you can rip the HTML and CSS of any website easily. Only ever give your information when you are 100% certain of the person you're speaking to. No company will call you with urgency asking for credentials; they don't really need that. This is becoming much more sophisticated of an attack with the advancements of AI and face/voice deepfakes so be careful.

## Weak/reused Passwords
Weak passwords are easy to guess either using brute force or wordlists attacks using tools like *john the ripper*. Kaspersky, a cybersecurity solutions and research company, ran a test where they tried brute forcing accounts using real wordlists the got from the dark web. They found that 48% of account password could be cracked in under one minute, 60% in under an hour, and 68% in a day. Check if your password is A, already compromised, and B, strong enough to endure brute force attacks.

# Tier 2

## SQL injection
SQL injection happens when an application builds a database query by pasting user input directly into a string, like `"SELECT * FROM users WHERE name = '" + input + "'"`. If the input contains SQL syntax, such as ' OR 1=1 --, the database runs it as code instead of treating it as data. Depending on the query, an attacker can skip logins, dump entire tables or change records. It's one of the oldest web bugs and still common. The fix is well understood. Parameterized queries (prepared statements) keep the query structure separate from the values, so input can never be read as SQL.
