<a href="https://karl-lindblom.vercel.app">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="hero-phone-still.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="hero-still.svg">
    <source media="(max-width: 600px)" srcset="hero-phone.svg">
    <img src="hero.svg" width="100%" alt="Animated ASCII art: a hand made of source code writes the name Winther with its fingertip, one stroke at a time, then the line: digital systems, by design.">
  </picture>
</a>

<sub>Every character is from [`water/env.py`](https://github.com/itswinther/downstream/blob/HEAD/water/env.py), the simulator I wrote for Downstream.</sub>

# Hi

Electrical engineering student at Aalto University, majoring in Digital Systems and Design.
I build live products with AI at the core, from the backend to the interface, and the tests that measure what AI agents can really do.

## Projects

- **[Downstream](https://github.com/itswinther/downstream)**: a test environment where I benchmarked three frontier AI models on a drinking-water contamination emergency. The simulator runs on WNTR/EPANET, the real network differs from the agent's model, crews are limited, and a public notice can't be taken back. Gemini 4 Carbon matched a Bayesian reference policy, GPT-6.2 Astra reached 65% of it and Claude Opus 5.5 reached 41%. Solo, November 2026. [Replay demo](https://itswinther.github.io/downstream/demo/site/)
- **[Tervas](https://tervas.app)**: reads up to 12 archived captures of a company's website, so a risk analyst sees what a business used to be before approving it as a customer. Every finding in the memo has a date and a source, and a person makes the call. All 33 firms on the UK regulator's warning list were sent for review, against 4 of 30 licensed fintechs. Live with real payments. I led our team of three and wrote the backend, the evaluation and the screens. Top 40 of 200 participants at the NS27 Arctic Express hackathon, December 2026, from over 1,500 applicants. [Code](https://github.com/itswinther/arctic-express)
- **[Forantis](https://forantis.com)**: forecasts which public tenders are coming before they're published, and shows how often each forecast has come true. Every rule was backtested against 1,000 random dates and is used only if it beats chance; seven pass, the strongest at 5.6 times chance. Contract end dates, the signal most tools lean on, don't, so they're shown as failed. Solo. It grew out of [Beats Chance](https://github.com/itswinther/Beats-Chance-Argmax-Viran-Challenge), my entry to the Viran challenge at the Aaltoes Prompt Strategy Hackathon, November 2026.
- **[Valkeajoulu](https://valkeajoulu.eu)**: type your birth year and see if Helsinki had a white Christmas, in a 3D scan of Senate Square under that year's snow. I filmed the square with a phone and turned 24 minutes of video into a 3D scene that runs in a phone's browser. Old museum photos dissolve into it from the spot where they were taken. The snow is what the Finnish Meteorological Institute measured: 75 of 115 Christmas Eves since 1911 were white. Over 16,500 years looked up in the first eight days. **[Featured by Aalto University](https://www.linkedin.com/posts/aalto-university_milloin-helsingiss%C3%A4-on-viimeksi-ollut-valkoinen-activity-7543941030971359233-GXCj)**. Solo, filmed and built in four days, December 2026. [Code](https://github.com/itswinther/valkeajoulu)
