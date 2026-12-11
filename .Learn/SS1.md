# From Euler’s Formula to Fourier, Laplace, Z, FFT, Wavelets, and Eigenvectors

I interpret “lie euilera” as **Euler’s formula**. The short answer to “what comes first?” is:

1. **Complex exponentials and Euler’s formula** are the algebraic foundation.  
2. **Fourier series** is the first major transform idea: representing periodic functions by sines and cosines.  
3. **Fourier transform** is the continuous-frequency limit of Fourier series.  
4. **Laplace transform** generalizes Fourier by adding damping and complex frequency; it is ideal for causal systems and differential equations.  
5. **Z-transform** is the discrete-time analog of the Laplace transform for sampled signals.  
6. **FFT** is a fast algorithm for computing the discrete Fourier transform.  
7. **Wavelet transform** is a later alternative that gives time-frequency localization.  
8. **Eigenvalues and eigenvectors** are the linear-algebra backbone running through all of these ideas: Fourier modes, exponentials, and z-modes are eigenfunctions of derivative, shift, and convolution operators.

Historically the line is not perfectly straight. Laplace-type integrals have roots earlier than Fourier’s work, and eigenvector ideas developed in parallel. But conceptually, Euler’s formula and orthogonality come first, then Fourier series, then the continuous and discrete transforms.

---

## 1. Euler’s Formula: The First Key

Euler’s formula is

\[
e^{i\theta}=\cos\theta+i\sin\theta .
\]

From it,

\[
\cos\theta=\frac{e^{i\theta}+e^{-i\theta}}{2},\qquad
\sin\theta=\frac{e^{i\theta}-e^{-i\theta}}{2i}.
\]

This is the first enabling idea because it turns trigonometry into algebra with complex exponentials. A sine wave becomes a sum of two complex exponentials. Differentiation and multiplication become simple:

\[
\frac{d}{d\theta}e^{i\theta}=i e^{i\theta}.
\]

So \(e^{i\theta}\) is an **eigenfunction** of differentiation with eigenvalue \(i\).

Euler announced the formula in the 18th century. It led directly to phasors in electrical engineering, rotating vectors, AC circuit analysis, quantum wavefunctions, and the complex exponential form of Fourier series.

---

## 2. Eigenvalues and Eigenvectors: The Parallel Foundation

For a matrix \(A\), an eigenvector \(v\neq 0\) and eigenvalue \(\lambda\) satisfy

\[
Av=\lambda v.
\]

The eigenvalues are found from

\[
\det(A-\lambda I)=0.
\]

If \(A\) has a full set of eigenvectors, it can be diagonalized:

\[
A=PDP^{-1},
\]

where \(D\) contains eigenvalues. For real symmetric matrices,

\[
A=Q\Lambda Q^{T},
\]

with orthonormal eigenvectors.

Why this matters for transforms:

- \(e^{i\omega t}\) is an eigenfunction of the derivative operator:
  \[
  \frac{d}{dt}e^{i\omega t}=i\omega e^{i\omega t}.
  \]
- \(e^{st}\) is an eigenfunction of the derivative and of linear time-invariant systems:
  \[
  \frac{d}{dt}e^{st}=s e^{st}.
  \]
- \(z^n\) is an eigenfunction of the unit delay:
  \[
  z^{n-1}=z^{-1}z^n.
  \]
- Fourier modes are eigenfunctions of the Laplacian, which is why they solve the heat and wave equations.

So Fourier analysis is, in a deep sense, eigenvector analysis for shift-invariant and derivative operators. Eigenvalues also power PCA, vibration analysis, stability theory, Markov chains, quantum mechanics, and graph clustering.

---

## 3. Fourier Series: Periodic Signals as Harmonics

Fourier’s major work on heat conduction around 1807–1822 argued that a periodic function can be represented by a sum of sines and cosines. For a function with period \(2L\),

\[
f(x)\sim \frac{a_0}{2}
+\sum_{n=1}^{\infty}\left(
a_n\cos\frac{n\pi x}{L}
+b_n\sin\frac{n\pi x}{L}
\right).
\]

The coefficients are

\[
a_n=\frac{1}{L}\int_{-L}^{L} f(x)\cos\frac{n\pi x}{L}\,dx,
\]

\[
b_n=\frac{1}{L}\int_{-L}^{L} f(x)\sin\frac{n\pi x}{L}\,dx.
\]

Using Euler’s formula, the complex form is cleaner. Let

\[
\omega_0=\frac{2\pi}{T},\qquad T=2L.
\]

Then

\[
f(x)=\sum_{n=-\infty}^{\infty} c_n e^{in\omega_0 x},
\]

with

\[
c_n=\frac{1}{T}\int_{-T/2}^{T/2}
f(x)e^{-in\omega_0 x}\,dx.
\]

### Derivation by orthogonality

Assume

\[
f(x)=\sum_n c_n e^{in\omega_0 x}.
\]

Multiply by \(e^{-im\omega_0 x}\) and integrate over one period:

\[
\int f(x)e^{-im\omega_0 x}dx
=
\sum_n c_n\int e^{i(n-m)\omega_0 x}dx.
\]

The integral is \(T\) when \(n=m\) and \(0\) otherwise. Hence

\[
c_m=\frac{1}{T}\int f(x)e^{-im\omega_0 x}dx.
\]

This is the central trick: **multiply by the conjugate basis function and integrate**. The same idea gives Fourier transforms, wavelet coefficients, and eigenvector projections.

### Use cases

Fourier series is used for periodic signals: AC power, musical harmonics, vibration modes, heat conduction, signal distortion, and communication waveforms.

---

## 4. Fourier Transform: The Continuous-Frequency Limit

For a nonperiodic signal, let the period \(T\to\infty\). Then the frequency spacing \(\Delta\omega=2\pi/T\to 0\), and the sum becomes an integral. The Fourier transform is

\[
F(\omega)=\int_{-\infty}^{\infty} f(t)e^{-i\omega t}\,dt.
\]

The inverse transform is

\[
f(t)=\frac{1}{2\pi}\int_{-\infty}^{\infty}
F(\omega)e^{i\omega t}\,d\omega.
\]

### Derivation sketch

Start with a periodic approximation on \([-T/2,T/2]\):

\[
f_T(t)=\sum_n c_n e^{in\omega_0 t},
\qquad
c_n=\frac{1}{T}\int_{-T/2}^{T/2}
f_T(t)e^{-in\omega_0 t}dt.
\]

Define \(\omega_n=n\omega_0\). Then

\[
f_T(t)=\frac{1}{2\pi}\sum_n
\left(\int_{-T/2}^{T/2}
f_T(\tau)e^{-i\omega_n\tau}d\tau\right)
e^{i\omega_n t}\Delta\omega.
\]

As \(T\to\infty\), \(\Delta\omega\to0\), the sum becomes the inverse integral, and the inner integral becomes \(F(\omega)\). Thus

\[
f(t)=\frac{1}{2\pi}\int F(\omega)e^{i\omega t}d\omega.
\]

### Properties

\[
\mathcal{F}\{f'(t)\}=i\omega F(\omega),
\]

\[
\mathcal{F}\{f(t-t_0)\}=e^{-i\omega t_0}F(\omega),
\]

\[
\mathcal{F}\{f*g\}=F(\omega)G(\omega).
\]

The last property is why convolution can be done by multiplication in frequency.

### Use cases

Fourier transforms are used in spectral analysis, filtering, communications, diffraction, image processing, probability characteristic functions, MRI, and quantum mechanics.

---

## 5. Laplace Transform: Damped Fourier and System Analysis

The unilateral Laplace transform is

\[
F(s)=\int_0^\infty f(t)e^{-st}dt,
\qquad s=\sigma+i\omega.
\]

The inverse is a contour integral:

\[
f(t)=\frac{1}{2\pi i}
\int_{\sigma-i\infty}^{\sigma+i\infty}
F(s)e^{st}ds.
\]

The Laplace transform has older roots, but in modern form it is best understood as a generalization of the Fourier transform. If \(f(t)=0\) for \(t<0\) and we evaluate at \(s=i\omega\), then

\[
F(i\omega)=\int_0^\infty f(t)e^{-i\omega t}dt,
\]

which is the Fourier transform. More generally, \(e^{-\sigma t}\) is a damping factor.

### Derivative derivation

Using integration by parts,

\[
\int_0^\infty f'(t)e^{-st}dt
=
\left[f(t)e^{-st}\right]_0^\infty
+s\int_0^\infty f(t)e^{-st}dt.
\]

Assuming the boundary term vanishes,

\[
\mathcal{L}\{f'\}=sF(s)-f(0).
\]

Similarly,

\[
\mathcal{L}\{f''\}=s^2F(s)-sf(0)-f'(0).
\]

This converts differential equations into algebraic equations. For a linear time-invariant system, the transfer function is

\[
H(s)=\frac{Y(s)}{X(s)}.
\]

Poles of \(H(s)\) determine stability and natural modes.

### Use cases

Laplace transforms are central in control theory, circuit analysis, mechanical vibrations, chemical process models, and causal system analysis. The region of convergence is essential because different signals can have the same algebraic \(F(s)\).

---

## 6. Z-Transform: The Discrete-Time Laplace Transform

For a discrete-time sequence \(x[n]\), the bilateral z-transform is

\[
X(z)=\sum_{n=-\infty}^{\infty} x[n]z^{-n}.
\]

The unilateral form sums from \(n=0\). The inverse is

\[
x[n]=\frac{1}{2\pi i}\oint X(z)z^{n-1}dz.
\]

### Derivation from sampled Laplace

Sample a continuous signal:

\[
x_s(t)=\sum_{n=-\infty}^{\infty}x[n]\delta(t-nT).
\]

Take the Laplace transform:

\[
X_s(s)=\sum_n x[n]e^{-snT}.
\]

Set

\[
z=e^{sT}.
\]

Then

\[
X(z)=\sum_n x[n]z^{-n}.
\]

So the z-transform is the Laplace transform of a sampled signal with \(z=e^{sT}\). The imaginary axis \(s=i\omega\) maps to the unit circle \(z=e^{i\omega T}\). The DFT is the z-transform evaluated at equally spaced points on the unit circle.

### Difference equations

A delay becomes multiplication by \(z^{-1}\):

\[
\mathcal{Z}\{x[n-1]\}=z^{-1}X(z).
\]

Thus difference equations become algebraic equations, just as differential equations become algebraic under Laplace.

### Use cases

The z-transform is used in digital filters, digital control, DSP, communications, and discrete-time system stability.

---

## 7. DFT and FFT: Computing Fourier Transforms

For a finite sequence \(x_0,\dots,x_{N-1}\), the discrete Fourier transform is

\[
X_k=\sum_{n=0}^{N-1}x_n e^{-2\pi i kn/N},
\qquad k=0,\dots,N-1.
\]

The inverse is

\[
x_n=\frac{1}{N}\sum_{k=0}^{N-1}X_k e^{2\pi i kn/N}.
\]

The DFT is the z-transform on the unit circle at

\[
z_k=e^{2\pi i k/N}.
\]

Direct computation costs \(O(N^2)\). The fast Fourier transform, popularized by Cooley and Tukey in 1965, computes it in \(O(N\log N)\).

### Cooley–Tukey derivation sketch

For even \(N\), split the sum into even and odd indices:

\[
X_k=\sum_{m=0}^{N/2-1}x_{2m}e^{-2\pi i k(2m)/N}
+
\sum_{m=0}^{N/2-1}x_{2m+1}e^{-2\pi i k(2m+1)/N}.
\]

Let

\[
E_k=\sum_{m=0}^{N/2-1}x_{2m}e^{-2\pi i km/(N/2)},
\]

\[
O_k=\sum_{m=0}^{N/2-1}x_{2m+1}e^{-2\pi i km/(N/2)}.
\]

Then

\[
X_k=E_k+e^{-2\pi i k/N}O_k,
\]

and

\[
X_{k+N/2}=E_k-e^{-2\pi i k/N}O_k.
\]

Recursing gives the FFT.

### Use cases

FFT is used in audio and image processing, OFDM, spectrum analyzers, fast convolution, radar, MRI, and numerical PDEs.

---

## 8. Wavelet Transform: Localized Time-Frequency Analysis

Fourier methods use global sinusoids. A short high-frequency burst and a long low-frequency tone both become sinusoids in the Fourier transform, so time localization can be poor. Wavelets use small waves that are scaled and shifted.

The continuous wavelet transform is

\[
W(a,b)=\frac{1}{\sqrt{a}}
\int_{-\infty}^{\infty}
f(t)\psi^*\left(\frac{t-b}{a}\right)dt,
\]

where \(a>0\) is scale and \(b\) is translation. The inverse exists under an admissibility condition. The discrete wavelet transform uses

\[
\psi_{j,k}(t)=2^{j/2}\psi(2^j t-k),
\]

with coefficients

\[
d_{j,k}=\int f(t)\psi_{j,k}^*(t)dt.
\]

A scaling function \(\phi\) captures the low-pass approximation, while the wavelet \(\psi\) captures details.

The Haar wavelet is

\[
\psi(t)=
\begin{cases}
1, & 0\le t<1/2,\\
-1, & 1/2\le t<1,\\
0, & \text{otherwise}.
\end{cases}
\]

### Use cases

Wavelets are used in JPEG 2000, denoising, ECG and EEG analysis, seismic processing, turbulence, fault detection, and multiresolution image analysis.

---

## 9. How Everything Fits Together

The conceptual chain is:

\[
\text{Euler’s formula}
\rightarrow
\text{Fourier series}
\rightarrow
\text{Fourier transform}
\rightarrow
\text{Laplace transform}
\rightarrow
\text{z-transform}
\rightarrow
\text{DFT/FFT}.
\]

Wavelets are a later branch that replaces global sinusoids with localized scaled waves. Eigenvalues and eigenvectors are the linear-algebra thread underneath all of them.

A compact map:

| Tool | Formula | Main idea | Typical use |
|---|---|---|---|
| Euler | \(e^{i\theta}=\cos\theta+i\sin\theta\) | Complex exponentials | Oscillations, phasors |
| Fourier series | \(f=\sum c_n e^{in\omega_0 t}\) | Periodic harmonic decomposition | Periodic signals, heat |
| Fourier transform | \(F(\omega)=\int f e^{-i\omega t}dt\) | Continuous spectrum | Filtering, spectra |
| Laplace | \(F(s)=\int_0^\infty f e^{-st}dt\) | Damped/complex frequency | ODEs, control |
| Z | \(X(z)=\sum x[n]z^{-n}\) | Discrete-time frequency | Digital filters |
| DFT/FFT | \(X_k=\sum x_n e^{-2\pi ikn/N}\) | Finite spectrum, fast algorithm | DSP, OFDM |
| Wavelet | \(W(a,b)=\int f\psi^*_{a,b}\) | Localized multiscale analysis | Denoising, compression |
| Eigen | \(Av=\lambda v\) | Invariant directions/modes | PCA, stability, vibrations |

The deepest unifying statement is this: **Fourier, Laplace, and z-transforms decompose signals into eigenfunctions of derivative, shift, and convolution operators.** Euler’s formula supplies the complex exponential language; Fourier made it a transform; Laplace and z extended it to causal and discrete systems; FFT made it fast; wavelets made it local; and eigenanalysis explains why it all works.