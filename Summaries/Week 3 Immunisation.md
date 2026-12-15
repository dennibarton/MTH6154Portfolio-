# Week 3 Immunisation

[Contents](../README.md)

*Summary*
Assets represent payments we expect to receive, whereas liabilities represent payments we owe. Immunisation aims to minimise the effect of changes in interest rates on the difference between their present values.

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

To achieve Redington immunisation, our assets and liabilities must have equal present values and effective durations. The convexity of our assets must also be greater than or equal to that of our liabilities.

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

*Solved Exercises*
