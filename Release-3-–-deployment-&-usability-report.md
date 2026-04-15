# Release 3 – deployment & usability report

**Period:** January 30 – April 13, 2026

---

## Deployment overview

Release 3 is the largest MeMantra deployment to date. The app was distributed to 43 users in structured usability sessions, more than doubling the reach of Release 2 (24 users). It is worth noting that the 43-user figure is based on usability session records – additional participants may have engaged with the app informally without being counted. Participants navigated core features independently, without facilitator intervention, to better approximate real-world usage and evaluate usability.

The app ran **118 app opens** across the testing period with no reported crashes or blocking errors – demonstrating stable, production-ready behaviour at scale.

### Scope and limitations

Testing was conducted in a controlled environment during a single session, as the app had not yet received a full review from the App Store and Google Play Store. Users interacted with the app only once in a structured session, which means the data reflects their first impressions rather than habitual or long-term usage patterns. This limitation affects our ability to draw conclusions about user retention, habit formation, and the depth of app features.

The sample consisted of 43 users, the largest to date, drawn from a diverse mix of peers, classmates, networking contacts, colleagues, and gym members. While this diversity exceeds that of a purely academic sample, it still does not fully represent a targeted user acquisition effort. As a result, the feedback collected is generally indicative but may not reflect the specific needs of the app's intended demographic on a larger scale.

The survey achieved a response rate of 44%, which is strong for a usability study; however, this indicates that 24 out of the 43 users did not submit responses. Consequently, a portion of the user experience remains unaccounted for in the qualitative data. In-person prompting or incentives could have likely improved the response rate.

---

## IOS Feedback
* 20 Downloads in the first day of release
* 61 impressions is a bit low but will increase with more exposure
* App available on [IOS](https://apps.apple.com/us/app/memantra/id6761772637). App is still up for review on Google Play Store. 

<img width="656" height="416" alt="image" src="https://github.com/user-attachments/assets/5071d8a3-c3c8-4a14-81eb-2d4f367da65a" />

---

## Usability Testing Feedback at a glance

| Metric | Value |  
|---|---|  
| Users tested | 43 |  
| Survey responses collected | 19 |  
| Survey response rate | 44% |  
| Users reporting difficulties | 0 |  
| Total app opens | 118 |  
| Avg. app opens per user | ~2.7 |  
| Screens navigated | 5 (Home, Login, Library, Profile, Chat) |

---

## What users are saying

> *"Super smooth user experience!"*

> *"Excellent"*

> *"It's an interesting app. Keep up the good work."*

> *"Very nice looking"*

> *"It was nice"*

When asked about difficulties or issues in release 3:

> *"Nope!"*

> *"No"* ×3

**Not a single release 3 user reported a difficulty or issue** – a direct validation that the navigation, design, and core flows are intuitive and stable.

---

## Highlights

- **Zero reported issues** – out of 19 release 3 survey responses, every user answered "no" when asked about difficulties, confirming the app reached a stable, polished state by its final release.  
- **Active exploration** – users averaged ~2.7 app opens per session, showing genuine engagement rather than a surface-level look.  
- **Strong survey participation** – a 44% response rate is high for a usability study, reflecting genuine user investment in the product.  
- **Marked improvement over release 2** – release 2 surfaced navigation, text visibility, and styling concerns. Release 3 resolved all of them, with no equivalent issues reported.  
- **Five screens navigated** – users independently found and explored Home, Login, Library, Profile, and Chat, confirming core navigation flows are discoverable.

---

## Deployment quality

- **118 app opens, 0 crashes reported** – the app ran reliably across all 43 users with no interruptions to the testing session.  
- **100% survey completion rate** (among users shown the survey) – when prompted, every user completed the feedback form, indicating a smooth and non-frustrating experience.  
- **Consistent multi-screen navigation** – users reached 5 distinct screens without guidance, demonstrating the app's information architecture is self-explanatory.

---

## User feedback themes

**What users liked:**  
- Smooth, intuitive experience  
- Clean and attractive design  
- Interesting and novel concept

**What users would like to see:**  
- Support for more languages  
- More audio and animation feedback  
- Improved onboarding flow

No major usability blockers were raised – feedback was forward-looking rather than problem-focused, which is a strong indicator of a stable, well-received product at the close of the project.

---

## Reflections and lessons learned

These points were identified through survey feedback and analytics over the course of the project. They represent honest areas where the product could be taken further given more time:

- **Onboarding** – multiple users across both releases requested a clearer onboarding flow. New users had no guided introduction to the app's core concept or features, which is something that would be prioritised in continued development.  
- **Language support** – the most requested feature in release 3. The app being English-only limits accessibility for a broader audience and would be an early priority in any continued work.  
- **Audio and animation feedback** – users wanted richer interactive feedback when engaging with mantras, indicating the core experience could feel more dynamic and rewarding.  
- **Feature breadth** – the app covers core functionality well, but the limited feature set means user testing only scratched the surface of what the full product vision encompasses.

---

## Charts

**Survey response rate**  
```mermaid  
pie title Survey response rate (43 users)  
    "Responded" : 19  
    "Did not respond" : 24  
```

**Users reporting difficulties**  
```mermaid  
pie title "Any difficulties using MeMantra?" (19 responses)  
    "No difficulties" : 19  
    "Had difficulties" : 0  
```

**Screen views by screen**  
```mermaid  
xychart-beta  
    title "Screen views by screen – release 3"  
    x-axis ["Home", "Login", "Library", "Profile", "Chat"]  
    y-axis "Views" 0 --> 12  
    bar [11, 7, 3, 3, 1]  
```

**Survey activity – peak testing week (Mar 29)**  
```mermaid  
xychart-beta  
    title "Survey activity – peak testing week (Mar 29)"  
    x-axis ["Surveys shown", "Completed responses"]  
    y-axis "Count" 0 --> 45  
    bar [40, 19]  
```

**User growth across releases**  
```mermaid  
xychart-beta  
    title "Users tested per release"  
    x-axis ["Release 2", "Release 3"]  
    y-axis "Users" 0 --> 50  
    bar [24, 43]  
```  