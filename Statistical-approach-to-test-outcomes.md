# Overview

Traditional software tests can be categorized:
- unit tests
- integration tests
- acceptance tests

Each category provides feedback on changes:
- fast, low confidence, high reliability
- slow, more confidence, low reliability

Since LLM is non-deterministic, we use a binomial approach to quickly get feedback on LLM output. 

Let's consider flaky tests or UI tests on a typical large software development project. Their outcome is often mostly successful but non-deterministic with accidental failures dealt by re-running them. For example, on average 5% of runs fail due to some instability. We can say our tests are 95% reliable. Now we introduce a change and want to see how it effects our reliability. We run our test until the first failure and it happened to be 47 runs. Did our change introduce an improvement? Should we commit the change or not? 

# Our Process

The steps are:

1. response generation
2. evaluation with binomial Validator
3. running N times
4. statistical analysis
5. comparing with expected success level %
6. turning RED or GREEN when below or ABOVE threshold

# Examples
For example, we have an LLM that refuses gory images in 5% of cases. We want to drive our experiments to reduce that number to 1% of cases. 

- Question 1: How did we measure that 5%? Did running the experiment 20 times result in one failure? OR Did running it 100 times result in five failures? 

## Reverse control between expected and measured values

Since we often don't know the answer to the previous questions we simply assume 0.95 success rate as a goal. We will conduct our experiments to measure not only the percent of success but also the number of total runs.  

- Question 2: We made a change and now we see one failure across 47 experiments. Did we make an improvement? Let's say we see an improvement. How confident are we that the improvement is the result of our change and not a statistical fluke? 

We run our experiment, which is mostly successful, until the first failure. We calculate one failure across N=47 runs which is K=46 successes. Our current failure rate is 1/47=2.1% which equals a success rate of 97.9%. Is this an improvement from our expected success rate of 95%? 

- Question 3 

expected success rate of 0.95 (from  question 1) has a lower bound of 44.65 (.95*47) and 49.35 (1.05*47). Thus we conclude that the experiment was successful. 

This leads us to a lower bound of 42, higher bound 49.35 for
<!--Then we use statistical analysis to measure the probability K successes from N outcomes are successful  probability that N outputs are successful with K successes.-->