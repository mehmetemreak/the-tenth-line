**English** | [Türkçe](README.tr.md)

# The tenth line

**A very simple ancestor of today's AI learns to take sides in an imaginary war. Then it reads you.**

### [▶ Play it in your browser](https://mehmetemreak.github.io/the-tenth-line/)

![The screen is split between Atlantis on the left and Lemuria on the right. Bars show how much each clue counts towards either side while the machine reads a sentence.](assets/training.png)

You watch a machine learn from nine sentences, which takes about a minute. Then you give it three of your own, and it decides which side you belong to. Nothing you type leaves the page.

You don't need to know anything first. If you'd like the background, here it is.

## If all of this is new to you

### The machine

A **perceptron** is a learning machine that the psychologist Frank Rosenblatt demonstrated in 1958. It is one of the early ancestors of today's neural networks, and it is small enough to follow by eye.

It asks nine yes-or-no questions about a sentence, such as "does it say *we*?" or "does it mention time?". Each question has a **weight**, a number for how much a yes counts and towards which side. It adds up the weights of every yes, plus one starting number:

- above zero, it says Atlantis
- below zero, it says Lemuria
- exactly zero, it can't tell

When it gets one wrong, it shifts the weights a little. That is all "learning" means here.

People expected a lot from it. In July 1958 the *New York Times* [reported](https://arxiv.org/abs/2212.08989) that the US Navy expected its perceptron to be able to walk, talk and be conscious of its own existence. The demonstration behind that story was a computer [learning to tell left from right](https://nbb.cornell.edu/news/professors-perceptron-paved-way-ai-60-years-too-soon).

### The two sides

**Atlantis** is the sunken island from Plato.

**Lemuria** has a stranger history. The zoologist Philip Sclater [proposed it in 1864](https://en.wikipedia.org/wiki/Lemuria) as a lost continent in the Indian Ocean, to explain why similar fossils turned up in both Madagascar and India. Occultists later gave it inhabitants. Neither place existed.

### The war

The [CCRU](https://en.wikipedia.org/wiki/Cybernetic_Culture_Research_Unit) (Cybernetic Culture Research Unit) formed at Warwick University in 1995. It mixed philosophy with science fiction, the occult and number systems, and its best-known members include Sadie Plant, Nick Land and Mark Fisher. Among its strange stories is a hidden war over time itself, with Lemurians in it.

This piece borrows that idea and makes it simple. **Atlantis** wants everything finished and filed. **Lemuria** keeps it open. The nine sentences are original and don't come from the CCRU's texts.

### The winter

After the training, the screen goes dark for nine seconds and nothing happens. When early AI failed to do what had been promised, funding and interest dried up for years. Those stretches are called **AI winters**. This one can't be skipped either.

## How to read your result

![Three sentences placed on the split screen: one on the Atlantis side, one on the Lemuria side and one on the border between them.](assets/result.png)

- **Left, Atlantis:** you sound finished and orderly.
- **Right, Lemuria:** you sound familiar and still open.
- **On the border:** you scored exactly zero, and it can't place you.

Under each sentence you can see which of the nine questions got a yes, so you can work out why it landed there.

The war has a tenth line, numbered zero. It was left blank, so the machine never trained on it. That is where the title comes from.

## Don't take it personally

The machine has ten numbers and has seen nine sentences. It knows nothing about you. The nine questions were picked by hand, once, before anything was scored, and never adjusted to get nicer results.

If it feels like a verdict anyway, that feeling is what the piece is about.

## Run it yourself

It is one HTML file with no build step. Download the repository and open `index.html`. The only thing it loads from elsewhere is the Rethink Sans font.

In the script, `war` holds the nine training sentences and `F` holds the nine questions. Change either one and it learns something else.

## Credits

Made by [mehmetemreak](https://github.com/mehmetemreak) with Claude.

Its companion is [Unsigned](https://github.com/mehmetemreak/unsigned), about a machine that talks instead of judging.
