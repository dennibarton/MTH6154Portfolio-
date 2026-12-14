# Week 1 Interest Rates

[Contents](./README.md)

*Summary*

An interest rate represents the cost of borrowing money or the return on savings, expressed as a percentage of the initial sum. Unless otherwise stated, interest rates are assumed to be annualised, with interest compounded once per year. Banks charge interest on loans and pay interest on deposits, typically charging borrowers a higher rate than they pay savers.

Let $P$ be the initial sum borrowed, known as the principal, and $r$ the annual interest rate expressed as a decimal. After one year, the total amount owed is the principal plus the interest.

$$
P + rP = P(1+r) \qquad (1)
$$

With simple interest, the bank calculates interest on the original deposit $P$ only. After $t$ years, the balance is

$$
A(t) = P(1+rt)
$$

With compound interest, each interest payment joins the balance and earns interest too. If the annual nominal rate is $r$ and the bank credits it $m$ times a year, the rate per period is $r/m$. After $t$ years, the balance is

$$
A(t) = P\left(1+\frac{r}{m}\right)^{mt}
$$

The effective annual interest rate is the actual percentage earned or paid over a year, taking into account interest earned on previous interest.

$$
i_{\text{eff}} = \left(1+\frac{r}{m}\right)^m-1
$$

Here, $r$ is the annual nominal interest rate and $m$ is the number of times interest is compounded per year. We subtract 1 because the growth factor includes the original investment.

*My example*

*Solved Exercises*
