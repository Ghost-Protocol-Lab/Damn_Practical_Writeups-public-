let's start by what Asset and content discovery

**Asset Discovery** :  is the process of identifying everything an organization owns or controls that could be part of the attack surface

**Content Discovery** : is the process of finding everything that exists within one specific target (a single web application or host) that isn't immediately visible or linked from the main pages

the end goal of day 1 - day 4 is to make you mind comfortable enough to enumerate a website on it's a be booming with idea of different exploit and where to point them at

>[!NOTE]
>During the writeups day 1-4 the definition of asset discovery is loosely followed as these are often inter-linked rather than being completely separate

---
## 0. Hold your horses

this phase is more about holding your excitement reading the scope first and making the list on starting in-scope and out-of scope target , so we do not step over the intended boundaries and miss a target that could have resulted in critical hit !

### Defined scope : Making the list
**Duration of this step : 5 mins**

I will suggest to make a folder in this format [targetName-Date-month-year] in your practise folder , this would make keeping track of things a lot easier later on and to put the targets into a target.txt and non scoped targets into non-target.txt file with exactly this format

```text
ghostprotocol.com
labs.ghost.com 
www.example.com 
```
this way you will have a clear idea of the targets you wanna hit on as well as these target list can later be used to feed into the tools we are going to use , you will get the list of scoped and non scoped targets in the scope of programme
### Quick Dorking : Initial set of targets 
**Duration of this step : 5 mins**

what is dorking : is the practice of using advanced search operators on a search engine to find specific information that isn't meant to be easily discoverable . well  let me tell you never knew how to use google till this point

why dorking : this will help us get the first few endpoint that we are going to hit , the very initial attack vector

**Google**
```url
# subdomains Google has indexed, excluding www
site:*.target.com -site:www.target.com

# config files
site:target.com (filetype:env OR filetype:yaml OR filetype:xml OR filetype:conf OR filetype:ini)

# database dumps and backups
site:target.com (filetype:sql OR filetype:db OR filetype:bkp OR filetype:bak)

# internal documents
site:target.com (filetype:pdf OR filetype:docx OR filetype:xlsx) ("internal use only" OR "confidential")
```
Add any new entries to the target file and and for any important document add it to the new file `docs-found` 

if you found yourself stuck you can always take help of the **Google hacking database** [here](https://www.exploit-db.com/google-hacking-database) which is a collection of thousands dorking commands and try to use multiple **different browsers** like bing and brave 

also visit Shodan [here](https://www.shodan.io/) and FOFA [here](https://en.fofa.info/) and search for your target there it hardly takes any time and can give you a lot of input right from the beginning 
### Recording along the way 

why this section at all? well cause you do not wanna be stuck with 20 files , 6 tools and 4 different scan results running half way through the engagement process 

**1. Proper folder structure**
```
TARGET_NAME/
│
├── 00_official docs/
│   └── scope.md, ROE.pdf, authorization.pdf
│
├── 01_target/
│   ├── target.txt
│   ├── non-target.txt
│   └── other_lists
│
├── 02_enumerate/
│   ├── dir/
│   ├── param/
│   ├── subs/
│   └── endp/
│
├── 03_vulnerability/
│   ├── suspected/
│   └── confirmed/
│        └── POC_<vuln-name>/
│              └── request.txt, response.txt, payload.txt, |                  screenshot.png, notes.md
│
├── 04_note/
│   ├── daily_log.md                # timestamped journal  |   |                              most important file here
│   └── todo.md
│   └── report/
│   |       ├── draft.md
│   |       └── final.pdf
│   └── other/ # put anything extra in this folder 
```

- keep screenshots of everything you do or get 
- properly save the output of every tool you run 
- document the entire process and methods 
- you can also record you terminal (more on this later)

**2. Way of naming output file** 
```
target-ToolName-Date-Time.txt 
```
this is similar for screen shot and terminal and screen recording naming too , simple easy and keep things tidy

**3.  Terminal recording using the asciinema**
```bash
# Install
sudo apt install asciinema

# Start recording
asciinema rec session.cast

# Stop recording
exit   # or Ctrl+D

# Replay it
asciinema play session.cast

# Upload and share (optional)
asciinema upload session.cast
```

**4. Recording the screen with simple recorder**
```bash
sudo apt install simplescreenrecorder

# Launch
simplescreenrecorder
```

**5. Terminal tab segregation format**
this is what you should name you terminal tabs when using terminal so things do not get messy 
```bash
| tab 1: manual | tab 2: automated | tab 3 : vpn/checks |
```
otherwise you would have 7 tabs open , and you would forget where you placed the running tool 

---
## 1. Manual probing & Asset Discovery 

### Manual probing 
**Duration of this step : 5-10 mins/page**

> [!TIP]
> Just as a quick kill shot start by visiting these three directories first `robots.txt` (hidden dir) , `sitemap.xml` (dir map) , `humans.txt` and `/.well-known/security.txt` (contacts) , i know it its annoying but helpful

Lean throughout this entire step i want you to grab a notebook and divide page into 4 parts , put one sub into each and start the process , there is no such thing as checklist or manual here because there cannot simply be 

1. **First, you just... browse it like a normal person.** Click every nav link, every footer link, every "about us," every tiny icon in the corner. You're not hacking anything yet, you're building a mental map: what pages exist, what features this thing has, where's the login, is there a cart, a search bar, a comment section, a "forgot password," a profile page. Half of finding stuff later is just knowing the site exists in the first place.

2. **Then you start opening devtools and never close it again.** Every page you load, Network tab's running in the background. You're watching what XHR/fetch calls fire that never show up in the HTML — that's usually where the real API lives, the stuff the nav doesn't even hint at. You see a call to `/api/v2/user/profile?id=4821` and suddenly you've got a parameter to poke at later.

3. **View-source becomes a reflex.** Ctrl+U on everything. You're skimming for comments devs forgot to strip — `<!-- TODO remove before prod -->`, old API keys, a `console.log` someone left with an endpoint in it. You pull up the JS files and just read them, or beautify and search for `fetch(`, `axios.`, `/api/`, `token`, `admin` — basically anything that smells like it talks to a backend.

4. **You poke the login form like it owes you money.** Wrong username + wrong password. Right username + wrong password. See if the error message changes even slightly — that's enumeration right there. Then you try the "forgot password" flow the same way. You register a throwaway account if you can, just to see what the authenticated side looks like, because half the interesting stuff is behind a login wall that took you ten seconds to get past legitimately.

5. **Then the URL bar becomes your toy.** `?id=4821` becomes `?id=4820`, then `?id=1`, then `?id=-1`, then `?id=abc`. You're checking: does changing this number show you someone else's data? Does throwing garbage in break it in an interesting way, or just 404 politely? Same instinct applies to any UUID vs sequential ID you spot — sequential IDs are basically an invitation.

6. **You go typing random stuff into the address bar directly**  `/robots.txt`, `/sitemap.xml`, `/.git/`, `/admin`, `/.env`, `/backup.zip`, `/.well-known/security.txt`. Half the time it's nothing. Every so often `robots.txt` straight-up lists a path called `/internal-tools/` that nobody meant to advertise.

7. **If there's an upload feature anywhere, you're testing it immediately**  what extensions it accepts, whether it checks the actual file content or just trusts the extension, where the uploaded file actually ends up (can you browse to it directly after?).

8. **You deliberately try to break it.** Submit a form with weird input — emojis, super long strings, `' OR 1=1 --`, a stray `<script>` tag — not necessarily expecting a vuln, just watching how it fails. A clean 400 with a generic message tells you they're handling errors properly. A stack trace with file paths and a framework version tells you they're not, and now you know exactly what they're running.

9. **You check the headers Burp/the zap caught, almost absent-mindedly** while you're doing all the above — `Server`, `X-Powered-By`, cookie flags (`HttpOnly`? `Secure`? `SameSite`?), whether CORS is wide open, whether `OPTIONS` reveals methods nobody meant to leave enabled like `PUT` or `TRACE`.

10. **Eventually you step outside the live site entirely** — Wayback Machine, to see if there's an old version of this app still partially alive, old endpoints that got "removed from nav" but never actually deleted server-side. A quick `site:target.com` Google dork sometimes surfaces pages the site's own navigation never links to.

11. **And through all of this you're narrating it to yourself in notes** — not formally, just "hey, this endpoint returns different JSON shape when logged in vs out," "this ID looks sequential," "this error leaked a stack trace," "this cookie isn't marked Secure" — because six hours in, you will absolutely forget the weird thing you noticed in minute four unless you wrote it down the second you saw it.

**This is a process that is tamed through the relentless practise not through following checklist and command**

---
### Along side automation 
**Duration of this step : keep running in background**

Objective of these phase is to keep running automated tools in the background while we are doing manual poking of the website , these tools can effectively hunt down other target domains , endpoint and vhosts for us , providing us with more inputs 
#### Ffuf introductions

**what is ffuf** : ffuf is basically a web request fuzzing tool which can perform brute force and fuzz http requests to enumerate directories , subdomain and vhosts as well as perform brute force attacks on password . all that as a single tool

**why ffuf** : Simply insane customisation and versatility , can be completely customise and can be used for 1000 things that would have otherwise required 100 seprate tools 

**how to use ffuf** : ffuf comes with certain flags that help in red teaming and pen-testing i will describe the flags here and will show the command in their respective section 

**installation**  - if not already 
```bash 
# Via Go (recommended — gets latest version)
go install github.com/ffuf/ffuf/v2@latest

# Via apt (Debian/Ubuntu/Kali — may be an older version)
sudo apt install ffuf

# Via git clone + build manually
git clone https://github.com/ffuf/ffuf
cd ffuf
go build

# Verify installation
ffuf -V
```

| Purpose                    | Flag                          | Value                                                  |
| -------------------------- | ------------------------------ | ------------------------------------------------------ |
| Threads                    | `-t`                          | Speed vs staying under rate thresholds                 |
| Delay between requests     | `-p`                          | Fixed delay is a signature; a range adds jitter        |
| Rate limit (req/sec)       | `-rate`                       | Hard cap on throughput                                 |
| Max time per run           | `-maxtime`                    | Avoids long, obvious scan sessions                     |
| Wordlist size              | `-w`                          | Coverage vs minimizing total requests                  |
| Recursion                  | `-recursion -recursion-depth` | Recursion multiplies request volume fast               |
| User-Agent                 | `-H "User-Agent: ..."`        | Default ffuf UA is a known fingerprint                 |
| Match filter               | `-mc`                         | Broad = full visibility; narrow = less noise to review |
| Filter by size/words/lines | `-fs` / `-fw` / `-fl`         | Pre-calculating cuts the real run short                |
| Randomized wordlist order  | n/a (pre-shuffle the file)    | Sequential requests are a detectable pattern           |
| Output                     | `-o` + `-of`                  | Deliverable vs minimal footprint                       |
| Proxy / redirector         | `-x`                          | Keeps real source IP off target logs                   |
| Error handling             | `-sa` / `-se`                 | Blind retries on rate-limit are themselves detectable  |
| Color/verbose output       | `-c`, `-v`                    | Manual review vs automated triage                      |
i will also ask you to use curated list in red team engagement , since large word lists generate a lot of noise and use `-r` flag in general to  reuse request instead of re-declaring all headers 
#### Seclists introduction 

**what is seclist** : seclist is a bundle of many word-lists that can be fed into tools directly or used in security testing , it's the only bundle of word-lists you will ever need !

**why seclists** : it have a word-list for everything you could think of in different sizes . Segregated in folder and directories making it easier to use them 

**how to use seclists** : it is already divided into folder and can be used easily generally located in kali linux at `/usr/share/seclists` but due to the vast number of these lists i will specify few of them with their respective uses 

**installation** - if not already 
```bash
# Via git clone (recommended — gives you the full repo, easy to update)
sudo git clone https://github.com/danielmiessler/SecLists.git /usr/share/seclists

# Via apt (Kali — already included by default on most Kali installs)
sudo apt install seclists
# Installs to /usr/share/seclists

# Verify it's there
ls /usr/share/seclists

# Update later (if cloned via git)
cd /usr/share/seclists
sudo git pull
```

here is lists and uses table 

| Purpose                              | List                                                                                          |
| ------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Directory/content discovery           | `raft-large-directories.txt` / `raft-small-directories.txt` or `common.txt`                      |
| Full content (dirs + files combined)  | `directory-list-2.3-big.txt` / `directory-list-2.3-small.txt`                                    |
| Parameter discovery                   | `burp-parameter-names.txt` / `top-25-params.txt`                                                  |
| Subdomain enumeration                 | `subdomains-top1million-110000.txt` / `subdomains-top1million-5000.txt`                           |
| DNS wordlist (general)                | `namelist.txt` / `bitquark-subdomains-top100000.txt` (first 5-10k only)                           |
| Username enumeration                  | `xato-net-10-million-usernames.txt` / `top-usernames-shortlist.txt`                               |
| Password spraying                     | not used (brute-force instead) / `probable-v2-top1575.txt` or `Seasons.txt` + company name variants |
| Default credentials check             | `default-passwords.txt` / same, but tested one-by-one, spaced out                                 |
| API endpoints                         | `api-endpoints.txt` / same list, filtered to relevant tech stack only                              |
| CMS-specific (WordPress, etc.)        | `CMS/wp-plugins.fuzz.txt` (full) / same, filtered to plugins seen in OSINT/fingerprinting          |
| Fuzzing payloads (XSS/SQLi/etc.)      | `Fuzzing/XSS/` + `Fuzzing/SQLi/` full sets / hand-picked 3-5 payloads per class, not full list     |
| File extensions to probe              | `raft-large-extensions.txt` / `-e .php,.bak,.old,.env` (manual, few extensions)                   |
| LFI/path traversal payloads           | `Fuzzing/LFI/LFI-Jhaddix.txt` (full) / 5-10 targeted payloads only                                 |
| Big username+password combo           | `Combined_Lists/` (full) / not used — too noisy, triggers lockouts                                 |
| User-Agent fuzzing (general)          | `user-agents.txt`                                                                                  |
| User-Agent fuzzing (deduplicated)     | `uniq-user-agents.txt`                                                                             |

#### Nmap Introduction 

**What is nmap ?** : Nmap is a very famous port scanning tool , used for scanning ports , host discovery , service banner grabbing , and can go as far as to execute scripts and exploits on the targets 

**Why nmap ?** : customisation and capability, no tool has ever matched nmap in sheer capability and customisation it provides (just have a look at the flags)

**How to use nmap ?** : Nmap works by dividing its process into 3 sections -- host discovery , port scanning and exploitation (optional) , i will show you the flags right now .. i will not go in the depth of nmap since it's beyond the scope of the write-up

**installation** -- if not already 
```bash
# Debian/Ubuntu/Kali
sudo apt update
sudo apt install nmap

# Fedora/RHEL/CentOS
sudo dnf install nmap

# Arch Linux
sudo pacman -S nmap

# macOS (via Homebrew)
brew install nmap

# Verify installation
nmap --version
```

Useful flag 

| Purpose                    | Flag                                     | Value                                              |
| -------------------------- | ----------------------------------------- | --------------------------------------------------- |
| Full port discovery        | `-p-`                                    | Scans all 65535 ports                              |
| Verbosity / debug          | `--reason` / `-v` / `-vv` / `-d` / `-dd` | Increasing detail; `-vv` recommended on every scan |
| Service + script detection | `-sCV`                                   | Combines version detection + default scripts       |
| Output filtering & timing  | `--open` / `--stats-every [sec]`         | Show only open ports / print stats at an interval  |
Firewall evasion + info 

| Purpose                      | Flag                                                                                     | Value                                                                |
| ---------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Delay & discovery control    | `--scan-delay` / `-iL [file]` / `-Pn` / `-n` / `-R`                                      | Space out probes, load targets from file, skip/force discovery & DNS |
| Idle scan                    | `-sI ZOMBIE_IP [ip]`                                                                     | Spoofs scan through a third host — strong OPSEC                      |
| Version/service/OS detection | `-p` / `-sV` / `--version-intensity <0-9>` / `--version-trace` / `-sC` / `-O`            | Pick ports, detect version (depth 0-9), scripts, OS fingerprint      |
| Timing & retry limits        | `-T<0-5>` / `--max-retries` / `--host-timeout`                                           | Speed template, cap retries, give up after set time                  |
| Rate/delay throttling        | `--scan-delay` / `--max-scan-delay` / `--min-rate` / `--max-rate`                        | Throttle or force packet send speed                                  |
| Packet manipulation          | `-f` / `--mtu` / `--data` / `--data-string` / `--data-length` / `--ip-options` / `--ttl` | Fragment packets, append custom payload, tamper IP options/TTL       |
| Identity masking             | `-D decoy1,decoy2,ME` / `--spoof-mac` / `--proxies`                                      | Decoy IPs, fake MAC, relay through HTTP/SOCKS4 proxies               |
Type of output 

| Purpose        | Flag                                  | Value                                                      |
| -------------- | ---------------------------------------- | -------------------------------------------------------- |
| Output formats | `-oN` / `-oX` / `-oS` / `-oG` / `-oA` | Normal, XML, script-kiddie, grepable, or all three at once |
Type of port scans 

| Purpose                  | Flag                            | Value                                                              |
| ------------------------ | --------------------------------- | -------------------------------------------------------------------- |
| TCP scans (connect/SYN)  | `-sT` / `-sS`                   | Full handshake (no root) vs half-open SYN (needs root)             |
| UDP scan                 | `-sU`                           | Slower, harder to scan reliably                                    |
| Firewall-mapping scans   | `-sA` / `-sW` / `-sM`           | ACK (open/closed state), window (TCP window size), Maimon (legacy) |
| Stealth flag scans       | `-sN` / `-sF` / `-sX`           | Null/FIN/Xmas — don't work against Windows                         |
| Protocol & SCTP scans    | `-sO` / `-sY` / `-sZ`           | IP protocol scan, SCTP INIT, stealthier SCTP COOKIE-ECHO           |
| Custom flags & idle scan | `--scanflags` / `-sI ZOMBIE_IP` | Manual flag combos, or spoof scan through a zombie host            |
Type of host scans 

| Purpose                 | Flag                                  | Value                                                                 |
| ----------------------- | ---------------------------------------- | --------------------------------------------------------------------- |
| Host-only scan          | `-sn`                                 | Discovers live hosts, no port scan                                    |
| ICMP-based discovery    | `-PE` / `-PE -sn` / `-PP` / `-PM`     | Echo request, echo-only, timestamp (if echo blocked), netmask request |
| List / ARP discovery    | `-sL` / `-sL -n` / `-PR`              | List targets (resolved/unresolved), ARP scan (default for local LAN)  |
| Protocol-based pings    | `-PS` / `-PA` / `-PU` / `-PY` / `-PO` | SYN, ACK (bypasses SYN-blocking FW), UDP, SCTP INIT, IP protocol ping |
| DNS & default behavior  | `-n` / `-R` / `-PB`                   | Skip/force DNS resolution, default combined ping (`-PE`+`-PP`+`-PA`)  |
| Skip discovery entirely | `-Pn`                                 | Best when firewall presence suspected — slower but thorough           |

>[!TIP]
>Always run nmap with sudo and -v flag at least for better output and better default modes to fall back to (nmap use different default modes depending on the previlge it is given)
#### Katana introduction 

**what is katana** : katana is a next-generation crawling and spidering framework . It crawls web applications to extract endpoints, JS files, forms, and URLs — supporting both standard HTTP crawling and headless (JS-rendered) crawling in a single tool.

**why katana** : most crawlers choke on JS-heavy SPAs since they never execute the JavaScript that generates the actual links/routes. Katana can run a real headless Chrome instance to render the page first, then crawl what a normal user's browser would actually see . it's fast, scriptable, and pipeable 

**how to use katana** : katana comes with flags split across input, crawl config, headless mode, scope control, filtering, rate-limiting, and output — I'll describe the flags here and show commands in their respective sections.

**installation** - if not already

```bash
# Via Go (recommended — gets latest version)
go install github.com/projectdiscovery/katana/cmd/katana@latest

# Via ProjectDiscovery Tool Manager (manages updates for all PD tools)
pdtm -ia

# Via apt (Kali — may be an older version)
sudo apt install katana

# Verify installation
katana -version
```

| Purpose                         | Flag                                 | Value                                                                             |
| --------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------- |
| Target input                    | `-u` / `-list`                       | Single URL or a file of URLs to crawl                                             |
| Crawl depth                     | `-d` / `-depth`                      | How many link-levels deep to follow — shallow for recon, deep for full map        |
| JS endpoint extraction          | `-jc` / `-jsluice`                   | Parses JS files for endpoints; jsluice also pulls secrets/params                  |
| Headless (JS-rendered) crawling | `-hl` / `-sc` / `-sb` / `-nos`       | Enables real browser rendering; use system Chrome, show browser, or no-sandbox    |
| XHR capture                     | `-xhr`                               | Extracts XHR request/response pairs during headless crawl                         |
| Crawl duration cap              | `-ct`                                | Stops crawling after a set time — avoids open-ended runs                          |
| Known files                     | `-kf`                                | Also crawls `robots.txt`, `sitemap.xml` for extra seed URLs                       |
| Scope control                   | `-cs` / `-cos` / `-fs` / `-ns`       | In/out-of-scope regex, predefined scope (dn/rdn/fqdn), or disable scope entirely  |
| Show out-of-scope hits          | `-do`                                | Still displays external endpoints found, even if excluded from crawl              |
| Match/filter conditions         | `-mdc` / `-fdc`                      | DSL-based conditions to keep or drop specific responses                           |
| Extension filtering             | `-em` / `-ef`                        | Match only given extensions (`php,html,js`) or filter out (`png,css`)             |
| Field selection                 | `-f` / `-sf`                         | Choose what to display/store: url, path, fqdn, qurl, file, kv, etc.               |
| Custom headers                  | `-H "Header: value"`                 | Same purpose as ffuf's `-H` — set cookies, auth tokens, custom UA                 |
| Proxy / timeout / retry         | `-proxy` / `-timeout` / `-retry`     | Route through proxy, cap wait time per request, retry failed requests             |
| Concurrency & rate control      | `-c` / `-p` / `-rd` / `-rl` / `-rlm` | Concurrent fetchers/inputs, delay between requests, rate cap per sec/min          |
| Output format                   | `-o` / `-j`                          | Write to file; `-j` for JSONL output (easy to pipe into other tools)              |
| Store raw traffic               | `-sr` / `-srd` / `-or` / `-ob`       | Save full req/resp pairs to a dir, or omit raw/body to save space                 |
| Noise control                   | `-silent` / `-nc` / `-v` / `-debug`  | Clean output for piping, disable color, or increase verbosity for troubleshooting |
| Crawl statistics                | `-stats`                             | Shows live stats on request count, speed, errors during the crawl                 |

#### Opsec advise before we start 

**why ?** : Because if you tried to do anything without blending in with the normal traffic , the firewall will immediately block you (opsec is blending in with normal traffic to bypass defences like firewalls)

**when ?** : Wherever you suspect a firewall , which in today's world means all the time simply to put , but you can still use following tools and commands to detect the presence of a firewall

```bash
wafw00f https://target.com -v # -v for verbose 
wafw00f https://target.com -a # -a for all , but creates noise 

sudo nmap -p 80,443 \
  --script http-waf-detect \
  --script-args http-waf-detect.uri='/' \
  target.com
```

**how ?:** you can always follow  certain rules and principles to not stand out and avoid most of basic firewalls for example 

- Speed and timing :  Reduce speed and thread count  , Add in random jitter if possible ,  Reduce the number of target/stuff , Only scan during the work hours 
 
- blending in with traffic : Changing user agent string , Changing the TTL  , Changing default packet lengths , Always routing through the proxy

- breaking detection : splitting across chunks (fragmentation) ,Using steganography / wrapping packets  

> this list will keep going so , will add more in future 
#### Tier 1 : Passive subs & Active sub enumeration 
##### passive vs active 
passive scanning is enumerating the target without ever touching it so you cannot be ever detected, by query pre existing databases and their own provided information , active scanning on the other hand works by interacting with the target but can be detected and blocked , active scanning yields great results but is riskier 

**what ?** : subdomain enumeration is the process of finding the subdomains of the main website , each sub is a new target 

**how ?** using the following tools and commands 

>[!TIP]
>In pure red engagements where stealth is important , jumble your wordlist using the following command `shuf /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt > /tmp/subs_shuf.txt`

passive 
```bash
subfinder -d example.com -all -recursive -o example-subfinder-120019may

assetfinder --subs-only target.com > example-assestfinder-120019may
```

active 
```bash
# put the url like this : "https://FUZZ.target.com/" 

ffuf -request requet.txt \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
  -ac \
  -t 5 \
  -p "0.8-2.5" \
  -timeout 10 \
  -maxtime 3600 \
  -mc all \
  -o example-ffuf-SUB-120019may
```
i have written this command with a lot of obfuscation for bypassing the firewall and very slow rate purposely with smaller word list , do not mind to change those factors when needed  

the 4 pillars of enumeration are crawling , passive , active , historical analysis 
#### Tier 1.5 : Historical Url discovery and Crt.sh (optional)

**what ?** : historical url refer to using tools that collect urls and endpoint from snapshot of the website instead of probing the current one or going for the passive stuff , where as the crt.sh is one of passive method and a very good one 

**how ?** just use the following command for the said task 
```bash
gau example.com --subs -o example-gau-120019may

# sub finder already uses crt.sh so no separate requirement 
```
#### Tier 2 : Active directory discovery  

**what ?** : refer to finding the directories present on a website domain or subdomain using passive and active enumeration 

**how ?** : Use the following command to perform the said action 

active 
```bash
# put the url like this "https://<TARGET_IP>/FUZZ" 

ffuf -request request.txt \
  -w /usr/share/seclists/Discovery/Web-Content/raft-small-directories.txt \
  -mc 200,301,302,403 \
  -fs <baseline_size> \
  -t 3 \
  -p "1.5-4" \
  -timeout 10 \
  -maxtime 7200 \
  -k \
  -o example-ffuf-DR-120019may
```
About why i have not mentioned any good passive discovery method here cause i believe there is no good method here , what ever can give directories passively is already mentioned  

#### Tier 3 : Passive and active Vhost discovery 

what is vhost : It is when different website is served based on the host header even when the ip/server hosting the website is same 

**what ?** : simply to put we are now enumerating different vhosts present on the target 

**how ?**: use the following command for the said purpose 

active 
```bash
# put the host line like this "Host: FUZZ.target.com"

ffuf -request request.txt \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt \
  -ac \
  -t 5 \
  -p "0.8-2.5" \
  -timeout 10 \
  -maxtime 3600 \
  -o example-ffuf-VH-120019may
```
again why there is no passive method mentioned , same reason as earlier ! 

There is also another tool that works well for vhost discovery called **SNItch** i will keep it brief here but you can deep dive into it 

snitch usage and installation command 
```bash
go install github.com/cirosec/snitch@latest
snitch example.com # the tool ui is good :|
```

there is bunch of other method too to the vhost discovery process which i will list very briefly here 
1. Reverse ip search using [View DNS's rev search](https://viewdns.info/reverseip/) on the ip of the server (this method is mainly destroyed cause of CDN upfront)
2. Web based dns search using [NetcraftDns](https://searchdns.netcraft.com/) , this method is also not as reliable as the SNI-layer tool and ffuf brute forcing 
#### Tier 4 : Crawling for more endpoints 

**what ?** : Okay now crawling means to take a completely different approach here , instead of brute forcing the website which generates a lot of noise we will crawl it , a method that generate way lesser noise and way better results 

**how ?** : we are going to use katana for this , use the following command to use katana to crawl the website 

```bash
katana -u https://target.com \
  -d 3 \
  -jc \
  -kf all \
  -fx \
  -xhr \
  -hl \
  -sc \
  -fs dn \
  -c 2 \
  -p 2 \
  -rl 10 \
  -rd 3 \
  -timeout 10 \
  -retry 1 \
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/129.0.0.0 Safari/537.36" \
  -silent \
  -j \
  -o example-katana-200019may.jsonl
```

#### Tier 5: Missed Files Discovery

**what ?**: This is when admin or developer mistakenly leave out files into the web directory that was not intended , like the backup copies made by editing apps or backup copies they made themselves , any other sensitive or useful files 

**How ?**: Guessing the file names based on what is already present is  always a thing , or you can always use following command to discover these files 

 using ffuf for brute forcing the mis-configured files 
```bash
ffuf -u https://target.com/FUZZ \
  -w /usr/share/seclists/Discovery/Web-Content/raft-small-words.txt \
  -e .bak,.old,.zip,.tar,.tar.gz,.sql,.swp,.orig,.save,.1,.log,.config,.inc \
  -mc 200,403 \
  -fs <baseline_size> \
  -t 5 \
  -p "1.0-2.5" \
  -rate 5 \
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/129.0.0.0 Safari/537.36" \
  -o leftover-files.json -of json
```

To get the already existing list of files , use this katana command 
```bash
katana -u https://target.com \
  -d 3 \
  -jc \
  -kf all \
  -fx \
  -xhr \
  -hl \
  -sc \
  -fs dn \
  -ndef \
  -em pdf,doc,docx,xls,xlsx,ppt,pptx,csv,txt,rtf,zip,rar,tar,gz,tgz,7z,bak,old,orig,save,swp,env,config,ini,conf,yml,yaml,sql,log,map,pem,key,crt,pfx,p12 \
  -c 2 \
  -p 2 \
  -rl 10 \
  -rd 3 \
  -timeout 10 \
  -retry 1 \
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/129.0.0.0 Safari/537.36" \
  -silent \
  -j \
  -o files-only-katana.jsonl
```
This would help you with guessing the other file names , (also look for .map file , it's a gold mine file and will provide you with links to other files)
#### Tier 6: Cleaning up (dead/alive check)

**what ?** : Since now that we have collected many subdomains , Vhosts and directories let's check which of these is actually real and which of these are just false positives 

**how ?**: Use the provided command , we are going to use httpx to perform this action (httpx will be covered in the future write up, do not worry)

```bash
# This tool can single handedly get the job done for all three : vhosts , subdomains and directory

httpx -l collected_targets.txt \
  -silent -sc -title -fr \
  -timeout 10 \
  -t 5 \
  -rl 5 \
  -H "Accept-Language: en-US,en;q=0.9" \
  -o live-httpx-120009may.txt
```
#### Mass screenshot in automated pipeline 

**what ?**: Mass screen shot is when you use tools like eyewitness or go witness to automatically take screenshot of lot of subdomain and directories, so you do not have to go and visit each one manually , this is only good for automated scripts and has no value in live engagements 

**how ?** : you can use the following command to send eyewitness to take screenshot of every target present in the list file and place them into a directory 

```bash
eyewitness -f live_targets.txt --web -d screenshots --no-prompt \
  --timeout 10 \
  --jitter 5 \
  --delay 3 \
  --user-agent "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Safari/537.36"
```


**The end present**
there is this tool that is actively being developed by OWASP , **OWASP noir** this is a useful tool for white box pen-testing 

it works by deeply scanning the code and giving you all the paths, methods, parameters, headers, cookies that you can attack .. saves a lot of time ... do check it out at [here](https://github.com/owasp-noir/noir)

---
## Home work and tomorrow's promise 

We promise you to return tomorrow with the topic of `Tech stack discovery & port scanning` 
#### **Day 1 - 4  home work** 

**WSTG**
- Read 1 : [4.1 Information Gathering (WSTG-INFO-01 to 10)](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/)
- Read 2 : [4.2 Configuration & Deployment Mgmt Testing (covers 4.2.4–6)](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/)

**The Web Application Hacker's Handbook**
- Pages : [Publisher page / where to get it](https://www.wiley.com/en-us/The+Web+Application+Hacker%27s+Handbook%3A+Finding+and+Exploiting+Security+Flaws%2C+2nd+Edition-p-9781118026472) — Chapter 4

**Web Hacking 101** (Peter Yaworski)
- Pages : [Free online read](https://leanpub.com/read/web-hacking-101/) — Ch. 21 and 23

**TryHackMe**
Module 
- Module 1 : [ Information Gathering and Vulnerability Scanning](https://tryhackme.com/module/information-gathering-and-vulnerability-scanning)
- Module 2 : [Network Security (reconnaissance)](https://tryhackme.com/module/network-security)
- Module 3 : [Nmap](https://tryhackme.com/room/furthernmap)
- Module 4 — Web Application Security [1, 2, 3]:
    - [Walking An application](https://tryhackme.com/room/walkinganapp)
    - [Content Discovery](https://tryhackme.com/room/contentdiscoveryx)
    - [Modern Web stack](https://tryhackme.com/room/modernwebstacks)
- Module 5 : [Bypassing WAF](https://tryhackme.com/module/bypassingwaf)

Rooms
- Room 1 : [ffuf](https://tryhackme.com/room/ffuf)
- Room 2 : [Gobuster](https://tryhackme.com/room/gobusterthebasics)
- Room 3 : [Introduction to Wordlists](https://tryhackme.com/room/introductiontowordlists)
- Room 3.5 — Behind Every Door
- Room 4 : [Web Enumeration](https://tryhackme.com/room/webenumerationv2)
- Room 5 : [Subdomain Enumeration](https://tryhackme.com/room/subdomainenumeration)
- Other rooms:
    - [Takeover](https://tryhackme.com/room/takeover)
    - [Lookup](https://tryhackme.com/room/lookup)
    - [Team](https://tryhackme.com/room/team) 
    - [Bookstore](https://tryhackme.com/room/bookstoreoc)
    - [Soupedecode 01](https://tryhackme.com/room/soupedecode01)

**PentesterLab**
- Module 1 : [Junior Pentester track Chapter 1](https://pentesterlab.com/tracks/junior-pentester)

 **PortSwigger Academy**
- Module 1 : [API Testing → "Getting started with API testing"](https://portswigger.net/web-security/api-testing)
- Module 2 : [Information Disclosure](https://portswigger.net/web-security/information-disclosure)

**Self**
- Task 1: Enumerate at least 2 targets today 

**PicoCTF**
- Room 1 : Inspect HTML (2022)
- Room 2 : Search source (2022)
- Room 3 : Where are the robots (2019)
- Room 4 : Local authority (2022)
- Room 5 : Scavenger hunt (2021)
- Room 6 : Insp3ct0r (2019)
- Room 7: Cookies (2021)
- Room 8: Power Cookie (2022)
- Room 9: Logo (2019)
- Room 10: donot-use-client-side (2019)
- Room 11: GET aHEAD (2021)
- Room 12: Robot Sans (2022)
- Room 13: More cookies (2021)

**Root-Me.org**
- [Web-Client category](https://www.root-me.org/en/Challenges/Web-Client) — covers: HTML Source Code, HTTP Cookie
- [Web-Server category](https://www.root-me.org/en/Challenges/Web-Server) — covers: HTTP User-Agent, Directory Indexing, Backup File, HTTP Headers, Install Files, Insecure Code Management, IP Restriction Bypass, Weak Password

> Note they are total 10 rooms total that you must complete 

**OverTheWire (Natas)**
- [Natas Wargame — official](https://overthewire.org/wargames/natas/) — Level 1 through 9 (basic enumeration)

>[!NOTE]
>Day  3-4 will have extra homework added on those specific days , and that is not included here