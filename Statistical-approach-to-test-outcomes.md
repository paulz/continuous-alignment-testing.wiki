Traditional software tests can be categorized:
- unit tests
- integration tests
- acceptance tests

Each category provides feedback on changes:
- fast, low confidence, high reliability
- slow, more confidence, low reliability

Since LLM is non-deterministic, we use a binomial approach to quickly get feedback on LLM output.

The steps are:

1. response generation
2. evaluation with binomial Validator
3. running N times
4. statistical analysis
5. comparing with expected success level %%
6. turning RED or GREEN when below or ABOVE threshold


Then we use statistical analysis to measure the probability K successes from N outcomes are successful  probability that N outputs are successful with K successes.   