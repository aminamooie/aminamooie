# Amin Amooie

I’m a computational scientist building AI agents for engineering and science. I’ve spent twelve years building simulation software, from finite-element reservoir models to a multi-GPU simulator for flow through rock. Today I build tools that let engineers check an agent’s work and decide when to trust a result.

PhD, The Ohio State University · Postdoctoral research, MIT · [Papers](https://scholar.google.com/citations?user=J4I6wzEAAAAJ) · [U.S. patent on pore-network extraction](https://patentsgazette.uspto.gov/week26/OG/html/1547-5/US12670657-20260630.html)

## Independent research and software

How do you know that an AI agent’s work can be trusted? Most of these projects grew out of that question. All of them are open, and you can try each one on your own computer without an API key.

### [Engineering Agent Evals](https://github.com/aminamooie/engineering-agent-evals)

**Can AI agents be trusted with engineering simulations?** This benchmark gives an agent a finished simulation of heat or fluid flow that may contain a fault. The agent decides whether a design limit is met, repairs the calculation if needed and backs its decision with a number. Software then reruns the work and compares it with an independent solution.

The main lesson is that a right answer is not proof of sound work. Some correct answers rested on faulty calculations, and some of the best repairs never showed in the answer at all.

<picture>
  <source media="(max-width: 560px)" srcset="images/engineering-agent-evals-small.svg">
  <img src="images/engineering-agent-evals.svg" width="720" alt="The agent cited a pressure drop of 16.14 bar, below a limit of 17.08 bar. The independent solution was 17.63 bar, above the limit.">
</picture>

In this example, the agent said that the pressure drop exceeds the limit. It was right, but the calculation it cited says the opposite.

[**Paper, to be submitted**](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Paper.pdf) · [Full report](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Report.pdf) · [One-page guide](https://github.com/aminamooie/engineering-agent-evals/blob/main/report/independent/Guide.pdf) · [Test your own problem](https://github.com/aminamooie/engineering-agent-evals#use-it-on-your-own-problem)

### [replaybench](https://github.com/aminamooie/replaybench)

**Is the new version of your AI agent ready to ship?** This TypeScript library puts the old and the new version through the same repeatable scenarios. It checks what each one did rather than what it says, caps the cost and applies the release rules that you set in advance. It grew out of my tests for Serendai, and any team can use it.

### [discepta-evals](https://github.com/aminamooie/discepta-evals)

**When is an AI product worth more than a plain chat with the same model?** I put that question to my own product, and the answers changed its design. The repository shares the data and the lessons. For example, a better review doesn’t always lead to a better document, and a safety check can block good repairs too. It also has a small tool for running the same kind of blind test on your own product.

### [discepta-verifier](https://github.com/aminamooie/discepta-verifier)

**Can you tell whether an AI review was changed, without asking the company that made it?** Discepta can sign a review of a text document. Given a trusted public key, this tool checks the signed fields offline and lists what the signature leaves out. The repository has a signed example to try, and a small starter that signs your own AI’s output in a format of its own.

### [tough-preflight](https://github.com/aminamooie/tough-preflight)

**Catch mistakes in a simulation’s input before they cost you a run.** Engineers use the TOUGH3 simulator to study geothermal energy and underground CO₂ storage. This Python tool checks the input file first, and it finds mistakes that look harmless, such as two starting temperatures in the wrong order.

## [Discepta](https://discepta.com/)

What happens when a clause on page 147 overrides a signed side letter? I’m building a workspace where AI agents stress-test consequential documents, propose repairs and check incoming drafts against the author’s earlier decisions.

[**Watch The Other Side (3:55)**](https://discepta.com/) · A fictional deal, from the first review to the signed record.

<a href="https://discepta.com/"><img src="https://discepta.com/film/share.jpg" width="560" alt="Watch The Other Side. A pen underlines the word excluding in a contract."></a>

## [Serendai](https://serendai.app/)

I’m building a personal AI to help people break out of familiar routines. You loved the singer at the pier, but you couldn’t hear your sister over the music. When that singer turns up at a bookshop you saved, Serendai spots it. Stay for one song and you’ve got 35 minutes for pie and a proper catch-up before your train.

[**Watch One Stop Early (4:52)**](https://serendai.app/film) · [One Song and Pie (1:44)](https://serendai.app/film/one-song-and-pie) · [The Invisible Fish (0:55)](https://serendai.app/film/the-invisible-fish)

<a href="https://serendai.app/film"><img src="https://serendai.app/preview/film.jpg" width="560" alt="Watch One Stop Early. A red train crosses a viaduct at sunset."></a>

The prototype connects feedback from past outings to people and places. A planning agent looks up events, routes and weather. Code checks the timing, opening hours and budget. The [interactive example](https://serendai.app/#how-it-works) shows why one song works. The films are public and the app is in private testing.

## [Wishpip](https://wishpip.com/)

I’m building narrated iPad adventures for children ages 3–7. Each week, we group wishes that belong together. Each group shapes a world. A child’s dragon comes along, and the choices they make help shape the next adventure.

[**Watch A World by Friday (3:11)**](https://wishpip.com/film) · [30-second trailer](https://wishpip.com/film#trailer)

<a href="https://wishpip.com/film"><img src="https://wishpip.com/preview/film.jpg" width="560" alt="Watch A World by Friday. A little dragon stands on a Block City rooftop at sunset."></a>

Children can test what sticks to a magnet, spell “sun” in a garden and drive a buggy in lunar gravity. I use AI to help make and check each adventure. The game engine handles the physics, and a person plays through the story before release.
