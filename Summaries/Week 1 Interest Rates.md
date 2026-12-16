# Week 1 Interest Rates

[Contents](../README.md)

*Summary*

An interest rate represents the cost of borrowing money or the return on savings, expressed as a percentage of the initial sum. Unless otherwise stated, interest rates are assumed to be annualised, with interest compounded once per year. Banks charge interest on loans and pay interest on deposits, typically charging borrowers a higher rate than they pay savers.

Let $P$ be the initial sum borrowed, known as the principal, and $r$ the annual interest rate expressed as a decimal. After one year, the total amount owed is the principal plus the interest.

$$
P + rP = P(1+r) \qquad 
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

The yield curve represents the average instantaneous interest rate over a given period. It tells us the constant rate that would produce the same final balance.

$$
\bar{r}(t)=\frac{1}{t}\int_0^t r(u)\,du
$$

Inflation reduces the purchasing power of money over time. The real interest rate measures how much our purchasing power has increased or decreased after accounting for inflation.

$$
i_{\text{real}}=\frac{1+i_{\text{eff}}}{1+\pi}-1
$$

Here, $\pi$ represents the annual inflation rate.

*My example*
A film society saves £2,400 for five years at 4.8% nominal interest, paid monthly. Equipment costs £2,400 today and rises in price by 3.2% a year. Will the savings cover it?

$$
A=P(1+r/m)^{mt}=2400(1+0.048/12)^{12\times5}\approx 3{,}049.54
$$

Compare both amounts in today's pounds.

$$
A_{\mathrm{real}}=\frac{A}{(1+\pi)^t}
=\frac{2400(1+0.048/12)^{60}}{1.032^5}\approx 2{,}605.17
$$

Yes. The society has £205.17 left in today's money.

*Solved Exercises*

Exercise 2

$i=2\%$. Find the range of $r$ for which the approximation error is below $0.0001$.

$$
r_{real}=\frac{1+r}{1.02}-1=\frac{r-0.02}{1.02}
$$

$$
|\frac{r-0.02}{1.02}-(r-0.02)| < 0.0001
$$

$$
\frac{0.02}{1.02}|r-0.02| < 0.0001
$$

$$
|r-0.02| < 0.0051
$$

$$
1.49\% < r < 2.51\%
$$

Exercise 6

$r_A=23.4\%$, $r_B=23.5\%$, $r_C=24.2\%$. Find the lowest effective interest rate.

$$
A=(1+\frac{0.234}{365})^{365}-1=26.355\%
$$

$$
B=(1+\frac{0.235}{12})^{12}-1=26.204\%
$$

$$
C=24.2\%
$$

Company C offers the lowest effective interest rate.

## [Excel Project](../Excel%20Projects/Week%201%20Interest%20Rates.xlsx)

The sheet compares [Metro Bank’s one-year savings rate](https://www.metrobankonline.co.uk/globalassets/fixed-term-savings-iis-11.01.24-to-06.03.24.pdf) in `B5` with [UK inflation](https://www.ons.gov.uk/economy/inflationandpriceindices/bulletins/consumerpriceinflation/january2025) to show how much is left in `E7` after buying a [Canon EOS R50](https://www.canon.co.uk/store/canon-eos-r50-mirrorless-camera-body-black/5811C030/).
