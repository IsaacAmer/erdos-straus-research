# Erdős–Strauss Research Lab — Project Overview

**Snapshot:** 28 December 2026  
**Repository:** IsaacAmer/erdos-straus-research

## Research question

The Erdős–Straus conjecture asks whether every integer \(n\ge2\) admits positive integers \(x,y,z\) such that
\[
\frac4n=\frac1x+\frac1y+\frac1z.
\]
This repository is an independent computational and analytic investigation of selected divisor criteria, Type-II witness constructions, quadratic-character restrictions, finite certificates, and sieve estimates. It does **not** prove the conjecture.

## Principal mathematical objects

For a quadratic Dirichlet character \(\chi\), define the strict character semigroup
\[
S(\chi)=\{m\ge1:\ q\mid m,\ q\text{ prime}\Longrightarrow \chi(q)\ne-1\}.
\]
Split and ramified prime divisors are allowed, while every inert prime divisor is excluded, even if it occurs to an even exponent. This differs from the usual norm-of-ideal condition in a quadratic field, which permits inert rational primes to occur to even exponents.

For the fixed shifts \(3\) and \(7\), and a prime \(p\equiv1\pmod{24}\), put
\[
a_p=(p+3)/4,\qquad b_p=(p+7)/4=a_p+1.
\]
The two fixed-denominator constructions are tied to \(a_p\in S(\chi_{-3})\) and \(b_p\in S(\chi_{-7})\).

The associated norm forms are
\[
Q_3(x,y)=x^2+xy+y^2,\qquad Q_7(u,v)=u^2+uv+2v^2.
\]
Their difference surface \(Q_7-Q_3=1\) is a geometric reformulation, not by itself a density theorem.

## Research tracks

1. **Exact arithmetic and finite computation.** Divisor conversions, Type-I/Type-II criteria, quotient and small-factor searches, finite certificates, Jacobi-symbol audits, and parameter-family optimizations. Historical benchmarks are environment-specific.
2. **Restricted Type-II density families.** Phases 11–14 culminate in a totient-sublevel family and corrected layer-cake argument. The corollary is restricted to the selected parameter family and depends on Dahan's theorem; it does not prove the exceptional set empty.
3. **Mixed quadratic-character semigroups.** Paper 1 studies two distinct primitive linear forms under two possibly distinct quadratic characters. Its main theorem requires specialist verification of the lower linear sieve, uniform dimension-\(3/2\) lemma, exceptional-factor summation, and priority.
4. **Joint shift-3/shift-7 obstruction.** Paper 2 gives exact criteria and a dimension-two upper-bound sieve. No lower bound for the intersection is proved; the upper-bound order has prior-art overlap.
5. **Fuchs-family and moving-modulus route.** Phases 19–24 explore CRT residue classes, weighted distribution in shifted quadratic-form prime families, secondary sieves, and local factors. The missing moving-modulus estimate and control of two large inert factors prevent an unconditional lower bound for \(J(X)\).

## Evidence policy

Label each public statement as an exact algebraic identity, literature theorem/application, manuscript theorem candidate, conditional result, finite computation, heuristic/model, or withdrawn claim. The canonical status register is CLAIMS-AND-PROOF-STATUS.md.