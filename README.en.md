# QS CODE: your whole project, under inspection

[العربية](README.md) | Original on the website: [qscode.ink/en/fact-sheet](https://qscode.ink/en/fact-sheet) | Last updated: 28 December 2026

**We built QS CODE to be the strongest platform in the world for scanning code, auditing it and finding vulnerabilities.**

QS CODE is a Saudi platform that competes on method: a complete inspection that does not stop at the code, but goes through your project layer by layer: code, libraries, secrets, sign-in, data, servers and the live website. Then it puts one report in front of you: the problem, where it is, what it can cost, and how to fix it.

- **35 checks** in 7 parts, working together on one project.
- **More than 1,800 rules**, over 370 of them written by us. A rule is the pattern of one specific problem we look for.
- **10 languages** in which we follow what a user types until it reaches the place where it does harm.
- **One report** in Arabic and English, for the manager, the developer and the security lead.

**Contents**

- [1. Who we serve](#section-1)
- [2. When to use it](#section-2)
- [3. How we inspect](#section-3)
- [3.1 The journey of a scan, step by step](#section-3-1)
- [3.2 How we read code](#section-3-2)
- [3.3 How we set severity](#section-3-3)
- [3.4 How we reduce wrong findings](#section-3-4)
- [4. The full guide: 35 checks](#section-4)
- [4.1 Behind the scenes: 11 checks](#section-4-1)
- [4.2 Routes: 5 checks](#section-4-2)
- [4.3 Personal data: 1 check](#section-4-3)
- [4.4 Back end: 9 checks](#section-4-4)
- [4.5 Front end: 2 checks](#section-4-5)
- [4.6 Malicious code and specialised checks: 4 checks](#section-4-6)
- [4.7 Servers: 3 checks](#section-4-7)
- [5. The fields and their global categories](#section-5)
- [6. The report](#section-6)
- [7. Why QS CODE](#section-7)
- [8. Languages, platforms, prices and how your code is protected](#section-8)
- [9. Frequently asked questions](#section-9)
- [10. The limits of the service](#section-10)

<a id="section-1"></a>

## 1. Who we serve

We serve everyone who owns a digital project, builds one, takes delivery of one, or answers for one.

| Who | What they gain |
|---|---|
| Large organizations and companies | See their projects and websites in one dashboard, on one scale, and know which one needs a decision today. |
| Mid-sized companies | Bring security, quality and compliance into one scan instead of a tool for each. |
| Startups | Ship fast, while we scan what changes on GitHub before and after it is merged. |
| Development teams | Get the file, the line, the reason and the ways to fix it, and see what is new and what is gone since the last scan. |
| Security teams | Follow the danger from the user's input to the point of harm, with the likely attack and how to prevent it. |
| Compliance and privacy teams | Know where personal data is collected, stored and shared, and prepare the record of processing and the evidence. |
| Freelancers | Hand over the work with a report that shows what was checked. |
| Students | Learn from their own projects: every finding has an explanation, an example and a fix. |
| Project and store owners | Know the state of what they paid for, and ask the developer the right question. |

<a id="section-2"></a>

## 2. When to use it

- **During development:** we scan a GitHub repository on every change that reaches the main branch or a pull request from the same repository. A pull request is the review of a change before it is accepted.
- **Before handover, on either side:** scan the project before the last payment, or before you deliver it to your client.
- **Before launch:** find the forgotten key and the open page before the first visitor arrives.
- **After launch:** watch what changes in the code, and scan the live website as the internet sees it.
- **When preparing for compliance:** turn the requirements of the Saudi Personal Data Protection Law into a clear list with evidence.
- **For code written by AI:** check what the assistant wrote before you trust it: missing sign-in, sample data, or a page that calls a route that does not exist.
- **For code written by hand:** get a second look that never tires and never flatters.

<a id="section-3"></a>

## 3. How we inspect

Our strength is the method. We do not look at one corner and judge the whole project. We go through seven layers, and each layer has a question.

| Layer | Its question | What we do |
|---|---|---|
| Access | Who can get in, and what can they see once inside? | Inspect routes, sign-in, sessions and each user's permissions. |
| Input | Where does what the user types end up? | Follow it from the field to the database, the server's commands or the page. |
| Secrets | What is exposed? | Search the files and the repository's history for keys and passwords. |
| Libraries | What is old, what is vulnerable, and where did it come from? | Match libraries with published vulnerabilities, and check their source, licence and end of support. |
| Personal data | Where does the data go? | Trace how it is collected, stored and shared, and compare that with the law's requirements. |
| Server and cloud | Is the server set up safely? | Review container, cloud, database and automated deployment files. |
| Website and quality | What does the visitor see, and can the code grow? | Scan the live website and its speed, and measure complexity, duplication and unfinished work. |

**How does each check complete the others?**
Each layer gives the others their meaning, so we bring them together in one report.

- A vulnerable library is news. When we know that your code really imports it, and in which file, it becomes a priority.
- An open route is a finding. When its input also reaches the database, it is a door.
- A password in a settings file is a problem. When the database port is open as well, it is urgent.
- A passing test is reassuring. When it was switched off or forced to pass, we tell you.

When the evidence is complete, we say so: this is a danger. When part of it cannot be seen in the code, we give you one specific question. You answer it once, and your answer stays with the report.

<a id="section-3-1"></a>

## 3.1 The journey of a scan, step by step

From the moment you connect to the last line of the report, your project goes through eight stages. Each stage has a clear job and a benefit to you.

| Stage | What happens | What it means to you |
|---|---|---|
| 1. Permission | You choose the repository, and we take read-only permission. | We cannot change a single line, and you withdraw the permission whenever you like. |
| 2. Isolation | A new machine is prepared for this scan alone, and we make sure it is isolated before any file reaches it. | Your project never meets another client's project. |
| 3. Closing | The code reaches the machine, which is then closed to the internet before the scan starts. | The scan reads your code, and there is no way for it to leave to the internet. |
| 4. Understanding | We recognise the project's languages, frameworks, routes and libraries, and what is working code and what is a test or an example. | We judge your project as it is, not by one mould for everyone. |
| 5. Inspection | The checks work side by side, each in its own field. If one breaks, the others go on. | You see the scan's progress, and one part never loses you the whole. |
| 6. Connection | We put the results next to each other: which one confirms another, and which ones describe the same problem? | Fewer findings, with a clearer meaning. |
| 7. Judgement | We set each finding's severity, and separate a visible danger from a question that needs your answer. | You know where to start and what can wait. |
| 8. Delivery | The report reaches your dashboard, compared with the scan before it. Then the machine and all it holds are destroyed. | The results stay with you, and your project does not stay with us. |

A live website's scan has a shorter journey: first we make sure the website is yours, then we read it from the outside as a visitor sees it, with no attack and no form sent.

<a id="section-3-2"></a>

## 3.2 How we read code

Code is not understood from one word. The same line can be dangerous in one place and sound in another. So we read with four looks:

- **A look at the line:** does it hold a pattern known to be dangerous, such as old encryption or a written secret?
- **A look at the journey:** where did the value come from, where does it end, and did it pass something that protects it on the way?
- **A look at the meaning:** what is this part for? A payment page, a sign-in or an admin panel? Each has its own mistakes.
- **A look around it:** libraries, server settings, deployment and tests. The problem may be outside the code altogether.

**An example of the difference.** A query reads an order number from the link. The first look sees an ordinary query. The second sees that the number came from the visitor. The third asks: did the code make sure this order belongs to that person? Here appears the problem that the line alone does not show.

<a id="section-3-3"></a>

## 3.3 How we set severity

Severity is not an opinion. We ask how easy the problem is to exploit, how large the harm is and how strong the evidence is, then give the finding its level. For published library vulnerabilities we rely on their published global rating (CVSS).

| Level | What it means | When to fix it |
|---|---|---|
| Critical | An open door: exploited directly, and it reaches your data or your server. | Before anything else. |
| High | Easy to exploit, with great harm. | As soon as possible. |
| Medium | Needs another condition with it, or its harm is limited. | In the coming work. |
| Low | Its impact is small. | With maintenance work. |
| For information | A piece of information, or a question not proven to be a vulnerability. | When you review the question. |

<a id="section-3-4"></a>

## 3.4 How we reduce wrong findings

A report full of alarms that mean nothing is ignored, and the real danger is ignored with it. So we work by these principles:

- **One problem is not repeated:** when two checks describe the same problem in the same place, we keep the more precise description.
- **Evidence before judgement:** what lacks enough evidence is put as a question, not declared a danger.
- **Place has a meaning:** we do not hold a trial page inside the tests to account as if your customers opened it. We still search there for secrets and malicious code.
- **Nothing is hidden in silence:** a finding on a file built by a tool stays, with a note that the fix belongs in its source.
- **Your answer is respected:** when you answer a finding and it closes, we do not ask you again while the code in its place stays as it was.
- **We say what we did not see:** a check that did not run appears in the report by name, and we never write "healthy" about something we did not look at.

Even so, we may be wrong about a finding. That is why each one carries its reason and its place, so you can verify it yourself.

<a id="section-4"></a>

## 4. The full guide: 35 checks

This is what we inspect, check by check. Under each one are the kinds of problem it looks for, how many there are in the platform's own code, why it matters, and an example.

<a id="section-4-1"></a>

## 4.1 Behind the scenes: 11 checks

### 1. Secret detection

- **We look for:** keys to cloud services such as AWS, Azure and Google Cloud, payment keys such as Stripe, keys for GitHub, GitLab, Slack, OpenAI, Anthropic, Twilio, Shopify and Telegram, private encryption keys, access tokens, passwords written in the code, and a secret disguised as ordinary text.
- **Kinds:** more than 220 patterns, in the current files and in Git history, the earlier versions of those files.
- **Why it matters:** you close the door before someone else finds its key.
- **Example:** a payment key the developer deleted from the file a year ago, still kept in the repository's history.

### 2. Identifying the service and type of exposed keys

- **We look for:** which service the exposed key belongs to, and whether it has the form of a real key or is an empty frame or a public text that resembles one.
- **Kinds:** keys of 8 services: GitHub, GitLab, Slack, Stripe, OpenAI, Anthropic, SendGrid and npm.
- **Why it matters:** you know which account to open first to revoke the key. The check runs in a machine closed to the internet, so your key is sent to no one. Treat every exposed key as if it works.
- **Example:** the key appears with the name of the service that issued it, so you revoke it there and issue a new one.

### 3. Libraries scan

- **We look for:** libraries with published vulnerabilities, indirect libraries that another library brought in, and the version that fixes each one. A library is ready-made code by someone else that your project uses.
- **Kinds:** published vulnerabilities across 10 registries: npm, PyPI, Maven, NuGet, Go, Packagist, RubyGems, crates.io, pub.dev and Hex.
- **Why it matters:** you update only what is needed, and you know the safe version.
- **Example:** five vulnerabilities in one library, all fixed by one update. We group them into one item.

### 4. Reach of library vulnerabilities into the code

- **We look for:** whether your code imports the vulnerable library, and in which files, or whether it came with another library and your code never names it.
- **Kinds:** 2 answers: used in your code, with the place, or not named in it.
- **Why it matters:** you start with the vulnerability that touches you.
- **Example:** two vulnerable libraries. One is in the payment page, the other is named by no file. You start with the first.

### 5. Library source scan

- **We look for:** a name one letter away from a well-known library, a library fetched without encryption, straight from Git, or from outside the official registry, an extra index that lets someone replace your private library, and an index whose certificate is not verified.
- **Kinds:** 6.
- **Why it matters:** you catch the fake library before it runs in your project.
- **Example:** one missing letter in a library's name, and the command installs one an attacker wrote.

### 6. End-of-support scan

- **We look for:** a version that no longer gets security fixes, and one whose support is about to end, in Python, Node.js, PostgreSQL, Ubuntu, Debian, Alpine and Django.
- **Kinds:** 2, across 7 products.
- **Why it matters:** you plan the upgrade before it becomes an emergency.
- **Example:** a server running a version whose maker has stopped fixing its vulnerabilities.

### 7. Unused libraries scan

- **We look for:** installed JavaScript and Python libraries that no code or settings file names.
- **Kinds:** 2, one for each ecosystem: npm and PyPI.
- **Why it matters:** you remove what adds size and attack surface for nothing.
- **Example:** a chart library tried once, and still installed with every deployment.

### 8. Licences scan

- **We look for:** a licence that requires you to publish your code even when you offer it as an online service, one that may require you to publish the whole product's code when you distribute it, and one whose obligations stay with the library itself.
- **Kinds:** 3 levels of obligation, for npm and PyPI libraries.
- **Why it matters:** you know your legal obligations before a sale or an investment.
- **Example:** an AGPL library inside a closed commercial product.

### 9. Workflow scan

- **We look for:** permissions wider than needed, secrets passed all at once or shown in the log, a command a stranger could inject, an outside step that is not pinned to its version or is no longer maintained, a build cache that can be poisoned, a condition that can be bypassed, credentials written in the file, a private build server open to outside code, and automatic updates with no safety delay. A workflow is the file that builds and deploys your project automatically on GitHub.
- **Kinds:** more than 25.
- **Why it matters:** you protect the road your code takes to your customers.
- **Example:** an issue title anyone can write turns into a command the build server runs.

### 10. Script files scan

- **We look for:** a program downloaded from the internet and run at once, an encoded command decoded and run, a connection that hands the machine to an attacker, a crypto miner, wiping a database or a file system, a delete with a variable that may be empty, encryption switched off, a switch that disables sign-in, a magic password, a redirected library source, a command that runs on install or when Python starts, a program posing as a known tool, sending data to a chat, a throwaway address or a bare number, a file anyone can write to, and tampering with scanning tools.
- **Kinds:** 20.
- **Why it matters:** you know what the scripts do before they do it.
- **Example:** an install script fetches a file from an unknown address and runs it with full permissions.

### 11. Disabled checks scan

- **We look for:** a test that always passes, a skipped test, a test that runs alone and switches off the rest, a result forced to pass, a step turned off, a security warning silenced in a line, a file or the settings, a file that excludes parts from scanning, deleted tests, and coverage set to zero.
- **Kinds:** 13.
- **Why it matters:** you can tell a healthy project from one whose alarms were switched off.
- **Example:** every test is green, because the command was written to pass whatever happens.

<a id="section-4-2"></a>

## 4.2 Routes: 5 checks

A route is the address that receives a request in your system, such as the orders page.

### 12. Route protection scan

- **We look for:** a route that changes data without sign-in, one that shows private data without sign-in, an admin route that does not check for an admin, a record opened by someone who does not own it, and an outside notification accepted without a signature.
- **Kinds:** 5.
- **Why it matters:** you know the open doors in your system by name.
- **Example:** a customer changes the order number in the link and sees someone else's order.

### 13. Sign-in scan

- **We look for:** a password stored as plain text or with a weak hash, a short or default password or no password rules, sign-in with no limit on attempts, a sign-in token that is unsigned, unchecked, never expires or lasts too long, a signing key written in the code, and a role read from the user's own browser.
- **Kinds:** 12.
- **Why it matters:** you protect your customers' accounts from guessing and impersonation.
- **Example:** a user changes one word in their browser and becomes an administrator.

### 14. Cache and sessions scan

- **We look for:** a personal page saved and shown to someone else, on the server, in the browser or in the delivery network, an unprotected session cookie, a long session, a session key written in the code, a sign-in token inside a link, a request another site forges in the user's name, an internal error shown to a visitor, open debug pages, and text shown without cleaning.
- **Kinds:** 15.
- **Why it matters:** no customer sees another customer's data.
- **Example:** the “My account” page was cached, and another visitor saw it with someone else's name.

### 15. Input tracing

- **We look for:** what the user types reaching a database query (SQL and NoSQL), a system command, code that is executed, a file path, the page (XSS), a visitor redirect, a request the server sends (SSRF), a template, a user directory (LDAP) or an XML query (XPath).
- **Kinds:** 11 dangers.
- **Why it matters:** you see the whole journey: where the value came in, where it arrived, and what an attacker does with it.
- **Example:** a crafted text in a search field makes the page show the whole database.

### 16. Cross-file input tracing

- **We look for:** input that enters in one file, passes through a second, and reaches the danger in a third.
- **Kinds:** the dangers of the check above, between files, in 9 languages: JavaScript, TypeScript, Python, PHP, Java, C#, Kotlin, Swift and Dart.
- **Why it matters:** you find what is invisible to anyone reading one file at a time.
- **Example:** a number read in the routes file reaches an unsafe query in the database file.

<a id="section-4-3"></a>

## 4.3 Personal data: 1 check

### 17. Requirements of the Personal Data Protection Law (PDPL)

- **We look for:** a form that collects data without consent, consent that cannot be withdrawn, no way to see, correct or delete one's data, personal data in logs or links, sending it to a third party, real people's data in the code or the tests, sensitive data with no visible protection, and a privacy policy that is missing or lacks its contact, retention, rights or transfer-abroad terms.
- **Kinds:** 16, linked to a readiness list of 19 requirements, of which we count those that apply to your project.
- **Why it matters:** you prepare with evidence from your own code, not with guesses.
- **Example:** the national ID number is written to the system log on every sign-up.

<a id="section-4-4"></a>

## 4.4 Back end: 9 checks

The back end is the code that runs on the server, where the visitor never sees it.

### 18. Code scan

- **We look for:** a system command or a query built from text, code executed from text, data unpacked in a way that can run code, an encryption certificate that is not verified, a weak hash, debug mode left on, a written secret, an open redirect, any website allowed to read replies, text put in the page without cleaning, a sign-in token kept in browser storage, an unprotected cookie, a token whose signature is not checked, protection from forged requests turned off, and a file path, template or request chosen by the user.
- **Kinds:** 50 patterns in JavaScript, TypeScript, Python, PHP, Java and Go.
- **Why it matters:** you catch known mistakes before they become incidents.
- **Example:** certificate checking was turned off during a trial, and the line reached production.

### 19. Security code scan

- **We look for:** old encryption or encryption that shows the pattern beneath it, weak hashes, codes that can be predicted, an unprotected cookie, an XML reader that opens the server's files, and in Python also unsafe temporary files and old unencrypted connections.
- **Kinds:** more than 75 in Python, and 8 in Java.
- **Why it matters:** you find code that is dangerous by nature, whatever the input.
- **Example:** a password reset code made of numbers that can be predicted.

### 20. Business logic and trust scan

- **We look for:** in money: a price sent by the buyer, a payment accepted because of the return page, a balance spent twice, and a payment notice accepted again. In accounts: an admin known by an unverified email, a message that reveals an account exists, a reset link that never expires, sessions that survive a password change, locking someone else's account, and an account linked without proof. In data: a list that shows everyone, a request that can write any field, the role included, and a secret in a log or a temporary file. In requests: an address the server opens or sends the visitor to, code the user chooses, a time or a network address believed as sent, a shared attempt limit, and an open debug route or admin page. In files: uploads with no size limit, under their original name, or in a public place.
- **Kinds:** 25.
- **Why it matters:** you find the code that works perfectly and costs you money.
- **Example:** the buyer changes the price to one riyal before sending, and the server accepts it.

### 21. System completeness scan

- **We look for:** a page that calls a route that does not exist, a function never written, postponed work, sample data, a made-up person, filler text, a duplicate route, an undocumented setting, and a default that differs between two files.
- **Kinds:** 9.
- **Why it matters:** you know what is finished and what only looks finished.
- **Example:** a fine “Export” button that calls an address nobody built.

### 22. Build integrity scan

- **We look for:** a syntax error in Python, a type error in TypeScript, a broken package file, a broken lock file, and a lock file that disagrees with the library list in npm and in uv. A lock file fixes the version of every library.
- **Kinds:** 6.
- **Why it matters:** you know the project builds before deployment day.
- **Example:** the developer added a library and did not update the lock file, so the build fails on the server.

### 23. Dead code detection

- **We look for:** functions, classes and parts in JavaScript, TypeScript and Python that nothing calls.
- **Kinds:** 1.
- **Why it matters:** less to read, maintain and secure.
- **Example:** an old copy of the discount calculation that the new developer takes for the working one.

### 24. Complexity measurement

- **We look for:** functions with so many branches that they are hard to understand and change.
- **Kinds:** 1, in two degrees: complex, and very complex.
- **Why it matters:** you know where the next change will cost you most.
- **Example:** one function that branches into so many paths that testing them all is hard.

### 25. Duplication detection

- **We look for:** code copied in more than one place.
- **Kinds:** 1.
- **Why it matters:** you fix a mistake once, not in every copy.
- **Example:** the tax calculation is copied in three files, and was corrected in two.

### 26. Project analyzer

- **We look for:** in order: a large file, a crowded or deep folder, a duplicate file, a missing readme or ignore file, and a committed file of private settings. In upkeep: no lock file, vulnerability reporting policy, automatic updates, code owner or licence, tests that nothing runs, and libraries with no version. In use: a page with no link to it, a route nothing calls, and a file nothing imports. In isolation: a container with the server's full power, an extra permission, a share in the server's network or folders, control of the container engine, or its protection turned off.
- **Kinds:** 23.
- **Why it matters:** you see the project as a whole house, not as scattered files.
- **Example:** a `.env` file with the production settings, committed with the code.

<a id="section-4-5"></a>

## 4.5 Front end: 2 checks

### 27. Live site scan

- **We look for:** a refused certificate or one about to expire, old encryption, a site that does not move visitors to the encrypted connection, unprotected session cookies, tracking that starts before consent, another site allowed to read replies, a page that can be embedded in a deceptive site, the server's type and version shown, missing HSTS, CSP, X-Content-Type-Options and Referrer-Policy settings, exposed sensitive files such as `.env` and `.git`, and server services the internet can reach.
- **Kinds:** 23. We also ask the site's server about 14 services, among them MySQL, PostgreSQL, MongoDB, Redis, Docker and remote desktop.
- **Why it matters:** you see your website as a stranger sees it.
- **Example:** the site's database answers any machine on the internet.

### 28. Site speed and ease-of-use scan

- **We look for:** slow loading, barriers for people with disabilities, what weakens the page in search engines, and departures from sound browser practice.
- **Kinds:** 4 areas: performance, accessibility, search engines and best practices.
- **Why it matters:** you keep the visitor who was about to leave.
- **Example:** a huge image on the first page delays the content.

<a id="section-4-6"></a>

## 4.6 Malicious code and specialised checks: 4 checks

### 29. Safe security scan of the site from the outside

- **We look for:** error messages that reveal internal details, forms with no protection from forged requests, old libraries in the browser, unencrypted content inside an encrypted page, visible internal network addresses, and open folder listings.
- **Kinds:** it reads the replies of the public pages themselves, with no attack and no form sent.
- **Why it matters:** you know what your website tells anyone who watches it quietly.
- **Example:** an error page shows the path of the files on the server.

### 30. Malicious files and hidden code

- **We look for:** a page that runs a visitor's commands on the server, code that is downloaded and run at once, code that gathers secrets and sends them, reads the machine owner's keys, or reports the machine on install, a program disguised as an ordinary file or with two names, code inside a picture, code that is scrambled, reversed or pushed out of sight, invisible text, code inside an office document, a ready program nobody can review, and an antivirus trial file.
- **Kinds:** 15 signs.
- **Why it matters:** you notice the back door even when its name looks innocent.
- **Example:** a file named as an invoice whose content is a Windows program.

### 31. Mobile apps

- **We look for:** an unencrypted connection, accepting any certificate, a secret kept unencrypted on the phone, a backup that takes the app's data out, a released app that can be debugged, a part or a data store open to other apps, a written signing password, a trial key, trusting certificates the user adds, a query built from text, and a page inside the app that reads files, calls the app's code or ignores a certificate warning.
- **Kinds:** 14, in the code of Android, iOS, Flutter and React Native.
- **Why it matters:** you protect the customer's data on the phone and on its way to your server.
- **Example:** the sign-in token is kept in an ordinary file on the phone.

### 32. C# and ASP.NET projects

- **We look for:** old encryption, accepting any certificate, reading data in a way that can run code or accept any type, a sign-in token that is not fully checked, a query built from text, a page that shows text without cleaning, input protection turned off, debug mode deployed, developer errors shown to visitors, any website allowed, and a database password in the settings.
- **Kinds:** 12.
- **Why it matters:** you check business systems built on Microsoft's platform in their own language and server settings.
- **Example:** a deployed website with its debug mode still on.

<a id="section-4-7"></a>

## 4.7 Servers: 3 checks

### 33. Containers and infrastructure scan

- **We look for:** a container running with the highest permission, an unfixed version, certificate or signature checking turned off, an open management port, a container that shares the server's network and processes, public cloud storage, a database or disk without encryption, a network open to everyone, wide cloud permissions, and logs that are not enabled.
- **Kinds:** more than 1,200 rules, in Dockerfile, Kubernetes, Terraform, CloudFormation, Serverless, ARM and Bicep.
- **Why it matters:** you fix the server while it is still a file, before it is an exposed server.
- **Example:** one line in Terraform makes customers' files public.

### 34. Container images scan

- **We look for:** high and critical vulnerabilities with a published fix, inside the public image your app is built on. The image is the ready-made system your code runs on.
- **Kinds:** 1, grouped for each image with its vulnerabilities and the command that fixes them.
- **Why it matters:** you close vulnerabilities that never appear in your own code.
- **Example:** your code is sound, and the system beneath it has a vulnerability fixed months ago.

### 35. Database settings and who can reach it

- **We look for:** a table without row protection, protection turned off, a policy that lets everyone add or change, permissions for everyone or from any machine, an account with full power, a password inside an SQL file, a database deployed with no password, a weak one or an open port, and Firebase rules that let a visitor read, write, create or reach files.
- **Kinds:** 16.
- **Why it matters:** you know who can reach your data, from the project's files and without entering your database.
- **Example:** a customers table any visitor can read from a browser.

<a id="section-5"></a>

## 5. The fields and their global categories

Specialists know these checks by global names. This is what we offer in each.

| Field | Global category | What we offer |
|---|---|---|
| Cybersecurity | SAST: analysing code without running it | Input tracing, vulnerability patterns, sign-in and sessions. |
| Secrets | Secrets Detection | Files and Git history, with more than 220 patterns. |
| Libraries | SCA: analysing libraries | Published vulnerabilities, real use, source and end of support. |
| Licences | License Compliance | npm and PyPI licences, in three levels. |
| Cloud and servers | IaC Security: scanning infrastructure files | Containers, Kubernetes, cloud and databases. |
| Containers | Container Scanning | Vulnerabilities in the public image that have a fix. |
| Delivery chain | CI/CD Security: safe build and deployment | GitHub workflows and script files. |
| Website | Passive Web Scanning: reading the site from outside | Security settings, certificate, and exposed files and services. |
| Performance | Web Performance and Accessibility | Speed, accessibility, search engines and best practices. |
| Mobile | Mobile Code Analysis | Android, iOS, Flutter and React Native code and settings. |
| Code quality | Code Quality | Complexity, duplication, dead code, completeness and build integrity. |
| Business logic and payment | Business Logic | Price, payment, balance and who owns a record. |
| Data protection | Privacy Readiness | The Saudi Personal Data Protection Law (PDPL). |

<a id="section-6"></a>

## 6. The report

Everything above ends in one ordered report.

- **Score:** a number out of 100 and a clear verdict: healthy, needs attention, or danger. A project with an open critical danger never gets a high score.
- **Priority:** what cannot wait comes first, then what follows, then what time allows, then the questions waiting for your answer.
- **Impact:** what can really happen, in clear words with an example.
- **Place:** the file and the line.
- **Likely attack:** who may exploit the problem, how, and how to prevent it.
- **Steps to fix:** more than one way when there is more than one, and the next scan judges by the result.
- **A ready fix instruction:** copy it to the coding assistant you use, so it fixes the cause and does not hide the finding.
- **Comparison:** what is new and what is gone since the last scan. A check that did not run is never counted as a fix.
- **Your answers are kept:** answer a finding and it closes, with your answer on record. If the code there changes, it opens again.
- **Malicious code warning:** if the scan finds signs of tampering or malicious code, your dashboard shows a warning, what may happen and how to prevent it.
- **Export:** PDF and a text file, in Arabic or English, and a separate privacy report.

| Reader | What they take from the report |
|---|---|
| Manager | The score, the verdict, what needs a decision, and where the project is heading. |
| Developer | The file, the line, the reason, the ways to fix it, and an instruction ready for a coding assistant. |
| Security or compliance lead | Likely attacks, what was checked and what was not completed, the list of requirements, a draft record of processing, and evidence. |
| Project owner | What the problem is, what it can cost, and what to ask whoever built the project. |

**Three complete examples.** Real results from scanning a sample store we wrote for this document, with the mistakes put there on purpose.

### Example one: text in a link reads the whole database

- **Finding:** what the user types goes straight into a database query (SQL injection).
- **Severity:** critical.
- **Place:** `routes/orders.py:12`
- **Impact:** a crafted text in the link can read the database or change what is in it.
- **Question for the developer:** why does the input go into the text of the query instead of being passed as a separate value?
- **Fix:** pass the value as a separate parameter, use a database layer, or limit the value to a fixed list.

### Example two: the buyer chooses the price

- **Finding:** the price or amount comes from the buyer.
- **Severity:** high.
- **Place:** `routes/checkout.py:11`
- **Impact:** the buyer changes the amount to one riyal before sending, and takes the full product.
- **Question for the developer:** does the server work out the price itself from the database?
- **Fix:** calculate the amount on the server from the product itself, and confirm payment from the payment gateway's signed notice.

### Example three: the customers table is open to any visitor

- **Finding:** the “customers” table has no row protection, and the browser connects to the database directly.
- **Severity:** critical.
- **Place:** `supabase/migrations/0001_customers.sql:1`
- **Impact:** anyone who opens the site can read customers' names, phone numbers and addresses, or change them.
- **Question for the developer:** where is row protection turned on for this table?
- **Fix:** turn on row protection, and tie every row to its owner.

Three different layers: input, business logic and the database. One report.

### The dashboard: your project in front of you between scans

The report tells you what was found. The dashboard shows you the whole project and tells you where to start. It works on phone and computer, in Arabic and English.

| Page | What you see |
|---|---|
| What do I do now? | The fixes in order, the most dangerous first, each with its place in the code. |
| Scan areas | The state of every area: healthy, with findings, or not scanned yet. |
| Findings | Everything the scan found, filtered by category or severity. |
| System map | The parts of your project and the links between them, as we found them in the code. |
| Request path | A request's journey from the button to the database, and the checks that guard each stop. |
| System parts | Each part in numbers: its files, lines and findings. |
| Project files | The largest file in each part, whether it has grown too large, and how many files it should become. |
| Scan log | What happened in each scan, and where the findings are heading from one scan to the next. |

### The Personal Data Protection Law: the list of 19 requirements

We read 15 requirements from the code and one from your live website, and ask you about 3 whose answer does not appear in code. We count only what applies to your project, so your dashboard may show fewer than 19.

| Group | Requirements | Place in the law |
|---|---|---|
| Privacy policy (5) | A published policy, a way to make contact about data, how long it is kept, the person's rights, and any transfer outside the Kingdom. | Articles 4, 12, 13, 18 and 29 |
| The person's rights (3) | People see their data and take a copy, correct it, and delete their account and data. | Articles 4 and 18 |
| Consent (3) | Consent before collecting, withdrawing it at any time, and no tracking before the visitor agrees. | Articles 5, 6 and 13 |
| Protecting the data (4) | Sensitive data is protected, tests use made-up data, and no personal data sits in logs and links, or in the code. | Articles 1, 11 and 19 |
| Third parties (1) | Those who receive the data are known and named in the policy. | Articles 8 and 29 |
| The organization (3) | A person responsible for data protection, an impact assessment, and policies approved by management. | Articles 12 and 22, and Article 32 of the Implementing Regulation |

Each requirement has its meaning in one sentence, its evidence from your code or your answer, and the steps to meet it. If the scan finds a file on your website open to visitors, a 72-hour clock starts with 5 steps: stop the leak, assess what was exposed, notify SDAIA, notify the people concerned if it may harm them, and document what you did. This is a technical guide. The legal judgement belongs to the competent authority.

<a id="section-7"></a>

## 7. Why QS CODE

Our goal is for QS CODE to be the strongest platform in the world for scanning, auditing and finding vulnerabilities. This is what we build it on:

- **We inspect the whole project:** 35 checks across 7 parts, in one dashboard.
- **We trace, not only search:** we follow input between lines and files to the point of danger.
- **We understand business logic:** price, payment, balance and who owns a record. Mistakes that never look like a fault, because the code works.
- **We explain:** every finding has a reason, an impact, an example and a fix. The manager understands it, and the developer carries it out.
- **We start from Arabic:** a report written in Arabic from the start, with an English one beside it.
- **We know the Saudi market:** a check of its own for the Personal Data Protection Law, with a list of 19 requirements of which we count those that apply to your project, a draft record of processing, and tracking of the 72-hour deadline after a data breach.
- **We find the alarm that was switched off:** we tell you if the project's tests were disabled or its warnings silenced.
- **We charge for scan time:** by the second, not by the number of developers, with no monthly subscription.

In the categories global platforms are known for, we offer SAST, SCA, secrets detection, IaC scanning, container images, licences and CI/CD security. In the same report we add business logic, the live website and its speed, mobile, code quality and the Personal Data Protection Law.

Do not settle for our word. Scan the same project with us and with others, and compare by these questions:

| Question | Our answer |
|---|---|
| Will I know where the problem is? | Yes: the file and line when it is in the code, and the address when it is on the website. |
| Will my manager understand the report? | Yes: a verdict, a score and an impact in clear words, in Arabic and English. |
| Does it cover more than code? | Yes: libraries, servers, the website, personal data and mobile. |
| Will I know what was not checked? | Yes: the report names it. |
| How do I pay? | By real scan time, and your minutes do not expire. |

<a id="section-8"></a>

## 8. Languages, platforms, prices and how your code is protected

| Field | Supported |
|---|---|
| Input tracing | JavaScript, TypeScript, Python, PHP, Go, Java, C#, Kotlin, Swift and Dart. In Go within one file, and in the others between files too. |
| Mobile | The code of Android, iOS, Flutter and React Native, and the settings of APK and IPA files. |
| Cloud and servers | Docker, Kubernetes, Terraform, CloudFormation, Serverless, ARM and Bicep. |
| Code repositories | GitHub, GitLab and Bitbucket. |
| Live websites | Websites hosted on Railway or Vercel, once you connect the account so we know the site is yours. |

**When a scan runs:** it starts when you connect. On GitHub it runs again on every change that reaches the main branch or a pull request from the same repository, as long as your balance has minutes. On GitLab, Bitbucket and websites, press “Scan now”, once every 4 hours.

**Prices:** creating an account and connecting are free, and every new account gets 10 free scan minutes, once.

| Minutes | Price, VAT included |
|---|---|
| 600 | SAR 99 |
| 1,400 | SAR 199 |
| 2,300 | SAR 299 |
| 4,000 | SAR 499 |

Or top up with an amount you choose, from SAR 10, at 60 minutes for every SAR 10. We charge completed scan time by the second. Waiting and failed scans are not charged, and minutes you buy do not expire.

**How your code is protected:**

- **Read-only:** we read and change nothing, and you can disconnect at any time.
- **Isolation:** every repository scan has a machine of its own, closed to the internet during the scan and destroyed after it.
- **We do not run your code:** we only read and analyse it.
- **We do not keep your project:** only the findings remain. A finding may show the line with the problem, with the secrets the scan recognises hidden.
- **No training:** neither your code nor its results are used to train AI, and we do not sell your data.
- **Your account:** two-step verification is required, by a code from an authenticator app or by face or fingerprint, and each organization's data is kept apart from the others'.
- **Where it is processed:** the Netherlands, outside Saudi Arabia.
- **Deletion:** you delete your account yourself. What remains afterwards, and for how long, is in the privacy policy.

<a id="section-9"></a>

## 9. Frequently asked questions

**What is QS CODE?**
A Saudi platform for scanning and auditing code and websites, built to be the strongest in the world at finding vulnerabilities. It runs 35 checks on your project and gives you one report with the problem, its place, its impact and its fix.

**Is QS CODE the same as a QR code?**
No. A QR code is a square symbol read by a camera. QS CODE is a platform that scans code and websites, at qscode.ink.

**How do I scan my project's code?**
Create an account and connect the repository from GitHub, GitLab or Bitbucket. The scan starts, then you read the report. You install nothing on your machine.

**How do I know if my store or app is secure?**
Start by scanning it. Connect its code, connect its website if it is on Railway or Vercel, then fix what the report puts first.

**AI wrote my code. Should I scan it?**
Yes. We scan it with the same checks: security, business logic, sample data and unfinished parts.

**A developer handed me a project. What should I do before the last payment?**
Scan it before you accept it, and send them the report. Every finding has the place, the question and the way to fix it.

**Which languages do you scan?**
We trace input in JavaScript, TypeScript, Python, PHP, Go, Java, C#, Kotlin, Swift and Dart. We also scan the code of Android, iOS, Flutter and React Native apps, and server and cloud files.

**How long does a scan take?**
Usually minutes, depending on the project's size. You pay for its real time, by the second.

**Can anyone see my code, and do you keep it?**
No screen in the platform shows your project's files to anyone, our team included. We do not keep the project after the scan: it is scanned in an isolated machine that is destroyed afterwards.

- **The code:** technical access is possible only during the scan, for the authorised operations staff who run the scan servers, and for the hosting provider within its role. The purpose is to run the service and fix its faults.
- **Scan results in the team's dashboard:** the team sees the repository's name and branch, the state of its last scan, the number of findings by severity, and an alert if signs of malicious code appear. It is not shown a finding's text, file name or line number. The purpose is to follow how scanning works and notice danger.
- **Scan results in the database:** they may include the line of the problem. They stay stored while your account exists, and the authorised operations staff who run the database can technically reach them, as can the hosting provider within its role. The purpose is to run the service, fix its faults and keep backups.

**Do you detect malicious code?**
We look for its signs: a back door in a page, code hidden in a picture, a command that downloads a program and runs it, or a program posing as another. If we find one, a warning appears in your dashboard. No scan finds all malicious code, which is why we say signs.

**How do I know where to start fixing?**
Open the page “What do I do now?”. Its steps are in order, the most dangerous first, each with its place and the way to fix it.

**Do you change my code?**
No. Our access is read-only. We explain the fix and prepare an instruction you can copy to your coding assistant. The decision is yours.

**Can you help me with the Personal Data Protection Law?**
Yes. We find where personal data appears in the code, measure your readiness against those of the 19 requirements that apply to your project, and prepare a draft record of processing.

**Why does my dashboard show fewer than 19 requirements?**
Because we count only what applies to your project. For example, if no live website is connected, the requirement on tracking before a visitor agrees is not counted.

**Is the scan continuous?**
On GitHub, yes: on every change that reaches the main branch or a pull request from the same repository. Elsewhere you ask for it with one press.

**What is your accuracy rate?**
We measure the scan internally on public tests and develop it on that basis. We have not published a rate yet.

**How much does it cost?**
You start free with 10 minutes, then buy from SAR 10. The first package is 600 minutes for SAR 99, VAT included.

<a id="section-10"></a>

## 10. The limits of the service

QS CODE is a scan and an audit. It is not a penetration test, a compliance certificate or legal advice. Detection varies by language and by kind of problem, passwords and malicious code included, and a scan may miss problems or be wrong about a finding. The report names whatever was not completed. For sensitive systems, combine continuous scanning with a penetration test by a specialist.

---

Website: [qscode.ink](https://qscode.ink) | Email: info@qscode.ink
