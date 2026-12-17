![The tools have changed. The thinking still matters.](assets/LinkedInProfile.png)

# Hi, I’m Helder

I work on software for field teams at Simply Workflow. I build Android apps with Kotlin and Jetpack Compose, and most of my backend work has been in PHP and Laravel.

“I tapped Save and nothing happened.” The first thing I want to know is whether the request ever left the phone. Once, it didn’t. The bug was in the code that was supposed to show the loading spinner.

## A few things worth a look

- **[TreePoint](https://github.com/hventura/treepoint)** — You can get a GPS fix and still have no mobile signal. I worked on the Android app that lets surveyors record a tree, take photos and sync later. The project page has screenshots. The code is proprietary.
- **[Runique](https://github.com/hventura/runique/blob/e5afabd5c14d266bb87fecb8384ea26a00cf5a52/core/data/src/main/java/pt/hventura/core/data/run/OfflineFirstRunRepository.kt#L86-L109)** — There’s a `return` I like in this course project. If I record a run offline and delete it before it syncs, why tell the server about it at all?
- **[ITBio](https://itbio.pt/helder)** — Our Laravel site has two profiles. Whichever one you open, it should remember the language you picked on the home page. A Pest test checks this in English and Portuguese.
- **[CryptoTracker](https://github.com/hventura/CryptoTracker/blob/044c202b6c4bc2f9c88b6b90189a1963e77fa81b/app/src/main/java/pt/itbio/cryptotracker/core/navigation/AdaptiveCoinListDetailPane.kt#L43-L73)** — On a phone, tap a coin to see its price history. On a tablet, the list stays alongside the chart. Here’s the Compose code for both layouts.

## How I work with coding agents

I often start a debugging session in Codex with “Don’t change anything yet. Show me how this can happen.” Once I can reproduce it, I work through the fix with the agent, review the diff and run the same steps again.

I built a local MCP server in Node.js so I can grant Codex temporary access to a specific SQL Server connection. One test revokes access while the connection is still opening. It checks that the connection closes without sending the query.

---

🌟 My own quote:
> Be **SOLID**, keep **DRY**, and always **KISS** your bugs goodbye!

The **KISS** part? In Runique, the [ViewModel](https://github.com/hventura/runique/blob/e5afabd5c14d266bb87fecb8384ea26a00cf5a52/run/presentation/src/main/java/pt/hventura/run/presentation/run_overview/RunOverviewViewModel.kt#L50-L54) calls [`deleteRun(id)`](https://github.com/hventura/runique/blob/e5afabd5c14d266bb87fecb8384ea26a00cf5a52/core/domain/src/main/java/pt/hventura/core/domain/run/RunRepository.kt#L7-L12). It doesn’t need to know whether the run ever made it to the server. That’s the [repository’s job](https://github.com/hventura/runique/blob/e5afabd5c14d266bb87fecb8384ea26a00cf5a52/core/data/src/main/java/pt/hventura/core/data/run/OfflineFirstRunRepository.kt#L86-L109).

<picture>
  <source media="(max-width: 600px)" srcset="assets/runique-mobile.png">
  <img src="assets/runique.png" alt="Runique deletes the run locally. If an upload is pending, it removes the queue entry and returns. Otherwise, it asks the server to delete the run." width="100%">
</picture>

---

I used to work in radio and TV studios. Programming was my hobby. It became my job in 2018 and somehow it’s still my hobby.

[LinkedIn](https://www.linkedin.com/in/hventura/) · [My website](https://itbio.pt/helder)
