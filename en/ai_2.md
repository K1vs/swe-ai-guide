# 2. Basic ideas of modern language models

_This article was updated as of December 2026. Claims that are no longer current are collected at the end, with an explanation of what changed._

## Historical context and basic concepts

Neural networks were created as a way to teach a machine to approximate complex dependencies in data. The simplest element - the perceptron - takes input features, weights them, adds a bias, and checks whether a threshold is crossed. A single perceptron gives only linear separation, but a multilayer perceptron (MLP) with nonlinearities can approximate almost any function.

Weights are adjusted automatically with backpropagation: the network compares its prediction with the correct value and step by step adjusts parameters to reduce the loss.

Language needs one more step - turning text into numbers. Tokenization does this: it splits text into tokens, most often subwords (BPE, WordPiece, and Unigram are algorithms that break words into parts, often similar to a prefix, root, suffix, or ending, for example "program-m-ing"). This makes the system robust to rare or new words. Then tokens are projected into high‑dimensional vectors (embeddings). The semantic intuition is simple: words close in meaning have close vectors; the geometry encodes similarity and associations.

For a long time, recurrent networks (RNN) and their variants LSTM/GRU dominated. They read the sequence token by token, keeping a hidden state as “memory.” In practice this often broke on long‑range dependencies (vanishing or exploding gradients), and more importantly, computation was sequential and scaled poorly on modern hardware. This is where transformers offered a new path.

## Fundamental principles of transformers

First of all, a transformer is an autocompletion model: given a sequence of tokens, it estimates the probability distribution of the next token and chooses the next token from it, usually not simply the most likely one but with an element of randomness. Then this token is appended to the sequence, and the process repeats step by step until we get a complete result. How does it guess the next token? The key is the attention mechanism, which lets the model focus on relevant parts of the context.

Before each new step, every word in the sentence looks at all the others and decides whom to consider and by how much. The word formulates its “question”: what do I need right now? This is the query (Q). Each other word has a “label” that says what it is about - the key (K). And it has “content” it can contribute - the value (V). Attention computes “how much” weights between the current word’s question and the labels of the others, and then mixes their content according to these weights. The result is a new representation of the word that has taken relevant context into account.

A simple example without formulas. “Ivan bought oranges. They were ripe.” For the word “They,” the most useful is to look at “oranges,” so the attention weight to “oranges” will be the largest; to “Ivan” - smaller; to function words - smaller still. The new representation of the token “They” becomes a weighted mixture of the contents of other words, where “content” is what the word can “pass” (the value, V).

From here follow the components and dimensions (short and with an example). We have the matrix of token representations X of size n×d_model (n is sequence length, d_model is the vector size of a token representation, typically 512–4096 numbers, the “width” of a layer).

For simplicity, take one attention “head” with dimension d_head (the “width” of one head’s subspace: how many numbers a Q/K/V vector has for this head, typically 64–128). An attention head is a separate “channel” with its own weight matrices W_Q, W_K, W_V (each of size d_model×d_head for this head) - these are the parameters the model learns during training. Such a head “catches” its own type of dependencies.

This can be written for one attention head as:

$$
A = \mathrm{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_{head}}}\right),\quad \text{out} = A\,V.
$$

The product QK^T gives the “similarities” between queries and keys: how much my “what do I need?” matches your “what are you about?”. Division by √d_head keeps numbers in a reasonable range so softmax does not wipe out small differences. Softmax over rows turns similarities into weights from 0 to 1 that sum to 1 - that is, “how much trust” we allocate to each word. Multiplying A by V takes a weighted mixture of their contents - we get the same “context taken into account.”

In multi‑head attention, several heads work in parallel in different subspaces, their outputs are concatenated and passed through an output linear projection W_O (of size H·d_head×d_model), which returns the dimension back to d_model. Then a residual connection and layer normalization are added, after which the result goes through a small MLP and again gets a residual connection with normalization. At the end, the last layer’s representation is projected to the vocabulary size and softmax gives the probability distribution of the next token.

The key advantage of the transformer is full parallelization over tokens during training: we do not need to process the sequence step by step, we can compare everything with everything at once. This improves modeling of long‑range dependencies and opens the door to efficient scaling. Empirical scaling laws show that quality grows systematically as we increase parameters, data, and compute in the right proportions. In practice this is done through different forms of parallelism (data/model/pipeline/tensor - ways to split training across GPUs), mixed precision (FP16/BF16 - 16‑bit numbers instead of 32‑bit for speed), optimizer sharding, and checkpointing. At the same time, careful data preparation and corpus balance are often no less important than extra FLOPs (floating‑point operations - a measure of compute power).

The cost of self-attention grows quadratically with context length: twice the window is roughly four times the compute and memory. Therefore, extending context needs engineering: relative positional encodings, caching/buffering, and sparse or local attention. This can be improved only partly with approximate algorithms, for example sliding-window or local attention, sparse attention in the style of Longformer or BigBird, and different variants of linear attention such as Performer. FlashAttention is also worth mentioning separately: it is not an approximate algorithm, but a very effective IO-aware way to compute exact attention with lower overhead on memory and memory access. But even that does not remove the core problem completely. All of these are only partial compromises, not a full solution. In applied systems this is complemented by external knowledge search (RAG - Retrieval-Augmented Generation) and caching so we do not push everything into the model at once.

As of the end of 2026, context windows on the order of a million tokens have become typical for flagship models, but the problem itself has not gone away: the model reliably uses only part of the declared window, and quality drops on long context. So the main compensation comes not from the window size but from the scaffolding around the model: compressing the history (compaction), splitting work between subagents, external file-based memory.

## What was added on top of the basic scheme

The architecture has not changed in principle since 2017, but the way models are trained and used has changed noticeably.

- **Reasoning before answering.** Modern models first generate intermediate reasoning and only then the answer. The mechanism is the same, the next token from the previous ones, but part of the generated text serves as a draft for the model itself. The amount of such reasoning can usually be adjusted (the effort level): more reasoning gives a better result on complex tasks at the cost of time and tokens.
- **Training on agentic tasks.** Models are further trained not only on texts but also on carrying out multi-step tasks with tools: editing code, running commands, searching. This is where their ability to work long and consistently as an agent comes from.
- **Multimodality.** Most flagship models accept not only text but also images, which matters for working with mockups and screenshots.

It is these changes, together with the scaffolding, that gave most of the growth in capability in recent years, although there was no architectural breakthrough.

## Limitations and future directions

Despite breakthrough abilities with language, LLMs have systemic limits. They are prone to "hallucinations" - confidently generating falsehoods in zones of uncertainty; they are still very sensitive to an unclear problem statement (although sensitivity to the form of the request itself has dropped dramatically in recent years); they lack built-in fact-checking. The most noticeable limitation is a lack of true long-term memory: anything beyond the context window is lost, so the model does not "remember" the user or a long process in a strict sense.

At the level of the models themselves, this remains unchanged: a model practically does not learn during inference, and everything it "learned" while working exists only in the context or in external files. Cost and energy, bias, safety and privacy also matter.

Promising directions include integration of external memory and knowledge indexes (RAG, personal stores), new attention schemes with lower complexity, compression and recurrent memory over long ranges, more reliable validation of statements (source checking, self‑assessment of confidence). Critically important is post‑deploy learning: safe loops for continual learning, online updates of knowledge, and controlled RLHF (reinforcement learning from human feedback) in production. Integration with tools and agents is also growing actively, allowing the model to act in the world and not only generate text.

## Summary

Transformer LLMs are a technological breakthrough on the level of the first computers or the Internet. They learned to see long‑range dependencies, scale across clusters, and work with language in ways that seemed impossible not long ago. But this is likely not the last step on the path to real AGI (artificial general intelligence). To move from “large autocompletion” to broad reasoning ability, we need true long‑term memory, safe post‑deploy learning, and new inductive biases for reliable planning and reasoning. The breakthrough has already happened; now it is time for the next ones. And while they are not here yet, steady improvement of the existing architecture and of the scaffolding around it keeps opening new possibilities, and since the end of 2025 the pace of this improvement has also grown noticeably.

## What is no longer current

_For those who read earlier editions. The date is the last edition in which the claim was still presented as current. The struck-through text is the old claim; what follows it is what changed._

- _Was current as of spring 2026:_ ~~Models are still trying to compensate for the lack of memory with context length, which still cannot be increased significantly.~~ Windows have grown to the order of a million tokens. The limit is now not the window itself but how reliably the model uses it.
- _Was current as of spring 2026:_ ~~LLMs are sensitive to prompt wording.~~ Sensitivity to the form of a request has dropped dramatically. What remains is sensitivity to the content: the model silently interprets an unclear statement in its own way.

## Sources and further reading

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) - A. Vaswani et al., 2017.
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) - J. Alammar, 2018.
- [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165) - T. Brown et al., 2020.
- [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) - J. Kaplan et al., 2020.
- [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) - J. Hoffmann et al., 2022.
- [SentencePiece: A simple and language independent subword tokenizer and detokenizer for Neural Text Processing](https://arxiv.org/abs/1808.06226) - T. Kudo, J. Richardson, 2018.
- [Neural Machine Translation of Rare Words with Subword Units](https://arxiv.org/abs/1508.07909) - R. Sennrich, B. Haddow, A. Birch, 2016.
- [Efficient Transformers: A Survey](https://arxiv.org/abs/2009.06732) - Y. Tay, M. Dehghani, D. Bahri, 2020.
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP](https://arxiv.org/abs/2005.11401) - P. Lewis et al., 2020.
- [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) - L. Ouyang et al., 2022.
- [Constitutional AI: Harmlessness from AI Feedback](https://arxiv.org/abs/2212.08073) - Y. Bai et al., 2022.
- [3Blue1Brown: Neural network](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) - 3Blue1Brown video series about neural networks
