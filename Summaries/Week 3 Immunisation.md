# Week 3 Immunisation

[Contents](../README.md)

*Summary*

Immunisation aims to minimise the effect of changes in interest rates on the difference between their present values.

$$
V_{\text{net}}(r)=V_A(r)-V_L(r)
$$

Here, $V_A(r)$ and $V_L(r)$ represent the present values of assets and liabilities at interest rate $r$.

Duration $\tau$ represents the weighted average time until we receive our payments. Each payment is weighted by its present value.

$$
\tau=\frac{\sum_{i=1}^{n}t_iC_iD(t_i)}{V(r)}
$$

Here, $C_i$ is the payment received at time $t_i$, $D(t_i)$ is its discount factor and $V(r)$ is the total present value of the payments.

Effective duration $\nu$ measures how sensitive the present value is to changes in the interest rate.

$$
\nu=-\frac{V'(r)}{V(r)}
$$

Under continuous compounding, effective duration and duration are equal. Under annual compounding, we have

$$
\nu=\frac{\tau}{1+r}
$$

Convexity $c$ measures the curvature of the relationship between present value and interest rates.

$$
c=\frac{V''(r)}{V(r)}
$$

Here, $V'(r)$ and $V''(r)$ are the first and second derivatives of present value with respect to the interest rate.

Redington immunisation is when assets and liabilities have equal present values and effective durations. The convexity of our assets must also be greater than or equal to that of our liabilities.

$$
V_A=V_L
$$

$$
\nu_A=\nu_L
$$

$$
c_A\geq c_L
$$

*My example*

A theatre needs £1,000 in 2 years for new lighting. Can it achieve Redington immunisation using 1-year and 3-year zero-coupon bonds at 5% interest compounded continuously?

The present value of the liability is

$$
V_L=1000e^{-0.05(2)}=904.84
$$

To match the present values, we invest £904.84 equally between both bonds.

$$
V_A=\frac{904.84}{2}+\frac{904.84}{2}=904.84
$$

We check whether the durations match.

$$
\tau_A=\frac{1(452.42)+3(452.42)}{904.84}=2=\tau_L
$$

Finally, we compare the convexities.

$$
c_A=\frac{1^2(452.42)+3^2(452.42)}{904.84}=5
$$

$$
c_L=2^2=4
$$

Since $5>4$, all three conditions are satisfied and Redington immunisation is achieved.

*Solved Exercises*

Exercise 2

$r=4\%$ compounded continuously. Find the present value, duration, effective duration and convexity.

**a)** $C_2=1000$, $C_3=500$.

$$
V_A=1000e^{-0.08}+500e^{-0.12}=1366.58
$$

$$
\tau_A=\nu_A=\frac{2(1000)e^{-0.08}+3(500)e^{-0.12}}{1366.58}
$$

$$
\tau_A=\nu_A\approx2.32
$$

$$
c_A=\frac{2^2(1000)e^{-0.08}+3^2(500)e^{-0.12}}{1366.58}
$$

$$
c_A\approx5.62
$$

**b)** $L_3=1500$, $L_4=1500$.

$$
V_L=1500e^{-0.12}+1500e^{-0.16}=2608.60
$$

$$
\tau_L=\nu_L=\frac{3(1500)e^{-0.12}+4(1500)e^{-0.16}}{2608.60}
$$

$$
\tau_L=\nu_L\approx3.49
$$

$$
c_L=\frac{3^2(1500)e^{-0.12}+4^2(1500)e^{-0.16}}{2608.60}
$$

$$
c_L\approx12.43
$$

Exercise 3

$r=7\%$, $L_{10}=20$, $L_{15}=40$. Find the 25-year bond repayment $P$ and bank deposit $Q$ required for immunisation. All amounts are in millions.

Matching present values

$$
V_L=20e^{-0.7}+40e^{-1.05}=23.9292
$$

$$
Pe^{-1.75}+Q=23.9292
$$

Matching durations

$$
25Pe^{-1.75}=10(20)e^{-0.7}+15(40)e^{-1.05}
$$

$$
25Pe^{-1.75}=309.2797
$$

$$
P=\frac{309.2797}{25e^{-1.75}}=71.19
$$

$$
Q=23.9292-71.19e^{-1.75}\approx11.56
$$

Checking convexities

$$
c_A=\frac{25^2Pe^{-1.75}}{23.9292}\approx323.12
$$

$$
c_L=\frac{10^2(20)e^{-0.7}+15^2(40)e^{-1.05}}{23.9292}\approx173.12
$$

Since $c_A>c_L$, Redington immunisation is achieved.

Using 5-year bonds instead

$$
\tau_L=\frac{309.2797}{23.9292}=12.92
$$

$$
\tau_A\leq5 < 12.92
$$

First-order immunisation is impossible because the durations cannot match.

## [Excel Project](../Excel%20Projects/Week%203%20Immunisation.xlsx)

The surplus in `E8` shows whether two bonds cover a bill based on [Hightown’s £102 payment](https://www.rns-pdf.londonstockexchange.com/rns/1756T_-2017-10-10.pdf) when the [10-year gilt rate](https://www.bankofengland.co.uk/boeapps/database/fromshowcolumns.asp?CSVF=TT&DAT=RNG&FD=1&FM=Jan&FNY=Y&FY=2010&Filter=N&FromSeries=1&SeriesCodes=IUMMNZC&TD=11&TM=May&TY=2025&ToSeries=50&Travel=NIxAZxSUx&UsingCodes=Y&VPD=Y&html.x=66&html.y=26&title=IUMMNZC) in `B7` changes.
