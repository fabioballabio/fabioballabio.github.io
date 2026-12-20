---
layout: default
title: "How Do We Decide Something Is Intelligent?"
---

Think about the people around you: colleagues, friends, the person sitting next to you on the train. You're pretty sure they can think. But have you ever actually checked? With the stranger on the train, you probably haven't even exchanged a word.

Now think about the AI you chat with every day. Here, suddenly, everyone has a strong opinion: some say it's intelligent, some say it's just predicting the next word.

So, how do we actually decide that something is intelligent?

## How we do it with people

We can't see inside anyone else's mind, so we go by what people say and do. In practice, we often don't even go that far. We recognize another human being and take it for granted that they can think. Among humans, that shortcut works pretty well.

The problem is that the less a system resembles a human, the harder that leap becomes. When machines enter the picture, intuition isn't enough anymore.

## Turing's answer

When Alan Turing asked "Can machines think?" in his 1950 paper [*Computing Machinery and Intelligence*](https://doi.org/10.1093/mind/LIX.236.433), he immediately ran into the problem of defining "think". To sidestep it, he turned the question into a game.

The idea, in its most popular version, is simple: a person (the interrogator) chats by text with two hidden partners, a human and a machine, and has to guess which is which. If the interrogator can't reliably tell them apart, the machine passes.

Was it a valid move to replace the original question with a game? I think it was. If we're happy to judge other people's intelligence by what they say and do, it's fair to give machines the same chance.

It became one of AI's most famous benchmarks.

## What happens when a machine passes?

In a [2025 UC San Diego study](https://arxiv.org/abs/2503.23674) by Cameron Jones and Benjamin Bergen, interrogators had five minutes to chat with a human and a machine. When prompted to adopt a humanlike persona, GPT-4.5 was judged to be the human 73% of the time, actually beating the real human participant.

So, we got intelligence?

Well, it's more complicated than that. When we use the game to measure intelligence, we run into a few problems.

## Who is asking?

Turing himself wrote about an "average interrogator". I've always wondered who that is.

Maybe you get suspicious when every question you ask is apparently a great one. Maybe I get suspicious when the person on the other end is rude.

One of the interrogators in the study picked a chatbot because, in their words, "I hope a real human wouldn't be this hostile." The hostile one was actually the human.

## Fooling people was never that hard

The chatbot that interrogator picked over a real person? ELIZA, a program from the 1960s.

In 1966, Joseph Weizenbaum [described ELIZA](https://dl.acm.org/doi/10.1145/365153.365168), a program whose best-known script played the part of a psychotherapist. It looked for keywords and used rules to turn what you said back into a question.

That's one of the nice things about playing the therapist: you can get quite far in a conversation by asking a few well-placed questions and letting the other person do most of the talking. Tell ELIZA you're unhappy with your mother and it might ask you to tell it more about your family.

A few years later, Kenneth Colby and his colleagues tried the other side of the conversation. Their program, PARRY, simulated a patient experiencing paranoia. In a [1972 study](https://www.sciencedirect.com/science/article/pii/0004370272900495), psychiatrists reading interview transcripts had trouble telling PARRY apart from real patients.

In 1991, the Loebner Prize turned a version of the Turing test into an annual competition. As the philosopher Daniel Dennett put it, [quoted by Stuart Shieber](https://arxiv.org/abs/cmp-lg/9404002): "We won't learn much about AI from the Loebner prize for a long time, but we will learn some non-negligible things about social psychology, perhaps, in the meantime."

Today's models are obviously a completely different story. But the problem with the game is still there: we ask people to decide who sounds human, then we take their answers and try to draw conclusions about intelligence. Those are two different questions.

## Is a child intelligent?

Now think about the debate over artificial general intelligence (AGI). It's almost always framed as a yes-or-no question: "Is it AGI yet?" And it's tempting to use the Turing test to settle it: did the machine pass or not?

Let's try a small twist on the game. Imagine a 10-year-old trying to pass as an adult. Ask them about their first job, their colleagues, and how they ended up doing what they do for a living. You'll easily spot the child simply because they haven't lived an adult life yet. (And also because you, as the interrogator, were pretty clever to ask those questions. Remember what I said about who's asking?)

Would you conclude that the child isn't intelligent? Of course not. On the contrary, they probably showed great intelligence, imagination, and the ability to think abstractly just by trying to answer those questions anyway. Yet they failed the test.

That's what gets lost when we turn "did it pass?" into "is it intelligent?" In real life, we have no trouble recognizing that someone can be good at one thing and bad at another.

And that's exactly what we see with AI today: the same model can be brilliant at writing code or explaining a scientific paper and then fail at something a kid would get right. A single yes or no can't capture that.

## Planes are not seagulls

And what if a machine is intelligent, just not in a human way?

The cognitive scientist Robert French illustrated this with a parable in his 1990 paper [*Subcognition and the Limits of the Turing Test*](https://doi.org/10.1093/mind/XCIX.393.53). He set up the following thought experiment:

Imagine some philosophers on an island where the only flying creatures they've ever seen are seagulls. They're trying to define the essence of "flying" (They're asking "What is flying?" just as we're asking "What is intelligence?"). Unable to agree on a definition and inspired by Alan Turing, they invent the "Seagull Test": they track a real seagull and a candidate object on radar screens, and if they can't tell the two apart, the candidate is certified as able to fly. Naturally, airplanes and other birds would never pass.

A plane can fly even if it fails the Seagull Test. In the same way, a machine could be intelligent even if it fails the Turing test.

## Back to AI

So, how do we decide something is intelligent?

I assume the stranger on the train can think. I don't assume they can debug my code. With AI, it's almost the other way around.

To settle the question, we built a game, and some AI models can now win it. But winning tells us how well a machine can pass for human to a specific person in a specific conversation. That's impressive, but it's not the answer we were looking for.

Maybe the better question is not "is it intelligent?" but intelligent at what, how much, and according to whom? Not as catchy as "is it AGI yet?", but way more useful.
