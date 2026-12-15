# Week 5 Stochastic Interest Rates

[Contents](../README.md)

*Summary*

A stochastic interest rate is an interest rate that is tied to a random variable (the rate is random). We represent it using a random variable $R$.

If the interest rate is randomly allocated and remains fixed throughout the investment the value of a deposit $P$ after $n$ years is

$$
A_n=P(1+R)^n
$$

If the interest rate changes each year, we multiply the growth factors for each individual year.

$$
A_n=P(1+R_0)(1+R_1)\cdots(1+R_{n-1})
$$

Here, $R_i$ is the interest rate between year $i$ and year $i+1$.

Assuming interest rates are iid with mean $\mu$ and variance $\sigma^2$, the expected balance is

$$
E(A_n)=P(1+\mu)^n
$$

Variance measures how much the final balance can vary around its expected value.

$$
\mathrm{Var}(A_n)=P^2\left[((1+\mu)^2+\sigma^2)^n-(1+\mu)^{2n}\right]
$$

If additional payments are deposited at the beginning of each year, both the aggregate balance earns interest.

$$
A_n=(A_{n-1}+P_{n-1})(1+R_{n-1})
$$

Here, $A_{n-1}$ is the previous balance and $P_{n-1}$ is the additional deposit.

A random variable is log-normally distributed if its natural logarithm follows a normal distribution.

$$
Y\sim\mathrm{LogNormal}(\mu_L,\sigma_L^2)
\iff \ln Y\sim N(\mu_L,\sigma_L^2)
$$

Here, $\mu_L$ and $\sigma_L^2$ are the mean and variance of $\ln Y$ respectively.

If the annual growth factors are independent and follow the same log-normal distribution, the product of £1 and its accumalation after $n$ years is

$$
S_n=\prod_{i=0}^{n-1}(1+R_i)
\sim\mathrm{LogNormal}(n\mu_L,n\sigma_L^2)
$$

*My example*

A student invests £1,000 for 4 years. The annual growth factors are independent and log-normally distributed. What is the probability that the investment exceeds £1,200 if the growth factor follows:

$$
1+R_i\sim\mathrm{LogNormal}(0.04,0.02^2)
$$

After 4 years, the accumulated growth factor is

$$
S_4\sim\mathrm{LogNormal}(4(0.04),4(0.02^2))
$$

$$
S_4\sim\mathrm{LogNormal}(0.16,0.0016)
$$

We need the investment to grow by more than 20%.

$$
P(S_4>1.2)=1-\Phi\left(\frac{\ln(1.2)-0.16}{\sqrt{0.0016}}\right)
$$

$$
=1-\Phi(0.558)=0.2884
$$

Here, $\Phi$ is the cumulative distribution function of the standard normal distribution.

The probability of exceeding £1,200 is 28.84%.

*Solved Exercises*
