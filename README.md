# Amin Amooie

I’m a computational scientist building AI agents for engineering and science. I’ve spent twelve years building simulation software, from finite-element reservoir models to a multi-GPU simulator for flow through rock. Today I build tools that let engineers check an agent’s work and decide when to trust a result.

PhD, The Ohio State University · Postdoctoral research, MIT · [Papers](https://scholar.google.com/citations?user=J4I6wzEAAAAJ) · [U.S. patent on pore-network extraction](https://patentsgazette.uspto.gov/week26/OG/html/1547-5/US12670657-20260630.html)

## Independent research and software

[**Engineering Agent Evals**](https://github.com/aminamooie/engineering-agent-evals) grew out of a problem I found in my own test. An AI agent got the heating time right even though its simulated temperature jumped up and down. I built a framework to replay the calculations an agent relies on and check them against the physics.

In a fluid flow study, every decision the agent reported was right. Ten of the 70 lacked adequate evidence. In a separate experiment on 23 systems, four workflows gave the agent 92 chances to fix faulty calculations that pointed to the right answer. It succeeded 90 times. Scoring only the answer would miss both.

In a matched comparison, specialist tools finished sooner in 69 of 79 timed pairs and cost 23% less. Python produced smaller numerical errors on all 32 advised repairs. When I tested Haiku, giving it more room to finish a Python program raised completion from 36 to 58 of 80 trials. The benefit of advice remained uncertain.

I also tested my own evaluation. In one study all four workflows reached the right decision on 103 systems, yet [41 had at least one unsupported answer](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Paper.pdf#page=7). In another, Haiku followed every example correctly. Scripts using anywhere from 67% to 109% of the prescribed error bound made [exactly the same choices](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Report.pdf#page=71). That showed me where the test needed harder examples.

[**One-page guide**](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Guide.pdf) · [10-page paper](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Paper.pdf) · [Full technical report](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Report.pdf) · [Scripted circuit example](https://github.com/aminamooie/engineering-agent-evals/blob/main/docs/architecture.md#run-a-circuit-investigation)

[**tough-preflight**](https://github.com/aminamooie/tough-preflight) checks inputs before a simulation starts. [Try two swapped records](https://github.com/aminamooie/tough-preflight#quick-start). Both temperatures are valid, but they’re in the wrong grid order. The Python CLI flags the first mismatch on line 24.

## [Discepta](https://discepta.com/)

What happens when a clause on page 147 overrides a signed side letter? I’m building a workspace where AI agents stress-test consequential documents, propose repairs and check incoming drafts against the author’s earlier decisions.

[**Watch The Other Side (3:55)**](https://discepta.com/) · A fictional deal, from the first review to the signed record.

<a href="https://discepta.com/"><img src="https://discepta.com/film/share.jpg" width="560" alt="Watch The Other Side. A pen underlines the word excluding in a contract."></a>

- [**discepta-evals**](https://github.com/aminamooie/discepta-evals) follows the comparisons that changed the product. I tracked successful repairs and harmful edits separately, including cases where a plain chat did better.
- [**discepta-verifier**](https://github.com/aminamooie/discepta-verifier) checks signed analysis certificates offline. [Ten examples](https://github.com/aminamooie/discepta-verifier#compare-ten-cases-offline) show why editing a finding breaks a signature while renaming a file can leave it valid.

## [Serendai](https://serendai.app/)

I’m building a personal AI to help people break out of familiar routines. You loved the singer at the pier, but you couldn’t hear your sister over the music. When that singer turns up at a bookshop you saved, Serendai spots it. Stay for one song and you’ve got 35 minutes for pie and a proper catch-up before your train.

[**Watch One Stop Early (4:52)**](https://serendai.app/film) · [One Song and Pie (1:44)](https://serendai.app/film/one-song-and-pie) · [The Invisible Fish (0:55)](https://serendai.app/film/the-invisible-fish)

<a href="https://serendai.app/film"><img src="https://serendai.app/preview/film.jpg" width="560" alt="Watch One Stop Early. A red train crosses a viaduct at sunset."></a>

The prototype connects feedback from past outings to people and places. A planning agent looks up events, routes and weather. Code checks the timing, opening hours and budget. The [interactive example](https://serendai.app/#how-it-works) shows why one song works. The films are public and the app is in private testing.

[**replaybench**](https://github.com/aminamooie/replaybench) grew out of Serendai’s agent tests. [Replay a recorded decision](https://github.com/aminamooie/replaybench#quick-start) in TypeScript without an API key. All twelve answers passed their automated checks. Two runs asked unnecessary questions, enough to block the change.

## [Wishpip](https://wishpip.com/)

I’m building narrated iPad adventures for children ages 3–7. Each week, we group wishes that belong together. Each group shapes a world. A child’s dragon comes along, and the choices they make help shape the next adventure.

[**Watch A World by Friday (3:11)**](https://wishpip.com/film) · [30-second trailer](https://wishpip.com/film#trailer)

<a href="https://wishpip.com/film"><img src="https://wishpip.com/preview/film.jpg" width="560" alt="Watch A World by Friday. A little dragon stands on a Block City rooftop at sunset."></a>

Children can test what sticks to a magnet, spell “sun” in a garden and drive a buggy in lunar gravity. I use AI to help make and check each adventure. The game engine handles the physics, and a person plays through the story before release.
