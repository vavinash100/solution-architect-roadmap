# 15 Mobile application architecture

**Step 78 of 218** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 4 h

> Information reflects December 2026. Azure first.

## 1. Title and learning goals
You will be able to:
- Choose between a website, a cross-platform app and native apps, with reasons.
- Design an app that works in a tunnel and synchronises later.
- Plan for old versions that you cannot take back.
- Protect sign-in, stored data and the API behind the app.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Front-end architecture decisions](14-Front-End-Architecture-Decisions.md) and [Idempotency and retries](../03%20System%20Design/12-Idempotency-and-Retries.md).

## 4. Why
A website lives on your servers. If something is wrong, you can repair it in ten minutes. An app lives **on somebody else's phone**. It may be offline, short of battery, two years old, and in the hands of an attacker who can look inside. A repair waits for a store review and then for a user who installs updates.

These four facts, *offline, limited, old, exposed*, decide the architecture. The choice of the framework comes later.

## 5. What it is
**Plain language.** Mobile architecture is the plan for a program that runs on phones, talks to your servers when it can, and stays useful when it cannot.

**Analogy.** A travelling salesperson with a notebook. They have the price list in the bag, write down orders on the train, and send them in the evening. The office must understand orders that arrive late, or twice.

**Five ways to be on a phone**

| Way | What it is | Good for | Weak at |
|---|---|---|---|
| Website | Pages in the browser | Rare use, being found by search | Offline, device functions |
| **PWA** | A website that can be installed | One team, simple offline use | Fewer device functions, limits on iOS |
| **Cross-platform** | One code base for both systems: .NET MAUI, Flutter, React Native | Most business apps | The newest device features |
| **Native** | Swift for iOS, Kotlin for Android | Games, camera, top quality | Two code bases |
| Web in a shell | A website inside an app frame | Quick start with an existing site | Can feel foreign, store rules |

**For a .NET team:** .NET MAUI lets you use C# and share code with the server. Its support time is **shorter** than that of .NET itself: MAUI 10 is supported until May 2027, while .NET 10 runs until November 2028. Plan one update every year. (Xamarin has been out of support since May 2024.)

## 6. How it works
![Animated diagram: An app that works without a network](../images/05-15-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    U["Screen: always fast"]
    D["Local database: on the phone"]
    O["Outbox: actions to send"]
    S["Sync: when online"]
    G["API: checks every right"]
    B["Server: the shared truth"]
    U -->|"1. The screen shows what is stored on the phone"| D
    U -->|"2. An action is saved first, with its own key"| O
    O -->|"3. Sync sends it when there is a network"| S
    S -->|"4. The API checks the user and the key"| G
    G -->|"5. The server stores it once, even if it arrives twice"| B
    S -.->|"6. New data comes back and the screen updates"| D
```

</details>

*The screen reads local data. The network only brings it up to date.*

### The parts inside the app
| Part | Task |
|---|---|
| Screens | Show the state; no business rules |
| State and logic | Decides what happens; can be tested without a phone |
| **Local database** | The screens read from here |
| **Outbox** | Actions that still have to be sent |
| Sync | Sends the outbox, fetches news |
| Secure storage | Tokens, in the Keychain (iOS) or protected by the Keystore (Android) |

**The most important rule:** the screen reads from the **local** database, not from the network. Then the app is fast with good reception and still works without any.

### When two devices disagree
Asha changes her address on the phone, offline. At the same time support changes it in the office. Who wins?

| Rule | Good for | Danger |
|---|---|---|
| The last change wins | Settings, drafts | Somebody's change disappears silently |
| The server decides | Stock, prices | The user must be told |
| Merge by field | Profile, forms | More code |
| Ask the user | Notes, texts | Annoying if it happens often |

Choose **for each kind of data**, and not once for the whole app.

### The API must live with old apps
On any day, several versions of your app are in use. So:
1. Only add to the API. Remove nothing without a long notice.
2. The app sends its version with each call.
3. The server can say: "please update" (friendly) or "you must update" (only for security).
4. Switch features on and off from the server, with feature flags.

## 7. Need and when to use it
**Build an app when** people use it often, need it offline, or need the camera, location or notifications.

**Do not build one** for a form that a customer fills in once a year. Few people will install it. A good mobile website is cheaper and reaches everyone.

**Notifications** are a permission that people take back quickly. Send what the *user* needs, such as "your parcel arrives today", and not what marketing would like.

## 8. Alternatives comparison
| Need | Azure and Microsoft | AWS | GCP and Google | Other |
|---|---|---|---|---|
| Framework | .NET MAUI | Amplify libraries | Flutter | React Native |
| Notifications | Notification Hubs | SNS | Firebase Cloud Messaging | OneSignal |
| Sign-in for customers | Entra External ID with MSAL | Cognito | Firebase Authentication | Auth0 |
| Backend for the app | API Management, Container Apps, Functions | AppSync, API Gateway | Cloud Run, Firebase | Supabase |
| Crash reports | Application Insights (check mobile support) | CloudWatch RUM | Firebase Crashlytics | Sentry |
| Build and release | GitHub Actions, Azure Pipelines | Device Farm for tests | Firebase App Distribution | Fastlane |

**Note.** Visual Studio App Center has been retired. Older guides still name it for builds and crash reports.

## 9. How to use it (hands-on, Azure first)
**Goal:** understand the outbox. This small model of an app can be tested without a phone.
```python
import uuid


class Server:
    def __init__(self):
        self.orders = {}

    def save(self, key, order):
        self.orders.setdefault(key, order)       # the same key is stored only once


class App:
    def __init__(self, server):
        self.server, self.outbox, self.online = server, [], False

    def buy(self, book):
        self.outbox.append((str(uuid.uuid4()), book))    # save first, send later
        return "saved on this phone"

    def sync(self, answer_lost=False):
        if not self.online:
            return "offline, will try later"
        for item in list(self.outbox):
            self.server.save(*item)
            if answer_lost:
                return "sent, but no answer: keep it"
            self.outbox.remove(item)
        return "all sent"


server = Server()
app = App(server)
print(app.buy("Python for beginners"))
print(app.sync())
app.online = True
print(app.sync(answer_lost=True))
print(app.sync())
print("orders on the server:", len(server.orders))
```
```text
saved on this phone
offline, will try later
sent, but no answer: keep it
all sent
orders on the server: 1
```
The order was sent **twice** and stored **once**, because it carried its own key.

**Then, with .NET MAUI and Azure**
1. `dotnet new maui -n ShopApp` creates a project (it needs the MAUI workload; building for iOS needs a Mac).
2. SQLite for the local data and the outbox.
3. Sign-in with MSAL through the **system browser**, never in a window of your own.
4. Notification Hubs for messages. The app fetches the content after the message, so that nothing private is in it.
5. Release to 5 percent of the users first.

## 10. Architecture patterns and a reference scenario
**Reference scenario.** The shop's drivers deliver parcels in areas with poor reception. In the morning the app loads the tour. The driver scans, takes a photo and collects a signature, all offline. The app synchronises whenever it can. The server accepts deliveries up to two days late, and stores both the time **at which it happened** and the time of arrival.

### Worked failure walkthrough: the release that nobody could take back
![Animated diagram: Old versions live for months](../images/05-15-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    O["App 4.0 to 4.6: 60% of users"]
    N["App 5.0: new field"]
    A["API: field renamed"]
    R["Repair: send both fields"]
    M["Dashboard: calls per version"]
    O -.->|"1. Most phones still use the old field"| A
    N -->|"2. Only the newest app knows the new one"| A
    R -->|"3. Bring the old field back on the server"| A
    A -->|"4. Count which versions still call"| M
```

</details>

*You can repair a server in minutes. An app takes days.*

1. **What happened.** The server team renamed a field in the API and updated the website on the same day. Everything looked fine.
2. **Signal.** The number of orders through the app falls by 60 percent within an hour. The website is normal.
3. **Why.** The old field was still used by app versions 4.0 to 4.6, on the phones of 60 percent of the customers.
4. **Contain.** Bring the old field back **on the server**. That works within minutes. A new app would take days: build, review, and waiting for people to update.
5. **Fix.** Send both fields. Remove the old one only when almost nobody uses it.
6. **Prevent.** Tests of the server run against every app version that is still supported. The dashboard shows calls per app version.

**A second failure: the key in the app.** An API key was hidden in the code. Somebody opened the app file with a free tool and found it in ten minutes. **Rule:** everything in an app is public. Secrets stay on the server, and the server checks every right by itself.

## 11. Well-Architected view
| Pillar | What it means for an app |
|---|---|
| Reliability | Local data first; repeated sending without duplicates |
| Security | Trust nothing that comes from the phone |
| Cost optimization | One code base, fewer calls, smaller images |
| Operational excellence | Crash reports, releases in steps, feature flags |
| Performance efficiency | Quick start, little battery, little data |

## 12. Security, governance and cost
- **Sign-in** through the system browser with PKCE; tokens in secure storage; short life.
- **Extra protection for sensitive apps:** *app attestation* (Play Integrity, App Attest) helps to show that a request comes from a genuine app. It makes attacks harder, not impossible.
- **Ask for permissions only when you need them,** with a reason. A torch that wants your contacts loses trust.
- **Lost phone:** end the sessions on the server, and wipe company data through Intune.
- **Store rules** on privacy and payment can block a release. Read them before you design.
- **Cost drivers:** store fees, test devices, notifications, support. Check current pricing.

## 13. Common pitfalls and anti-patterns
| Mistake | What happens | Better |
|---|---|---|
| Screens read directly from the network | White pages in the lift | Local database first |
| Secrets in the app | Found within minutes | On the server |
| Changing the API like a website | Old apps break | Only add, and measure versions |
| Forcing everyone to update often | One-star reviews | Force it only for security |
| Testing only on new phones in the office | Slow and broken for customers | An old phone, in a train |

## 14. Solution Architect decision lens
**Trade-offs.** One code base against the best feeling on each system. Working offline against the effort for conflicts.

**Ask:** How often will people use it? What must work without a network? How old are their phones? Who releases on a Sunday if something breaks?

**Checklist:**
- [ ] A reason why it is an app and not a website.
- [ ] Offline behaviour and a conflict rule for each kind of data.
- [ ] Every action carries its own key.
- [ ] No secret in the app.
- [ ] A plan for old versions, with numbers per version.
- [ ] Releases in steps, and features that can be switched off from the server.

## 15. Glossary
- **Native app:** written for one system with its own tools.
- **Cross-platform:** one code base for several systems.
- **PWA (progressive web app):** a website that can be installed and can work offline.
- **.NET MAUI:** Microsoft's framework for apps on phones and desktops with C#.
- **Offline-first:** the app works with local data, and the network is an extra.
- **Outbox:** a list of actions that still have to be sent.
- **Synchronisation:** bringing local and central data together.
- **Conflict:** two different changes to the same data.
- **Push notification:** a message that the server sends to a phone.
- **App attestation:** evidence that a request comes from the genuine app.
- **Staged rollout:** releasing to a growing share of users.
- **Keychain and Keystore:** the protected storage of iOS and Android.

## 16. Self-check questions and an exercise
1. Why does the screen read from the local database?
2. An order was sent, but no answer came. What does the app do?
3. Why is a renamed field worse for an app than for a website?
4. May an API key be in the app if it is encrypted?

**Exercise.** Design the offline behaviour of an app for meter readers: what is stored, what is sent, and which conflict rule applies?

**Answers.** 1) It is fast and works without a network. 2) It keeps the order and sends it again with the same key. 3) Old versions stay on phones for months. 4) No. The app must also contain the way to decrypt it. Exercise, one good answer: the list of meters for the day and the last readings are stored. New readings with photo, time and a key go into the outbox. A reading is a new entry and never replaces an old one, so there is no conflict. If two arrive for one day, a person looks at both.

## 17. Further reading
- [.NET MAUI documentation](https://learn.microsoft.com/dotnet/maui/) (Microsoft Learn, verify) and its [support policy](https://dotnet.microsoft.com/platform/support/policy/maui).
- [Android: build an offline-first app](https://developer.android.com/topic/architecture/data-layer/offline-first) (verify).
- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/) (OWASP, verify).

## 18. Gaps identified and filled
**Also covered:** an outbox that you can test without a phone, conflict rules, and old versions. The Python example was run. No app was built for this document.
**Verify:** current support dates, store rules, and which crash reporting fits your framework.

---
**Stage 5 checkpoint.** Build a small API with health checks, tracing and one retry policy, and break the database on purpose.

**Previous:** [Front-end architecture decisions](14-Front-End-Architecture-Decisions.md) · **Next:** [Azure messaging and eventing: Event Grid, Event Hubs, Service Bus](../06%20Integration%20and%20Microservices/01-Azure-Messaging-and-Eventing-Event-Grid-Event-Hubs-Service-Bus.md) · [Learning path](../LEARNING-PATH.md)
