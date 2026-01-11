# 100-days-challenge-day-15

OWASP Juice Shop showed me how modern applications fail due to logic flaws,  

Insecure authentication,

Improper validation.

OWASP Juice Shop

OWASP Juice Shop is a deliberately vulnerable web application created by OWASP to help learners understand real-world web security flaws in a safe, legal environment.

 What it is
 
•	An intentionally insecure e-commerce app

•	Covers OWASP Top 10 and beyond

•	Used by ethical hackers, SOC analysts, and security students

 What you can practice
 
•	SQL Injection

•	XSS (Reflected, Stored, DOM)

•	Authentication & Authorization flaws

•	IDOR

•	CSRF

•	Security misconfigurations

•	Logic & business flaws

 Why it’s important
 
•	Learn how attacks actually work, not just theory

•	Safe alternative to attacking real websites

•	Perfect for 100 Days of Cybersecurity / Ethical Hacking challenges

 How professionals use it
 
•	Run locally with Docker / Node.js

•	Combine with Burp Suite, OWASP ZAP

•	Write real pentest-style vulnerability reports

How modern applications fail due to logic flaws

Modern applications often fail not because of broken security controls, but because the logic itself is wrong. 

These are called logic flaws or business logic vulnerabilities—and they are among the hardest and most dangerous issues to detect.

What are Logic Flaws?

Logic flaws occur when an application:

•	Works exactly as coded

•	But the intended business rules are incomplete, inconsistent, or exploitable

 No hacking tools required — just thinking like a user or attacker.
 
How Modern Applications Fail Due to Logic Flaws

1️ Trusting the Client Too Much

Problem: App assumes users won’t modify requests

Failure: Attackers change prices, quantities, or roles

 Example:
 
•	Frontend restricts coupon to “1 per user”

•	Backend never validates it

•	Result: Unlimited discounts

2️ Broken Workflow Assumptions

Problem: App assumes steps happen in order

Failure: Attackers skip or replay steps

 Example:
 
•	Checkout: Cart → Payment → Confirmation

•	Attacker directly accesses /order/confirm

•	Order placed without payment

3️ Weak Authorization Logic

Problem: Role checks exist but are incomplete

Failure: Users access admin or other users’ data

 Example:
 
•	API checks isLoggedIn = true

•	Does NOT check isOwner = true

•	Result: IDOR (Insecure Direct Object Reference)

4️ Race Conditions (Time-Based Logic)

Problem: App doesn’t handle simultaneous requests

Failure: Double spending or abuse

 Example:
 
•	Wallet balance = ₹1000

•	Two purchases of ₹800 at the same time

•	Both succeed → negative balance

 5 Abuse of Business Features
 
Problem: Features designed for convenience

Failure: Used in unintended ways

 Example:
 
•	“Refer & Earn” feature

•	Attacker creates fake accounts

•	Extracts unlimited rewards

6️ Incorrect Assumptions About User Behavior

Problem: App assumes “normal” usage

Failure: Attackers intentionally behave abnormally

 Example:
 
•	Password reset link valid for 10 minutes

•	No limit on reset requests

•	Used for account lockout or spam

7️ Edge Cases Not Considered

Problem: Developers test only happy paths

Failure: Rare scenarios break logic

 Example:
 
•	Cancel order after refund but before inventory update

•	Results in free products

Why Logic Flaws Are So Dangerous

•	 No signatures → WAF can’t detect them

•	 No crashes → logs look normal

•	 Automated scanners miss them

•	 Real attackers love them

How Professionals Find Logic Flaws

•	Map entire workflows

•	Ask: “What if I do this out of order?”

•	Try boundary & abuse cases

•	Compare business rules vs actual behavior

•	Practice on OWASP Juice Shop, PortSwigger Academy

Real-World Impact

•	Free purchases

•	Financial loss

•	Data leaks

•	Reputation damage

Most major breaches didn’t happen due to complex exploits — they happened because someone thought differently.

Insecure Authentication 

One of the most exploited weaknesses in modern applications—and a core issue in OWASP Top 10.

What is Insecure Authentication?

Insecure authentication happens when an application fails to properly verify a user’s identity, allowing attackers to:

•	Log in as other users

•	Bypass login mechanisms

•	Take over accounts

Common Ways Authentication Fails

1️ Weak Password Policies

Failure

•	Short or simple passwords

•	No complexity or reuse checks

Impact

•	Easy brute-force or credential stuffing

 Example:
 
password123

admin@123

2️ No Rate Limiting on Login

Failure

•	Unlimited login attempts

Impact

•	Brute-force attacks succeed silently

Real-world:

•	Attacker tries 10,000 passwords → no lockout

3️ Credential Stuffing

Failure

•	App doesn’t detect reused credentials

Impact

•	Accounts compromised using leaked passwords

 Example:
 
•	Email + password from past breach

•	Same combo works on your app

4 Authentication Bypass

Failure

•	Logic errors in login checks

 Examples:
 
•	if (password != null) login = true

•	Hidden admin login endpoints

Impact

•	Login without valid credentials

5️ Broken Session Management

Failure

•	Predictable session IDs

•	Session not invalidated after logout

Impact

•	Session hijacking / fixation

 Example:
 
•	Attacker reuses stolen cookie

6️ Insecure Password Reset

Failure

•	Guessable reset tokens

•	Tokens not expiring

•	Reset link reusable

Impact

•	Full account takeover

 Example:
 
reset

Improper Validation 

A silent but high-impact vulnerability where applications accept untrusted or malformed input and make security-critical decisions based on it.

What is Improper Validation?

Improper validation happens when an application:

•	Fails to validate input correctly

•	Validates only on the client side

•	Trusts user-supplied data, headers, or parameters

Result: attackers send unexpected values that break logic or security controls.

Common Ways Validation Fails

1 Client-Side Only Validation

Failure

•	JavaScript checks inputs

•	Backend trusts frontend

Attack

•	Modify request using Burp/ZAP

 Example:
 
{ "price": 1 }

Instead of:

{ "price": 999 }

2️ Missing Type Validation

Failure

•	App expects numbers, gets strings/objects

Attack

•	Type confusion

Example:

{ "isAdmin": "true" }

3️ Broken Boundary Checks

Failure

•	No min/max limits

 Examples:
 
•	Quantity = -10

•	Age = 999

•	Transfer amount = 0 or -500

Impact

•	Free items, money manipulation

4 Trusting Hidden Fields & Parameters

Failure

•	Assumes hidden fields are safe

 Example:
 
<input type="hidden" name="role" value="user">

Attack

•	Change to:

role=admin

5 Improper File Validation

Failure

•	Only checks file extension

 Example:
 
shell.php.jpg

Impact

•	Remote code execution

6️ Improper API Validation

Failure

•	APIs accept extra or missing fields

 Example:
 
{
  "userId": 101,
  
  "balance": 1000000
  
}
Impact

•	IDOR, privilege escalation

7️ Incorrect Trust in Headers & Tokens

Failure

•	Trusts:

o	X-Forwarded-For

o	Referer

o	Role headers

 Example:
 
Role: admin

Why Improper Validation is Dangerous

•	 Looks like normal traffic

•	 Bypasses business rules

•	 Automated scanners often miss it

•	 Enables multiple attack chains

How Professionals Test for It

•	Send unexpected data types

•	Test negative, zero, huge values

•	Remove required fields

•	Add extra parameters

•	Replay modified requests

 Real-World Impact
 
•	Free purchases

•	Account takeover

•	Data corruption

•	Financial loss

#ImproperValidation

#WebSecurity

#CyberSecurity

#Pentesting 

#BugBounty

#AppSec

#EthicalHacking 

#100DaysOfCybersecurity

#OWASP 

#JuiceShop 

#EthicalHacking 

#WebSecurity

#CyberSecurity 

#OWASPTop10

Academy : SKILLSUPRISE

Mentor : Manojkumar Koravangi


