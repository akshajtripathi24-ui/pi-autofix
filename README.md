# 🛠️ Pi AutoFix

> ⚠️ **Honest note:** AutoFix doesn't work well yet, and I haven't worked on it much. Everything here is what I built so far. The code is public, so you can try it, but expect it to get things wrong.

An AI coding helper that **tests its own code and keeps fixing it until every test passes**.

Describe a program (or paste buggy code), and Pi AutoFix:

1. asks a free AI model to write the code **and** unit tests for it
2. turns **your own examples** into locked tests the AI must pass and can't change
3. runs all the tests, plus the program's demo, on your Raspberry Pi in a **locked-down sandbox**
4. if anything fails, sends the exact error back to the AI to fix
5. checks the tests are any good by **planting small bugs** in the code to see if the tests catch them, and asks for stronger tests if they don't
6. repeats until everything passes (up to a limit you choose)
7. gives you the tested code to copy or download, with every attempt shown along the way

It's **100% free and private**. The AI runs on your own laptop with [Ollama](https://ollama.com), with no accounts and no API keys.

**🌐 [Project page](https://akshajtripathi24-ui.github.io/pi-autofix/): watch real runs replayed in the real website, plant bugs yourself to see how test strength works, and try to break out of the sandbox, right in your browser.**

![Pi AutoFix showing a failed first attempt, the test errors, and the fixed code passing on attempt 2](docs/screenshot.png)

```
 Your browser ──▶ Raspberry Pi (website + sandbox that runs the tests)
                       │  "write this program"  /  "here's the error, fix it"
                       ▼
                   Laptop (Ollama + free coding AI model)
```

## Features

- **✨ Build something:** describe what you want, and get working, tested Python code.
- **🐞 Fix my code:** paste buggy code (and what it should do), and get it fixed and tested.
- **📝 Your examples become locked tests:** write a few examples in plain words (e.g. `add "Milk", complete task 0 → Milk shows as done`). The AI must pass them and can't change them, so **you** decide what "correct" means.
- **🧬 Test strength score:** AutoFix plants small bugs (like `<` → `<=`, `+` → `-`, `if x:` → `if not x:`) one at a time and checks the tests catch them. "Caught 12 of 15 = 80%". Below your goal, it asks the AI for stronger tests.
- **🧠 Lessons memory:** every kind of bug the tests miss becomes a lesson (e.g. "test a negative index AND a too-big index separately"). The most common lessons are given to the AI every time, so it writes better tests from the start. The more you use it, the better it gets.
- **▶ Runs the demo:** the program's `if __name__ == "__main__":` demo runs too, and must not crash.
- **Clear rules for the AI:** functions return results instead of printing, bad input raises an error instead of printing a message, numbering is consistent, and each method does exactly what its name says.
- **Shows its work:** every attempt, the AI's time, which tests failed, the full error output and what the demo printed.
- **Can't cheat:** if the AI tries to delete failing tests instead of fixing the code, AutoFix keeps the old tests. When making tests stronger, it isn't allowed to change the code.
- **Safe sandbox:** the AI's code runs as a separate user with **no internet**, **no access to your files**, a **20-second time limit** and a **512 MB memory limit**.
- **History** of your last 50 jobs, **light/dark mode**, works on phones.

Stage 1 supports **Python**. More languages, ESP32/Arduino hardware projects (code, wiring, parts) and 3D-printed cases are planned. See [Roadmap](#roadmap).

---

## What you need

- A **Raspberry Pi** ([Raspberry Pi 4 ↗](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/); tested on a Pi 4 with 4GB, Raspberry Pi OS Bullseye) on your home Wi-Fi, with SSH working
  - a **32GB microSD card** ([Raspberry Pi SD cards ↗](https://www.raspberrypi.com/products/sd-cards/)), the **official 15 W power supply** ([15 W power supply ↗](https://www.raspberrypi.com/products/type-c-power-supply/)), a **case with a fan** ([Pi 4 case with fan ↗](https://www.amazon.com/s?k=Raspberry+Pi+4+case+with+fan)), **heatsinks** ([Pi 4 heatsinks ↗](https://www.amazon.com/s?k=Raspberry+Pi+4+heatsink+set)) and a **micro-HDMI cable** ([Micro-HDMI cable ↗](https://www.raspberrypi.com/products/micro-hdmi-to-standard-hdmi-a-cable/))
- A **laptop or desktop** on the same Wi-Fi to run the AI, ideally with **16 GB RAM** (8 GB works with the small model)
- About **6 GB** of free space on the laptop for the AI models

*Links: the official page for Raspberry Pi parts. The small parts are made by lots of brands, so those links are a store search: any brand works.*

### 🧰 Or buy it as a kit
- [CanaKit Raspberry Pi 4 Starter Kit (4 GB) ↗](https://www.canakit.com/raspberry-pi-4-starter-kit.html): a Raspberry Pi 4 (4 GB), a 32GB microSD card, a case with a fan, heatsinks, a 3.5 A power supply and a micro-HDMI cable: everything on this list.

*Kits change what's inside from time to time, so check the listing before you buy.*

## Part 1: Set up the AI on your laptop

### 1. Install Ollama

1. Go to **https://ollama.com/download** and download the Windows (or Mac) version.
2. Run the installer. A llama icon appears by the clock when it's running.
3. If it asks you to sign in, choose to **use it locally**. You don't need an account; signing in is only for Ollama's cloud models.

### 2. Download the coding models

Open **Command Prompt** (Windows key → type `cmd` → Enter) and run:

```
ollama pull qwen2.5-coder:3b
```

This is about **1.9 GB**. It's the fast model AutoFix uses by default.

Optional, a smarter but slower model (about 4.7 GB):

```
ollama pull qwen2.5-coder:7b
```

### 3. Check the speed

```
ollama run qwen2.5-coder:3b --verbose "Write a Python function that checks if a number is prime"
```

At the bottom, look at **eval rate**. On a laptop with Intel Iris Xe graphics and 16 GB we measured:

| Model | Speed | One answer takes about |
|---|---|---|
| `qwen2.5-coder:3b` | ~10.5 tokens/s | 30–60 seconds |
| `qwen2.5-coder:7b` | ~4.5 tokens/s | 1–2 minutes |

**Make it faster:** plug the laptop in, and set **Settings → System → Power & battery → Power mode → Best performance**. On battery, it can be 3× slower.

### 4. Let the Pi talk to Ollama

By default Ollama only accepts requests from the laptop itself.

1. Right-click the **llama icon** by the clock → **Quit Ollama**.
2. In Command Prompt run:
   ```
   setx OLLAMA_HOST 0.0.0.0
   ```
3. Start **Ollama** again from the Start menu.
4. If Windows asks about the firewall, tick **Private networks** only and click **Allow**.

This lets devices on your **home** Wi-Fi use the AI. On public Wi-Fi (school, cafés), Windows treats the network as Public and keeps it blocked.

### 5. Find the laptop's IP address

```
ipconfig
```

Under **Wireless LAN adapter Wi-Fi**, note the **IPv4 Address**, e.g. `192.168.1.150`.

> Your router may give the laptop a new address after a restart. If AutoFix suddenly says "AI offline", run `ipconfig` again and update the address in AutoFix's ⚙️ Settings.

## Part 2: Install AutoFix on the Pi

Connect to the Pi with SSH, then:

### 1. Check the Pi can reach the AI

Use your laptop's IP:

```bash
curl http://192.168.1.150:11434/api/tags
```

If it prints text containing `qwen2.5-coder`, it works. If it hangs or says "connection refused", recheck Part 1 step 4.

### 2. Download AutoFix

```bash
sudo apt install -y git
git clone https://github.com/akshajtripathi24-ui/pi-autofix.git ~/autofix
cd ~/autofix
```

AutoFix only uses Python's standard library, so there's nothing else to install.

### 3. Lock down the sandbox

```bash
bash setup-sandbox.sh
```

This:
- creates a separate user called `autofix` (no password, no login) that runs the AI's code
- lets AutoFix start programs as that user
- makes your home folder private (`chmod 700 ~`), so the AI's code can't read your files

You should see:

```
✓ Separate sandbox user works.
✓ Internet is blocked for the AI's code.
```

### 4. Make it run in the background

```bash
bash setup-autostart.sh
```

AutoFix now runs all the time and starts when the Pi boots. It uses port **8001**, so it runs fine next to Pi Stock Tracker (port 8000).

### 5. Open it and connect the AI

1. On any device on your Wi-Fi, open `http://<your-pi-ip>:8001`.
2. The ⚙️ Settings box opens. Enter your laptop's address, e.g. `192.168.1.150:11434`, pick the model, and click **Save**.
3. You should see **✓ Connected to the AI on your laptop**, and two green badges at the top: **● AI ready** and **🧪 Sandbox: locked down**.

## Using it

### ✨ Build something

1. Describe the program. Be specific: what goes in, what comes out, and any special cases.
   - 👍 "A function `is_strong(password)` that returns True if it has at least 8 characters, a number, an uppercase letter and a symbol"
   - 👎 "password thing"
2. Or click one of the example chips.
3. Optional, but recommended: add **📝 Your examples** (see below).
4. Click **▶ Start** and watch the attempts.

### 🐞 Fix my code

1. Paste your Python code.
2. Say what it should do. This helps the AI write the right tests.
3. Add **📝 Your examples** if you can.
4. Click **▶ Start**. It keeps your function names, so the fixed code still fits your project.

### 📝 Your examples: the best way to make sure it's right

The AI writes the code **and** its own tests, so it can make the **same mistake in both**. For example, it might think "complete" should delete a task, then write a test checking that it gets deleted. Every test passes, but the code is wrong.

Your examples fix this. Write one per line, in your own words or as code:

```
add "Milk", then complete task 0 → list shows Milk as done (not deleted)
add "   " (only spaces) → error
remove task 5 when there's only 1 task → error
roman_to_int("XIV") → 14
```

AutoFix asks the AI to turn them into `test_examples.py`. Those tests are **locked**: the AI must pass them in every attempt and can never change them. Open the **test_examples.py** tab at the end to check they match what you meant.

### 🧬 Test strength

After the tests pass, AutoFix makes up to 15 copies of the code, each with **one small bug planted**: `<` becomes `<=`, `+` becomes `-`, `True` becomes `False`, `if x:` becomes `if not x:`, a number goes up by 1, or a function returns `None`. It runs the tests against each copy:

- tests **fail** → the bug was **caught** 👍
- tests still **pass** → the tests **missed** it, so they aren't checking that part of the code

The score is the percentage caught. If it's below your goal (default 70%), the bugs the tests missed go back to the AI with "add tests that catch these", without changing the code. It stops if the tests don't get stronger. Click **Bugs the tests missed** to see them.

Professional developers use this technique too; it's called **mutation testing**.

**What it can't do:** test strength measures whether the tests **notice changes** to the code. It can't tell whether the AI **misunderstood what you wanted**. A to-do list where "complete" deletes the task scored 93% in our testing, because its tests matched its own mistake. Only your examples catch that. Also, some planted bugs make no real difference to how the code works (e.g. checking `index <= len(list)` when the next line would fail anyway), so 100% isn't always possible.

### Reading the results

| You see | Meaning |
|---|---|
| **AI is writing the code and tests… 0:34** | Waiting for the laptop's AI. With the 3B model, usually under a minute. |
| **✗ 2 of 4 tests failed** | Open **Test output** to see exactly what went wrong. That's what gets sent back to the AI. |
| **✓ All 4 tests passed** | The AI's tests pass. |
| **✓ 📝 2 of 2 of your examples passed** | Your locked example tests pass. |
| **✓ The demo ran without crashing** | The `if __name__ == "__main__":` demo works. Open **Demo output** to see what it printed. |
| **🧬 Test strength 80%** | The tests caught 80% of the planted bugs. Open **Bugs the tests missed** for the rest. |
| **Attempt 3 · stronger tests** | The AI is adding tests to catch the bugs that got through. The code isn't allowed to change. |
| **The AI changed the tests** | Read the tests to make sure they still check the right thing. |
| **The AI tried to remove tests** | AutoFix refused and kept the old tests. |
| **❌ Couldn't fix it** | It ran out of attempts. Describe it more clearly, raise **Max attempts**, or switch to the 7B model. |

**Use the code:** click **Download** for each file (`solution.py`, `test_solution.py`, and `test_examples.py` if you gave examples), put them in one folder, then run `python -m unittest` to see the tests pass and `python solution.py` for the demo.

> **Passing tests ≠ perfect.** Tests only check what they test. Add examples, look at the test strength, and always read the code and the tests before you rely on them.

### 🧠 Lessons: AutoFix learns from its mistakes

Training an AI model (fine-tuning) needs a powerful graphics card and thousands of examples. Instead, AutoFix **remembers what went wrong** and reminds the AI. Many real AI tools work this way.

Every planted bug the tests miss has a **kind**, and each kind teaches one lesson:

| The tests missed… | Lesson the AI gets next time |
|---|---|
| `or` → `and` in a check | 🔀 Test each part of an `and`/`or` on its own: e.g. a negative index **and** a too-big index |
| `<` → `<=` | 📏 Test exact boundary values: 9, 10 and 11 for `x < 10`; 0, the last index and one past the end |
| `==` → `!=`, `in` → `not in` | 🟰 Test a value that matches and one that doesn't |
| `+` → `-`, `*` → `/` | ➗ Check exact calculated numbers |
| `+=` → `-=` | 🔢 Check exact totals after several steps |
| `return x` → `return None` | ↩️ Check every return value |
| `if x:` → `if not x:` | 🔁 Test both the yes and no path of every `if` |
| a number changed by 1 | 🔟 Check results that depend on limits, starting values and step sizes |
| `True` → `False` | ✅ Check True/False results exactly |

The **5 most common** lessons go into the AI's instructions for every new job. The **🧠 Lessons** card shows each lesson:
- **Tests missed this in N jobs:** how often that kind of gap was found
- **Given to the AI in N jobs:** how often it was used
- **Helped N times:** jobs where the AI had the lesson and its tests then caught that kind of bug
- **in use:** it's currently given to the AI

Click ✕ to forget a lesson, **Forget all** to start fresh, or untick **Give lessons to the AI** to compare results without them.

The lessons are fixed sentences written into AutoFix, not made up by the AI, so a confused AI can't teach itself something wrong. They're saved in `lessons.json` on the Pi.

**Good to know:** some planted bugs make no real difference to the code (see "What it can't do" above), so a lesson can keep appearing even when the tests are fine. That's why it's a reminder for the AI, not a rule.

### Settings (⚙️)

| Setting | Default | Meaning |
|---|---|---|
| Laptop's Ollama address | (empty) | e.g. `192.168.1.150:11434` |
| AI model | `qwen2.5-coder:3b` | Any model you've pulled on the laptop. `3b` = fast, `7b` = smarter. |
| Max attempts | 5 | How many times it may try before giving up (1–10). Making examples into tests and making tests stronger also use attempts. |
| Test strength goal | 70% | Below this, AutoFix asks for stronger tests. 0 turns the check off (faster). |

## Commands

| To do this | Run on the Pi |
|---|---|
| Update to the latest version | `cd ~/autofix && git pull && sudo systemctl restart pi-autofix` |
| Check it's running | `systemctl is-active pi-autofix` |
| See the live log | `journalctl -u pi-autofix -f` (Ctrl + C to stop watching) |
| Restart | `sudo systemctl restart pi-autofix` |
| Stop / start | `sudo systemctl stop pi-autofix` / `sudo systemctl start pi-autofix` |
| Turn off auto-start | `sudo systemctl disable --now pi-autofix` |

## How the sandbox keeps you safe

AI-written code can have bugs, or occasionally do something unexpected. AutoFix never runs it as you:

| Protection | How |
|---|---|
| **Separate user** | The tests run as the `autofix` user via `sudo`. It can't change or delete your files, and your home folder is private. |
| **No internet** | `unshare -rn` gives the code its own empty network, so it can't download or send anything. |
| **Time limit** | `timeout` kills it after 20 seconds (infinite loops, `input()` waiting forever). |
| **CPU and memory limits** | 15 seconds of CPU and 512 MB of memory, so it can't freeze the Pi |
| **Throwaway folder** | Each test run gets a fresh temporary folder that's deleted afterwards. |

We tested it with code that tries to use the internet, read a private file, delete a file, use 2 GB of memory, loop forever and call `input()`. All were blocked.

If the badge says **🧪 Sandbox: basic**, run `bash setup-sandbox.sh` and restart AutoFix.

## Troubleshooting

| Problem | Fix |
|---|---|
| **● AI offline** | Is the laptop on, awake, on the same Wi-Fi, with Ollama running (llama icon by the clock)? Did the laptop's IP change (`ipconfig`)? Did you do Part 1 step 4? |
| **● Model missing** | On the laptop run `ollama pull qwen2.5-coder:3b` (or whichever model you picked). |
| `curl` to port 11434 hangs from the Pi | Windows Firewall is blocking it, or your Wi-Fi is set to "Public". In Windows: **Settings → Network & internet → Wi-Fi → your network → Private network**. |
| It's very slow | Plug the laptop in, use **Best performance** power mode, close big apps, and use the `3b` model. The first answer after a while is slower because the model has to load (up to a minute). |
| **🧪 Sandbox: basic** | Run `cd ~/autofix && bash setup-sandbox.sh`, then `sudo systemctl restart pi-autofix`. |
| "Internet isn't blocked for tests" | Your Pi's system doesn't allow `unshare`. The other protections still work. |
| "The AI didn't follow the answer format" | Small models sometimes forget the format. AutoFix asks again automatically. If it keeps happening, try the `7b` model. |
| Tests time out | The code has an infinite loop, or calls `input()`. The AI is told about the timeout and usually fixes it. |
| "Your example tests couldn't run" | The AI made broken example tests. AutoFix makes them again on the next attempt. Writing examples more clearly (with exact names, e.g. `roman_to_int("XIV") → 14`) helps. |
| Test strength takes a while | Each planted bug is a separate test run in the sandbox, about 1 second each on a Pi 4. Set the goal to 0 in ⚙️ Settings to skip it. |
| "The tests didn't get any stronger" | The remaining planted bugs may make no real difference to the code, so no test can catch them. That's normal. |
| `Unit pi-autofix.service not found` | Run `cd ~/autofix && bash setup-autostart.sh`. |
| The page shows an old version after updating | Press **Ctrl + F5**. |

## How it works

- **`server.py`:** a Python web server (standard library only) on port 8001. For each job it builds a prompt, calls Ollama's `/api/chat`, pulls `solution.py` and `test_solution.py` out of the answer, turns your examples into `test_examples.py` (once), runs `python -m unittest` and the demo in the sandbox, and loops with the output until everything passes. Then it uses Python's `ast` module to plant one bug at a time (mutation testing) and scores the tests. Jobs are saved in `jobs/` and settings in `config.json`; both are in `.gitignore`.
- **`index.html`:** the whole website in one file. It uses [highlight.js](https://highlightjs.org/) for code colours.
- **`setup-sandbox.sh`** creates the sandbox user; **`setup-autostart.sh`** creates the `pi-autofix` systemd service.

## Roadmap

- [x] **Stage 1:** Python, build and fix modes, test-and-fix loop, sandbox
- [x] **Stage 1.5:** your examples as locked tests, test strength (mutation testing), demo check, clearer rules for the AI
- [x] **🧠 Lessons memory:** learns from the bugs its tests missed and reminds the AI next time
- [ ] **Stage 2:** more languages: JavaScript, C, C++, Java, Bash
- [ ] **Stage 3:** hardware mode: ESP32/Arduino code that compiles, wiring table, parts list, wiring safety checks
- [ ] **Stage 4:** 3D-printable cases designed in OpenSCAD, rendered and checked, with a preview

## License

[MIT](LICENSE)
