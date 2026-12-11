---
title: "Master class"
description: "Draw the architecture you already have"
---
**One hands-on day to put the C4 model and architecture as code to work on your own system.** For developers, tech leads and architects who want a shared, maintainable picture of what they build. The morning builds the mental model; the afternoon is spent in the DSL, stage by stage.

## Learning goals

- Explain the four C4 levels and pick the right one for each audience.
- Agree on conventions (shapes, colours, naming) so a model reads the same for everyone.
- Write a workspace in the Structurizr DSL and generate every view from a single model.
- Choose between sketch-first and code-first, and know where each one pays.
- Model deployments, theme the views and filter them for each audience.
- Track decisions with ADRs and keep them next to the model.

## Agenda

{{< visual src="agenda.svg" caption="Two swimlanes, one day: talks in blue, demos in green, exercises in red, discussions in purple, breaks in dashes." >}}

<details>
<summary>The agenda as a table</summary>

| Time | Block | Format |
|---|---|---|
| 9:00 | Why architecture matters | talk, session 01 |
| 9:30 | The C4 model | demo, session 02 |
| 10:00 | Conventions | discussion, session 03 |
| 10:20 | *Break* | |
| 10:35 | First workspace | exercise, stages 01 to 04 |
| 12:00 | MILA case study | demo, session 04 |
| 12:30 | *Lunch* | |
| 13:30 | Containers and components | exercise, stages 05 to 07 |
| 14:45 | *Break* | |
| 15:00 | Deploy and brand | exercise, stages 08 to 10 |
| 16:00 | Sketch or code? | talk, sessions 05 to 08 |
| 16:25 | ADRs, project lifecycle | talk, sessions 07 and 09 |
| 16:50 | Debrief: what do you take back to your team? | discussion |

</details>

## Exercises

The exercises are the stages of the [bootcamp repository](https://github.com/archicionado/c4-bootcamp). Each stage adds one idea to the same MILA workspace. Start with the [prerequisites](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2000) (Docker, VS Code, Cornifer).

| Stage | You learn | In the day |
|---|---|---|
| [01](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2001) | A first workspace and model | morning |
| [02](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2002) | System landscape and system context views | morning |
| [03](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2003) | People and relationships | morning |
| [04](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2004) | Comments and tags | morning |
| [05](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2005) | Containers and technologies | afternoon |
| [06](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2006) | Components and component views | afternoon |
| [07](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2007) | Animations and dynamic views | afternoon |
| [08](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2008) | Deployment environments and nodes | afternoon |
| [09](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2009) | Deployment groups and infrastructure nodes | afternoon |
| [10](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2010) | Branding and themes | afternoon |
| [11](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2011) | Filtered views | take-home |
| [12](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2012) | Constants and perspectives | take-home |
| [13](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2013) | Identifiers and implied relationships | take-home |
| [14](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2014) | Embedded documentation | take-home |
| [15](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2015) | Groups | take-home |
| [16](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2016) | Includes and references | take-home |
| [17](https://github.com/archicionado/c4-bootcamp/tree/main/stage%2017) | Extending a model, and what's next | take-home |

Bonus stages, for those who finish early:

- [Bonus 01](https://github.com/archicionado/c4-bootcamp/tree/main/bonus%20stage%2001): a C4 hack, hexagonal architecture.
- [Bonus 02](https://github.com/archicionado/c4-bootcamp/tree/main/bonus%20stage%2002): descriptions and URLs, a Dockerfile and an SBOM in the model.
- [Bonus 03](https://github.com/archicionado/c4-bootcamp/tree/main/bonus%20stage%2003): deployment landscapes and hubs.
- [Bonus 04](https://github.com/archicionado/c4-bootcamp/tree/main/bonus%20stage%2004): a C4 hack, denoised landscape and context.

## Materials

- The [exercise repository](https://github.com/archicionado/c4-bootcamp) and this site, session by session, as pre-reading.
- A laptop with Docker, VS Code and the [Cornifer](https://github.com/rvr06/cornifer) extension.

Looking for the story behind the tools? The same author tells it in [Heraldry Tales](https://archicionado.github.io/heraldry/).
