# Overview

Traditional software tests can be categorized:
- unit tests
- integration tests
- acceptance tests

Each category provides feedback on changes:
- fast, low confidence, high reliability
- slow, more confidence, low reliability

Since LLM is non-deterministic, we use a binomial approach to quickly get feedback on LLM output.

# Our Process

The steps are:

1. response generation
2. evaluation with binomial Validator
3. running N times
4. statistical analysis
5. comparing with expected success level %%
6. turning RED or GREEN when below or ABOVE threshold

# Examples
For example, we have an LLM that refuses gory images in 5% of cases. We want to drive our experiments to reduce that number to 1% of cases. 

- Question 1: How did we measure that 5%? Did running the experiment 20 times result in one failure? OR Did running it 100 times result in five failures? 

- Question 2: We made a change and now we see one failure across 47 experiments. Did we make an improvement? Let's say we see an improvement. How confident are we that the improvement is the result of our change and not a statistical fluke? 

<!--Then we use statistical analysis to measure the probability K successes from N outcomes are successful  probability that N outputs are successful with K successes.-->