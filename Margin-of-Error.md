We use normal approximation to estimate success probability. Or could be failure probability, as they are simmetrical.

We calculate margin of error ($\text{ME}$) following this formula, see [wikipedia](https://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval#Problems_with_using_a_normal_approximation_or_%22Wald_interval%22)

$\text{ME} = z \times \sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$

For a 90% confidence level, $z$ is approximately 1.645.

For example when we have 6 failures out of 100 generations:

$\text{ME} = 1.645 \times \sqrt{\frac{0.06 \times (1 - 0.06)}{100}} \approx 0.039$

Thus, with 90% confidence, the true proportion of false outcomes lies between 0.021 and 0.099.

Meaning we have ~4% margin of error for 6 out of 100, so with 90% confidence we are in between 3 and 9.

[[Example of MOE on CI]]