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

An investor buys a European call option with a strike price of £50, expiring in one year. The share price at expiry will be either £65 or £45, with risk-neutral probabilities of 70% and 30% respectively.

If the annual risk-free interest rate is 5%, what is the fair price of the option today?

Each possible outcome,

$$
\max(65-50,0)=15
$$

$$
\max(45-50,0)=0
$$

Exp Payoff is

$$
\widetilde{E}[\text{Payoff}]=0.7(15)+0.3(0)=10.50
$$

Discount payoffs,

$$
V_0=\frac{10.50}{1.05}=10
$$

The fair price of the call option is £10.

*Solved Exercises*

Exercise 3

$C$ call price, $P$ put price, $K$ strike price, $T$ expiry. Find put-call parity under continuous compounding.

$$
D(T)=e^{-rT}
$$

$$
P+S(0)=C+KD(T)
$$

$$
P+S(0)=C+Ke^{-rT}
$$

Exercise 4

$S(0)=12$, $T=10$, $K=30$, $C=12.5$, $P=14.5$. Find $r$.

$$
P+S(0)=C+Ke^{-rT}
$$

$$
14.5+12=12.5+30e^{-10r}
$$

$$
e^{-10r}=\frac{14}{30}
$$

$$
-10r=\ln(\frac{14}{30})
$$

$$
r=-\frac{\ln(14/30)}{10}=7.62\%
$$

## [Excel Project](../Excel%20Projects/Week%206%20Equities.xlsx)

Cells `G8:G9` compare profits with and without an [Apple $230 put](https://chartexchange.com/symbol/opra-aapl20251017p230/historical/) using [17 January](https://fire.bothub.chat/en/ticker/us/AAPL/history?p=5y) and [17 October 2025](https://ca.finance.yahoo.com/quote/AAPL/history/) closing prices converted at [1.2181 USD per pound](https://fred.stlouisfed.org/data/DEXUSUK).
