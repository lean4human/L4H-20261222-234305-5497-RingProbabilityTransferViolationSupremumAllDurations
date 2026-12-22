# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Largest violation of the classical bound on probability transfer on a ring over all durations

## Original statement

    The supremum of $\Delta_+(\varphi,\alpha)=T_{QM}(\varphi,\alpha)-\sum_{m=1}^{N}\lceil 2m\alpha/\pi\rceil|c_m|^2$ over all $\alpha\ge0$, all angles $\varphi\in\mathbb R$, all $N\ge0$ and all $c_{-N},\dots,c_N\in\mathbb C$ with $\sum_{m=-N}^{N}|c_m|^2=1$ equals $\tfrac12$.

## Source or original work

    Shiloh Kiu, Tomasz Paterek and Arseni Goussev, arXiv 2612.00327 version 1, Section V, first paragraph, with the abstract and Section I.

## Definitions and assumptions

    The state $\psi(\theta)=\sum_{m=-N}^{N}c_m e^{im\theta}/\sqrt{2\pi}$ describes a particle of mass $M$ on a ring of radius $R$ observed from time $-T/2$ to $T/2$, and $\alpha=\hbar T/(4MR^2)$. The quantum probability transfer through the angle $\varphi$ is $T_{QM}(\varphi,\alpha)=\frac{\alpha}{\pi}\sum_{m,n=-N}^{N}(m+n)\,\overline{c_m}\,c_n\,\operatorname{sinc}\big(\alpha(m^2-n^2)\big)e^{-i(m-n)\varphi}$ with $\operatorname{sinc}x=\sin x/x$ and $\operatorname{sinc}0=1$, and $\sum_{m\ge1}\lceil 2m\alpha/\pi\rceil|c_m|^2$ is the classical upper bound $B_+$. Finite superpositions suffice because the edition identifies the supremum over all states with the limit of the largest eigenvalues of the truncated matrices in Eqs. (27) and (28).
