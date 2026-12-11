# From Maxwell’s Equations to Antennas and Waveguides: A Complete Historical and Mathematical Article

The previous article traced how Euler’s formula led to Fourier, Laplace, z, FFT, and wavelets. This article follows a parallel chain in electromagnetics:

1. **Maxwell’s equations** (1860s) are the foundation.  
2. **The electromagnetic wave equation** follows directly from Maxwell’s equations.  
3. **Poynting’s theorem** (1884) expresses energy conservation and defines power flow.  
4. **Transmission line theory** (telegrapher’s equations) describes guided waves on circuits.  
5. **Waveguides** (Rayleigh 1897; rediscovered 1930s) are hollow pipes that guide waves above a cutoff frequency.  
6. **Antenna theory** explains how guided waves radiate into space; the **Friis equation** links transmitted and received power.

The historical line is not perfectly linear. Telegraphy preceded Maxwell, Poynting’s theorem came after Maxwell but before Hertz’s experimental confirmation, and waveguide theory was largely forgotten until microwave sources made it practical.

---

## 1. Maxwell’s Equations: The Foundation

James Clerk Maxwell formulated his electromagnetic field theory in the 1860s, most famously in “A Dynamical Theory of the Electromagnetic Field” (1864). His key innovation was the **displacement current**, which completed Ampère’s law and predicted self-sustaining electromagnetic waves. The modern vector form of Maxwell’s equations was later recast by Heaviside and Hertz.

### Differential form (time domain)

In SI units,

\[
\nabla \cdot \mathbf{D} = \rho,
\]

\[
\nabla \cdot \mathbf{B} = 0,
\]

\[
\nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t},
\]

\[
\nabla \times \mathbf{H} = \mathbf{J} + \frac{\partial \mathbf{D}}{\partial t}.
\]

The term \(\partial \mathbf{D}/\partial t\) is the displacement current. Without it, Ampère’s law would be inconsistent with charge conservation. Taking the divergence of \(\nabla \times \mathbf{H}\) gives

\[
0 = \nabla \cdot \mathbf{J} + \frac{\partial \rho}{\partial t},
\]

which is exactly the continuity equation.

### Constitutive relations

In linear media,

\[
\mathbf{D} = \epsilon \mathbf{E}, \qquad \mathbf{B} = \mu \mathbf{H}, \qquad \mathbf{J} = \sigma \mathbf{E}.
\]

In vacuum, \(\epsilon = \epsilon_0\), \(\mu = \mu_0\), and \(c = 1/\sqrt{\mu_0\epsilon_0}\).

---

## 2. The Electromagnetic Wave Equation

In free space with no charges or currents (\(\rho = 0\), \(\mathbf{J} = 0\)), Maxwell’s equations become

\[
\nabla \cdot \mathbf{E} = 0,\quad
\nabla \cdot \mathbf{B} = 0,
\]

\[
\nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t},\quad
\nabla \times \mathbf{B} = \mu_0\epsilon_0 \frac{\partial \mathbf{E}}{\partial t}.
\]

Take the curl of the \(\mathbf{E}\) equation:

\[
\nabla \times (\nabla \times \mathbf{E})
=
-\frac{\partial}{\partial t}(\nabla \times \mathbf{B}).
\]

Using the vector identity

\[
\nabla \times (\nabla \times \mathbf{E})
=
\nabla(\nabla \cdot \mathbf{E}) - \nabla^2 \mathbf{E},
\]

and \(\nabla \cdot \mathbf{E} = 0\), we obtain

\[
-\nabla^2 \mathbf{E}
=
-\mu_0\epsilon_0 \frac{\partial^2 \mathbf{E}}{\partial t^2}.
\]

Thus

\[
\nabla^2 \mathbf{E}
-
\frac{1}{c^2}\frac{\partial^2 \mathbf{E}}{\partial t^2}
=
0,
\]

where

\[
c = \frac{1}{\sqrt{\mu_0\epsilon_0}}.
\]

The same equation holds for \(\mathbf{B}\). The general one-dimensional solution is

\[
\mathbf{E}(z,t) = \mathbf{E}_0 f(z - ct) + \mathbf{E}_1 g(z + ct),
\]

representing forward and backward waves.

### Use cases

The wave equation underpins radio, radar, optics, microwave engineering, and wireless communications.

---

## 3. Poynting’s Theorem: Energy Flow

John Henry Poynting formulated his theorem in 1884. It is the electromagnetic energy conservation law.

### Derivation

Start with

\[
\nabla \times \mathbf{H} = \mathbf{J} + \frac{\partial \mathbf{D}}{\partial t},
\]

\[
\nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t}.
\]

Dot the first with \(\mathbf{E}\) and the second with \(\mathbf{H}\), then subtract:

\[
\mathbf{E} \cdot (\nabla \times \mathbf{H})
-
\mathbf{H} \cdot (\nabla \times \mathbf{E})
=
\mathbf{E} \cdot \mathbf{J}
+
\mathbf{E} \cdot \frac{\partial \mathbf{D}}{\partial t}
+
\mathbf{H} \cdot \frac{\partial \mathbf{B}}{\partial t}.
\]

Using

\[
\nabla \cdot (\mathbf{E} \times \mathbf{H})
=
\mathbf{H} \cdot (\nabla \times \mathbf{E})
-
\mathbf{E} \cdot (\nabla \times \mathbf{H}),
\]

we get

\[
-\nabla \cdot (\mathbf{E} \times \mathbf{H})
=
\mathbf{E} \cdot \mathbf{J}
+
\frac{\partial}{\partial t}
\left(
\frac{1}{2}\epsilon E^2
+
\frac{1}{2}\mu H^2
\right).
\]

Define the **Poynting vector**

\[
\boxed{\mathbf{S} = \mathbf{E} \times \mathbf{H}}
\quad (\text{W/m}^2),
\]

and the electromagnetic energy density

\[
u = \frac{1}{2}\epsilon E^2 + \frac{1}{2}\mu H^2.
\]

Then

\[
\frac{\partial u}{\partial t} + \nabla \cdot \mathbf{S}
=
-\mathbf{J} \cdot \mathbf{E}.
\]

The right-hand side is the power delivered to charges. Integrating over a volume \(V\),

\[
-\frac{d}{dt}\int_V u\,dV
=
\oint_{\partial V} \mathbf{S} \cdot d\mathbf{A}
+
\int_V \mathbf{J} \cdot \mathbf{E}\,dV.
\]

This states that the rate of decrease of stored electromagnetic energy equals the power flowing out through the surface plus the Ohmic losses inside.

### Time-average Poynting vector

For time-harmonic fields, the time-averaged power density is

\[
\langle \mathbf{S} \rangle
=
\frac{1}{2}\operatorname{Re}(\mathbf{E} \times \mathbf{H}^*).
\]

### Use cases

Poynting’s theorem is used in antenna power budgets, waveguide power handling, radar cross-section, and electromagnetic interference analysis.

---

## 4. Transmission Lines: The Telegrapher’s Equations

Telegraphy was in use before Maxwell’s equations were complete. The **telegrapher’s equations** describe voltage and current waves on a transmission line.

Model the line with per-unit-length parameters:

- \(R\): series resistance,
- \(L\): series inductance,
- \(G\): shunt conductance,
- \(C\): shunt capacitance.

### Derivation

Consider a short segment \(\Delta z\). Kirchhoff’s voltage law gives

\[
V(z+\Delta z,t) - V(z,t)
=
-R\Delta z\, I(z,t)
-
L\Delta z\, \frac{\partial I(z,t)}{\partial t}.
\]

Divide by \(\Delta z\) and let \(\Delta z \to 0\):

\[
\frac{\partial V}{\partial z}
=
-RI - L\frac{\partial I}{\partial t}.
\]

Similarly, Kirchhoff’s current law gives

\[
\frac{\partial I}{\partial z}
=
-GV - C\frac{\partial V}{\partial t}.
\]

These are the **telegrapher’s equations**.

### Wave equation

Differentiate the voltage equation with respect to \(z\) and substitute the current equation:

\[
\frac{\partial^2 V}{\partial z^2}
=
LC\frac{\partial^2 V}{\partial t^2}
+
(RC + GL)\frac{\partial V}{\partial t}
+
RG\,V.
\]

For a lossless line (\(R = G = 0\)),

\[
\frac{\partial^2 V}{\partial z^2}
=
LC\frac{\partial^2 V}{\partial t^2}.
\]

The wave propagates with speed

\[
v_p = \frac{1}{\sqrt{LC}}.
\]

The characteristic impedance is

\[
Z_0 = \sqrt{\frac{L}{C}}.
\]

### Use cases

Transmission line theory is used in PCB traces, coaxial cables, microstrip, power lines, and impedance matching.

---

## 5. Waveguides: Guiding Waves in Hollow Pipes

Lord Rayleigh published a theoretical analysis of electromagnetic wave propagation in conducting tubes in 1897, but the idea was largely forgotten. It was rediscovered independently by George C. Southworth at Bell Labs and Wilmer L. Barrow at MIT in the 1930s, culminating in public demonstrations in 1936. The advent of microwave sources such as the klystron and magnetron made waveguides practical.

### Rectangular waveguide modes

Consider a rectangular waveguide with width \(a\) and height \(b\), filled with a dielectric \((\epsilon,\mu)\). Assume propagation in the \(z\) direction:

\[
\mathbf{E}(x,y,z) = \mathbf{E}(x,y)e^{-j\beta z}.
\]

The transverse fields satisfy

\[
\left(
\frac{\partial^2}{\partial x^2}
+
\frac{\partial^2}{\partial y^2}
+
k_c^2
\right)
E_z(x,y) = 0,
\]

where

\[
k_c^2 = k^2 - \beta^2,
\qquad
k = \omega\sqrt{\mu\epsilon}.
\]

For **TE modes** (\(E_z = 0\), \(H_z \neq 0\)),

\[
H_z(x,y)
=
H_0 \cos\left(\frac{m\pi x}{a}\right)
\cos\left(\frac{n\pi y}{b}\right).
\]

The boundary conditions require

\[
k_c^2
=
\left(\frac{m\pi}{a}\right)^2
+
\left(\frac{n\pi}{b}\right)^2.
\]

The **cutoff frequency** is

\[
\boxed{
f_{c,mn}
=
\frac{1}{2\sqrt{\mu\epsilon}}
\sqrt{
\left(\frac{m}{a}\right)^2
+
\left(\frac{n}{b}\right)^2
}
}
\]

for both TE and TM modes.

The **dominant mode** is TE\(_{10}\) (\(m=1, n=0\)), with the lowest cutoff:

\[
f_{c,10} = \frac{1}{2a\sqrt{\mu\epsilon}}.
\]

Below cutoff, the wave is evanescent; above cutoff, it propagates with phase constant

\[
\beta = \sqrt{k^2 - k_c^2}.
\]

### Use cases

Waveguides are used in microwave links, radar feeds, satellite communications, and millimeter-wave systems.

---

## 6. Antennas: Radiating Waves into Space

An antenna converts guided waves into free-space radiation, and vice versa. The simplest radiator is the **infinitesimal dipole**, followed by the **half-wave dipole**.

### Half-wave dipole

For a thin dipole of length \(l = \lambda/2\) with a sinusoidal current distribution, the far-field electric field is

\[
E_\theta \propto
\frac{\cos\left(\frac{\pi}{2}\cos\theta\right)}{\sin\theta}.
\]

The radiation resistance is approximately

\[
R_{\text{rad}} \approx 73\,\Omega.
\]

The directivity is

\[
D = 1.64 \quad (\approx 2.15\text{ dBi}).
\]

These results come from integrating the radiated power density over the sphere.

### Antenna gain and effective area

The gain \(G(\theta,\phi)\) includes losses:

\[
G(\theta,\phi) = e_{\text{cd}} D(\theta,\phi),
\]

where \(e_{\text{cd}}\) is the radiation efficiency. The effective aperture \(A_e\) is related to gain by

\[
A_e = \frac{\lambda^2}{4\pi}G.
\]

### Friis transmission equation

The Friis equation relates received power \(P_R\) to transmitted power \(P_T\) for two antennas separated by a distance \(R\) in the far field:

\[
\boxed{
\frac{P_R}{P_T}
=
G_T G_R
\left(\frac{\lambda}{4\pi R}\right)^2
}
\]

where \(G_T\) and \(G_R\) are the gains of the transmitting and receiving antennas.

The derivation combines the power density radiated by the transmitting antenna,

\[
S = \frac{P_T G_T}{4\pi R^2},
\]

with the effective aperture of the receiving antenna,

\[
P_R = S A_{eR}
=
\frac{P_T G_T}{4\pi R^2}
\frac{\lambda^2 G_R}{4\pi}.
\]

Rearranging gives the Friis equation.

### Use cases

Antennas are used in every wireless system: cellular, Wi-Fi, satellite, radar, radio astronomy, and RFID.

---

## 7. How Everything Fits Together

The conceptual chain is:

\[
\text{Maxwell’s equations}
\rightarrow
\text{Wave equation}
\rightarrow
\text{Poynting theorem}
\rightarrow
\text{Transmission lines}
\rightarrow
\text{Waveguides}
\rightarrow
\text{Antennas}
\rightarrow
\text{Friis link budget}.
\]

A compact map:

| Concept | Core formula | Main idea | Typical use |
|---|---|---|---|
| Maxwell | \(\nabla \times \mathbf{H} = \mathbf{J} + \partial \mathbf{D}/\partial t\) | Fields, sources, displacement current | All electromagnetics |
| Wave equation | \(\nabla^2 \mathbf{E} - (1/c^2)\partial^2 \mathbf{E}/\partial t^2 = 0\) | Propagating waves | Radio, optics |
| Poynting | \(\mathbf{S} = \mathbf{E} \times \mathbf{H}\) | Power flux | Antenna/waveguide power |
| Telegrapher | \(\partial V/\partial z = -RI - L\partial I/\partial t\) | Guided waves on lines | Cables, PCB traces |
| Waveguide cutoff | \(f_c = \frac{1}{2\sqrt{\mu\epsilon}}\sqrt{(m/a)^2+(n/b)^2}\) | Modes above cutoff | Microwave plumbing |
| Dipole | \(R_{\text{rad}} \approx 73\,\Omega\), \(D = 1.64\) | Radiation resistance and directivity | Basic antenna design |
| Friis | \(P_R/P_T = G_T G_R(\lambda/4\pi R)^2\) | Link budget | Wireless system planning |

The deepest unifying statement is this: **Maxwell’s equations contain the wave equation, Poynting’s theorem explains where the energy goes, transmission lines and waveguides show how to guide the wave, and antennas show how to launch and receive it.** The same field theory that predicted light in the 1860s became the engineering basis for radio, radar, microwave communications, and modern wireless systems.