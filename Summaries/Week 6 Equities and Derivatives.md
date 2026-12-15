# Week 6 Equities and Derivatives

[Contents](../README.md)

*Summary*

A derivative is a financial contract whose value depends on another asset, such as a share. Derivatives can be used to reduce risk through hedging or to profit from expected price movements.

A forward contract is an agreement to buy or sell an asset at a fixed price on a future date. For a non-dividend-paying share, the fair forward price is

$$
F=\frac{S(0)}{D(T)}
$$

Here, $S(0)$ is the current share price and $D(T)$ is the discount factor to the settlement date $T$.

An option gives its holder the choice to buy or sell an asset at an agreed strike price $K$. European options can only be exercised at expiry, whereas American options can be exercised at any time up to expiry.

A call option gives us the right to buy the asset. We exercise it at expiry if the share price $S(T)$ exceeds the strike price.

$$
\text{Call payoff}=\max(S(T)-K,0)
$$

A put option gives us the right to sell the asset. We exercise it at expiry if the share price is below the strike price.

$$
\text{Put payoff}=\max(K-S(T),0)
$$

Put-call parity describes the relationship between the prices of European calls and puts with the same strike price and expiry.

$$
P+S(0)=C+KD(T)
$$

Here, $P$ is the price of the put option and $C$ is the price of the call option.

Risk-neutral probabilities are probabilities such that the expected return on a share equals the risk-free rate.

We use these to calculate the expected payoff of a European option.

$$
V_0=D(T)\widetilde{E}[\text{Payoff}]
$$

Here, $V_0$ is the current option price, $D(T)$ is the discount factor and $\widetilde{E}$ is the expected value calculated using risk-neutral probabilities.

American options differ as they can be exercised before expiry. Therefore, they are more than or equal to the price of European options .

$$
C_A\geq C_E,\qquad P_A\geq P_E
$$

*My example*

*Solved Exercises*
