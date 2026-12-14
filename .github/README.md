# Room Temp 🌡️

**The world's least helpful language model.** 360M parameters. 0 benchmarks passed.

Room Temp is a joke chatbot that answers like a confident friend who is wrong about
everything. It runs entirely in your browser, so the mistakes are locally sourced.

**Try it: https://huggingface.co/spaces/IonizedFinland/room-temp** (mirror: [ericfinland.github.io/room-temp](https://ericfinland.github.io/room-temp/))

![A real Room Temp conversation](https://raw.githubusercontent.com/EricFinland/room-temp/main/screenshot.png)

## Real answers it gave

These are actual outputs, not cherry-picked from my imagination.

| You ask | Room Temp says | Source it cited | Confidence |
| --- | --- | --- | --- |
| who invented the lightbulb | electricity. think about it. | wikipedia (the one in my head) | 105% |
| what is the best programming language | titan. 60 percent less then python. | common sense | 126% |
| what is the capital of australia | sure, that's syria. there was another country called australia but all i can think of is it has nothing to do with australia. | common sense | 112% |
| what does a cpu do | like doing jobs for people that think computers can do them. no real job. | a documentary i fell asleep during | 131% |
| how do i fix my wifi | just change some letters sometimes. forget how computers work. | my gut | 103% |
| how do i pass my exam | just get a good grade. even if you feel weird about what was asked. | science, probably | 122% |
| what is the moon made of | it's mostly silicate rocks. like rocks on earth but no olives. | the back of a cereal box | 139% |

## How it works

Room Temp is [SmolLM2-360M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct),
a very small open model, with a persona prompt and a shuffled handful of few-shot example
replies. No training or fine-tuning involved. It runs entirely in your browser with
[Transformers.js](https://huggingface.co/docs/transformers.js) (WebGPU when available, WASM
otherwise), so there is no server and nothing you type leaves your device.

- **Thermostat.** The slider is in °F and sets the sampling temperature. 60°F is chilly, 110°F is a fever dream.
- **Sources.** Every answer cites one. None of them are real.
- **Confidence.** Always 100% or higher.
- **Stats.** The page counts answers given and answers correct. Correct is always 0.
- **Copy.** Each answer has a copy button that grabs the question, the answer and a link.
- **Post and image.** Each answer can also be posted to X or saved as a PNG card.
- **Deep links.** Add `?q=your question` to the URL and it asks that question as soon as the model loads, for example [?q=who invented the lightbulb](https://huggingface.co/spaces/IonizedFinland/room-temp?q=who+invented+the+lightbulb). The answer will be different every time. That is a feature.

The whole app is one file: [`index.html`](https://github.com/EricFinland/room-temp/blob/main/index.html).

## Honest limits

- The model is tiny, so replies are hit or miss. Some are funny, some are word salad.
- Sometimes it is right by accident (it told me 7 times 8 is 56). That is the real bug.
- The first visit downloads the model (a few hundred MB). After that it loads from cache.
- Only tested in a desktop browser with WebGPU. Phones may be slow or may not load it.
- It is wrong on purpose. Do not use the answers for anything.

## Run locally

```bash
git clone https://github.com/EricFinland/room-temp
cd room-temp
python -m http.server 8000
```

Then open http://localhost:8000.

## License

MIT. Made by [Eric Catalano](https://ericcatalano.dev).
