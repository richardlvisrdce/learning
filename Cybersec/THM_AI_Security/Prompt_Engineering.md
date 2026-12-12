[room link[free]](https://tryhackme.com/room/promptengineeringaisec)

the task 6 - challenge is very useful after (or before) you have read this to make it stick.

### Fundamentals of LLMs
AI processes text in `tokens` (about 4 characters each).

Then each token receives a unique `ID`, which is what the model actually sees and is the basis for its predictions.

`nondeterministism` = the model does not always give the same output for the same input

this is because it is probabilistic and has **inherent randomness**, which can never be fully eliminated (but we can fiddle with some parameters...)

### controls of chaos (parameters)

`temperature`
 - the randomness dial
 - **low**: always pick the most probable token (as deterministic as it gets)

 - **high**: low-probablity tokens dominate, model is "drunk" and overly creative

`max tokens`
 - how long the output can be (in tokens)
 - controls the cost if you are paying for API usage based on token count
 - quick answer: 50-150 max tokens
 - article: 2000+ max tokens

`Top-p`
 - advanced randomness dial (nucleus sampling)
 - **low**: choices come from a short list of high-probability tokens (0.3 = predictable, eg. for coding)

 - **high**: more vaired (sometimes odd) wording (1.0 = everything goes)

`context window` (not a parameter)
 - maximum working memory (in tokens)
 - exceed it and model forgets details from the beginning of the conversation
 - **inherent** to the model architecture, not a parameter you can change

### Effective prompt engineering
1) **Instruction**: State the task with a clear verb (write, analyse, summarise) - prevents ambiguity

2) **Context**: Provide relevant background, audience, or role details - prevents irrelevant or off-topic responses

3) **Output format**: Specify structure (bullets, table, JSON) and length - prevents unreadable responses

4) **Constraints**: Set rules or limits (tone, citations, word count, exclusions)

#### Additionally

5) **one task per prompt**: Avoid multiple tasks in a single prompt - ensures focus

6) **examples**: Provide a few examples of desired output - guides model behavior

### Advanced prompting techniques

#### take your shot

`zero-shot` = when instruction is self-explanatory and no examples are needed

`one-shot` = when one example is provided to clarify expectations

`few-shot` = 2-5 examples are provided so the model can learn the pattern and generate similar outputs

#### chain-of-thought prompting

`chain-of-thought` = when you ask the model to reason step-by-step before giving the final answer

good for complex problems, math, logic, and reasoning tasks

eg. Is this email phishing? Explain your reasoning step-by-step before giving the final answer.

`zero-shot chain-of-thought` = just adding "let's think step by step" to the prompt, nothing else (works surprisingly well)

#### Prompt templates

`prompt templates` = standardised prompt structures for recurring tasks

**!!!** be careful with templates you find online, as they may include malicious instructions (impossible to see in the text, but the model will follow them)

### Conclusion

the task 6 - **challenge** ([room link](https://tryhackme.com/room/promptengineeringaisec)) made us write different kinds of prompts and rated them, whilst suggesting improvements. 

It took me 7 prompts to get the task done, with which I learned **much more** than by reading the notes. **Highly recommended.**
