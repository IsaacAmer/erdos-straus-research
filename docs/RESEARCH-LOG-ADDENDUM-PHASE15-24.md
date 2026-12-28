# Research Log Addendum — Phases 15–24

**Evidence source:** the full 1,695-line project report supplied on 28 December 2026, supplemented by manuscript and audit notes. Formulas recorded here are not automatically independently verified theorems.

## Phase 15 — Two-parameter totient-sublevel family

Define
\[
\mathcal P(T)=\{(u,a)\in\mathbb N^2:(u,a)=1,\ \varphi(4ua)-2\le T\}.
\]
For \(m=ua\), each complete prime-power component of \(m\) is assigned wholly to either \(u\) or \(a\), so the number of ordered coprime pairs is \(2^{\omega(m)}\). Hence
\[
\#\mathcal P(T)=\sum_{\substack{m\ge1\\\varphi(4m)\le T+2}}2^{\omega(m)}.
\]
The report records
\[
\#\mathcal P(T)\sim \frac{9}{2\pi^2}T\log T.
\]
The project history withdraws a novelty/priority claim after identifying earlier work, including Lau–Wu (2002) and work attributed to Bhattacharjee–Bhattacharya (October 2026). Preserve the identity and derivation, but do not call the asymptotic a new theorem of this project. The \(m=0\) table-entry error was corrected.

## Phase 16 — Joint shift-3/shift-7 finite audit

The report records a C++ run at \(N=2^{27}=134,217,728\):
\[
(B,A_3,A_7,J)=(949942,378548,197353,70302).
\]
An independent SymPy run at \(N=10^6\) is recorded as
\[
(B,A_3,A_7,J)=(9732,4540,2382,989).
\]
These are finite counts, not evidence for an asymptotic. The function named joint_log2_over_N computes the natural logarithm, not base-2 logarithm. The current GitHub tree does not contain the named joint-shift source, so this run is not reproducible from this repository snapshot alone.

## Phase 17 — Local constants and norm surfaces

The report corrects the fixed-\(z\) product \(P_A\) to
\[
P_A\approx0.8011709037217524,
\]
with the earlier \(1.402049\ldots\) value withdrawn. Keep distinct:
\[
R_{\rm integer}\approx0.93188,\quad
R_{\rm prime}\approx0.8830167,\quad
P_A\approx0.8011709.
\]
The local \(C_h^{\rm loc}\) correction is \(3/4\to3/2\); a special factor at \(q\mid h\) replaces rather than multiplies the generic factor. The threshold for \(M_k\) is \(k\ge3\), not \(k\ge5\).

Three surfaces remain distinct:
\[
Q_7-Q_3=1,\quad 2Q_7-Q_3=1,\quad 4Q_7-Q_3=1.
\]

## Phase 18 — Dimension-\(5/2\) sieve and model optimization

A secondary sieve was explored with dimension \(5/2\), large-factor sums \(L_3,L_7\), and
\[
S_4(R)=\prod_{\ell\mid R}(1-1/\ell)^{-4}.
\]
A numerical optimization reports \(\alpha\approx0.21547\) and \(c_J^{\rm model}\approx0.02127\). These are model outputs, not proved lower-bound constants.

Corrections: \(J\ge T-L_{1/2}\), not \(J\ge T-\tfrac12L_{1/2}\); \((\delta,\epsilon)=(0.01,0.03)\) gives \(s<2\), outside the lower-sieve range; and \(M_z(X)=(X/14)V(z)+O_z(1)\) is not justified for growing \(z=X^{1/3}\).

## Phase 19 — CRT and mixed sieve weights

The corrected modulus is
\[
W=\operatorname{lcm}(210,f_1,f_2,\operatorname{rad}(a_1a_2\Delta)).
\]
The corrected CRT phase is
\[
e\!\left(\frac{4k\overline{d_3}}{d_7}\right).
\]
A product structure in the local CRT conditions does not imply that sieve weights factor. Maynard's well-factorable level statements do not automatically apply to moving residue sets and the required lower-bound weights. The remaining Type-II/Kloosterman-style error and Fuchs shift-3 exceptional range were not closed.

## Phase 20 — Norm forms and local filters

The forms
\[
Q_3(x,y)=x^2+xy+y^2,\qquad Q_7(u,v)=u^2+uv+2v^2
\]
give the surface \(Q_7-Q_3=1\) under the relevant norm conditions. A proposed weighted count with weight
\[
[12\cdot2^{\omega(n)+\omega(n+1)}]^{-1}
\]
requires local restrictions. In the \((-3,-7)\) setting, the report identifies conditions such as \(n\equiv1\pmod6\) and \(7\nmid n+1\), so \(p=4n-3\equiv1\pmod{24}\). Without the local filter, the raw identity counts beyond the intended \(J\)-set.

The Fuchs level of size approximately \(\sqrt X/(\log X)^U\) is not enough alone to support a naive sieve modulus range \(D>z^2>X^{1/2}\).

## Phase 21 — Inverse Fuchs family

An inverse construction and a large bad-factor sieve were explored. Fuchs Lemma 3.6 imposes a product/modulus restriction recorded as logarithmic size, preventing direct use for the required larger moduli. The notes also contain inconsistent weight bounds: Phase 21 uses a bound involving \(2^{\omega(d)}\), while Phase 24 uses \(h_R(d)/g_R(d)\ll(\log D)^2\). The exact weights and remainders must be reconciled before the lemma is called closed.

## Phase 22 — Mixed weighted Bombieri–Vinogradov proposal

The proposed estimate is schematically
\[
\sum_{\substack{d\le D\\\mu^2(d)=1\\q\mid d\Rightarrow q\in B_3\cup B_7}}
2^{k(d)}E(X;24d)\ll_A \frac{X}{(\log X)^A},
\quad D=X^{1/2}(\log X)^{-B}.
\]
The proposed proof separates small \(k(d)\) (classical Bombieri–Vinogradov) and large \(k(d)\) (Brun–Titchmarsh plus an Euler product such as \(\sum 4^{k(d)}/\varphi(d)\ll(\log D)^2\)). This is a candidate weighted corollary, not a new distribution theorem. Local factors at 2 and 3, the error definition, and weight/remainder conventions need checking.

The report applies Dahan's Theorem 4.6 to the unrestricted totient-sublevel family and records
\[
\kappa_*=\frac{15}{256\pi^2}\approx0.005936788104.
\]
For \(\gamma=0.999\) and \(\delta_0=1/65536\), it records \(\kappa\approx0.005930127335\). This is a derived corollary under Dahan's hypotheses; it does not show the restricted exceptional set is empty. The report's Trybushnyi citation was not independently verified here.

## Phase 23 — Withdrawn general shift and corrected comparison

The general construction \(c=dv^2,\ p=4sf_d(x,y)-c\) was withdrawn for \(d>1\), because \(d\mid p\) contradicts primality. A proposed shift-7 rescue argument is a consequence of existing Dahan/Fuchs results and the upper-bound work, not a new lower bound.

The report corrects \(P_{\rm sublevel}/P_{\rm hyp}\) from \(9/4\) to approximately \(1.06128\) (+6.13%).

## Phase 24 — \(S_2(R)\) dimension-\(3/2\) candidate

The report records
\[
S_2(R)=\prod_{\ell\mid R}(1-1/\ell)^{-2},\qquad
\nu_R(\ell)=1+\mathbf1_{\ell\in B_7}\mathbf1_{\ell\nmid R}.
\]
With \(w=Y^{1/1000}\), \(D=Y^{1/4}\), it records weights with
\[
|\lambda_d|\le h_R(d)/g_R(d)\ll(\log D)^2,
\quad \mathbb E(\log d)\le2\log w+O(1),
\quad \Pr(d>D)\le1/125+o(1),
\]
and remainder \(E\ll D^2(\log D)^6\), giving
\[
T_R(Y)\ll S_2(R)\frac{Y}{(\log Y)^{3/2}}+Y^{1/2}(\log Y)^6.
\]
This refinement is not integrated into Paper 1, which still uses \(S_3(R)\), and requires independent audit of support and all local factors.

The report also records
\[
F_\chi(s)=\sum_{r\in S(\chi)}S_2(r)r^{-s}
=H_\chi(s)\sqrt{\zeta(s)L(s,\chi)}
\]
and a candidate asymptotic
\[
\sum_{\substack{r\le T\\r\in S(\chi)}}\frac{S_2(r)}r
\sim\frac{2A_\chi}{\sqrt\pi}\sqrt{\log T}.
\]
The Euler product, analytic continuation/regularity, and Tauberian hypotheses still need verification.

For \(p=16Q_7(U,V)-7\), \(K_3=4Q_7(U,V)-1\), the recorded local factor for \(q\equiv2\pmod3,\ q\ge5\) is
\[
\beta_q=\frac{q-\chi_q}{q^2-q+\chi_q-1},\quad
\chi_q=\left(\frac{-7}{q}\right).
\]
The report gives \(\beta_5=1/3\), \(\beta_{11}=1/11\), and \(\beta_q=1/q+O(q^{-2})\). Check the primitive residue count and exceptional local factors before using this in a sieve theorem.

## Exact remaining lower-bound gap for \(J(X)\)

The target \(J(X)\gg X/(\log X)^2\) requires at least:
1. A moving-modulus distribution estimate
\[
\sum_{d\le D}|\lambda_d|\,|A_d(X)-g_3(d)A_1(X)|
=o(X/(\log X)^2).
\]
2. A bound for two large \(B_3\)-inert factors dividing \(K_3=4Q_7(U,V)-1\), under \(\chi_{-3}(K_3)=1\).

Neither is currently proved.