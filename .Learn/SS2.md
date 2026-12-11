# **From Euler's Formula to Fourier, Laplace, Z-Transforms, FFT, Wavelets and Eigenvalues: A Historical and Mathematical Journey**

## **1. Introduction: How did modern signal processing mathematics evolve?**

Many mathematical concepts used in electrical engineering, electronics, communication systems, control systems, computer science, image processing, and artificial intelligence are closely connected.

Consider the following concepts:

1. Euler's formula
2. Complex numbers and phasors
3. Fourier series
4. Fourier transform
5. Laplace transform
6. Z-transform
7. Discrete Fourier Transform (DFT)
8. Fast Fourier Transform (FFT)
9. Wavelet transform
10. Eigenvalues and eigenvectors

At first glance, these appear to be separate mathematical techniques. However, they developed from a common mathematical motivation:

**How can we represent a complicated function or signal using simpler mathematical components, and how can we analyse those components independently?**

For example, consider an electrical signal containing several frequencies:

\\[ x(t)=3\sin(2\pi 50t)+2\sin(2\pi 100t) \\]

Looking at this signal in the time domain tells us how its amplitude changes with time. However, it does not immediately tell us which frequencies are present or how much each frequency contributes.

Fourier developed mathematical techniques to answer precisely this type of question.

Later, engineers needed to analyse transient behaviour, unstable systems, sampled signals, digital filters, and signals whose frequency content changes over time. This motivated the development and practical adoption of Laplace transforms, Z-transforms, FFT algorithms, and wavelet transforms.

Eigenvalues and eigenvectors provide another important mathematical perspective: they identify directions or modes that remain structurally unchanged under a linear transformation. This becomes particularly useful in systems analysis, vibration analysis, dimensionality reduction, and signal processing.

Before studying each technique, it is important to understand the historical sequence and the mathematical problems that motivated it.

## **2. Historical timeline: The evolution of these mathematical concepts**

The following is a simplified chronology. These developments were not all direct inventions of the preceding technique; several evolved independently and were later connected through mathematics and engineering.

| Period      | Mathematician / development                              | Major contribution                                                             |
| ----------- | -------------------------------------------------------- | ------------------------------------------------------------------------------ |
| 1748        | Leonhard Euler                                           | Euler's formula connecting exponential and trigonometric functions             |
| 1750s–1760s | Joseph-Louis Lagrange and others                         | Development of analytical mechanics and linear algebra foundations             |
| 1807–1822   | Joseph Fourier                                           | Heat equation and representation of functions using trigonometric series       |
| 1820s–1830s | Fourier and subsequent mathematicians                    | Development and analysis of Fourier integrals                                  |
| 1850s–1870s | George Boole, James Clerk Maxwell and others             | Mathematical foundations and physical applications of linear systems and waves |
| 1880s–1890s | Oliver Heaviside                                         | Operational calculus for differential equations and electrical circuits        |
| 1890s       | Élie Cartan and others                                   | Development of modern linear algebra and eigenvalue theory                     |
| 1899–1900   | Oliver Heaviside and Thomas Bromwich                     | Operational methods and inversion techniques                                   |
| 1903        | Edmund Whittaker                                         | Sampling-related mathematical foundations                                      |
| 1910s–1920s | Pierre-Simon Laplace's legacy and later transform theory | Wider engineering use of Laplace-transform methods                             |
| 1930s       | Norbert Wiener and others                                | Harmonic analysis and stochastic signal theory                                 |
| 1940s       | Digital numerical computation                            | Practical development of discrete spectral analysis                            |
| 1946        | John von Neumann and Stanislaw Ulam                      | Early numerical computing developments                                         |
| 1948        | Claude Shannon                                           | Mathematical foundation of information theory                                  |
| 1965        | James Cooley and John Tukey                              | Practical FFT algorithm popularization                                         |
| 1970s–1980s | Digital signal processing                                | Widespread use of DFT, FFT and digital filters                                 |
| 1980s       | Jean Morlet and others                                   | Modern wavelet analysis                                                        |
| 1989        | Stéphane Mallat                                          | Multiresolution analysis framework                                             |

One important distinction: the mathematical foundations of eigenvalues are older than many of the signal-processing applications listed here. Eigenvalue theory is not simply an extension of Fourier analysis.

Let's start from the mathematical foundation.

## **3. The mathematical foundation: Complex numbers and Euler's formula**

### **3.1 Why were complex numbers necessary?**

Before Fourier analysis, mathematicians already understood ordinary trigonometric functions:

\\[ \sin(\theta),\qquad \cos(\theta) \\]

These functions describe periodic behaviour such as:

- Mechanical vibrations
- Pendulum oscillations
- Sound waves
- Alternating electrical current
- Electromagnetic waves

However, solving differential equations involving oscillations becomes considerably easier when sine and cosine are represented using exponential functions.

This is where complex numbers become important.

A complex number has the form:

\\[ z=a+ib \\]

where:

- \\(a\\) is the real component.
- \\(b\\) is the imaginary component.
- \\(i=\sqrt{-1}\\), so \\(i^2=-1\\).

The remarkable observation is that complex exponential functions can represent rotations and oscillations.

### **3.2 Euler's formula (1748)**

[Gli occhi di Eulero | Il Bo Live](https://images.openai.com/static-rsc-4/0B6g-ubVOXVnTqnVre8DYEvlh8fptG3KB6ArKRUJAieXr6hH7v1LqqdqR9cWUtwvblU9uyXRC6VhvBgxnPBeKVgnGTIgWL_Cgf0cgBHYZRT3MYUtkYbmQHQcWb7LtXhPd3SZ29h89137icx3H2dMJv9aAGjw4hy1V8r2ny4Iwr4?purpose=inline)

**Leonhard Euler (1707–1783)**

Swiss mathematician who established many foundational relationships in mathematical analysis, including the famous connection between complex exponentials and trigonometric functions.

Euler's formula is:

\\[ \boxed{e^{i\theta}=\cos\theta+i\sin\theta} \\]

This formula is one of the most important mathematical connections in engineering.

Let's understand where it comes from.

We know the Taylor series expansion of an exponential function:

\\[ e^x=1+x+\frac{x^2}{2!} +\frac{x^3}{3!}+\cdots \\]

Substitute \\(x=i\theta\\):

\\[ e^{i\theta} = 1+i\theta+ \frac{(i\theta)^2}{2!} +\frac{(i\theta)^3}{3!} +\cdots \\]

Using the powers of \\(i\\):

\\[ i^2=-1,\quad i^3=-i,\quad i^4=1 \\]

We get:

\\[ e^{i\theta} = 1+i\theta- \frac{\theta^2}{2!} -i\frac{\theta^3}{3!} +\frac{\theta^4}{4!}+\cdots \\]

Now separate the real and imaginary components:

\\[ e^{i\theta} = \left(1-\frac{\theta^2}{2!} +\frac{\theta^4}{4!}-\cdots\right) \\]

\\[ +i\left(\theta-\frac{\theta^3}{3!} +\frac{\theta^5}{5!}-\cdots\right) \\]

But these are precisely the Taylor expansions of cosine and sine.

Therefore:

\\[ \boxed{e^{i\theta}=\cos\theta+i\sin\theta} \\]

This is the derivation of Euler's formula.

### **3.3 Euler's identity**

A particularly interesting result occurs when:

\\[ \theta=\pi \\]

Therefore:

\\[ e^{i\pi}=\cos\pi+i\sin\pi \\]

Since:

\\[ \cos\pi=-1,\qquad \sin\pi=0 \\]

We obtain:

\\[ \boxed{e^{i\pi}+1=0} \\]

This is called Euler's identity.

It connects five fundamental mathematical constants:

- \\(e\\): exponential growth
- \\(i\\): imaginary unit
- \\(\pi\\): geometry and periodicity
- \\(1\\): multiplicative identity
- \\(0\\): additive identity

### **3.4 Why is Euler's formula important in electrical engineering?**

Consider an alternating voltage:

\\[ v(t)=V_m\cos(\omega t+\phi) \\]

Using Euler's formula:

\\[ v(t)=\operatorname{Re} \left\\{V_m e^{i(\omega t+\phi)}\right\\} \\]

Where:

\\[ \omega=2\pi f \\]

Here:

- \\(f\\) is frequency in hertz.
- \\(\omega\\) is angular frequency in radians per second.
- \\(\phi\\) is phase angle.

Instead of separately manipulating sine and cosine functions, engineers can work with complex exponentials.

For example, consider a resistor, inductor and capacitor.

Their impedances are:

\\[ Z_R=R \\]

\\[ Z_L=i\omega L \\]

\\[ Z_C=\frac{1}{i\omega C} =-\frac{i}{\omega C} \\]

The impedance of a series RLC circuit becomes:

\\[ \boxed{ Z=R+i\left(\omega L-\frac{1}{\omega C}\right) } \\]

A differential-equation problem involving voltage and current can now be handled algebraically in the frequency domain.

This is the foundation of phasor analysis, AC circuit analysis, and frequency-response analysis.

**The important connection:** Euler's formula did not itself create Fourier analysis, but it provided the mathematical language that made the complex exponential formulation of Fourier analysis possible.

## **4. Fourier series: Representing complicated signals using simple waves**

### **4.1 The problem that motivated Fourier**

[Joseph Fourier, el matemático reclutado por Napoleón que disparó su propia revolución cuando se enamoró del calor - BBC News Mundo](https://images.openai.com/static-rsc-4/6zAbewj3A5TQVt7mRBMlTvGFz14X2X1VM4S271jbMJK7cjlbWw4lPFiNk-HcDCITmDqf33tEdDdLKNR18C1qq-zkIyt9AqRL4XzVVUVVttaNbTO-jNJAxJTiKVefuuHElhG1xSQ9HqwWtLX8NtqEpFUQLPRWOLbXoKk7Fk37GNQ?purpose=inline)

**Joseph Fourier (1768–1830)**

French mathematician and physicist. He investigated heat propagation in solid bodies and presented his important work to the French Academy in 1807. His expanded book, *Théorie analytique de la chaleur*, appeared in 1822.

Fourier was interested in a physical problem:

**How does heat spread through a solid object over time?**

Consider a long metal rod. One end is heated, and heat gradually travels through the rod.

The temperature varies with both position and time:

\\[ T=T(x,t) \\]

The governing heat equation is:

\\[ \boxed{ \frac{\partial T}{\partial t} = \alpha\frac{\partial^2T}{\partial x^2} } \\]

Where:

- \\(T(x,t)\\) is temperature.
- \\(\alpha\\) is thermal diffusivity.
- \\(x\\) represents position.
- \\(t\\) represents time.

Fourier needed a way to represent an arbitrary initial temperature distribution.

For example, the rod might initially have:

- A hot region in the middle.
- A hot region near one end.
- A nonuniform temperature distribution.

The key idea was to represent the complicated temperature distribution as a combination of simple sine and cosine functions.

### **4.2 What is a Fourier series?**

A Fourier series represents a periodic function as an infinite sum of harmonically related sine and cosine waves.

For a function with period \\(T_0\\):

\\[ \boxed{ f(t)=\frac{a_0}{2} + \sum\_{n=1}^{\infty} \left[ a_n\cos(n\omega_0t) + b_n\sin(n\omega_0t) \right] } \\]

Where:

\\[ \omega_0=\frac{2\pi}{T_0} \\]

The coefficients are calculated using integration over one complete period:

\\[ \boxed{ a_0=\frac{2}{T_0} \int\_{T_0}f(t)\\,dt } \\]

\\[ \boxed{ a_n=\frac{2}{T_0} \int\_{T_0}f(t)\cos(n\omega_0t)\\,dt } \\]

\\[ \boxed{ b_n=\frac{2}{T_0} \int\_{T_0}f(t)\sin(n\omega_0t)\\,dt } \\]

The terms have specific meanings:

| Term          | Meaning                          |
| ------------- | -------------------------------- |
| \\(a_0/2\\)   | DC component or average value    |
| \\(a_1,b_1\\) | Fundamental frequency components |
| \\(a_2,b_2\\) | Second harmonic                  |
| \\(a_3,b_3\\) | Third harmonic                   |
| \\(a_n,b_n\\) | Higher harmonics                 |

The fundamental frequency is:

\\[ f_0=\frac{1}{T_0} \\]

The harmonic frequencies are:

\\[ f_n=nf_0 \\]

### **4.3 Deriving the Fourier coefficients**

Why do we use integration to calculate these coefficients?

The answer comes from the orthogonality property of sine and cosine functions.

Over a complete period:

\\[ \int\_{-T_0/2}^{T_0/2} \cos(n\omega_0t)\cos(m\omega_0t)\\,dt=0 \\]

when \\(n\neq m\\).

Similarly:

\\[ \int\_{-T_0/2}^{T_0/2} \sin(n\omega_0t)\sin(m\omega_0t)\\,dt=0 \\]

when \\(n\neq m\\).

Also:

\\[ \int\_{-T_0/2}^{T_0/2} \sin(n\omega_0t)\cos(m\omega_0t)\\,dt=0 \\]

These properties mean that different harmonics are mathematically independent when we calculate their coefficients over a complete period.

Start with:

\\[ f(t)=\frac{a_0}{2} +\sum\_{n=1}^{\infty} [a_n\cos(n\omega_0t)+b_n\sin(n\omega_0t)] \\]

Multiply both sides by \\(\cos(m\omega_0t)\\) and integrate over one period.

All terms disappear except the term containing \\(a_m\\).

Since:

\\[ \int\_{-T_0/2}^{T_0/2} \cos^2(m\omega_0t)\\,dt=\frac{T_0}{2} \\]

We get:

\\[ \int\_{-T_0/2}^{T_0/2} f(t)\cos(m\omega_0t)\\,dt = a_m\frac{T_0}{2} \\]

Therefore:

\\[ \boxed{ a_m=\frac{2}{T_0} \int\_{-T_0/2}^{T_0/2} f(t)\cos(m\omega_0t)\\,dt } \\]

The same approach using sine produces:

\\[ \boxed{ b_m=\frac{2}{T_0} \int\_{-T_0/2}^{T_0/2} f(t)\sin(m\omega_0t)\\,dt } \\]

This is the fundamental derivation of Fourier series coefficients.

### **4.4 Example: Constructing a square wave using sine waves**

Consider a periodic square wave with amplitude \\(A\\):

\\[ f(t)= \begin{cases} A,&0\<t\<T_0/2\\\ -A,&-T_0/2\<t<0 \end{cases} \\]

This function is odd, so:

\\[ a_0=0,\qquad a_n=0 \\]

Only sine coefficients remain.

Calculating the coefficient:

\\[ b_n=\frac{2}{T_0} \int\_{-T_0/2}^{T_0/2} f(t)\sin(n\omega_0t)\\,dt \\]

Using odd symmetry:

\\[ b_n=\frac{4A}{T_0} \int_0^{T_0/2}\sin(n\omega_0t)\\,dt \\]

Integrating:

\\[ b_n= \frac{4A}{T_0} \left[ -\frac{\cos(n\omega_0t)}{n\omega_0} \right]\_0^{T_0/2} \\]

Substituting \\(\omega_0=2\pi/T_0\\):

\\[ b_n=\frac{2A}{n\pi} [1-\cos(n\pi)] \\]

Thus:

\\[ b_n= \begin{cases} \frac{4A}{n\pi},&n\text{ odd}\\\ 0,&n\text{ even} \end{cases} \\]

The final result is:

\\[ \boxed{ f(t)=\frac{4A}{\pi} \left[ \sin(\omega_0t) +\frac{1}{3}\sin(3\omega_0t) +\frac{1}{5}\sin(5\omega_0t) +\cdots \right] } \\]

[Understanding the Magic of Fourier Series: Part 1 | by Rafid Mohammad Ahsan | Medium](https://images.openai.com/static-rsc-4/Dd6pdkXr4QJK0mHxT3eDGkbxRJfl1u1xwJAw4nsFV4_9agoxzmzCsH-XgoWkY0rhBhmdZr-CQo9Qbsq0YzpS9-TVyk5-nnRCNKHAYaARq6nf_9rLw_8eVR0tqKiZh79zIei44j2_24e7GWf8ixD-3ockLG5KaZKEmvH1XpiLSw4?purpose=inline)

[Gibbs現象（ギブス現象）](https://images.openai.com/static-rsc-4/HxrOBvH4hkfUAxKBSOXJfMJrnSP2FOyFTeFSpdh3ExyhBitiuMIJmrs1iaNkus1yHMPBZ1OjmTRP_qnqfPuoztinaTTFwooUjdg191eK0Jy4b1ClCgl3o1axLRvoRQjeor0b_NxXrpAkZUp7JO1_5Ot9TqeX1zLC4aHyg3WAUHE?purpose=inline)

[Fourier Series in Electronics | Tutorials on Electronics | Next Electronics](https://images.openai.com/static-rsc-4/nWq29C3_pa0ekvZEZ73s87vzTUMDud24LDvTNZfONcqQ1Toq9ublgZj3PPXCKXBUVX2uQP1HIOKzipdxvM1E0yojsJQy8qlXoTemqJk2HZS2CDNORI3Vd-vHO_18cZBmenF0jDXCgxmvUDZqoewgdhyuSaZCYxlBZaXA4ikbT-0?purpose=inline)

10

Notice something important: a square wave, which has abrupt transitions, can be represented using smooth sine waves.

As we add more harmonics, the approximation becomes closer to the square wave. Near discontinuities, however, oscillations remain; this is related to the Gibbs phenomenon.

### **4.5 Where are Fourier series used?**

| Application            | Use                                      |
| ---------------------- | ---------------------------------------- |
| Electrical engineering | Harmonic analysis of AC waveforms        |
| Power systems          | Harmonic distortion and power quality    |
| Communication          | Periodic carrier and modulation analysis |
| Acoustics              | Musical tones and periodic sound         |
| Mechanical engineering | Vibration analysis                       |
| Heat transfer          | Temperature distribution                 |
| Electronics            | Analysis of periodic switching waveforms |

For example, when analysing an inverter output, the voltage may look like a square wave or a stepped waveform. Fourier series tells us the fundamental frequency and the harmonic components responsible for distortion.

## **5. Fourier transform: From periodic signals to non-periodic signals**

Fourier series has one important limitation: it is designed for periodic functions.

But real-world signals are often non-periodic.

Consider:

- A single pulse.
- A transient voltage.
- A radar pulse.
- A sudden vibration.
- A short communication burst.
- An impulse response of a circuit.

How can we represent these signals using frequency components?

This motivated the Fourier integral and Fourier transform.

### **5.1 From Fourier series to Fourier transform**

Consider a periodic signal with period \\(T_0\\):

\\[ f(t)= \sum\_{n=-\infty}^{\infty} c_ne^{in\omega_0t} \\]

Where:

\\[ \omega_0=\frac{2\pi}{T_0} \\]

The complex Fourier coefficients are:

\\[ c_n=\frac{1}{T_0} \int\_{-T_0/2}^{T_0/2} f(t)e^{-in\omega_0t}\\,dt \\]

Now imagine increasing the period indefinitely:

\\[ T_0\rightarrow\infty \\]

The spacing between adjacent frequencies becomes smaller:

\\[ \Delta\omega=\frac{2\pi}{T_0}\rightarrow0 \\]

The discrete frequency components become a continuous frequency spectrum.

The summation becomes an integration.

This leads to the Fourier transform.

### **5.2 Fourier transform formula**

Using the angular-frequency convention:

**Forward Fourier transform:**

\\[ \boxed{ X(\omega)= \int\_{-\infty}^{\infty} x(t)e^{-i\omega t}\\,dt } \\]

**Inverse Fourier transform:**

\\[ \boxed{ x(t)=\frac{1}{2\pi} \int\_{-\infty}^{\infty} X(\omega)e^{i\omega t}\\,d\omega } \\]

Here:

- \\(x(t)\\) is the time-domain signal.
- \\(X(\omega)\\) is the frequency-domain representation.
- \\(\omega\\) is angular frequency.
- \\(i\\) is the imaginary unit.

There are different Fourier transform conventions. Some use ordinary frequency \\(f\\), while others distribute the \\(2\pi\\) factors differently.

### **5.3 Understanding what the Fourier transform actually does**

The Fourier transform compares a signal with complex sinusoidal functions at different frequencies.

The expression:

\\[ e^{-i\omega t} \\]

acts as a frequency-analysis function.

For each frequency \\(\omega\\), the transform calculates:

\\[ X(\omega)= \int\_{-\infty}^{\infty} x(t)e^{-i\omega t}\\,dt \\]

This is effectively a measure of how strongly the signal corresponds to that frequency.

The result is complex:

\\[ X(\omega)=\operatorname{Re}[X(\omega)] +i\operatorname{Im}[X(\omega)] \\]

Its magnitude is:

\\[ \boxed{ |X(\omega)|= \sqrt{ \operatorname{Re}[X(\omega)]^2+ \operatorname{Im}[X(\omega)]^2 } } \\]

Its phase is:

\\[ \boxed{ \phi(\omega)= \tan^{-1} \left( \frac{\operatorname{Im}[X(\omega)]} {\operatorname{Re}[X(\omega)]} \right) } \\]

In practical implementations, use the two-argument arctangent function, \\(\operatorname{atan2}\\), to obtain the correct phase quadrant.

### **5.4 Example: Fourier transform of an impulse**

The Dirac delta function is defined by:

\\[ \delta(t)=0,\quad t\neq0 \\]

and:

\\[ \int\_{-\infty}^{\infty}\delta(t)\\,dt=1 \\]

Its Fourier transform is:

\\[ X(\omega)= \int\_{-\infty}^{\infty} \delta(t)e^{-i\omega t}\\,dt \\]

Using the sifting property:

\\[ \boxed{X(\omega)=1} \\]

This means an ideal impulse contains all frequencies equally in the mathematical sense.

This is extremely important in system analysis.

If we apply an impulse to a linear time-invariant system, the resulting output is its impulse response.

### **5.5 Example: Fourier transform of an exponential pulse**

Consider:

\\[ x(t)=e^{-at}u(t),\quad a>0 \\]

Where \\(u(t)\\) is the unit step function.

The Fourier transform is:

\\[ X(\omega)= \int_0^\infty e^{-at}e^{-i\omega t}\\,dt \\]

Combining exponential terms:

\\[ X(\omega)= \int_0^\infty e^{-(a+i\omega)t}\\,dt \\]

Integrating:

\\[ X(\omega)= \left[ -\frac{e^{-(a+i\omega)t}}{a+i\omega} \right]\_0^\infty \\]

Since \\(a>0\\), the exponential tends to zero as \\(t\to\infty\\).

Therefore:

\\[ \boxed{ X(\omega)=\frac{1}{a+i\omega} } \\]

We have converted a time-domain exponential into an algebraic frequency-domain expression.

This is one of the main benefits of integral transforms.

### **5.6 Fourier transform applications**

[LightningChart.Net 图表系列 | LightningChart -.Net和Web可视化图表控件](https://images.openai.com/static-rsc-4/POb-plWx_b8nYFbTuWx_SifJcDaOug5FDb83XEI1NldDloWcPDa4VcafIEy1owJ-3pgjmwY_jXYIyqSj8p1KBuPW1iEnCt-XyXeZopcmb3_PASHgrrIM0uukqeN91oy7m1lpcFiGlAJbkgZ2li4QyxOPLap0jrf9vtr8-IxYqYc?purpose=inline)

[Cardiovascular magnetic resonance physics for clinicians: part I | Journal of Cardiovascular Magnetic Resonance | Springer Nature Link](https://images.openai.com/static-rsc-4/ZxgkPcqnMxGBd5wc5qNpmkqgKecdWhDUaiS6tQDLLOnuUBThuZvnZocSUaJsJgABBMbrY87OaND9krecLLNZtf9HPWaWtxUHXcy4HprD-BPZogOAyP_r1gUcJfW8R4UNS-fNFxy1vH9plZb6T6blP0rvyw7TNGsMbLPJoW00Yow?purpose=inline)

[fft - Manually creating a lowpass filter from the frequency domain: what phase? - Signal Processing Stack Exchange](https://images.openai.com/static-rsc-4/kM5V4QLXvoRoGk2vwIzGDGLjiKI_Le1NxP-_fy2r1xf06fX3UeisI2_Nt1Cr5Gg5ePsXjXOuXYiWPUCN1uV93eX2GnUN3rxXU2N2YTfan-vegMKqxg9mSMNUwkeJxjDbkksG2SgVMeaKtcLcMdpwf47Lx6lQD-yUDzEKm87ohEM?purpose=inline)

11

- Audio processing: identifying frequency components.
- MRI: reconstructing images from spatial-frequency measurements.
- Radar: extracting information from reflected signals.
- Communication: analysing modulation and bandwidth.
- Image processing: frequency-domain filtering.
- Acoustics: identifying resonant frequencies.
- Seismology: analysing earthquake signals.

**Important distinction:** Fourier series decomposes periodic signals into discrete harmonics. The Fourier transform represents a general non-periodic signal using a continuous frequency spectrum.

## **6. Laplace transform: From frequency analysis to system dynamics**

### **6.1 Why was another transform necessary?**

Fourier analysis is excellent for understanding the frequency content of signals.

However, engineering systems frequently involve:

- Initial conditions.
- Switching operations.
- Transient responses.
- Exponential growth or decay.
- Damped oscillations.
- Stability analysis.
- Differential equations.

Consider a simple electrical circuit:

\\[ L\frac{di(t)}{dt}+Ri(t)=v(t) \\]

This is a differential equation.

We want to determine the current \\(i(t)\\) for a given voltage \\(v(t)\\), including its initial condition.

The Laplace transform provides a systematic method.

### **6.2 Historical background**

[События 23 марта — этот день в истории](https://images.openai.com/static-rsc-4/ZbXylXCyY_JOKg1vOTYu9qYmtVYCXbnU_zs8duA0BBwUBGsQdmJ_xRBNaLJQA2-bKkwsvVl8RjLDBToat9lFSTi9fA6LdKlkofXADN1YKsH76DmJYptMP9RUAU8tGwZHgIgO2YugyCqtSh2Cs2UKIk8VZO69NlQnaLVQT7eA4xk?purpose=inline)

**Pierre-Simon Laplace (1749–1827)**

French mathematician whose work involved probability, celestial mechanics and integral methods.

**Oliver Heaviside (1850–1925)**

English electrical engineer and mathematician who developed operational methods for solving differential equations in electrical engineering.

The Laplace transform has mathematical roots in earlier work by Euler and Laplace. Its systematic engineering application developed significantly through Heaviside's operational calculus and later rigorous mathematical treatments.

### **6.3 Laplace transform formula**

The unilateral Laplace transform is:

\\[ \boxed{ F(s)= \mathcal{L}\\{f(t)\\} = \int_0^\infty f(t)e^{-st}\\,dt } \\]

Where:

\\[ s=\sigma+i\omega \\]

This is an important difference from the Fourier transform.

The Fourier transform uses a purely imaginary exponential variable:

\\[ s=i\omega \\]

The Laplace transform uses a complex variable with both real and imaginary components.

The real component \\(\sigma\\) controls exponential growth or decay, while the imaginary component represents oscillation.

### **6.4 Deriving the Laplace transform of a derivative**

This is the most important property for solving differential equations.

Start with:

\\[ \mathcal{L}\\{f'(t)\\} = \int_0^\infty f'(t)e^{-st}\\,dt \\]

Apply integration by parts:

\\[ \int u\\,dv=uv-\int v\\,du \\]

Choose:

\\[ u=e^{-st},\qquad dv=f'(t)dt \\]

Alternatively, taking \\(u=f'(t)\\) is not necessary; the convenient choice is:

\\[ u=e^{-st},\quad dv=f'(t)dt \\]

Then:

\\[ du=-se^{-st}dt,\quad v=f(t) \\]

Therefore:

\\[ \mathcal{L}\\{f'(t)\\} = \left[f(t)e^{-st}\right]\_0^\infty +s\int_0^\infty f(t)e^{-st}\\,dt \\]

Assuming the boundary term at infinity vanishes:

\\[ \boxed{ \mathcal{L}\\{f'(t)\\}=sF(s)-f(0^-) } \\]

For a second derivative:

\\[ \boxed{ \mathcal{L}\\{f''(t)\\} = s^2F(s)-sf(0^-)-f'(0^-) } \\]

This is why Laplace transforms are so useful: differentiation in the time domain becomes algebraic multiplication by \\(s\\), with initial conditions explicitly represented.

### **6.5 Example: Solving an RC circuit using the Laplace transform**

Consider a series RC circuit with an input voltage \\(V\_{in}(t)\\).

Using Kirchhoff's voltage law:

\\[ V\_{in}(t)=Ri(t)+V_C(t) \\]

Since:

\\[ i(t)=C\frac{dV_C(t)}{dt} \\]

Substitute:

\\[ V\_{in}(t)=RC\frac{dV_C(t)}{dt}+V_C(t) \\]

Take the Laplace transform assuming zero initial capacitor voltage:

\\[ V\_{in}(s)=RCsV_C(s)+V_C(s) \\]

Factor:

\\[ V\_{in}(s)=V_C(s)(RCs+1) \\]

Therefore:

\\[ \boxed{ \frac{V_C(s)}{V\_{in}(s)} = \frac{1}{RCs+1} } \\]

This is the transfer function of a first-order RC low-pass filter.

Now consider a unit-step input:

\\[ V\_{in}(t)=u(t) \\]

Its Laplace transform is:

\\[ V\_{in}(s)=\frac{1}{s} \\]

Therefore:

\\[ V_C(s)=\frac{1}{s(RCs+1)} \\]

Using partial fractions:

\\[ V_C(s)=\frac{1}{s} -\frac{RC}{RCs+1} \\]

Taking the inverse Laplace transform:

\\[ \boxed{ V_C(t)=1-e^{-t/(RC)},\quad t\geq0 } \\]

This is the charging response of a capacitor.

[Clamper Circuits - Circuit Design](https://images.openai.com/static-rsc-4/CnjFQ-0Pvg0VaHdPg6YFlUJG37vkXchy4HuJriLFVf76mOpqkST0yNhHTUCtVFLieWJ8dSoAlALW1qEStoyZgRRFoFkdNdSNRgypM8NAaMTfWmdSwpY1Wb52oAlT6Ru8Bt_easLBBtYgFFR2Z6nizST9dzGxiw5MnlIMKz6sFww?purpose=inline)

[suriyamu1.github.io](https://suriyamu1.github.io/ClamperCircuits/circuit_design.html?utm_source=chatgpt.com)

The time constant is:

\\[ \boxed{\tau=RC} \\]

After one time constant, the capacitor reaches approximately 63.2% of its final voltage.

### **6.6 Region of convergence (ROC)**

The Laplace transform is not defined solely by its algebraic expression. Its region of convergence is also important.

For example:

\\[ f(t)=e^{-at}u(t) \\]

Then:

\\[ F(s)=\frac{1}{s+a} \\]

But the integral converges only when:

\\[ \boxed{\operatorname{Re}(s)>-a} \\]

The region of convergence is essential when analysing stability and distinguishing different signals with the same algebraic transform.

### **6.7 Where is Laplace transform used?**

- Control system design.
- Electrical circuit analysis.
- Transient response.
- Stability analysis.
- Mechanical vibration.
- Feedback systems.
- Differential equation solving.
- Transfer function modelling.

In control engineering, Laplace transforms are particularly useful because a complicated differential-equation system can be represented by a transfer function:

\\[ \boxed{H(s)=\frac{Y(s)}{X(s)}} \\]

For a zero-state linear time-invariant system.

## **7. Z-transform: The discrete-time counterpart**

### **7.1 Why did we need the Z-transform?**

Laplace transform is primarily used for continuous-time systems.

But modern computers and digital electronics do not generally process continuous signals directly.

They process samples.

Consider an analogue signal:

\\[ x(t) \\]

A sampling system produces:

\\[ x[n]=x(nT_s) \\]

Where:

- \\(n\\) is an integer sample index.
- \\(T_s\\) is the sampling period.

For example, an audio signal sampled at 48 kHz produces 48,000 samples per second.

Now we need mathematical tools to analyse discrete-time signals and digital systems.

This is where the Z-transform becomes important.

### **7.2 Z-transform formula**

The bilateral Z-transform is:

\\[ \boxed{ X(z)= \sum\_{n=-\infty}^{\infty}x[n]z^{-n} } \\]

For causal sequences, the unilateral Z-transform is:

\\[ \boxed{ X(z)= \sum\_{n=0}^{\infty}x[n]z^{-n} } \\]

Here \\(z\\) is a complex variable:

\\[ z=re^{i\omega} \\]

It has magnitude \\(r\\) and angle \\(\omega\\).

Compare the three important transform kernels:

| Transform   | Kernel               |
| ----------- | -------------------- |
| Fourier     | \\(e^{-i\omega t}\\) |
| Laplace     | \\(e^{-st}\\)        |
| Z-transform | \\(z^{-n}\\)         |

### **7.3 Deriving the Z-transform of a discrete exponential**

Consider:

\\[ x[n]=a^nu[n] \\]

Applying the Z-transform:

\\[ X(z)=\sum\_{n=0}^{\infty}a^nz^{-n} \\]

Rearrange:

\\[ X(z)=\sum\_{n=0}^{\infty}(az^{-1})^n \\]

This is a geometric series:

\\[ 1+r+r^2+r^3+\cdots=\frac{1}{1-r} \\]

provided:

\\[ |r|<1 \\]

Therefore:

\\[ X(z)=\frac{1}{1-az^{-1}} \\]

Or:

\\[ \boxed{ X(z)=\frac{z}{z-a} } \\]

The region of convergence is:

\\[ \boxed{|z|>|a|} \\]

### **7.4 Deriving a digital filter**

Consider a first-order difference equation:

\\[ y[n]-ay[n-1]=bx[n] \\]

Taking the Z-transform under zero initial conditions:

\\[ Y(z)-az^{-1}Y(z)=bX(z) \\]

Factor:

\\[ Y(z)(1-az^{-1})=bX(z) \\]

Therefore:

\\[ \boxed{ H(z)=\frac{Y(z)}{X(z)} = \frac{b}{1-az^{-1}} } \\]

This is the transfer function of a first-order recursive digital filter.

The poles and zeros of \\(H(z)\\) help us understand the filter's frequency response and stability.

For a causal, stable system, all poles must lie inside the unit circle:

\\[ \boxed{|z_p|<1} \\]

For a rational causal system, this condition applies to all its poles.

### **7.5 Connection between Laplace and Z-transforms**

This is a particularly important relationship.

For a continuous-time sampled signal:

\\[ z=e^{sT_s} \\]

Since:

\\[ s=\sigma+i\omega \\]

We get:

\\[ z=e^{(\sigma+i\omega)T_s} \\]

Therefore:

\\[ \boxed{ z=e^{\sigma T_s}e^{i\omega T_s} } \\]

This means:

- The left half of the \\(s\\)-plane maps inside the unit circle.
- The imaginary axis maps onto the unit circle.
- The right half of the \\(s\\)-plane maps outside the unit circle.

[z-transform slides](https://images.openai.com/static-rsc-4/1RcJXMF4BMk-FYKgv8gen5uflTVQoRCh2ifCTbJ-V1sOQKVsXXOtFzcbLrgvDddG0GBydT6A_ppMYkyjE-pXPPfemi0hESnk-yB4tbYXj2ZMKzvB4fcIQUumy4_NaOwnN_VYxlb6sFYd_LuW349Wa-pNCg14Tmd_NMPCErtL7uI?purpose=inline)

[cpjobling.github.io](https://cpjobling.github.io/EG-247-Resources/week8/z-transform.slides.html?utm_source=chatgpt.com)

This relationship is fundamental when converting continuous-time control systems into discrete-time digital controllers.

### **7.6 Applications of Z-transform**

- Digital filters.
- Digital control systems.
- Embedded signal processing.
- Audio processing.
- Digital communication.
- Discrete-time control.
- Recursive algorithms.
- Stability analysis.

For example, an IoT sensor node collecting temperature readings every second can use a digital low-pass filter to smooth noise before transmitting measurements.

The Z-transform provides the mathematical framework to analyse that filter.

## **8. Discrete Fourier Transform (DFT): Bringing Fourier analysis into computers**

We now have a mathematical method for analysing continuous-time signals.

But a computer stores finite samples, not continuous functions.

Suppose we have \\(N\\) samples:

\\[ x[0],x[1],x[2],\ldots,x[N-1] \\]

We need to determine their frequency components.

The Discrete Fourier Transform solves this problem.

### **8.1 DFT formula**

\\[ \boxed{ X[k]= \sum\_{n=0}^{N-1} x[n]e^{-i2\pi kn/N} } \\]

Where:

- \\(N\\) is the number of samples.
- \\(n\\) is the time-domain sample index.
- \\(k\\) is the frequency-bin index.
- \\(X[k]\\) is the complex frequency component.

The inverse DFT is:

\\[ \boxed{ x[n]= \frac{1}{N} \sum\_{k=0}^{N-1} X[k]e^{i2\pi kn/N} } \\]

### **8.2 Why does the DFT use complex exponentials?**

From Euler's formula:

\\[ e^{-i\theta}=\cos\theta-i\sin\theta \\]

Therefore:

\\[ X[k]= \sum\_{n=0}^{N-1} x[n] \left[ \cos\left(\frac{2\pi kn}{N}\right) -i\sin\left(\frac{2\pi kn}{N}\right) \right] \\]

The DFT measures the correlation of the input samples with different discrete-frequency sine and cosine components.

Each frequency bin corresponds to:

\\[ \boxed{ f_k=\frac{k f_s}{N} } \\]

Where \\(f_s\\) is the sampling frequency.

The frequency resolution is:

\\[ \boxed{ \Delta f=\frac{f_s}{N} } \\]

### **8.3 Numerical example**

Suppose a signal is sampled at:

\\[ f_s=1000\text{ Hz} \\]

And we collect:

\\[ N=1000 \\]

samples.

The frequency resolution becomes:

\\[ \Delta f=\frac{1000}{1000}=1\text{ Hz} \\]

The DFT can distinguish frequency bins spaced 1 Hz apart over its represented frequency range.

A component at 50 Hz corresponds to:

\\[ k=\frac{50\times1000}{1000}=50 \\]

Therefore, the 50 Hz component appears in frequency bin 50.

### **8.4 What are the limitations of DFT?**

The direct DFT requires approximately:

\\[ O(N^2) \\]

computations.

For a small number of samples, this is manageable.

But imagine processing millions of samples every second.

The computational cost becomes significant.

This led to the development and practical adoption of efficient Fourier algorithms.

## **9. Fast Fourier Transform (FFT): Making frequency analysis computationally practical**

### **9.1 What is the FFT?**

The FFT is not a new mathematical transform.

It is an efficient algorithm for calculating the Discrete Fourier Transform.

This distinction is important:

- DFT defines the mathematical operation.
- FFT defines an efficient way to calculate that operation.

The direct DFT requires:

\\[ O(N^2) \\]

operations.

A standard radix-2 FFT requires approximately:

\\[ \boxed{O(N\log_2N)} \\]

operations.

### **9.2 Historical development**

**James W. Cooley**

Developed the widely influential FFT algorithm with John Tukey.

[History of Information](https://images.openai.com/static-rsc-4/Hn9qsBI9QBOoVGd1r92rqHZAbrp-n4sTuiulbZ-omKVG8AVVmMhWJhXg5SiNpNd5sg8cocwuAj4IWdd2PDpuygDh7Pk5V4aP0KT_Iw3AT5fpvjqOueSvVf517GEmQtHpYQ9T417Dzo164ldDiHdczWm69Qeppw4kYbIlbKNv_aM?purpose=inline)

**John W. Tukey (1915–2000)**

American mathematician and statistician who co-developed the influential 1965 FFT algorithm.

In 1965, Cooley and Tukey published their famous paper, *An Algorithm for the Machine Calculation of Complex Fourier Series*.

However, the underlying computational idea was not entirely new. Carl Friedrich Gauss had developed an FFT-like method around 1805 while working on astronomical calculations.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://faculty.washington.edu\&sz=32)

faculty.washington.edu+1



### **9.3 How does the FFT reduce computation?**

Let's consider the DFT:

\\[ X[k]=\sum\_{n=0}^{N-1}x[n]W_N^{kn} \\]

Where:

\\[ W_N=e^{-i2\pi/N} \\]

The FFT uses the symmetry and periodicity of these complex exponential terms.

For simplicity, consider an input with an even number of samples.

Separate the samples into even and odd indices:

\\[ X[k]= \sum\_{m=0}^{N/2-1}x[2m]W_N^{2mk} + \sum\_{m=0}^{N/2-1}x[2m+1]W_N^{(2m+1)k} \\]

Since:

\\[ W_N^{2}=W\_{N/2} \\]

We can rewrite:

\\[ X[k]= \sum\_{m=0}^{N/2-1}x[2m]W\_{N/2}^{mk} + W_N^k \sum\_{m=0}^{N/2-1}x[2m+1]W\_{N/2}^{mk} \\]

Define:

\\[ E[k]= \sum\_{m=0}^{N/2-1}x[2m]W\_{N/2}^{mk} \\]

\\[ O[k]= \sum\_{m=0}^{N/2-1}x[2m+1]W\_{N/2}^{mk} \\]

Therefore:

\\[ \boxed{X[k]=E[k]+W_N^kO[k]} \\]

For the second half of the frequency bins:

\\[ \boxed{ X[k+N/2]=E[k]-W_N^kO[k] } \\]

This is the fundamental idea behind the radix-2 decimation-in-time FFT.

Instead of solving one large DFT, we solve smaller DFTs recursively and combine their results.

### **9.4 Butterfly operation**

The combination of two smaller frequency components is called a butterfly operation.

[Projects | Hunter Heidenreich](https://images.openai.com/static-rsc-4/dyxbZ3_ROCn-EuQTe7d8kARVV-WA7N-IjvfrnNhsJ0BztI1UQdmVN8BponNw9670QXJPQLt1PcAGSuSxPJ_0QPLgIU-p88mccd9qzbXbg-1_PPRwNaXXDjiCUiSNnT6xKLCEjR6sC2cwMxiQYELoj8xVPSjT08wXatinmlTmOr0?purpose=inline)

[hunterheidenreich.com](https://hunterheidenreich.com/projects/?utm_source=chatgpt.com)

The butterfly calculates:

\\[ A=E+WO \\]

\\[ B=E-WO \\]

Where \\(W\\) is the twiddle factor.

Each stage combines results from smaller stages.

For \\(N=1024\\):

\\[ \log_2(1024)=10 \\]

Therefore, a radix-2 FFT requires 10 computational stages.

The approximate complexity changes from:

\\[ N^2=1,048,576 \\]

to:

\\[ N\log_2N=10,240 \\]

This illustrates why FFT algorithms were so important for practical digital signal processing.

The exact number of arithmetic operations depends on the FFT implementation.

### **9.5 Where is FFT used?**

[FFT function on Rigol DHO804 - Page 1](https://images.openai.com/static-rsc-4/Ws0rYofGMNLdnC9J8IQyoLvJpyyUmWSvnWoOyFjpiuCPhCYrChNzSm95AJ1IDZ1i_K0_ZGLXDpqUXSQYT2A07pxIaQLeAs50GE7SgQaQk1x3TZaoxJuoNP_wS4RASdN4Qw6q-9J7o1-jqhVVVu6OlJW0DY-oXgg4maUswqIL4IE?purpose=inline)

[Physics vs Chemistry: High School Students' Dilemma in Onlin](https://images.openai.com/static-rsc-4/H5lZfs-x7sRCI1CxRogjwoNXSKnl7tro-P_qmyKlbROfduyui5cE7bRKu1WAZoinZJnfXWhQDM78-3QkjkzREt8px3uQ612Vwgx1d4NCRGYfdRAhdBnZj4WPXeFJbLiFqcxV5KNAWwfidbXJltSp-WX33k_11Ry3YYfju3JR4xQ?purpose=inline)

[RSA3408A Real-Time Spectrum Analyzers - Datasheet | Tektronix](https://images.openai.com/static-rsc-4/_IUMlRH7FrWbDNmzXZ4AzGN8WJoiouLlRXmLm60brNyCw6J9aNDkXUsJWJRyQpGMbpCPN18QoSvCkCmRGIUvhcufa9RlwdR1vq1Alf7bkQzV-PGWVs7Of41PckVtDoSRgcH3Z30pxgcOBL9KD2ObQxtwso3llJiCSOyMZa8SOFI?purpose=inline)

12

1. **Audio processing:** frequency spectrum, equalization, noise removal.
2. **Communication:** OFDM modulation and demodulation.
3. **Radar:** range and Doppler processing.
4. **Medical imaging:** MRI reconstruction.
5. **Vibration monitoring:** machinery fault detection.
6. **Image processing:** frequency-domain filtering.
7. **Scientific computing:** spectral analysis and numerical solutions.

One particularly important application is OFDM, used in technologies such as Wi-Fi and LTE.

OFDM uses the inverse FFT to generate multiple orthogonal subcarriers and the FFT to recover them at the receiver.

## **10. Wavelet transform: When frequency alone is not enough**

### **10.1 The limitation of Fourier analysis**

Fourier transform provides excellent frequency information.

But it has an important limitation: it does not directly tell us when a particular frequency occurred.

Consider two signals.

Signal A:

\- Contains a 50 Hz frequency throughout the entire recording.

Signal B:

- Contains 50 Hz for the first half.
- Contains 200 Hz for the second half.

Their overall frequency content can be similar, but their time-dependent behaviour is different.

The ordinary Fourier transform does not explicitly preserve the time at which each frequency occurs.

This is called the time-frequency localization problem.

It is particularly important for:

- Speech signals.
- ECG signals.
- Fault detection.
- Radar pulses.
- Seismic activity.
- Transient electrical signals.

### **10.2 Historical development of wavelets**

[Découvrir les membres d’IM’PACTES](https://images.openai.com/static-rsc-4/IVOuhYNsjjxgommtVHqzBoGBWGL50tbDD3hE7LDB20MeXbUMnjg32kF8xVPhU4ZJAxDY0cyxjB_RZLbBdsnre8HiPIv_XvEu3-DlIZSrqd7YTJfi9A_okurUH0R-0n7iB1co_-yikdi2r2aRX_YVSsFSLBkCweiqPUteSyAYwsc?purpose=inline)

**Jean Morlet**

French geophysicist who introduced important modern wavelet methods while analysing seismic signals in the early 1980s.

[Stéphane Mallat | CNRS](https://images.openai.com/static-rsc-4/fCt28858YRg6nJ1JmcOTu-zbsir9q4M1jptRqNpgct5Lc_FQwOmvzMSXWXrZpEwhhvpvP-vMDwCyO6ibYtDcL9QcSBvbb2BmNO9_QAPjZHlI4mcczc9TJXQTGUKEEvnql3YcPZ-Edn56jSE0C8Ob3xzE1ulP7zYdjVs9Cgw5djA?purpose=inline)

**Stéphane Mallat**

Developed the multiresolution analysis framework that helped establish the computational foundation of modern wavelet analysis.

Wavelet theory has older mathematical roots, particularly in Haar's work. However, modern wavelet analysis developed significantly through Morlet's work and the subsequent contributions of Ingrid Daubechies, Yves Meyer, Stéphane Mallat and others.

### **10.3 What is a wavelet?**

A wavelet is a small, localized oscillating function.

Unlike an infinitely extended sine wave, a wavelet is concentrated around a particular region of time.

The continuous wavelet transform is:

\\[ \boxed{ W(a,b)= \frac{1}{\sqrt{|a|}} \int\_{-\infty}^{\infty} x(t) \psi^\*\left(\frac{t-b}{a}\right)dt } \\]

Where:

- \\(x(t)\\) is the input signal.
- \\(\psi(t)\\) is the mother wavelet.
- \\(a\\) is the scale parameter.
- \\(b\\) is the translation parameter.
- \\(\psi^\*\\) is the complex conjugate.

Two operations are performed on the mother wavelet.

**Scaling:**

\\[ \psi_a(t)=\frac{1}{\sqrt{|a|}}\psi(t/a) \\]

Scaling changes the width of the wavelet.

- Small scale: compressed wavelet, representing higher-frequency behaviour.
- Large scale: expanded wavelet, representing lower-frequency behaviour.

**Translation:**

\\[ \psi\_{a,b}(t)= \frac{1}{\sqrt{|a|}} \psi\left(\frac{t-b}{a}\right) \\]

Translation moves the wavelet along the time axis.

Thus, the wavelet transform analyses a signal at different time positions and different scales.

### **10.4 Fourier transform versus wavelet transform**

[Lesson 7 — Frequency Spectra, Fourier Transforms, and the Fast Fourier Transform (FFT) | Learning SDR](https://images.openai.com/static-rsc-4/qK15bVrsCQTib2lZ1Huo7QlW5GX_g7qG7yNQfsCom_SFC665azMpCZkuTy87dHBntsl452zU6sO0iVVvFrN8OWZJ87gqNkU6OxjtzpAO8ZNujQMHcxwVno_YkG30Aul2ySmDJhn1zu2Ogi3OXsKPg3e0OZuEffC0Wka7CBWkqYg?purpose=inline)

**Fourier basis**

Sinusoidal functions extend across the entire analysis interval.

[The Power of the Continuous Wavelet Transform (CWT) in Machine Learning](https://images.openai.com/static-rsc-4/BA_6fVdg9IvbgaYW3idX2nsLNYeAUSz8r2mjXBQxqBnyOmKqoEVDlXOY-D1NmA0y11p9BI_WGKsAw5xgscY3BPBXJHoyush9hkty4giA5yEBFKRmsmFQzsdUp2ZzhQ6ra239p-uHZHd2rXRIoozrfvb2xbfID6QtnUYj1xAXTIg?purpose=inline)

**Wavelet basis**

Localized functions capture events at different positions and scales.

| Property                  | Fourier transform   | Wavelet transform     |
| ------------------------- | ------------------- | --------------------- |
| Frequency information     | Yes                 | Yes, through scale    |
| Time localization         | No, for ordinary FT | Yes                   |
| Basis                     | Sinusoids           | Localized wavelets    |
| Transient detection       | Limited             | Very useful           |
| Multi-resolution analysis | No, in ordinary FT  | Yes                   |
| Common applications       | Harmonic analysis   | Nonstationary signals |

### **10.5 Example: Haar wavelet**

The Haar wavelet is one of the simplest wavelets.

Its mother wavelet is:

\\[ \psi(t)= \begin{cases} 1,&0\leq t<1/2\\\ -1,&1/2\leq t<1\\\ 0,&\text{otherwise} \end{cases} \\]

[The Haar wavelet function. | Download Scientific Diagram](https://images.openai.com/static-rsc-4/gsJm6V4VjlvXfo9yWIjkWqLZcWC62RuHPn4WwuV5CR53gRLxNtfQjtWUo4T2j-MR8LOnwjUoY-SJh9zGFDYy9nAOdqjDyuHeAGAHLQBbzfQVZS7L-cFQIWv5S78FvJWYk2f5cA0RaimpywtLZxjA97cknlPaCWBRehKSTsFtHYo?purpose=inline)

[researchgate.net](https://www.researchgate.net/figure/The-Haar-wavelet-function_fig1_353663472?utm_source=chatgpt.com)

It has a positive half and a negative half.

This makes it useful for detecting sudden changes in a signal.

### **10.6 Discrete Wavelet Transform (DWT)**

The Discrete Wavelet Transform is commonly implemented using two filters:

1. Low-pass filter.
2. High-pass filter.

The low-pass filter extracts approximation coefficients, while the high-pass filter extracts detail coefficients.

After filtering, the signals are downsampled by two.

The resulting outputs are:

\\[ \boxed{ A_1[k]=\sum_n x[n]h[2k-n] } \\]

\\[ \boxed{ D_1[k]=\sum_n x[n]g[2k-n] } \\]

Where:

- \\(h[n]\\) is the low-pass analysis filter.
- \\(g[n]\\) is the high-pass analysis filter.
- \\(A_1[k]\\) contains approximation coefficients.
- \\(D_1[k]\\) contains detail coefficients.

The approximation coefficients can be decomposed again.

[Transforms · WaveletsExt.jl](https://images.openai.com/static-rsc-4/gLoXnlfzSuE3hE3vrvoecf_irSx-plsLPLL-WVhb0XVYbDFyDGSragF-jKfC_tgiDqhEOKGHmDQ2Gw55r9_OuzeBCfOUeTzL5WUJEceMAVS_44xtXGkNqkuHaFBc-KYJKXSpdJa2OqGQGZTKRGCZw2rHIOZ1VbMIuSZqPZDp3Es?purpose=inline)

[ucd4ids.github.io](https://ucd4ids.github.io/WaveletsExt.jl/stable/manual/transforms/?utm_source=chatgpt.com)

This creates a multilevel decomposition:

\\[ x[n]\rightarrow(A_1,D_1) \\]

\\[ A_1\rightarrow(A_2,D_2) \\]

\\[ A_2\rightarrow(A_3,D_3) \\]

And so on.

### **10.7 Why is multiresolution analysis important?**

Consider an accelerometer installed in a machine.

Most of the time, it records normal vibration.

Suddenly, a bearing develops a mechanical defect.

This defect might produce a short transient vibration.

A Fourier transform can identify the frequencies present in the complete recording, but it may not clearly identify when the abnormal event occurred.

A wavelet transform can identify localized high-frequency disturbances and their positions in time.

This is why wavelets are particularly useful for machinery fault detection, biomedical signal analysis, and nonstationary signals.

### **10.8 Applications of wavelets**

- ECG and EEG signal analysis.
- Image compression.
- Denoising.
- Seismic signal analysis.
- Mechanical fault detection.
- Transient detection.
- Biomedical image processing.
- Multiscale computer vision.

One notable application is JPEG 2000, which uses wavelet-based image coding.

## **11. Eigenvalues and eigenvectors: Understanding the mathematical modes of a system**

This topic is slightly different from the transforms discussed above.

Fourier, Laplace, Z and wavelet transforms are mathematical tools for representing or analysing signals.

Eigenvalues and eigenvectors belong to linear algebra. They provide a way to understand how a linear transformation acts on particular directions.

However, eigenvalue theory has a deep connection with Fourier analysis, differential equations, control systems and signal processing.

### **11.1 Historical background**

Eigenvalue theory emerged gradually from the development of algebra, determinants and differential equations in the eighteenth and nineteenth centuries.

Important contributors included:

- Joseph-Louis Lagrange.
- Augustin-Louis Cauchy.
- Carl Gustav Jacob Jacobi.
- Charles Hermite.
- Ferdinand Georg Frobenius.

The word *eigenvalue* comes from the German word *eigen*, meaning characteristic or intrinsic.

### **11.2 What is an eigenvector?**

Suppose we have a matrix:

\\[ A= \begin{bmatrix} 2&0\\\ 0&3 \end{bmatrix} \\]

And a vector:

\\[ v= \begin{bmatrix} 1\\\ 0 \end{bmatrix} \\]

Multiply:

\\[ Av= \begin{bmatrix} 2&0\\\ 0&3 \end{bmatrix} \begin{bmatrix} 1\\\ 0 \end{bmatrix} \\]

Therefore:

\\[ Av= \begin{bmatrix} 2\\\ 0 \end{bmatrix} \\]

Or:

\\[ Av=2v \\]

The vector has not changed its direction. Only its magnitude has changed.

This vector is called an eigenvector.

The number 2 is its eigenvalue.

The general equation is:

\\[ \boxed{Av=\lambda v} \\]

Where:

- \\(A\\) is a square matrix.
- \\(v\\) is a nonzero eigenvector.
- \\(\lambda\\) is the corresponding eigenvalue.

### **11.3 Geometric interpretation**

[Eigenvalues and Eigenvectors: How They Really Emerge | by Tomio Kobayashi | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/uihySU2aC_To__qCBWU1qJI55LRfePUUJnsaXh0pbzKYBUwAemoQfrBeekPt8bq95G7Kqq2UhEek4HrFvZNUbBOvy26kNHBIMos4iBEUUWDMX3KLpIhvvybzXSR28oO5W4vsfEDR-MZGmx4Nx4m3KBLwgZVeboAh-gPngwawQgQ?purpose=inline)

[medium.com](https://medium.com/%40tomkob99_89317/eigenvalues-and-eigenvectors-how-they-really-emerge-c8fc0978fe1f?utm_source=chatgpt.com)

Imagine a transformation that stretches and rotates a plane.

Most vectors change both their magnitude and direction.

However, certain special vectors remain along the same direction after transformation.

Those are eigenvectors.

The corresponding eigenvalues indicate the scaling factor.

- Positive eigenvalue: preserves direction.
- Negative eigenvalue: reverses direction.
- Magnitude greater than one: expands.
- Magnitude between zero and one: contracts.
- Zero eigenvalue: maps the eigenvector to zero.

### **11.4 Deriving eigenvalues**

Start with:

\\[ Av=\lambda v \\]

Move all terms to one side:

\\[ Av-\lambda v=0 \\]

Factor:

\\[ (A-\lambda I)v=0 \\]

For a nonzero solution \\(v\\) to exist, the matrix must be singular.

Therefore:

\\[ \boxed{ \det(A-\lambda I)=0 } \\]

This is called the characteristic equation.

### **11.5 Numerical example**

Consider:

\\[ A= \begin{bmatrix} 4&1\\\ 2&3 \end{bmatrix} \\]

The characteristic equation is:

\\[ \det(A-\lambda I)=0 \\]

Therefore:

\\[ \begin{vmatrix} 4-\lambda&1\\\ 2&3-\lambda \end{vmatrix}=0 \\]

Expand the determinant:

\\[ (4-\lambda)(3-\lambda)-2=0 \\]

\\[ 12-7\lambda+\lambda^2-2=0 \\]

Therefore:

\\[ \lambda^2-7\lambda+10=0 \\]

Factor:

\\[ (\lambda-5)(\lambda-2)=0 \\]

Thus:

\\[ \boxed{\lambda_1=5,\qquad\lambda_2=2} \\]

Now calculate the eigenvectors.

For \\(\lambda_1=5\\):

\\[ (A-5I)v=0 \\]

\\[ \begin{bmatrix} -1&1\\\ 2&-2 \end{bmatrix} \begin{bmatrix} v_1\\\v_2 \end{bmatrix}=0 \\]

Therefore:

\\[ -v_1+v_2=0 \\]

\\[ v_1=v_2 \\]

One eigenvector is:

\\[ \boxed{ v_1= \begin{bmatrix} 1\\\1 \end{bmatrix} } \\]

For \\(\lambda_2=2\\):

\\[ (A-2I)v=0 \\]

\\[ \begin{bmatrix} 2&1\\\ 2&1 \end{bmatrix} \begin{bmatrix} v_1\\\v_2 \end{bmatrix}=0 \\]

Therefore:

\\[ 2v_1+v_2=0 \\]

One eigenvector is:

\\[ \boxed{ v_2= \begin{bmatrix} 1\\\\-2 \end{bmatrix} } \\]

We have obtained two independent eigenvectors and their corresponding eigenvalues.

### **11.6 Why are eigenvalues important in engineering?**

The most important application is understanding the natural modes of a system.

Consider a mechanical vibration system:

\\[ M\ddot{x}+Kx=0 \\]

Where:

- \\(M\\) is the mass matrix.
- \\(K\\) is the stiffness matrix.
- \\(x\\) is the displacement vector.

Assume a solution of the form:

\\[ x(t)=ve^{i\omega t} \\]

Then:

\\[ \ddot{x}(t)=-\omega^2ve^{i\omega t} \\]

Substitute into the original equation:

\\[ -M\omega^2ve^{i\omega t} +Kve^{i\omega t}=0 \\]

Divide by the exponential:

\\[ (K-\omega^2M)v=0 \\]

Therefore:

\\[ \boxed{ Kv=\omega^2Mv } \\]

This is a generalized eigenvalue problem.

Its eigenvalues determine the squared natural frequencies:

\\[ \boxed{\lambda=\omega^2} \\]

Its eigenvectors determine the corresponding mode shapes.

This is fundamental in structural engineering, mechanical vibration, acoustics and aerospace engineering.

### **11.7 Connection between eigenvectors and Fourier analysis**

This is one of the most interesting connections in the entire subject.

Consider the second derivative operator:

\\[ \frac{d^2}{dt^2} \\]

Apply it to a complex exponential:

\\[ f(t)=e^{i\omega t} \\]

First derivative:

\\[ \frac{df}{dt}=i\omega e^{i\omega t} \\]

Second derivative:

\\[ \frac{d^2f}{dt^2} =(i\omega)^2e^{i\omega t} \\]

Therefore:

\\[ \boxed{ \frac{d^2}{dt^2}e^{i\omega t} =-\omega^2e^{i\omega t} } \\]

Look carefully at this equation.

The exponential function remains structurally unchanged after differentiation. It is simply multiplied by a scalar:

\\[ \text{Output}=-\omega^2\times\text{Input} \\]

This is an eigenvalue relationship.

Therefore:

- Eigenfunctions of differentiation operators include exponential functions.
- Fourier analysis uses complex exponentials as its basis functions.
- The Fourier transform represents signals in terms of these eigenfunctions.

This explains why Fourier methods are so effective in solving linear differential equations with constant coefficients.

For example, the Fourier transform of a derivative satisfies:

\\[ \boxed{ \mathcal{F}\\{x'(t)\\}=i\omega X(\omega) } \\]

And:

\\[ \boxed{ \mathcal{F}\\{x''(t)\\}=-\omega^2X(\omega) } \\]

A differential equation can therefore become an algebraic equation in the frequency domain.

### **11.8 Applications of eigenvalues and eigenvectors**

| Application            | Purpose                                 |
| ---------------------- | --------------------------------------- |
| Mechanical engineering | Natural frequencies and vibration modes |
| Electrical engineering | Stability of dynamic systems            |
| Control engineering    | State-space system analysis             |
| Computer vision        | Image and feature analysis              |
| Machine learning       | PCA and dimensionality reduction        |
| Communication          | MIMO channel analysis                   |
| Structural engineering | Buckling and modal analysis             |
| Signal processing      | Spectral decomposition                  |

A particularly important application in machine learning is Principal Component Analysis (PCA).

PCA uses eigenvectors of the covariance matrix to identify directions of maximum data variance.

This helps reduce the number of dimensions while retaining important information.

## **12. How are all these mathematical concepts connected?**

We can now bring everything together.

The mathematical development can be understood through four major ideas.

### **12.1 Idea 1: Represent complicated signals using simpler functions**

Euler's formula:

\\[ e^{i\theta}=\cos\theta+i\sin\theta \\]

provides a compact mathematical representation of oscillations.

Fourier series:

\\[ f(t)=\sum_n c_ne^{in\omega_0t} \\]

represents periodic signals using harmonic components.

Fourier transform:

\\[ X(\omega)=\int\_{-\infty}^{\infty}x(t)e^{-i\omega t}dt \\]

extends this representation to continuous frequency spectra.

### **12.2 Idea 2: Convert differential equations into algebraic equations**

Laplace transform:

\\[ F(s)=\int_0^\infty f(t)e^{-st}dt \\]

is particularly useful for continuous-time system dynamics and initial conditions.

Z-transform:

\\[ X(z)=\sum_nx[n]z^{-n} \\]

provides the corresponding framework for discrete-time systems.

### **12.3 Idea 3: Make the mathematics computationally practical**

DFT:

\\[ X[k]=\sum\_{n=0}^{N-1}x[n]e^{-i2\pi kn/N} \\]

provides a frequency-domain representation of finite digital signals.

FFT calculates the DFT efficiently.

Wavelets provide another representation that retains localized time-scale information.

### **12.4 Idea 4: Understand the intrinsic behaviour of systems**

Eigenvalue analysis:

\\[ Av=\lambda v \\]

identifies special directions or modes of a system.

It connects naturally with Fourier analysis, differential equations, vibration theory, control systems and machine learning.

## **13. Comprehensive comparison of the transforms**

This is the table worth remembering.

| Technique           | Input                      | Output / representation               | Main purpose                        |
| ------------------- | -------------------------- | ------------------------------------- | ----------------------------------- |
| Euler's formula     | Angle                      | Complex exponential                   | Represent oscillations              |
| Fourier series      | Periodic continuous signal | Discrete harmonics                    | Harmonic decomposition              |
| Fourier transform   | Continuous signal          | Continuous spectrum                   | Frequency analysis                  |
| Laplace transform   | Continuous-time function   | Complex \\(s\\)-domain                | Differential equations and dynamics |
| Z-transform         | Discrete-time sequence     | Complex \\(z\\)-domain                | Digital system analysis             |
| DFT                 | Finite discrete samples    | Finite frequency bins                 | Digital spectral analysis           |
| FFT                 | Finite discrete samples    | Same DFT result                       | Efficient computation               |
| CWT                 | Continuous signal          | Time-scale representation             | Time-frequency analysis             |
| DWT                 | Discrete samples           | Approximation and detail coefficients | Multiresolution analysis            |
| Eigenvalue analysis | Matrix or linear operator  | Eigenvalues and eigenvectors          | Natural modes and system properties |

## **14. A practical example: Which mathematical technique should you use?**

Consider an IoT-based machine monitoring system with an accelerometer, temperature sensor and vibration sensor.

The system continuously collects data and sends it to an embedded processor.

Different mathematical techniques solve different problems.

[buy LoRaWAN & NB-IOT devices, build IoT project](https://images.openai.com/static-rsc-4/xlCFshLRlquy30LthhJCPf_CnLsjwb1yPW9S5M24uZ8wIu46FWG1LRcLQn_t8NpmhBE93tyDC1jt0Ck91nAgpGce4aEJkpi39kSAcycURHl25m3GNAgwqdnpqSnmPF5rnJWKnhM1xfRre3jJt-v1PFJvfjyeBW4SJDSMvju9zj0?purpose=inline)

[market.thingpark.com](https://market.thingpark.com/advantech-predictive-maintenance-solution.html?utm_source=chatgpt.com)

| Problem                                            | Mathematical technique | Reason                        |
| -------------------------------------------------- | ---------------------- | ----------------------------- |
| Analyse periodic motor vibration                   | Fourier series         | Identify harmonics            |
| Identify vibration frequencies                     | Fourier transform      | Obtain frequency spectrum     |
| Analyse transient machine behaviour                | Wavelet transform      | Locate sudden disturbances    |
| Process sampled accelerometer data                 | DFT                    | Calculate discrete spectrum   |
| Perform spectral analysis on an embedded processor | FFT                    | Reduce computational cost     |
| Design a digital noise filter                      | Z-transform            | Analyse discrete-time filters |
| Model the continuous motor-control system          | Laplace transform      | Solve differential equations  |
| Determine motor mechanical resonance               | Eigenvalue analysis    | Identify natural frequencies  |
| Reduce sensor-data dimensions                      | PCA/eigenvectors       | Extract dominant features     |

This demonstrates why these techniques coexist. They are not competing mathematical methods; they address different aspects of the same engineering problem.

## **15. Important mathematical connections worth understanding**

There are some deeper connections that are particularly useful when moving from undergraduate mathematics to advanced engineering and research.

### **15.1 Fourier transform is a special case of the Laplace transform**

Recall:

\\[ \mathcal{L}\\{f(t)\\} = \int_0^\infty f(t)e^{-st}dt \\]

Substitute:

\\[ s=\sigma+i\omega \\]

We obtain:

\\[ F(s)= \int_0^\infty f(t)e^{-\sigma t}e^{-i\omega t}dt \\]

If:

\\[ \sigma=0 \\]

Then:

\\[ F(i\omega)= \int_0^\infty f(t)e^{-i\omega t}dt \\]

This resembles the Fourier transform of a causal signal.

For a general signal defined over the entire real axis, the corresponding bilateral Laplace transform is required:

\\[ F(s)=\int\_{-\infty}^{\infty}f(t)e^{-st}dt \\]

Setting \\(s=i\omega\\) gives the Fourier transform wherever the relevant integral converges.

Thus:

**The Fourier transform can be viewed as the Laplace transform evaluated along the imaginary axis, provided the region of convergence includes that axis.**

This is particularly useful for understanding frequency response and stability.

### **15.2 Z-transform is related to the Laplace transform through sampling**

Recall:

\\[ z=e^{sT_s} \\]

This equation connects continuous-time and discrete-time system analysis.

It is the mathematical basis for several continuous-to-discrete system transformations.

However, it is important to distinguish the mapping from a general numerical approximation: the mapping itself does not guarantee that every discretization method preserves system behaviour.

### **15.3 Fourier transform diagonalizes linear time-invariant systems**

This is a particularly important result.

For a continuous-time linear time-invariant system:

\\[ y(t)=x(t)\*h(t) \\]

Where \\(\*\\) represents convolution.

Taking the Fourier transform:

\\[ Y(\omega)=X(\omega)H(\omega) \\]

Therefore:

\\[ \boxed{ Y(\omega)=X(\omega)H(\omega) } \\]

A convolution operation in the time domain becomes multiplication in the frequency domain.

This is why Fourier analysis is extremely useful for filter design.

Instead of performing a complicated convolution, we can multiply the frequency-domain representations.

### **15.4 Eigenvalue decomposition and Fourier transform**

Consider a circulant matrix, which represents a special type of linear system where each row is a cyclic shift of the previous row.

The discrete Fourier basis vectors are eigenvectors of circulant matrices.

In matrix form:

\\[ \boxed{ C=F^{-1}\Lambda F } \\]

Where:

- \\(C\\) is a circulant matrix.
- \\(F\\) is the DFT matrix.
- \\(\Lambda\\) is a diagonal matrix containing eigenvalues.

This is a powerful connection between linear algebra and digital signal processing.

It explains why Fourier methods are so useful for convolution and filtering.

## **16. Further developments: Where does the mathematics lead?**

The mathematical concepts discussed above are foundations for several advanced areas.

[lydspektrograf – Store norske leksikon](https://images.openai.com/static-rsc-4/VXilE3fe5sC1vs93EQ5F3OPBkcGYMFKFuGwLgec7_AYhplh7uybqt0_dwaFUExqymNbt1fl-AaIKtkJ6D5WnCMJZq2PF_mITHXiXWL7jb6MhMM18ydO9VTSZgnCYWlzZe_V2xAgGbxVRte3-OQ5zi6VYg6SutwZOTmcX15xhPYs?purpose=inline)

**Short-Time Fourier Transform (STFT)**

Divides a signal into overlapping time windows and applies the Fourier transform to each window.

\\[ X(\tau,\omega)= \int x(t)w(t-\tau)e^{-i\omega t}dt \\]

Used in speech processing, music analysis and spectrogram generation.

[Time-Frequency Analysis: Wigner-Ville Distribution, Reduced Interference Distribution, and Other Methods](https://images.openai.com/static-rsc-4/d-Em-BLKe55bN8mlO6OQgBW3RfZV4rmsl-8LUOG-vboEzjyUi3_HLs-PpOMN7VxAGuikpAPMGJjZQ5bWzdCJDY4AW1jPrY7QBxlBlpv1ZULXHuO2wmsyAGbTcsERyQb45kf2XadB2pCUohiMIgRXTbDvQfM9Hj0FiM2mEOFk1gk?purpose=inline)

**Wigner–Ville Distribution**

Provides a time-frequency representation with high resolution, but can introduce cross-term interference.

Used in advanced radar, communication and nonstationary signal analysis.

[Empirical Mode Decomposition (EMD) | MetricGate](https://images.openai.com/static-rsc-4/_PB5R4V-sHfZv22Hlw10JKX-FJMIsCiK9fXksQqPx_aMlKeGQCHHzqdWgZTXQyB3Oc-wLn5V0ADump2ggoq0wQpn16UTPC4dyWg3JBmT59gYFa15LQZrs5AehJd5V3Vl4vVYnvdCbihpcb-VgJOes6LpuKYvl-PZD9gfp9nTYRk?purpose=inline)

**Hilbert–Huang Transform (HHT)**

Combines empirical mode decomposition and Hilbert spectral analysis.

Useful for nonlinear and nonstationary signals.

[Unmasking the Magic of PCA: A Journey into Eigenvalues and Eigenvectors | by Unicorn Day | Medium](https://images.openai.com/static-rsc-4/jnoF5Wy9KSKlG4-vx4v_OlMMrafOF-b05ZcYHGY-GbTh_zDvTc225EGjY6N-0iNlNMoIh_dU8ZxclwV-hXMVoJjrfeoqBsavkvDaSDj8gmq9sOwnyeHRKIyPWnDQdPOcn__cmewZMg309RnBqvCb7RX1S-bF7eldUYWiVorJP8k?purpose=inline)

**Principal Component Analysis (PCA)**

Uses eigenvalue decomposition or singular value decomposition to identify dominant directions in multidimensional data.

Used in machine learning, computer vision and feature extraction.

**Singular Value Decomposition (SVD)**

Decomposes a matrix into three matrices:

\\[ A=U\Sigma V^T \\]

Used in image compression, noise reduction, numerical methods and machine learning.

## **17. Suggested learning sequence**

If the objective is to understand these concepts mathematically rather than simply memorize their formulas, the following sequence is appropriate.

## **Stage 1: Mathematical foundations**

1. **Complex numbers**

   Complex plane, polar representation, magnitude, phase and complex arithmetic.
2. **Euler's formula**

   Taylor series, complex exponentials, rotations and phasors.
3. **Differential and integral calculus**

   Integration by parts, Taylor expansions, differential equations and partial derivatives.
4. **Linear algebra**

   Vectors, matrices, determinants, eigenvalues, eigenvectors and orthogonality.

## **Stage 2: Continuous-time signal analysis**

5. Fourier series and harmonic decomposition.
6. Fourier transform and inverse Fourier transform.
7. Laplace transform and inverse Laplace transform.
8. Transfer functions, poles, zeros and stability.

## **Stage 3: Digital signal processing**

9. Sampling theorem and aliasing.
10. Discrete-time signals and systems.
11. Discrete Fourier Transform.
12. FFT algorithms and butterfly operations.
13. Z-transform and digital filter design.

## **Stage 4: Advanced signal processing**

14. Short-Time Fourier Transform.
15. Continuous and Discrete Wavelet Transforms.
16. Multiresolution analysis.
17. Eigenvalue decomposition and SVD.
18. PCA and advanced signal-feature extraction.

## **18. Recommended practical experiments**

Understanding the mathematics becomes considerably easier when you implement each technique.

Python is particularly suitable because NumPy and SciPy provide implementations of most of these mathematical operations.

| Experiment                       | Python function / library     |
| -------------------------------- | ----------------------------- |
| Generate sine and cosine signals | `numpy.sin()`, `numpy.cos()`  |
| Plot complex exponential         | `numpy.exp()`                 |
| Calculate Fourier series         | Numerical integration / NumPy |
| Calculate Fourier transform      | `scipy.fft`                   |
| Calculate DFT                    | `numpy.fft.fft()`             |
| Calculate inverse DFT            | `numpy.fft.ifft()`            |
| Calculate Laplace transform      | `sympy.laplace_transform()`   |
| Calculate Z-transform            | Symbolic summation with SymPy |
| Design digital filters           | `scipy.signal`                |
| Calculate wavelet transform      | `PyWavelets`                  |
| Calculate eigenvalues            | `numpy.linalg.eig()`          |
| Calculate SVD                    | `numpy.linalg.svd()`          |
| Perform PCA                      | `sklearn.decomposition.PCA`   |

Some particularly useful experiments:

1. Generate a 50 Hz sine wave and a 100 Hz sine wave. Add them together and recover both frequencies using FFT.
2. Generate a square wave and reconstruct it using progressively more Fourier harmonics.
3. Simulate an RC circuit and compare its differential-equation solution with its Laplace-domain solution.
4. Sample an analogue signal and implement a digital low-pass filter using the Z-transform-derived difference equation.
5. Generate a signal containing a sudden frequency change and compare its FFT, STFT and wavelet representations.
6. Generate a mechanical mass-spring system and calculate its natural frequencies using eigenvalue decomposition.

## **19. Historical and mathematical references**

These are useful sources for studying the subject beyond introductory engineering textbooks.

1\. **Joseph Fourier – *The Analytical Theory of Heat* (1822).** Original foundational work on heat conduction and trigonometric series.

2\. **T. N. Narasimhan – Fourier's Heat Conduction Equation: History, Influence, and Connections.** A historical account of Fourier's contribution and its impact on mathematical physics.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://agupubs.onlinelibrary.wiley.com\&sz=32)

AGU Journals+1



3\. **NIST Digital Library of Mathematical Functions – Integral Transforms.** A mathematical reference for Fourier and Laplace transforms, definitions and properties. [NIST DLMF, Section 1.14](https://dlmf.nist.gov/1.14?utm_source=chatgpt.com).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://dlmf.nist.gov\&sz=32)

dlmf.nist.gov



4\. **Cooley and Tukey – An Algorithm for the Machine Calculation of Complex Fourier Series (1965).** The landmark paper on the modern FFT algorithm.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://faculty.washington.edu\&sz=32)

faculty.washington.edu



5\. **A History of Mathematics – Victor J. Katz.** Useful historical background on nineteenth-century mathematical analysis and the development of Fourier series. [Read the historical mathematics reference](https://www.math.mcgill.ca/darmon/courses/history/katz.pdf?utm_source=chatgpt.com#page=797).

6\. **University of Tennessee – Fourier Series: Fourier, Dirichlet, Poisson, Sturm and Liouville.** Historical context and the development of Fourier analysis. [Read the historical notes](https://web.math.utk.edu/~afreire/m400su06/Fourier%20series%20and%20transforms-history.pdf?utm_source=chatgpt.com#page=1).

## **20. Final conceptual understanding**

The most important thing to understand is that these mathematical techniques evolved to address different limitations in representing and analysing physical systems.

The progression can be summarized as:

**Euler's formula**

\\(e^{i\theta}=\cos\theta+i\sin\theta\\)

Mathematical representation of oscillations

**Fourier series**

\\(f(t)=\sum_n c_ne^{in\omega_0t}\\)

Decomposition of periodic signals

**Fourier transform**

\\(X(\omega)=\int x(t)e^{-i\omega t}dt\\)

Continuous frequency analysis

**Laplace transform**

\\(F(s)=\int_0^\infty f(t)e^{-st}dt\\)

Continuous-time dynamics

**Z-transform**

\\(X(z)=\sum_nx[n]z^{-n}\\)

Discrete-time dynamics

**DFT and FFT**

\\(X[k]=\sum_nx[n]e^{-i2\pi kn/N}\\)

Digital spectral analysis and efficient computation

**Wavelet transform**

Time-scale and multiresolution analysis

**Eigenvalue analysis**

\\(Av=\lambda v\\)

Intrinsic system modes and directions

The central idea is this:

- Euler gave us a powerful mathematical representation of oscillations.
- Fourier showed how complicated signals can be decomposed into simpler frequency components.
- Laplace extended integral-transform methods to system dynamics and initial-value problems.
- Z-transform provided the corresponding mathematical framework for discrete-time systems.
- DFT made frequency analysis possible for finite digital data.
- FFT made that computation efficient.
- Wavelets addressed the limitations of global frequency analysis for localized and nonstationary signals.
- Eigenvalue theory provides a way to understand the intrinsic modes of linear systems and connects directly with Fourier analysis.

Together, these concepts form much of the mathematical foundation of modern electronics, communication engineering, control systems, digital signal processing, scientific computing and machine learning.