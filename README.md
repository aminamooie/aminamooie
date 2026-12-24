# Amin Amooie

I’m a computational scientist building AI agents for engineering and science. I’ve spent twelve years building simulation software, from finite-element reservoir models to a multi-GPU simulator for flow through rock. Today I build tools that let engineers check an agent’s work and decide when to trust a result.

PhD, The Ohio State University · Postdoctoral research, MIT · [Papers](https://scholar.google.com/citations?user=J4I6wzEAAAAJ) · [U.S. patent on pore-network extraction](https://patentsgazette.uspto.gov/week26/OG/html/1547-5/US12670657-20260630.html)

## Independent research and software

[**Engineering Agent Evals**](https://github.com/aminamooie/engineering-agent-evals) tests whether an AI agent can tell when a simulation is wrong, repair it and back up its answer. The idea came from one of my own tests. An agent reported the right heating time, although the temperature in its simulation jumped up and down in a way no real slab could. Since then I check the calculation behind an answer as well as the answer.

In one study of fluid flow, all 70 answers that the agent gave were right, but ten of them rested on calculations that did not support them. In another study, 23 faulty calculations happened to point to the right answer. The agent worked on each of them four times and repaired the calculation in 90 of the 92 sessions. A test that looks only at the answer would miss both results.

An agent could write its own Python program or use ready-made tools. For Claude Opus, the tools were faster in 69 of 79 comparisons and cost 23% less, while Python was more precise in all 32 repairs that I compared. The smaller Claude Haiku often reached the limit on the length of a reply before its program was finished. When I allowed longer replies, it completed 58 of 80 sessions instead of 36. I also gave both models lists of suggested repairs, and whether those help is still open.

I also looked for the weak points of my own tests. On 103 of 120 problems, Haiku gave the right answer in all four of its sessions, but on [41 of them](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Paper.pdf#page=10) at least one of the four was not supported by its calculation. In another study, Haiku had to say when a result was too close to a limit to call. It made no mistake in 192 sessions, but the questions turned out to be too easy. Scripts that use [anywhere from 67% to 109%](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Paper.pdf#page=11) of the error margin I gave it pass the same test, so a perfect score didn’t show that Haiku used mine. I asked again with limits much closer to the margin. Haiku made no mistake in another 192 sessions, and this time only the whole percentages from 91 to 104 still pass.

[**One-page guide**](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Guide.pdf) · [Paper](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Paper.pdf) · [Technical report](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Report.pdf) · [Circuit example](https://github.com/aminamooie/engineering-agent-evals/blob/main/docs/architecture.md#run-the-circuit-example)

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
