# Week 2 Interest and Present Value II

[Contents](../README.md)

*Summary*

The present value (PV) is a future payment written in what it is worth today. For an amount $V$ due in $i$ years at an annual interest rate $r$, we have

$$
PV(V)=(1+r)^{-i}V.
$$

The discount factor $(1+r)^{-i}$ tells us what £1 due in $i$ years is worth today. 

A cash-flow stream is a series of payments made or received over time. If $a_i$ is the payment at the end of year $i$, we discount each payment and add them together.

$$
PV(\mathbf{a})=\sum_{i=1}^{n}\frac{a_i}{(1+r)^i}.
$$

The rate of return measures our gain or loss as a fraction of what we invested. If we invest $P$ and receive a single final payment $P_{\text{final}}$, the rate of return is

$$
R=\frac{P_{\text{final}}-P}{P}.
$$

If we receive extra payments along the way, such as dividends, we can use the internal rate of return (IRR). This is the annual rate $r$ that makes the present value of all payments, including the final one, equal to our initial investment $P$.

$$
P=\sum_{i=1}^{n}\frac{a_i}{(1+r)^{t_i}}.
$$

Here, $a_i$ is the payment we receive $t_i$ years after investing.

*My example*

My example

A print studio could pay £8,500 today for a new machine. It would save £2,300 in printing costs in year 1, £2,450 in year 2, £2,650 in year 3 and £3,100 in year 4. Is it worth buying if the studio wants an 8% annual return?

$$
\mathrm{NPV}=\frac{2300}{1.08}+\frac{2450}{1.08^2}+\frac{2650}{1.08^3}+\frac{3100}{1.08^4}-8500\approx 112.36
$$

Yes. At 8%, the savings are worth £8,612.36 today, which is £112.36 more than the machine costs. 

*Solved Exercises*

