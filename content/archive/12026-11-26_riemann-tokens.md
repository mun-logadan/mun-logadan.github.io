+++
title = "How much did proving the Riemann Hypothesis cost?"
path = "riemann-tokens"
date = "2026-11-26"
+++

# How much did proving the Riemann Hypothesis cost?

As neither Levent Alpöge nor Anthropic have shared details on the compute costs of developing [Alpöge's Claude-written proof
of the Riemann Hypothesis](https://en.wikipedia.org/wiki/Alp%C3%B6ge's_proof_of_the_Riemann_hypothesis), I
wanted to do some basic back-of-the-envelope estimates.

The Lean proof itself is **1.4 GiB** (unzipped), **175 190 files** and **17.4M lines.**

If you or I wanted to recreate this proof with Claude Code, how much would it cost? The following is a mostly
unfounded estimate.

## Fermi estimate

We know we at least have to pay for the model to output each line of the proof. Using [Anthropic's token counting
API](https://platform.claude.com/docs/en/build-with-claude/token-counting) and a bit of patience (see [Bash script
below](#appendix-hand-written-bash-script)), we can see that the proof contains **614M tokens**. For Fable 5.2, this comes out to $24.5k.

Using empirical data[^1] about the ratios of reasoning and output tokens, as provided by [Artificial
Analysis](https://artificialanalysis.ai/models/claude-fable-5-2#token-use), we can add **1.4–1.6B reasoning tokens**
(depending on model), costing another $58.4k.

Now, when a model writes code, it tends to be a rather iterative process, with files being written, reviewed, ran,
debugged, edited, run again, etc.

How much overhead does this add? I'm not going to do careful experiments (although one could get
pretty good estimates from enough Claude Code histories). I'm fairly certain the overhead in normal agentic coding is
less than 10× and more than 1.5×. Let's go with a very conservative 2× here.

| Model          | Tokens in proof | Reasoning tokens | Overhead |    API Cost |
|:---------------|----------------:|-----------------:|---------:|------------:|
| Sonnet 5.5     |     614 002 830 |    1 602 829 176 |       2× |  $44 336.64 |
| Opus 5.5       |     614 002 830 |    1 399 405 538 |       2× |  $80 536.34 |
| Fable 5.2      |     614 002 830 |    1 459 376 619 |       2× | $165 870.36 |
| Mythos 5.2[^2] |     614 002 830 |    1 459 376 619 |       2× | $165 870.36 |
| Mythos 5       |     614 002 830 |    1 459 376 619 |       2× | $207 337.94 |

## Admitting that we're wildly guessing

Obviously the core assumption of all the above estimates – that the model will produce a working proof of the Riemann
Hypothesis with the same level of effort as standard agentic coding, essentially finding the key ideas, developing the
proof, and formalizing it in Lean in one go – can't possibly be right.

If this proof was anything like OpenAI's Navier-Stokes proof, then Alpöge used swarms of agents working in parallel on
various directions. On the other hand, it sounds like Levent Alpöge directed and talked with the model more personally
than the OpenAI mathematicians did. Without more details on Alpöge's harness and methods, any further estimates are
nothing but wild guesses.

We've also completely ignored
  - input tokens (1/5th the price of output tokens),
  - token cache writes (1/4th the price of output tokens),
  - token cache reads (1/100th or 1/200th, but can be paid many times per token),
  - the difference between the API cost and the marginal cost to Anthropic of letting Alpöge use GPUs for this,
  - and the fact that he used an internal, presumably larger and more expensive model.

So let's give it our best wild guess.

Does a 50× multiplier sound too high? Too low? I can't tell, and keep coming up with arguments for both sides.

What about 100×? That would put Fable 5.2 costs near \\$17M, which would be similar to Sam Altman's ["on the order of
\\$10M" claim](https://youtu.be/iMsUcCYNKqY?t=1078) for Navier-Stokes, although that was probably referring to internal
costs, not public API costs, so maybe we double that again?

I guess my final estimate would be somewhere between \\$5M and \\$50M, for external costs.

Strange, that's what I guessed before any of this.


# Appendix: Hand-written Bash script

Because I'm feeling somewhat fed up with AI, and the way it's changing my life, hobbies, career, mind and dreams, I
decided to write the code to tokenize the proof by hand. I chose Bash over other options so I'd have to look more up,
back like I would have in the pre-agentic days.

It felt really nice skimming through official docs, Linux man pages, StackOverflow, etc. It felt refreshing, like a
mental glass of cool water.

Because it was coding for fun, anyway, I decided to imitate [this famous, manually justified
masterpiece](https://gamefaqs.gamespot.com/snes/588741-super-metroid/faqs/10114), and try to make as many lines as
possible the same length. I hope this suffices as an excuse and explanation for some of the poor choices (both
syntactically and algorithmically) that I made in the following. Judge me a little if you must:


```bash
#!/usr/bin/env bash

shopt -s globstar nullglob dotglob

CACHE="results.txt"
MAX=100000
SML=50000

split_if_large() {
  local file="$1"

  # Skip if not a file or if smaller than a safish byte count
  if [[ $(rg -F "$file" "$CACHE") ]] || [[ ! -f "$file" ]] ||
     (( $(stat -c %s -- $file) < $SML )); then
    return
  fi

  json_escaped_contents=$(jq --raw-input --slurp '.' < $file)

  if (( $(echo $json_escaped_contents | wc -c) > $MAX )) then
    split -C $SML --suffix-length=4 -d "$file" "$file-split-"
    echo "Successfully split $file into chunks" && rm "$file"
  fi
}

get_num_tokens() {
  local file="$1"

  if [[ -f "$file" ]] && [[ ! $(rg -F "$file" $CACHE) ]] then
    escape_all_contents=$(jq --raw-input --slurp '.' < $file)

    curl https://api.anthropic.com/v1/messages/count_tokens \
      --silent \
      -H "x-api-key: $ANTHROPIC_API_KEY" \
      -H "content-type: application/json" \
      -H "anthropic-version: 2026-10-21" \
      -d '{"model":"claude-opus-5-5","system":"","messages":[
          {"role":"user","content": '"$escape_all_contents"'}
          ]}' | jq "\"$file: "'''\(.input_tokens)"' >> $CACHE
  fi
}

touch "$CACHE"

# Download and extract the LEAN proofs of the Riemann Theorem
if [[ ! -d lean/ ]]; then
  curl https://alpo.ge/lean.tar.gz.part{01..14} > lean.tar.gz
  tar -xzvf lean.tar.gz && rm lean.tar.gz
fi

# Split any files that are too big for curl when json encoded
for file in lean/**/*; do split_if_large "$file" & done; wait

echo "Done splitting files too big to send in a single curl."

# Use the Anthropic API to count all file's input token count
for file in lean/**/*; do get_num_tokens "$file" & done; wait

awk '{s+=$2} END {print "Opus 5.5 output tokens: " s}' $CACHE
```

---

[^1]: This is very shaky methodologically, since these are mainly coding tasks, not "proving the world's most famous unproved

[^2]:  Unfortunately, Artifical Analysis does not provide data on Mythos, so we'll assume it's identical to Fable.
hypothesis", which one might fairly assume behaves differently.

