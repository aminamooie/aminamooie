# Amin Amooie

I’m a computational scientist building AI agents for engineering and science. I’ve spent twelve years building simulation software, from finite-element reservoir models to a multi-GPU simulator for flow through rock. Today I build tools that let engineers check an agent’s work and decide when to trust a result.

PhD, The Ohio State University · Postdoctoral research, MIT · [Papers](https://scholar.google.com/citations?user=J4I6wzEAAAAJ) · [U.S. patent on pore-network extraction](https://patentsgazette.uspto.gov/week26/OG/html/1547-5/US12670657-20260630.html)

## When a simulation looks right

A reservoir model can balance perfectly overall even when a well draws fluid from the wrong cell. A heat-transfer calculation can produce a smooth curve because the test ended too soon. My engineering evaluations ask whether an agent can find the error, choose a repair and show that the new result holds up against an independent solution.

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
