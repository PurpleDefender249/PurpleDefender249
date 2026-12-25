<a href="#play"><img src="arcade/title.svg" alt="Purple Defender. An arcade title screen where a small purple ship shoots down a row of invaders in front of a city at sunset. Press start." width="100%"></a>

<a href="https://github.com/PurpleDefender249"><img src="arcade/ticker-1.svg" alt="RED ATTACKS BLUE DEFENDS PURPLE DOES BOTH" width="100%"></a>

<a href="https://github.com/PurpleDefender249"><img src="arcade/player.svg" alt="Player select, with the flag of Sudan waving above. Mutaz. Class: Security analyst, pen tester. Team: Purple: I attack and I defend. Weapons: Linux, Python, Bash, JavaScript. Skill: Writing up breaches clearly. Builds: Tools that spot threats early. Quest: Keep people and companies safe." width="100%"></a>

<a href="https://github.com/PurpleDefender249"><img src="arcade/level.svg" alt="How I play, as a side-scrolling level. 1 RECON: Look around and map the target. 2 ATTACK: Break in, inside my own lab. 3 DETECT: Follow the evidence it leaves. 4 DEFEND: Build the rule that stops it. The flag of Sudan flies over the castle." width="100%"></a>

<a href="https://github.com/PurpleDefender249"><img src="arcade/gear.svg" alt="Choose your gear. Tools I use: Linux, Kali, Nmap, Metasploit, Wireshark, ELK Stack, Suricata, Wazuh, Python, Bash, JavaScript, AI." width="100%"></a>

<a href="https://github.com/PurpleDefender249"><img src="arcade/ticker-2.svg" alt="READ THE LOGS TRUST NOTHING WRITE IT DOWN" width="100%"></a>

<a href="https://github.com/PurpleDefender249"><img src="arcade/monsters.svg" alt="Know your monsters, and the evidence each one leaves behind. Brute Ram: Hundreds of failed logins. Phish: A link that is almost right. Ransom Box: Files renamed all at once. Reverse Shell: A connection going the wrong way. Beacon Ghost: A call home on a timer. Injector: Stray quotes in the web logs." width="100%"></a>

<a id="play"></a>

<a href="#play"><img src="arcade/fight.svg" alt="Your turn. Fight! Three quick rounds you can play below." width="100%"></a>

<a href="#play"><img src="arcade/round-1.svg" alt="Round 1. The log shows: 02:14:01  login FAILED  user root / 02:14:01  login FAILED  user root / ... 298 more in one minute / 02:15:02  login OK  user root. 300 failed logins, then one that works. What do you do first?" width="100%"></a>

<details>
<summary>🟥 <b>Reset the password and move on</b></summary>
<br>

<a href="#play"><img src="arcade/miss.svg" alt="It got away! Try another move." width="100%"></a>

The attacker is already logged in, and a new password does not close a session that is open.

</details>

<details>
<summary>🟦 <b>Isolate the machine and check what that login did</b></summary>
<br>

<a href="#play"><img src="arcade/hit.svg" alt="Direct hit!" width="100%"></a>

The guessing worked, so treat it as a break-in. Contain it first, then follow what the session touched.

</details>

<details>
<summary>🟨 <b>Block the address the logins came from</b></summary>
<br>

<a href="#play"><img src="arcade/miss.svg" alt="It got away! Try another move." width="100%"></a>

Worth doing, but the attacker is already inside and can come back from another address.

</details>

<a href="#play"><img src="arcade/round-2.svg" alt="Round 2. The log shows: 09:00:00  laptop-7  sends 312 bytes / 09:01:00  laptop-7  sends 312 bytes / 09:02:00  laptop-7  sends 312 bytes / same address, every minute, all night. Tiny messages, perfect timing. What is your move?" width="100%"></a>

<details>
<summary>🟥 <b>Ignore it, 312 bytes is nothing</b></summary>
<br>

<a href="#play"><img src="arcade/miss.svg" alt="It got away! Try another move." width="100%"></a>

Size is not the clue here, the rhythm is. People are messy, and programs keep time.

</details>

<details>
<summary>🟦 <b>Find the program that is making the calls</b></summary>
<br>

<a href="#play"><img src="arcade/hit.svg" alt="Direct hit!" width="100%"></a>

A steady beat can be malware checking in for orders. It can also be a harmless updater, so find the process before you decide.

</details>

<details>
<summary>🟨 <b>Restart the laptop</b></summary>
<br>

<a href="#play"><img src="arcade/miss.svg" alt="It got away! Try another move." width="100%"></a>

A restart wipes the memory, and that may hold your best evidence.

</details>

<a href="#play"><img src="arcade/round-3.svg" alt="Round 3. The log shows: GET /item?id=7            200 / GET /item?id=8            200 / GET /item?id=8' OR '1'='1  200 / and that last page is 40 times bigger. One of these is not like the others. How do you respond?" width="100%"></a>

<details>
<summary>🟥 <b>Nothing, code 200 means all is well</b></summary>
<br>

<a href="#play"><img src="arcade/miss.svg" alt="It got away! Try another move." width="100%"></a>

Code 200 only says the page was delivered. Here it may have delivered the whole table.

</details>

<details>
<summary>🟨 <b>Block the quote character</b></summary>
<br>

<a href="#play"><img src="arcade/miss.svg" alt="It got away! Try another move." width="100%"></a>

Attackers can write a quote in other ways, and you have just locked out everyone called O&#39;Brien.

</details>

<details>
<summary>🟦 <b>Check what leaked, then fix the query</b></summary>
<br>

<a href="#play"><img src="arcade/hit.svg" alt="Direct hit!" width="100%"></a>

The page is far bigger because the trick made every row match. Find out what was shown, then use parameterised queries so input is never run as code.

</details>

<a href="https://github.com/PurpleDefender249"><img src="arcade/bonus.svg" alt="Bonus stage. Signals run between an Arduino board, an ESP32 board and a pink gadget whose screen turns hand signs into words. I build hardware too, with Arduino and ESP32. Team project: it turns sign language into speech." width="100%"></a>

<a href="https://github.com/PurpleDefender249?tab=repositories"><img src="arcade/end.svg" alt="Thanks for playing. Continue? Click to see all my repos." width="100%"></a>

<details>
<summary>📜 <b>Read the game manual (this page as plain text)</b></summary>
<br>

Hi there, I am Mutaz 👋 I am a cybersecurity analyst and a penetration tester. I attack systems in my own lab, follow the evidence, and build what catches it next time.

- **Attack:** Kali Linux, Nmap, Metasploit
- **Defend:** ELK Stack, Suricata, Wazuh, Wireshark
- **Build:** Linux, Python, Bash, JavaScript, AI
- **Hardware:** Arduino and ESP32, including a group-built gadget that turns sign language into speech

🇸🇩

</details>
