# Largest violation of the classical bound on probability transfer on a ring over all durations

## Original statement

The supremum of $\Delta_+(\varphi,\alpha)=T_{QM}(\varphi,\alpha)-\sum_{m=1}^{N}\lceil 2m\alpha/\pi\rceil|c_m|^2$ over all $\alpha\ge0$, all angles $\varphi\in\mathbb R$, all $N\ge0$ and all $c_{-N},\dots,c_N\in\mathbb C$ with $\sum_{m=-N}^{N}|c_m|^2=1$ equals $\tfrac12$.

## Source or original work

Shiloh Kiu, Tomasz Paterek and Arseni Goussev, arXiv 2612.00327 version 1, Section V, first paragraph, with the abstract and Section I.

## Definitions and assumptions

The state $\psi(\theta)=\sum_{m=-N}^{N}c_m e^{im\theta}/\sqrt{2\pi}$ describes a particle of mass $M$ on a ring of radius $R$ observed from time $-T/2$ to $T/2$, and $\alpha=\hbar T/(4MR^2)$. The quantum probability transfer through the angle $\varphi$ is $T_{QM}(\varphi,\alpha)=\frac{\alpha}{\pi}\sum_{m,n=-N}^{N}(m+n)\,\overline{c_m}\,c_n\,\operatorname{sinc}\big(\alpha(m^2-n^2)\big)e^{-i(m-n)\varphi}$ with $\operatorname{sinc}x=\sin x/x$ and $\operatorname{sinc}0=1$, and $\sum_{m\ge1}\lceil 2m\alpha/\pi\rceil|c_m|^2$ is the classical upper bound $B_+$. Finite superpositions suffice because the edition identifies the supremum over all states with the limit of the largest eigenvalues of the truncated matrices in Eqs. (27) and (28).

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section V, Analytical upper bound for alpha equal to pi over 2

https://arxiv.org/pdf/2612.00327v1

Paper 6b2a1d95c055d8e48efa9926 / 3 / s5

SHA-256: d05cb43b987f6ec4118fc39b4f5fd1cffef8db06c9fb5d0ddc40bd4ac39bb332

Page 8, Section V, first paragraph, last sentence, extension of the bound of one half to every alpha

The proof relies on properties specific to this value of $\alpha$, and it is not clear how to extend the argument to arbitrary allowed values of $\alpha\ge0$.
