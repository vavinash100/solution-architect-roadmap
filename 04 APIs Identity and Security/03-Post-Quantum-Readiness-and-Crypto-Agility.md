# 03 Post-quantum readiness and crypto agility

**Step 49 of 218** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Explain in two minutes what quantum computers change about encryption, and what they do not.
- Say why some data must be protected **now**.
- Make a cryptographic inventory and rank it.
- Design systems in which an algorithm can be changed without a rebuild.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Hashing, encryption, key management](02-Hashing-Encryption-and-Key-Management.md).

## 4. Why
Somebody records encrypted traffic today and cannot read it. They keep it. One day a strong enough quantum computer could open the key exchange, and the recording with it. This is called **harvest now, decrypt later**. For a list of book orders it hardly matters. For medical files, contracts and state secrets, which must stay secret for twenty years, it does.

The second reason is time. Changing cryptography in a large organisation takes years, because nobody knows where it all is. **The work for the architect is not mathematics. It is finding, ranking and replacing.**

## 5. What it is
**Plain language.** Some of today's locks can probably be opened by a future machine. New locks exist. We must find out where the old ones are, and replace them in a sensible order.

**Analogy.** A city learns that one type of door lock will soon be easy to open. Nobody changes every door in one night. First you make a list: which doors, what is behind them, and who can change them? The bank vault comes before the garden shed.

**What is affected?**

| Use | Today | Effect of a large quantum computer | New standard |
|---|---|---|---|
| Agreeing on a key (TLS, VPN) | RSA, ECDH | **Broken** | ML-KEM (FIPS 203) |
| Signatures (certificates, code, tokens) | RSA, ECDSA | **Broken** | ML-DSA (FIPS 204), SLH-DSA (FIPS 205) |
| Encrypting data | AES-256 | Still strong | No change |
| Fingerprints | SHA-256, SHA-384 | Still strong enough | No change |

**So your AES-encrypted database is not the first problem.** The way in which keys are **exchanged** is.

**Hybrid** means using an old and a new method together. An attacker must break both. This is the normal way to start.

## 6. How it works
![Animated diagram: From inventory to replacement](../images/04-03-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    A["Inventory: where is RSA, ECC?"]
    B["Rank: years secret, to change"]
    C["Make agile: a setting, not code"]
    D["Hybrid: old and new together"]
    E["Measure: who uses the old?"]
    F["Retire: old method off"]
    A -->|"1. Scan systems, code and suppliers"| B
    B -->|"2. Long-lived data comes first"| C
    C -->|"3. Switch on hybrid key exchange, system by system"| D
    D -->|"4. Watch errors and old devices"| E
    E -->|"5. Turn the old method off when nobody needs it"| F
    F -.->|"6. The next algorithm change will come"| A
```

</details>

*The work is finding, ranking and replacing, not mathematics.*

### Which data first?
Three numbers are enough (often called *Mosca's rule*):
- **X:** how many years must the data stay secret?
- **Y:** how many years will the change take us?
- **Z:** in how many years could an attacker have such a machine?

If **X + Y is greater than Z**, you are already late. Nobody knows Z. Plan with the dates of authorities and providers.

| Data | X | Y | X + Y | Order |
|---|---|---|---|---|
| Patient files | 30 | 4 | 34 | First |
| Contracts | 10 | 3 | 13 | First |
| Orders of the shop | 2 | 2 | 4 | Later |
| Access tokens, valid for 10 minutes | 0 | 3 | 3 | Later, but signatures need their own plan |

### Dates to plan with (checked December 2026)
- NIST's three main standards have been final since August 2024.
- On 18 December 2026 Microsoft moved its goal for hybrid protection of its **critical** products and services from 2029 to the **end of 2027**. A detailed plan is announced for late January 2027.
- The roadmap of the EU asks for high-risk uses to be protected by the end of 2030. US federal agencies have dates at the end of 2030 (key exchange) and the end of 2031 (signatures).

### Crypto agility
This means that you can change an algorithm **without changing the program**.

| Not agile | Agile |
|---|---|
| `RSA-2048` written in 40 places in the code | One service or library decides, controlled by a setting |
| The stored data does not say how it was encrypted | Every record carries the name and version of its key and method |
| A device that can never be updated | An update path that is tested |
| A database field for exactly 256 bytes | Room for larger keys and signatures |

The last line hurts in practice: **the new signatures are much larger.** An ECDSA P-256 signature has 64 bytes, and an ML-DSA-65 signature has 3,309.

## 7. Need and when to use it
**Act now if** your data must stay secret for ten years or more, if you build devices that live long, or if you work for a bank, a hospital, a government or their suppliers.

**For everyone else:** keep systems current, use TLS 1.3, ask your suppliers for their plan, and build in agility. Much of the change will then come with normal updates.

**Never** write your own cryptography, and never use a new algorithm from a library that is not maintained.

## 8. Alternatives comparison
| Need | Azure and Microsoft | AWS | GCP | Open source |
|---|---|---|---|---|
| Hybrid key exchange in TLS | Windows Server 2025 with the 2026 updates; Azure service by service (verify) | In several services (verify) | In several services (verify) | OpenSSL 3.5 and later |
| In your code | .NET 10 (`MLKem`, `MLDsa`) | AWS-LC | BoringSSL, Tink | liboqs |
| Keys in a vault | Key Vault, Managed HSM (check which new algorithms are supported) | KMS | Cloud KMS | n/a |
| Finding cryptography | Code scanning such as CodeQL (verify) | Inspector (verify) | n/a | CBOM tools, `testssl.sh` |

## 9. How to use it (hands-on, Azure first)
**Goal:** make a first inventory and rank it.

**1. What does your website offer?**
```bash
openssl version
openssl s_client -connect www.example.com:443 -tls1_3 </dev/null 2>/dev/null \
  | grep -E "Protocol|Temp Key|Negotiated"
```
With OpenSSL 3.5 or later, a server that supports the hybrid method shows `X25519MLKEM768`. An older one shows only `X25519`.

**2. Rank what you have found.**
```python
systems = [                       # name, years secret, years to change, exposed to the internet
    ("patient archive", 30, 4, True),
    ("partner VPN", 10, 2, True),
    ("shop orders", 2, 2, True),
    ("internal wiki", 1, 1, False),
    ("signed firmware", 15, 5, True),
]
YEARS_UNTIL_RISK = 8              # an assumption: write down where it comes from


def urgency(system):
    _, secret, change, exposed = system
    return secret + change - YEARS_UNTIL_RISK + (2 if exposed else 0)


for system in sorted(systems, key=urgency, reverse=True):
    score = urgency(system)
    print(f"{system[0]:16} {score:4}  {'start now' if score > 0 else 'with normal updates'}")
```
```text
patient archive    28  start now
signed firmware    14  start now
partner VPN         6  start now
shop orders        -2  with normal updates
internal wiki      -6  with normal updates
```
**3. Ask every supplier three questions:** Which of your products use RSA or elliptic curves? When will you support hybrid methods? How do we switch it on, and how do we switch it back?

**4. Test one connection.** Between two systems that you control, turn on hybrid key exchange, and measure the time for the connection and the size of the first message.

## 10. Architecture patterns and a reference scenario
**Reference scenario.** A clinic chain has four kinds of encrypted connections: patients to the portal, branches to the centre (VPN), the centre to the laboratory, and backups. The order: first the laboratory and the backups, because they carry complete files that stay sensitive for decades. Then the VPN. The portal follows with the provider's normal update.

### Worked failure walkthrough: the switch that closed the branches
![Animated diagram: Bigger messages meet old firewalls](../images/04-03-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    B["Branch: sends a large hello"]
    F["Old firewall: drops packet 2"]
    G["Gateway: hybrid is on"]
    S["Setting: back in 2 minutes"]
    U["Update: 30 firewalls"]
    B -->|"1. The new first message needs two packets"| F
    F -.->|"2. The old device throws one away"| G
    G -.->|"3. 30 of 200 branches cannot connect"| B
    S -->|"4. One setting brings the old method back"| G
    U -->|"5. Update the old devices, then switch on step by step"| F
```

</details>

*A correct change can still break old equipment.*

1. **What happened.** The network team turned on hybrid key exchange for the central gateway. The laboratory test had been fine.
2. **Signal.** On Monday, 30 of 200 branches could not connect. The others noticed nothing.
3. **Why.** The first message of the connection had become larger and no longer fitted into one network packet. An old firewall in these branches threw away the second packet.
4. **Contain.** Switch the setting back. It took two minutes, **because it was a setting**.
5. **Fix.** Update the 30 firewalls. Then switch on branch by branch.
6. **Prevent.** Test with the **oldest** device in the network, not with the newest. Offer the classical method beside it until everyone is ready, and measure how many still use it.

**A second failure: the list in a drawer.** Consultants made an inventory with 900 entries. After a year it was worthless. **Fix:** collect it automatically from scans and from the build pipeline, with an owner for each system.

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | A change of algorithm is a risky release: small steps, with a way back |
| Security | Protects data with a long life |
| Cost optimization | Cheap with normal renewals, expensive in a hurry |
| Operational excellence | The inventory also helps with expired certificates |
| Performance efficiency | Key exchange is fast, but messages and signatures are larger |

## 12. Security, governance and cost
- **A policy in one page:** which algorithms are allowed, which are being phased out, and by when.
- **New contracts** ask for a post-quantum plan and updates.
- **Do not turn off the old method** before you know that nobody uses it.
- **Protect the inventory.** It tells an attacker where you are weak.
- **Cost drivers:** new devices, HSMs, tests, and people's time. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| "Quantum computers are far away" | Recorded data is lost anyway | Rank by how long data must stay secret |
| Changing AES first | Work with little benefit | Key exchange first, then signatures |
| Only new, without hybrid | A weakness in a young method hits you fully | Old and new together |
| Algorithm names in the code | The next change is just as hard | One place, controlled by a setting |
| Buying "quantum-safe" without questions | A label, and no protection | Which standard, which parameters, tested by whom? |

## 14. Solution Architect decision lens
**Trade-offs.** Early adoption against immature products. Stronger protection against larger messages and old devices.

**Ask:** Which data must still be secret in 2040? Where do we exchange keys? Which devices can never be updated? What is our supplier's date?

**Checklist:**
- [ ] Inventory with owners, collected automatically.
- [ ] Ranked with X, Y and an assumption for Z.
- [ ] TLS 1.3 everywhere as the basis.
- [ ] Algorithms chosen by a setting.
- [ ] One hybrid connection tested, including the way back.

## 15. Glossary
- **Post-quantum cryptography (PQC):** methods that should resist quantum computers; they run on normal computers.
- **Harvest now, decrypt later:** record encrypted data today and open it in the future.
- **Key exchange (key encapsulation):** how two sides agree on a secret key.
- **ML-KEM:** the new standard for key exchange, FIPS 203.
- **ML-DSA:** the new standard for signatures, FIPS 204.
- **SLH-DSA:** a second signature standard with a different kind of mathematics, FIPS 205.
- **Hybrid:** an old and a new method used together.
- **Crypto agility:** being able to change an algorithm without rebuilding the system.
- **Cryptographic inventory (CBOM):** a list of where which cryptography is used.
- **HSM (hardware security module):** a device that keeps keys and does not give them out.
- **TLS 1.3:** the current version of the protocol behind HTTPS.

## 16. Self-check questions and an exercise
1. Is AES-256 broken by quantum computers?
2. Why is key exchange more urgent than signatures for most systems?
3. What does "hybrid" protect against?
4. Data must stay secret for 12 years, and the change takes 3. You assume that the risk begins in 10 years. Are you late?

**Exercise.** Name five places in an online shop where public-key cryptography is used.

**Answers.** 1) No, it stays strong. 2) Recorded traffic can be opened later. A signature mostly has to be secure at the time when it is checked, with exceptions such as firmware and contracts. 3) A weakness in one of the two methods. 4) Yes: 12 + 3 = 15 is more than 10. Exercise: HTTPS to customers, connections to the payment provider, the VPN of the administrators, the signatures of access tokens, signed container images. Also email, SSH and database connections.

## 17. Further reading
- [NIST post-quantum cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography) (NIST, verify).
- [Quantum-safe security: progress towards next-generation cryptography](https://www.microsoft.com/security/blog/2025/08/20/quantum-safe-security-progress-towards-next-generation-cryptography/) (Microsoft Security Blog, verify).
- [ML-KEM in .NET](https://learn.microsoft.com/dotnet/api/system.security.cryptography.mlkem) (Microsoft Learn, verify).

## 18. Gaps identified and filled
**Also covered:** a ranking in code, current dates, and a rollout that failed on old firewalls. The Python example was run. The OpenSSL command was not run against a server.
**Verify:** which Azure services support hybrid methods, and Microsoft's plan of January 2027.

---
**Previous:** [Hashing, encryption, key management](02-Hashing-Encryption-and-Key-Management.md) · **Next:** [Sessions vs JWTs](04-Sessions-vs-JWTs.md) · [Learning path](../LEARNING-PATH.md)
