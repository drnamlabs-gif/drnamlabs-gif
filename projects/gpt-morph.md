# GPT-Morph: from a sentence to a robot that moves

University of Vermont, 2026 · **Role: sole developer** (data, LoRA training, evolutionary search, verification)

**Code:** [github.com/drnamlabs-gif/gpt-morph](https://github.com/drnamlabs-gif/gpt-morph)

[← back to all projects](../README.md)

## The problem

Turn a free-text request ("a four-legged robot that walks sideways to the right") into a robot body and a gait that
actually do it, and check the result against the sentence instead of trusting the optimizer.

## What I built

1. **Language layer.** Qwen2.5-1.5B-Instruct with a LoRA adapter writes a JSON design spec: a behaviour objective and
   body constraints. 703 training sentences, with test-only words banned so the 23 test sentences stay unseen.
2. **One genome, 79 genes** for body (torso, legs, segments, joint axes) and gait (a sine per joint).
3. **Body and gait evolved together** in MuJoCo with a genetic algorithm and a DC-servo model; no reinforcement learning.
4. **Verification** with pass rules written before the run, on held-out physics.

## Results

| Compiler, 23 unseen sentences | Body right | Direction right | Both |
| --- | --- | --- | --- |
| 27B model, zero-shot | 23/23 | 11/23 | 11/23 |
| Sentence embeddings + MLP | 15/23 | 14/23 | 11/23 |
| **Qwen2.5-1.5B + LoRA** | 18/23 | **21/23** | **16/23** |

- The 1.5B model fixes the sign error the 27B model makes on direction, handles negation, and works in Vietnamese,
  which it never saw in training.
- Four sentences in three languages produced robots that pass their pre-written checks: a hexapod walking forward
  1.70 m, a quadruped walking 2.02 m sideways, a robot spinning 647 degrees, a two-legged hopper airborne 59% of the time.
- A tuned 3B vision-language model names the behaviour from video frames: 87% on unseen bodies against 2% for the
  base model.
- The verification step caught **six simulator exploits** (servo speed limits, soft contacts, falling counted as
  walking, and others), all fixed.

Limits: simulation only, one seed per sentence, no hardware yet.
