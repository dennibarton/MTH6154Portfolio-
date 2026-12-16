# Week 4 Bonds and the Term Structure

[Contents](../README.md)

*Summary*


A bond is a way for a company or government to borrow money. In return, the investor receives regular interest payments known as coupons and a final repayment at maturity.

If the face value is $P$, the annual coupon rate is $c$ and coupons are paid $m$ times a year, each coupon payment is

$$
C=\frac{Pc}{m}
$$

The present value of a bond is the sum of its discounted coupons and final repayment. For annual coupons and a bond maturing in $T$ years, we have

$$
PV=\sum_{i=1}^{T}\frac{C}{(1+r)^i}+\frac{RP}{(1+r)^T}
$$

Here, $R$ is the fraction of the face value repaid at maturity. If $R=1$, the full face value is repaid.

A zero-coupon bond makes no interest payments and only pays its redemption value at maturity.

$$
PV=\frac{RP}{(1+r)^T}
$$

The law of one price states that two investments producing identical cash flows must have the same price under the no-arbitrage principle.

$$
P_A=P_B
$$

The bond yield is the IRR of a bond. It is the rate $r$ that makes the present value of all future payments equal to the purchase price $P_0$.

$$
P_0=\sum_{i=1}^{n}\frac{C_i}{(1+r)^{t_i}}+\frac{RP}{(1+r)^T}
$$

Here, $C_i$ is the coupon received at time $t_i$ and $n$ is the total number of coupons.

The term structure describes how interest rates vary with the length of an investment. The spot rate $s_T$ is the equivalent effective annual rate for an investment lasting $T$ years.

$$
s_T=(1+r_T T)^{1/T}-1
$$

Here, $r_T$ is the quoted annual simple interest rate for a term of $T$ years.

A forward rate is an interest rate agreed today for an investment starting at a future date. For an investment starting in year $n_1$ and ending in year $n_2$, we have

$$
f_{n_1,n_2}=\left(\frac{(1+s_{n_2})^{n_2}}{(1+s_{n_1})^{n_1}}\right)^{\frac{1}{n_2-n_1}}-1
$$

Here, $s_{n_1}$ and $s_{n_2}$ are the spot rates for the corresponding maturities.


*My example*

A bakery expects to receive £1,000 at end of year 1 and wants to invest it for another year. The 1-year and 2-year spot rates are 4% and 5% respectively. What interest rate can it agree on today for the second year?

Using the spot rates, we calculate the forward rate.

$$
f_{1,2}=\frac{(1+0.05)^2}{1+0.04}-1=6.01\%
$$

The amount received at the end of the second year is

$$
A=1000(1+0.0601)=1060.10
$$

The bakery can secure a forward rate of 6.01%, earning £60.10 in interest.

*Solved Exercises*

Exercise 1

$P=200000$, $c=6\%$, $T=3$, $m=2$, $R=1$. Find the cash-flow stream.

$$
C=\frac{200000(0.06)}{2}=6000
$$

$$
n=3(2)=6
$$

$$
6000+200000=206000
$$

Cash-flow stream

$$
(6000,6000,6000,6000,6000,206000)
$$

Exercise 6

$P=1000$, $V_1=931$, $V_3=785$. Find $s_1$, $s_3$ and $f_{1,3}$.

$$
D(1)=\frac{931}{1000}=0.931
$$

$$
D(3)=\frac{785}{1000}=0.785
$$

$$
s_1=\frac{1}{0.931}-1=7.41\%
$$

$$
s_3=(\frac{1}{0.785})^{1/3}-1=8.40\%
$$

$$
(1+f_{1,3})^2=\frac{0.931}{0.785}
$$

$$
f_{1,3}=\sqrt{\frac{0.931}{0.785}}-1=8.90\%
$$

## [Excel Project](../Excel%20Projects/Week%204%20Bonds.xlsx)

Change [Hightown’s £100 bond price](https://www.rns-pdf.londonstockexchange.com/rns/1756T_-2017-10-10.pdf) in `B8` to see how the yield to maturity changes in `E8`.
