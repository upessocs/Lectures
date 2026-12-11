# **From Maxwell's Equations to Electromagnetic Waves, Antennas and Waveguides: A Historical and Mathematical Journey**

## **1. Introduction: How did electromagnetic field theory lead to antennas and waveguides?**

Electromagnetic Field Theory (EMFT) is one of the fundamental subjects connecting mathematics, physics and electrical engineering.

It explains how electric and magnetic fields are generated, how they interact, how electromagnetic energy propagates through space, and how that energy can be guided, transmitted, received and controlled.

Many technologies that we use today are direct applications of electromagnetic field theory:

- Radio and television broadcasting.
- Mobile communication (4G, 5G and emerging 6G).
- Wi-Fi and Bluetooth.
- Radar and satellite communication.
- Microwave ovens.
- Optical fibre communication.
- Medical imaging.
- Antennas and phased arrays.
- Microwave circuits and waveguides.
- Electromagnetic compatibility and shielding.

But these technologies did not emerge independently. They developed through a sequence of scientific discoveries.

The central question was:

**How are electricity and magnetism related, and how can electromagnetic energy travel from one location to another without a physical electrical connection?**

Understanding the answer requires following the development of electromagnetic theory from electrostatics and magnetostatics to Maxwell's equations, electromagnetic waves, transmission lines, antennas and waveguides.

We will develop the concepts in that historical order, including the mathematical derivations, physical interpretations, important formulas and engineering applications.

## **2. Historical evolution of electromagnetic theory**

Before studying Maxwell's equations, it is important to understand the scientific discoveries that led to them.

[Charles-Augustin de Coulomb Facts For Kids | DIY.org](https://images.openai.com/static-rsc-4/AaowWxYAqX4XzPdkLfv4MzCMMrDMhC-pTxJWuDwSceeZNhQcKV7VN4LDEIqkclLDNZgVASpsDKba_EmrH6IUFaOAVtQhiLlCwrmWsAo6_iLkEYvVtcs4A3BgLO87j6Va2Zk7xf62C_ycvs9XWEkTgHVCMi7mvuornWKtL6pFMhE?purpose=inline)

**1785 – Charles-Augustin de Coulomb**

Established the inverse-square law describing the electrostatic force between electric charges.

[File:C.A. Jensen - Portrait of the Physicist Hans Christian Ørsted - KMS8176 - Statens Museum for Kunst.jpg - Wikimedia Commons](https://images.openai.com/static-rsc-4/jnkpAdz4MFgSW3og_2LZ-fOhWILNjxTJuNj43VZHsRlFBGCYmkbiPzWT4tRCk-nkc-sE9yNmwARxDkxsnKbycU-tyPJQgvNyLCjYDphWXBGt3sccKYjacbihmvFPqqR0j_pFob8KpZkPCY6j7OujVAuGu4CXyIaqfD5Btj4myxg?purpose=inline)

**1820 – Hans Christian Ørsted**

Discovered that an electric current produces a magnetic effect, demonstrating a relationship between electricity and magnetism.

[Ampere: History | NIST](https://images.openai.com/static-rsc-4/bK8Mq8hS37Or8NeMxIPf64iVK130JsetHIvAI5nKAIrA7LtFJsgOTtUO4xCum1QiqwWG3dw_BQY-XGfI_rZ6W8_lpf55EfKaE3AB-kuhHyqJVNALASaRPgIdx6b2R9p8FxMVz86hH0r99aul8fdOssd7lqKb7bX8vfxBn8UG1_w?purpose=inline)

**1820–1826 – André-Marie Ampère**

Developed mathematical relationships describing magnetic effects produced by electric currents.

[Category:Michael Faraday - Wikimedia Commons](https://images.openai.com/static-rsc-4/UxwJDzYTkp39GjE0kgbtSLjMT6RBi4zWGQ3IUiMFAg5gzDeol0BJEi9lTZT7on-r8M_mkobup8oJrEVh17R_PImiB6542_VIQi67FY_gW1wwGPngjRYp7VSBYd1GYpe8-KtC_jyadWU0HvGX9VDtLRK4x0zIorw3kCh8QqQaOYo?purpose=inline)

**1831 – Michael Faraday**

Discovered electromagnetic induction and introduced the physical concept of electromagnetic field lines.

[Porträt von JAMES CLERK MAXWELL, schottischer Physiker](https://images.openai.com/static-rsc-4/SrBBylebbyGOZZc9Hze55a0BfV7pak8wQ07R3hcWRErzcYG4fETkBOk8SjmTtCU3P0SUaypsHnMM_90EWvFQgnyyqxYHQNFfHOD85kpVq7kkdQQcfoE_u2ddG31zwlm9zr1-YPazqW1HTiULkCEU9TmJJDvUMedOPbfgLvufFJ8?purpose=inline)

**1861–1865 – James Clerk Maxwell**

Developed the mathematical theory unifying electricity, magnetism and light.

[В 1888 году Генрих Герц экспериментально подтвердил электромагнитную теорию света Джеймса Максвелла | Технологии связи](https://images.openai.com/static-rsc-4/KD2lr4HhWL8Oz5MQxk10FzQ_QNhgfDGALtDQVcR_oJtEmo0i2iQvna4DbJ655CoM_Wok0VhaoqyMz-4yopwf7RsENR_vcvO1zydgkB-O4kPjflk1vxN_XoLBwZ8Zmts3PQKleRsoNl8-1b8qsAdebfKktnGiv0heFRAFNlUaZ-8?purpose=inline)

**1886–1889 – Heinrich Hertz**

Experimentally demonstrated electromagnetic waves and their propagation and reflection.

[File:Marconi 1909.jpg - Wikimedia Commons](https://images.openai.com/static-rsc-4/oqKPauVcAAYQRV5Cbu6QVvPS02-y15GbfTU1LiIa1rQcNQ5F9z3c3Oqg9s7yBTk5PTi1GiGX74yotD9OBL-vS3LK4oRbfNANh9dwqX-XTP7ZKBQMRlesPYGzpDLRahB1FIdKZtfrvVmNUtXG5juyGFEnBhY8H39x2nrYvhphxic?purpose=inline)

**1890s–1901 – Guglielmo Marconi**

Developed practical wireless telegraphy systems and demonstrated long-distance radio communication.

[Oliver Heaviside: The Self-taught Pioneer of Electromagnetism and Vector Calculus - News](https://images.openai.com/static-rsc-4/5gDYn29zlCFqa7mS7DxJ4Izxx5J-cX7nebG0RZGi-SGl53kORlBXqH9D-CARIFdSUBz8yfaubAibvfSlfiO7I27HaGgeDTgbvYYBhuLHTXx4S4gv16iAD5WCjpVcYyDabWuQVBESXvou-eev-J2Rd627uZWPJIXZqEeR6L1uGfM?purpose=inline)

**Late nineteenth century – Oliver Heaviside**

Reformulated electromagnetic equations into the modern vector form and made important contributions to transmission-line theory.

**1930s – George C. Southworth**

Advanced practical hollow-pipe waveguide technology for microwave transmission.

The major historical transition was:

\\[ \boxed{ \text{Electricity and Magnetism} \rightarrow \text{Electromagnetic Fields} \rightarrow \text{Electromagnetic Waves} \rightarrow \text{Wireless Communication} } \\]

Let's understand the mathematical foundations behind this development.

## **3. Electric charge and Coulomb's law: The beginning of electrostatics**

### **3.1 What is electric charge?**

Electric charge is a fundamental property of matter responsible for electromagnetic interactions.

There are two types of electric charge:

- Positive charge.
- Negative charge.

Like charges repel each other, while unlike charges attract each other.

The SI unit of electric charge is the coulomb (C).

The elementary charge is:

\\[ e=1.602176634\times10^{-19}\ C \\]

A proton carries \\(+e\\), while an electron carries \\(-e\\).

### **3.2 Coulomb's law (1785)**

[Charles Augustin de COULOMB (1736 - 1806) | LEIFIphysik](https://images.openai.com/static-rsc-4/kg4i1Re1RIfvLGKvhl470GScYKhjZR64qyePjWJkt-mgjjjT3rKMX95388RHorFP8snNllxWPNVxQknrspeuLUVomvEU2BosDp6obs77NAKqn1fRPZMHT7ZDhJ6URFEKduSXgGTkxC0OBUrFPl2cmMEH65CR83C_bnajxYDZKg8?purpose=inline)

**Charles-Augustin de Coulomb (1736–1806)**

Established the quantitative relationship between electric charge and electrostatic force.

Consider two point charges \\(q_1\\) and \\(q_2\\), separated by a distance \\(r\\).

The electrostatic force is:

\\[ \boxed{ F=\frac{1}{4\pi\epsilon} \frac{|q_1q_2|}{r^2} } \\]

For vacuum:

\\[ \epsilon=\epsilon_0 \\]

Where:

\\[ \epsilon_0=8.854\times10^{-12}\ F/m \\]

Therefore:

\\[ F=\frac{1}{4\pi\epsilon_0} \frac{|q_1q_2|}{r^2} \\]

The proportionality constant is approximately:

\\[ \frac{1}{4\pi\epsilon_0} =8.99\times10^9 \\]

### **3.3 Why is Coulomb's law important?**

It tells us how electric charges interact, but it also motivates a more useful concept: the electric field.

Instead of calculating the force between every possible pair of charges, we can describe the influence of a charge at every point in space.

The electric field is defined as:

\\[ \boxed{ \vec E=\frac{\vec F}{q} } \\]

Therefore, for a point charge \\(Q\\):

\\[ \boxed{ \vec E= \frac{1}{4\pi\epsilon_0} \frac{Q}{r^2}\hat r } \\]

The electric field is measured in:

\\[ N/C \quad \text{or} \quad V/m \\]

[Effects of electric fields - Student Academic Success](https://images.openai.com/static-rsc-4/mHSXc-y4sygufFKjKB0FRoKZoBUOIDnDyjeSIPiULyGvOUXE3IREcvlUjpCZcPpb464kr-Xof1v52JqOcarUBT4DMMyUwyrQzgF38sBedfuIIohAyygk31QvMV8xeOvJW_qo_KeOLou9gEBSjtlvXnYSHfNIisZefJy1n9MzXjM?purpose=inline)

[monash.edu](https://www.monash.edu/student-academic-success/physics/effects-of-fields/effects-of-electric-fields?utm_source=chatgpt.com)

**Physical interpretation:** A charge creates an electric field in the surrounding space. Another charge placed in that field experiences a force.

This field-based description is the foundation of electromagnetic field theory.

## **4. Electric flux and Gauss's law**

### **4.1 What is electric flux?**

Imagine placing a charged object inside a closed spherical surface.

Electric field lines pass through the surface.

Electric flux measures the total electric field passing through a surface.

For a uniform electric field:

\\[ \Phi_E=EA\cos\theta \\]

For a nonuniform field:

\\[ \boxed{ \Phi_E=\oint_S\vec E\cdot d\vec A } \\]

Where:

- \\(\vec E\\) is the electric field.
- \\(d\vec A\\) is the differential surface-area vector.
- \\(S\\) is the closed surface.

### **4.2 Gauss's law**

Gauss's law states that the total electric flux through a closed surface is proportional to the enclosed charge.

\\[ \boxed{ \oint_S\vec E\cdot d\vec A = \frac{Q\_{\text{enclosed}}}{\epsilon_0} } \\]

In differential form:

\\[ \boxed{ \nabla\cdot\vec E=\frac{\rho}{\epsilon_0} } \\]

Where \\(\rho\\) is volume charge density.

The divergence operator measures how much a vector field spreads outward from a point.

Thus, Gauss's law tells us that electric charges are sources or sinks of electric fields.

### **4.3 Derivation for a point charge**

Consider a point charge \\(Q\\) at the centre of a sphere of radius \\(r\\).

By symmetry, the electric field has constant magnitude over the spherical surface and points radially outward.

Therefore:

\\[ \oint_S\vec E\cdot d\vec A = E\oint_SdA \\]

Since the surface area of a sphere is:

\\[ A=4\pi r^2 \\]

We obtain:

\\[ E(4\pi r^2)=\frac{Q}{\epsilon_0} \\]

Therefore:

\\[ \boxed{ E=\frac{Q}{4\pi\epsilon_0r^2} } \\]

This reproduces Coulomb's law.

### **4.4 Engineering applications**

- Capacitor design.
- Electrostatic shielding.
- High-voltage engineering.
- Dielectric material analysis.
- Electric-field distribution.
- Insulation design.

## **5. Electric potential and the relationship between electric field and voltage**

Electric field describes force per unit charge. But electrical engineering frequently works with voltage.

What is the mathematical connection?

The potential difference between two points is the negative line integral of the electric field:

\\[ \boxed{ V_B-V_A= -\int_A^B\vec E\cdot d\vec l } \\]

For an electrostatic field:

\\[ \boxed{ \vec E=-\nabla V } \\]

This equation is extremely important.

It means that the electric field points in the direction of decreasing electric potential.

### **5.1 Example: Electric potential of a point charge**

For a point charge:

\\[ E=\frac{Q}{4\pi\epsilon_0r^2} \\]

Assuming zero potential at infinity:

\\[ V(r)=-\int\_\infty^r E\\,dr \\]

Therefore:

\\[ V(r)= -\int\_\infty^r \frac{Q}{4\pi\epsilon_0r^2}\\,dr \\]

Solving:

\\[ \boxed{ V(r)=\frac{Q}{4\pi\epsilon_0r} } \\]

Notice the difference:

\\[ E\propto\frac{1}{r^2} \\]

\\[ V\propto\frac{1}{r} \\]

### **5.2 Why is this useful?**

Voltage is a scalar quantity, while electric field is a vector quantity.

For many electrostatic problems, solving for potential first is easier than solving directly for the electric field.

Once potential is known:

\\[ \vec E=-\nabla V \\]

This is widely used in capacitor modelling, semiconductor devices, electrostatic simulation and numerical field analysis.

## **6. Capacitance and dielectric materials**

A capacitor stores energy in an electric field.

For a parallel-plate capacitor:

\\[ \boxed{ C=\frac{\epsilon A}{d} } \\]

Where:

- \\(C\\) is capacitance.
- \\(\epsilon\\) is permittivity.
- \\(A\\) is plate area.
- \\(d\\) is plate separation.

The electric field between ideal parallel plates is:

\\[ E=\frac{V}{d} \\]

The electric flux density is:

\\[ \boxed{ \vec D=\epsilon\vec E } \\]

For a linear, isotropic dielectric:

\\[ \epsilon=\epsilon_0\epsilon_r \\]

Where \\(\epsilon_r\\) is relative permittivity.

The electric energy stored is:

\\[ \boxed{ W_E=\frac12CV^2 } \\]

In field form:

\\[ \boxed{ W_E=\frac12\int_V\vec E\cdot\vec D\\,dv } \\]

This establishes an important concept:

**Electromagnetic fields store and transport energy. They are not merely mathematical abstractions.**

## **7. Magnetism: From electric current to magnetic fields**

### **7.1 Ørsted's discovery**

[Portræt af naturvidenskabsmanden H.C. Ørsted, 1832 – 1833, C.A. Jensen | SMK Open](https://images.openai.com/static-rsc-4/qL2kWQY0uqb-eD5pmLIZh6UlzXP69ycbOYO01EgL4Ji4ixeDcPriuaxW_VH8ayFNj-cA-xYWIBKiGG_GKnyAN_ej6z8aFtSQ_hYz_VLutw3jvAeCsFodywzC2Q-O9OTm5Cjo_o86q0eOPpRfBJzId6CHX_fSk0BEPQg6CUJA75M?purpose=inline)

**Hans Christian Ørsted (1777–1851)**

In 1820, he observed that a compass needle deflected when placed near a current-carrying conductor.

This demonstrated that electric current produces a magnetic field.

It established an important connection:

\\[ \boxed{ \text{Electric current}\rightarrow\text{Magnetic field} } \\]

### **7.2 Magnetic field around a straight conductor**

Consider a long straight wire carrying current \\(I\\).

Using Ampère's circuital law:

\\[ \oint_C\vec H\cdot d\vec l=I\_{\text{enclosed}} \\]

For a circular path of radius \\(r\\), symmetry gives:

\\[ H(2\pi r)=I \\]

Therefore:

\\[ \boxed{ H=\frac{I}{2\pi r} } \\]

Magnetic flux density is:

\\[ \boxed{ B=\mu H } \\]

Thus:

\\[ \boxed{ B=\frac{\mu I}{2\pi r} } \\]

Where \\(\mu\\) is magnetic permeability.

In vacuum:

\\[ \mu=\mu_0 \\]

\\[ \mu_0\approx4\pi\times10^{-7}\ H/m \\]

[What is magnetism? Facts about magnetic fields and magnetic force | Live Science](https://images.openai.com/static-rsc-4/4HlL7nkYGS0Wpta-_Qg6Nq1n3XwYkuccd6KEvpG1Jqp-7OAbB5SuAzVMF1v7lkswriko3KB5NXVU7AucDUM53MEXCMElP-Aj2qIm-YXL8mQCAiB55lKUVoQ6jxJvZCHQb7gyLX0IiJkOJGZC_L3yVHlQoPSC-CEV1Uz1k-gS22M?purpose=inline)

[livescience.com](https://www.livescience.com/38059-magnetism.html?utm_source=chatgpt.com)

### **7.3 Biot–Savart law**

Ampère's law is convenient for highly symmetric current distributions.

For more general current configurations, the Biot–Savart law is useful.

\\[ \boxed{ d\vec B= \frac{\mu_0}{4\pi} \frac{I\\,d\vec l\times\hat r}{r^2} } \\]

Integrating over the complete conductor:

\\[ \vec B= \frac{\mu_0 I}{4\pi} \int \frac{d\vec l\times\hat r}{r^2} \\]

Applications include:

- Magnetic fields produced by coils.
- Inductors.
- Motors.
- Electromagnets.
- Magnetic sensors.
- Magnetic field simulation.

## **8. Faraday's law: The discovery that connected changing magnetic fields with electricity**

### **8.1 Michael Faraday's experiment**

[Michael Faraday (1791-1867). /Nenglish Chemist And Physicist. Oil On Canvas, 1842, By Thomas Phillips. Poster Print by Granger Collection - Item # VARGRC0020469 - Posterazzi](https://images.openai.com/static-rsc-4/w_x2FecmorqPu8PkTrMRbPeEAcFB-4LF_-WeNMUO1udL5pOYpASeq_D-z39i9tYQzWFFkZNqgOszdk5f3Xq100dNDpXCSnvw_ACnBCwz6NtHwFqFuW3XtU5LHmqq7dmF7Ed6F32sKX1PHSUXAZnYtF6VkVPYE6pjO_gC49PDU8c?purpose=inline)

**Michael Faraday (1791–1867)**

Discovered electromagnetic induction in 1831. He demonstrated that a changing magnetic field can produce an electromotive force.

Consider a coil connected to a galvanometer.

When a magnet moves towards the coil, the galvanometer shows a current.

When the magnet stops, the induced current disappears.

When the magnet moves away, the direction of induced current reverses.

This demonstrates that a changing magnetic flux induces voltage.

### **8.2 Magnetic flux**

Magnetic flux through a surface is:

\\[ \boxed{ \Phi_B=\int_S\vec B\cdot d\vec A } \\]

For a uniform field:

\\[ \Phi_B=BA\cos\theta \\]

Where:

- \\(B\\) is magnetic flux density.
- \\(A\\) is the area.
- \\(\theta\\) is the angle between the magnetic field and surface normal.

### **8.3 Faraday's law of electromagnetic induction**

For a coil with \\(N\\) turns:

\\[ \boxed{ V\_{\text{induced}}=-N\frac{d\Phi_B}{dt} } \\]

The negative sign represents Lenz's law.

Lenz's law states that the induced current acts in a direction that opposes the change in magnetic flux that produced it.

In integral form:

\\[ \boxed{ \oint_C\vec E\cdot d\vec l = -\frac{d}{dt} \int_S\vec B\cdot d\vec A } \\]

In differential form:

\\[ \boxed{ \nabla\times\vec E = -\frac{\partial\vec B}{\partial t} } \\]

This is a major transition in electromagnetic theory.

Previously, we considered electrostatic fields.

Now we understand that a changing magnetic field can create an electric field, even in a region without a conducting wire.

### **8.4 Applications**

- Electrical generators.
- Transformers.
- Induction motors.
- Induction heating.
- Wireless charging.
- Inductive sensors.
- Metal detectors.

This discovery is one of the foundations of electrical power generation.

## **9. Maxwell's contribution: Unifying electricity and magnetism**

We have now established four important observations:

1. Electric charges produce electric fields.
2. Electric currents produce magnetic fields.
3. Electric fields can be associated with electric charges.
4. Changing magnetic fields produce electric fields.

But there was an important missing piece.

### **9.1 The capacitor problem: Why did Maxwell need another equation?**

Consider a capacitor being charged through a wire.

Current flows through the wire, but no conduction current passes through the insulating gap between the capacitor plates.

However, the magnetic field around the wire must remain consistent regardless of which surface we use to calculate it.

Ampère's original law was:

\\[ \oint_C\vec H\cdot d\vec l=I\_{\text{enclosed}} \\]

This works for a steady current, but creates a problem for a charging capacitor.

[馬克士威方程組與位移電流：從散度矛盾到電磁波 — 優物理](https://images.openai.com/static-rsc-4/k1ytjqmtdgblgCD87XzVxY7KMnGB_zwVriOF4Pj3O5yOe18T052LZoUd4cDOjbXNr2037K0yEhohGqQ0xPaH7-PpNyQbOP8wZ9jvWkZnaMRZ162trjD4vii6v2Sp1DT_u8V0OX9nnCpCG1uUbd1tetR1wiT1oOKVuRRbYJ6ckic?purpose=inline)

[uedu.tw](https://uedu.tw/physics/a/maxwell-equations?utm_source=chatgpt.com)

Maxwell recognized that the changing electric field between the capacitor plates must also contribute to the magnetic field.

He introduced the concept of displacement current.

### **9.2 Displacement current**

Electric flux density is:

\\[ \vec D=\epsilon\vec E \\]

The displacement current density is:

\\[ \boxed{ \vec J_d=\frac{\partial\vec D}{\partial t} } \\]

For a surface:

\\[ \boxed{ I_d=\frac{d}{dt}\int_S\vec D\cdot d\vec A } \\]

For a linear dielectric with constant permittivity:

\\[ I_d=\epsilon\frac{d\Phi_E}{dt} \\]

The modified Ampère's law becomes:

\\[ \boxed{ \oint_C\vec H\cdot d\vec l = I_c+ \frac{d}{dt}\int_S\vec D\cdot d\vec A } \\]

In differential form:

\\[ \boxed{ \nabla\times\vec H = \vec J+\frac{\partial\vec D}{\partial t} } \\]

This is the Ampère–Maxwell law.

The important physical insight is:

**A changing electric field can generate a magnetic field, just as a changing magnetic field can generate an electric field.**

This symmetry made the mathematical description of electromagnetic waves possible.

## **10. Maxwell's four equations**

[James Clerk Maxwell iPhone Case by Science Photo Library - Science Photo Gallery](https://images.openai.com/static-rsc-4/gn1Y09jK2svhZbfo_e0MRNSeUpeuC9GjVjgLaHDU_TUDPNGxaEhZYa74Mr-MrFMdu6hwNIh_haG-lBBAVGSNUN5y4kA8N7zRbm8hKUqxpQ7vujyQDF0yITMsPQ6jjLrfbKjk98t9dGbLr6WSyYfSs-GBK-7NfcIxVoRG9BMHuCk?purpose=inline)

**James Clerk Maxwell (1831–1879)**

Maxwell unified the mathematical descriptions of electricity and magnetism. His theory predicted electromagnetic waves and showed that their speed in vacuum corresponds to the speed of light.

Maxwell's equations are the foundation of classical electromagnetic field theory.

They can be expressed in integral and differential forms.

### **10.1 Gauss's law for electricity**

Integral form:

\\[ \boxed{ \oint_S\vec D\cdot d\vec A=Q\_{\text{enclosed}} } \\]

Differential form:

\\[ \boxed{ \nabla\cdot\vec D=\rho_v } \\]

Meaning: electric charges are sources of electric flux.

### **10.2 Gauss's law for magnetism**

Integral form:

\\[ \boxed{ \oint_S\vec B\cdot d\vec A=0 } \\]

Differential form:

\\[ \boxed{ \nabla\cdot\vec B=0 } \\]

Meaning: isolated magnetic monopoles have not been observed in classical electromagnetism. Magnetic field lines form closed loops.

### **10.3 Faraday's law**

Integral form:

\\[ \boxed{ \oint_C\vec E\cdot d\vec l = -\frac{d}{dt}\int_S\vec B\cdot d\vec A } \\]

Differential form:

\\[ \boxed{ \nabla\times\vec E = -\frac{\partial\vec B}{\partial t} } \\]

Meaning: a changing magnetic field produces a circulating electric field.

### **10.4 Ampère–Maxwell law**

Integral form:

\\[ \boxed{ \oint_C\vec H\cdot d\vec l = \int_S\vec J\cdot d\vec A+ \frac{d}{dt}\int_S\vec D\cdot d\vec A } \\]

Differential form:

\\[ \boxed{ \nabla\times\vec H = \vec J+\frac{\partial\vec D}{\partial t} } \\]

Meaning: conduction current and changing electric flux density produce a circulating magnetic field.

### **10.5 All four equations together**

## **Maxwell's equations in differential form**

**1. Gauss's law for electricity**

\\[ \nabla\cdot\vec D=\rho_v \\]

Electric charge produces electric flux.

**2. Gauss's law for magnetism**

\\[ \nabla\cdot\vec B=0 \\]

There are no isolated magnetic sources in classical EMFT.

**3. Faraday's law**

\\[ \nabla\times\vec E=-\frac{\partial\vec B}{\partial t} \\]

Changing magnetic fields generate electric fields.

**4. Ampère–Maxwell law**

\\[ \nabla\times\vec H=\vec J+\frac{\partial\vec D}{\partial t} \\]

Current and changing electric fields generate magnetic fields.

For linear, isotropic, homogeneous materials:

\\[ \boxed{ \vec D=\epsilon\vec E,\qquad \vec B=\mu\vec H,\qquad \vec J=\sigma\vec E } \\]

These are called constitutive relations.

They connect the electromagnetic fields to the properties of the material.

The four Maxwell equations, together with the constitutive relations, form the foundation of electromagnetic analysis.

## **11. How did Maxwell predict electromagnetic waves?**

This is arguably the most important mathematical result in classical electromagnetism.

Maxwell's equations imply that electric and magnetic fields can sustain each other and propagate through space.

Let's derive this result.

### **11.1 Consider free space**

In a region without free charges or conduction currents:

\\[ \rho_v=0 \\]

\\[ \vec J=0 \\]

Maxwell's equations become:

\\[ \nabla\cdot\vec E=0 \\]

\\[ \nabla\cdot\vec H=0 \\]

\\[ \nabla\times\vec E = -\mu_0\frac{\partial\vec H}{\partial t} \\]

\\[ \nabla\times\vec H = \epsilon_0\frac{\partial\vec E}{\partial t} \\]

### **11.2 Derive the electric-field wave equation**

Start with Faraday's law:

\\[ \nabla\times\vec E = -\mu_0\frac{\partial\vec H}{\partial t} \\]

Take the curl on both sides:

\\[ \nabla\times(\nabla\times\vec E) = -\mu_0\frac{\partial}{\partial t} (\nabla\times\vec H) \\]

Substitute Ampère–Maxwell law:

\\[ \nabla\times\vec H = \epsilon_0\frac{\partial\vec E}{\partial t} \\]

Therefore:

\\[ \nabla\times(\nabla\times\vec E) = -\mu_0\epsilon_0 \frac{\partial^2\vec E}{\partial t^2} \\]

Use the vector identity:

\\[ \nabla\times(\nabla\times\vec E) = \nabla(\nabla\cdot\vec E)-\nabla^2\vec E \\]

Since:

\\[ \nabla\cdot\vec E=0 \\]

We obtain:

\\[ -\nabla^2\vec E = -\mu_0\epsilon_0 \frac{\partial^2\vec E}{\partial t^2} \\]

Therefore:

\\[ \boxed{ \nabla^2\vec E = \mu_0\epsilon_0 \frac{\partial^2\vec E}{\partial t^2} } \\]

This is the electromagnetic wave equation in free space.

### **11.3 Derive the magnetic-field wave equation**

Similarly, starting from Ampère–Maxwell law:

\\[ \nabla\times\vec H = \epsilon_0\frac{\partial\vec E}{\partial t} \\]

Taking curl and substituting Faraday's law gives:

\\[ \boxed{ \nabla^2\vec H = \mu_0\epsilon_0 \frac{\partial^2\vec H}{\partial t^2} } \\]

Both electric and magnetic fields satisfy wave equations.

### **11.4 Calculate the speed of electromagnetic waves**

The general three-dimensional wave equation is:

\\[ \nabla^2\psi= \frac{1}{v^2} \frac{\partial^2\psi}{\partial t^2} \\]

Comparing it with the electromagnetic wave equation:

\\[ \nabla^2\vec E= \mu_0\epsilon_0 \frac{\partial^2\vec E}{\partial t^2} \\]

We get:

\\[ \frac{1}{v^2}=\mu_0\epsilon_0 \\]

Therefore:

\\[ \boxed{ v=\frac{1}{\sqrt{\mu_0\epsilon_0}} } \\]

Substituting the values:

\\[ v\approx3\times10^8\ m/s \\]

This is the speed of light in vacuum.

Maxwell recognized that the speed predicted by his electromagnetic theory matched the experimentally known speed of light.

This led to one of the most significant conclusions in physics:

**Light is an electromagnetic wave.**

[Wave Model - Physics Online Tuition](https://images.openai.com/static-rsc-4/HKF0l01aCM8Dl_v9CVe6jX2Ura8JbCpVK8zgC6FXxIiVaeFnc4aD-CPkXUI3UJ9I6Diwx94xloyjvYmPK1JpoGB041WI2fdATTK6lMGVFuT2ANpzaodNBcawB09NOP4nEy3xQK0rxiZe0mcWmA_QLm0Yh9XoX7xNimel8bO-YtQ?purpose=inline)

[physicsonlinetuition.com](https://physicsonlinetuition.com/wave-model/?utm_source=chatgpt.com)

### **11.5 Understanding the geometry of an electromagnetic wave**

For a plane wave propagating along the positive \\(z\\)-axis:

\\[ \vec E=E_0\cos(\omega t-\beta z)\hat x \\]

\\[ \vec H=H_0\cos(\omega t-\beta z)\hat y \\]

Here:

- Electric field is along the \\(x\\)-axis.
- Magnetic field is along the \\(y\\)-axis.
- Wave propagates along the \\(z\\)-axis.

The three directions are mutually perpendicular.

The propagation direction is given by:

\\[ \boxed{\vec E\times\vec H} \\]

The ratio between electric and magnetic field amplitudes in free space is:

\\[ \boxed{ \eta_0=\frac{E_0}{H_0} =\sqrt{\frac{\mu_0}{\epsilon_0}} \approx377\ \Omega } \\]

This is called the intrinsic impedance of free space.

### **11.6 Wavelength, frequency and phase constant**

The fundamental wave relationships are:

\\[ \boxed{v=f\lambda} \\]

In free space:

\\[ c=f\lambda \\]

Angular frequency:

\\[ \omega=2\pi f \\]

Phase constant:

\\[ \boxed{ \beta=\frac{2\pi}{\lambda} =\frac{\omega}{v} } \\]

These relationships are fundamental to antenna dimensions, propagation, resonance and waveguide design.

## **12. Electromagnetic spectrum: One theory, many frequencies**

Once Maxwell established the electromagnetic wave equation, it became possible to understand radio waves, microwaves, infrared, visible light, ultraviolet and other radiation as manifestations of the same electromagnetic phenomenon.

[EM Spectrum graphic](https://images.openai.com/static-rsc-4/rYMzFy6ttknlIJnUKoFnKd_bi2x1nPMGsWAgv8GVqM-7klwFz4-VmJuqygYNuSBMsWkrjurgyccMzNHv5QIZXbes-RZT72s-PHtY-DDbBVXIEpncvhLWb-pjf4-hMlbyPQG0VXwSW1IBm9O3jxsceTcASCiWqKdMHCjsoOOdJgA?purpose=inline)

[nist.gov](https://www.nist.gov/image/designuassspectrum154169990hrjpg?utm_source=chatgpt.com)

| Region      | Approximate frequency range | Applications                           |
| ----------- | --------------------------- | -------------------------------------- |
| Radio       | 3 kHz–300 MHz               | Broadcasting, navigation               |
| VHF/UHF     | 30 MHz–3 GHz                | TV, radio, mobile communication        |
| Microwaves  | 3–300 GHz                   | Radar, Wi-Fi, satellite communication  |
| Infrared    | 300 GHz–400 THz             | Thermal imaging, optical communication |
| Visible     | 400–790 THz                 | Vision, optical systems                |
| Ultraviolet | 790 THz–30 PHz              | Sterilization, spectroscopy            |
| X-rays      | 30 PHz–30 EHz               | Medical imaging                        |
| Gamma rays  | Above 30 EHz                | Nuclear physics, radiotherapy          |

These are approximate engineering classifications; boundaries vary between references.

The wavelength decreases as frequency increases:

\\[ \lambda=\frac{c}{f} \\]

For example:

At 100 MHz:

\\[ \lambda=\frac{3\times10^8}{100\times10^6} =3\ m \\]

At 2.4 GHz:

\\[ \lambda=\frac{3\times10^8}{2.4\times10^9} =0.125\ m \\]

Therefore, the wavelength is 12.5 cm.

This explains why antenna dimensions are strongly related to operating frequency.

## **13. Electromagnetic wave propagation in materials**

Electromagnetic waves behave differently in different materials.

The important material parameters are:

- Permittivity \\(\epsilon\\).
- Permeability \\(\mu\\).
- Conductivity \\(\sigma\\).

### **13.1 Wave velocity in a dielectric**

For a lossless dielectric:

\\[ \boxed{ v=\frac{1}{\sqrt{\mu\epsilon}} } \\]

The refractive index is:

\\[ \boxed{ n=\frac{c}{v} } \\]

For a nonmagnetic material:

\\[ n\approx\sqrt{\epsilon_r} \\]

The wavelength inside the medium becomes:

\\[ \boxed{ \lambda=\frac{v}{f} } \\]

Frequency remains unchanged when a wave crosses a stationary interface, but its velocity and wavelength can change.

### **13.2 Intrinsic impedance**

The intrinsic impedance of a lossless medium is:

\\[ \boxed{ \eta=\sqrt{\frac{\mu}{\epsilon}} } \\]

Thus, the electric-to-magnetic field ratio changes when a wave enters another material.

### **13.3 Reflection and transmission**

Consider an electromagnetic wave travelling from one dielectric medium into another.

Some energy may be reflected, while the remaining energy is transmitted.

For normal incidence:

\\[ \boxed{ \Gamma= \frac{\eta_2-\eta_1}{\eta_2+\eta_1} } \\]

Where \\(\Gamma\\) is the electric-field reflection coefficient.

The transmission coefficient is:

\\[ \boxed{ \tau_E=1+\Gamma = \frac{2\eta_2}{\eta_1+\eta_2} } \\]

For lossless media, the reflected power fraction is:

\\[ R=|\Gamma|^2 \\]

The transmitted power fraction is:

\\[ T=\frac{\eta_1}{\eta_2}|\tau_E|^2 \\]

And:

\\[ R+T=1 \\]

This is important in antenna radomes, microwave interfaces, optical coatings and transmission-line impedance matching.

### **13.4 Skin effect**

When an electromagnetic field penetrates a conductor, its amplitude generally decreases with depth.

For a good conductor:

\\[ \boxed{ \delta=\sqrt{\frac{2}{\omega\mu\sigma}} } \\]

Where \\(\delta\\) is the skin depth.

At higher frequencies, the skin depth decreases.

This is why high-frequency current tends to concentrate near the surface of a conductor.

Applications include:

- RF conductor design.
- Microwave circuits.
- Electromagnetic shielding.
- Induction heating.
- High-frequency PCB design.

## **14. Polarization: How does an electromagnetic wave oscillate?**

We know that the electric and magnetic fields are perpendicular to the direction of propagation.

But the electric field can have different orientations and time-dependent trajectories.

This is called polarization.

### **14.1 Linear polarization**

Consider:

\\[ E_x=E_0\cos(\omega t-\beta z) \\]

\\[ E_y=0 \\]

The electric field oscillates along a fixed direction.

This is linear polarization.

### **14.2 Circular polarization**

Consider two perpendicular electric-field components:

\\[ E_x=E_0\cos(\omega t-\beta z) \\]

\\[ E_y=E_0\sin(\omega t-\beta z) \\]

The amplitudes are equal and the phase difference is 90 degrees.

The electric-field vector rotates with time, producing circular polarization.

### **14.3 Elliptical polarization**

When perpendicular components have unequal amplitudes or a phase difference other than the conditions for linear or circular polarization, the electric-field vector can trace an ellipse.

[Understanding Antenna Polarization - everything RF](https://images.openai.com/static-rsc-4/ahBfT5z5U6qGiSaaNNEtm0Su_xnyqcO6OkCWe457aMDdWEGByNQ6fwyseqWRBoYNtda59U8hnvzXZ0MRR0Co_s7YqETNnHgOaKLm7lW1S3F6OUiYKiByG09NIp6zmADpJ4DOdkMqxejCnSv_AFS-yYM9wAQwHFG61cNWM9J-vY8?purpose=inline)

[Classification of Polarization](https://images.openai.com/static-rsc-4/T-wZna5ocUkI_DiWyjpRZRq0a273BGVeh1mRRHKEuBcBGLSn5hNuWrOC66o6MUuqfRLG5osWOqcaDcvpIbN4AVCQHlk_ygAn72GAVrczRPjTXv1p1zWpGn45GDx49WhpMpcMhaZGrEmHkG0FtxNam_fAFzb1YfoQygBiWR822V0?purpose=inline)

[PPT - Basic Principles of Light Polarization Lecture #17 PowerPoint Presentation - ID:1273544](https://images.openai.com/static-rsc-4/QTUBd1AzowPoYtqrtcA5RCsyy2F-Ck3V7GhiVeo_KLye6WTdgeZ44Ski_NRx1UBqLHTbpHMNvEZX9gVyhBUsBexu3kWoF-LrfmnGOXyTLP9COl1fKkdGtH4VmYuJtq-wu4ItoZy7QdIuIrfqwkfxCSWOpjcDcDTm7toFzoAgFHM?purpose=inline)

8

### **14.4 Why does polarization matter?**

A transmitting antenna and receiving antenna generally need compatible polarization to achieve efficient coupling.

Applications include:

- Satellite communication.
- GPS.
- Radar.
- Circularly polarized Wi-Fi antennas.
- Remote sensing.
- RFID.

For ideal linearly polarized antennas, the polarization mismatch loss is related to the relative angle \\(\psi\\):

\\[ \boxed{ L_p=\cos^2\psi } \\]

For example, two ideal linear antennas at 90 degrees have zero coupling in the ideal polarization model.

## **15. Poynting vector: How is electromagnetic energy transported?**

Maxwell's equations describe the electric and magnetic fields, but how do we calculate the power carried by an electromagnetic wave?

The answer is the Poynting vector.

### **15.1 Definition**

\\[ \boxed{ \vec S=\vec E\times\vec H } \\]

Its unit is:

\\[ W/m^2 \\]

The direction of \\(\vec S\\) represents the direction of electromagnetic energy flow.

### **15.2 Poynting theorem**

For a linear, nondispersive medium, the electromagnetic energy density is:

\\[ u=\frac12(\vec E\cdot\vec D+\vec B\cdot\vec H) \\]

For a linear isotropic medium:

\\[ u=\frac12\epsilon E^2+\frac12\mu H^2 \\]

The Poynting theorem is:

\\[ \boxed{ \nabla\cdot\vec S+ \frac{\partial u}{\partial t} + \vec J\cdot\vec E=0 } \\]

It represents conservation of electromagnetic energy.

The three terms describe:

1. Net electromagnetic power flowing out of a volume.
2. Change in electromagnetic energy stored inside it.
3. Power delivered to charges and currents.

### **15.3 Why is this important?**

Suppose an antenna radiates electromagnetic energy.

That energy travels through space.

A receiving antenna intercepts a portion of this energy and converts it into electrical power.

The Poynting vector provides the field-based explanation of this energy transfer.

Applications include antenna radiation, microwave power transmission, electromagnetic exposure analysis and RF energy harvesting.

## **16. From electromagnetic waves to transmission lines**

We have established that electromagnetic waves can travel through free space.

But engineers frequently need to transfer electromagnetic energy from a source to a load through a physical structure.

For example:

- From a transmitter to an antenna.
- From an RF amplifier to a radar antenna.
- From an oscillator to a microwave circuit.
- Between components on a high-frequency PCB.

A simple wire may be adequate at low frequencies, but at high frequencies its distributed electrical properties become important.

This leads to transmission-line theory.

### **16.1 What is a transmission line?**

A transmission line is a structure that guides electromagnetic energy from one point to another.

Examples include:

- Coaxial cables.
- Two-wire lines.
- Microstrip lines.
- Stripline.
- Parallel-plate lines.

[Transmission Lines and Transformers - Part 1 - Off Topic - SOTA Reflector](https://images.openai.com/static-rsc-4/lkbaVJHStzIzdbzv2b5fs_yaukH1Q9zw8Zfzbfs89ys9tZmz_WIKCpQ3O21oM4HVfNtQIAwnzJc59vGt3VPMXqKJZZ9_Su-ldVbZSK_NpsTT9TUMUVWh3Ly9B6UuuLYtbwMA513WdGcvCVb2hMisK_cziO-C7hyaNH7xYXCsJT8?purpose=inline)

[File:Electric and Magnetic Fields for Microstrip.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/RUxxLrrcDF_v9yVwFYflSX2u6rLisJqZtkCMmjgDcrsK42WRZm-8L2zrFlZIVWz6zB9L7hkUmEWzA7Y1qGOTS_9-cOQXcQPAKcmPgCe8obLfa-VdfgUWwJ8g4bh9XHKngbtKrPkZAg00xrwvZS0hOcdApTPfA2DoKKkpQk7HxHY?purpose=inline)

[7.1: Línea de Transmisión de Alambre Paralelo - LibreTexts Español](https://images.openai.com/static-rsc-4/u--unqJGcAD27Ls0_Wa4Xw9jERGbBNmX31BDl8Rgk9mMB5An_m19XEttwsDlyii7_uAk2ztVUwaaNLDLxpfQOT6sWFXFtIofgUxnTtzEoMt_08ijUWxp3yelRbVWgQ9v6H9b47H3KDKmhZm2bY94UnX9ETc3zG2bJKSAH0wbVQE?purpose=inline)

10

### **16.2 Why can't we always use ordinary circuit theory?**

At low frequencies, a wire can often be approximated as an ideal connection.

But as frequency increases, voltage and current can vary along the length of the conductor.

The signal requires a finite propagation time.

For example, consider a 3 m cable.

If the propagation velocity is approximately:

\\[ v=2\times10^8\ m/s \\]

The propagation time is:

\\[ t=\frac{3}{2\times10^8} =15\ ns \\]

At sufficiently high frequencies, this delay becomes important.

The line must be treated as a distributed system.

### **16.3 Distributed parameters**

A transmission line has four primary parameters per unit length:

| Parameter | Meaning           | Unit           |
| --------- | ----------------- | -------------- |
| \\(R\\)   | Series resistance | \\(\Omega/m\\) |
| \\(L\\)   | Series inductance | H/m            |
| \\(G\\)   | Shunt conductance | S/m            |
| \\(C\\)   | Shunt capacitance | F/m            |

These parameters describe how energy is stored and dissipated along the line.

### **16.4 Derivation of the telegrapher's equations**

Consider a very small transmission-line section of length \\(\Delta z\\).

Using Kirchhoff's voltage law:

\\[ V(z,t)-V(z+\Delta z,t) = R\Delta z\\,I+ L\Delta z\frac{\partial I}{\partial t} \\]

Divide by \\(\Delta z\\) and take the limit:

\\[ \boxed{ \frac{\partial V}{\partial z} = -RI-L\frac{\partial I}{\partial t} } \\]

Similarly, using Kirchhoff's current law:

\\[ I(z,t)-I(z+\Delta z,t) = G\Delta z\\,V+ C\Delta z\frac{\partial V}{\partial t} \\]

Therefore:

\\[ \boxed{ \frac{\partial I}{\partial z} = -GV-C\frac{\partial V}{\partial t} } \\]

These are the telegrapher's equations.

They form the foundation of transmission-line theory.

### **16.5 Characteristic impedance**

For a sinusoidal steady-state signal, the characteristic impedance is:

\\[ \boxed{ Z_0= \sqrt{ \frac{R+j\omega L} {G+j\omega C} } } \\]

For an ideal lossless line:

\\[ R=0,\quad G=0 \\]

Therefore:

\\[ \boxed{ Z_0=\sqrt{\frac{L}{C}} } \\]

The characteristic impedance is not simply the resistance of the cable. It is the ratio of voltage to current for a travelling wave.

### **16.6 Reflection coefficient**

When a transmission line terminates in a load \\(Z_L\\), a mismatch can cause part of the incident wave to be reflected.

\\[ \boxed{ \Gamma_L= \frac{Z_L-Z_0}{Z_L+Z_0} } \\]

If:

\\[ Z_L=Z_0 \\]

Then:

\\[ \Gamma_L=0 \\]

There is no reflected wave in the ideal matched-line model.

### **16.7 Standing waves and VSWR**

Incident and reflected waves combine to produce standing-wave patterns.

The voltage standing-wave ratio is:

\\[ \boxed{ VSWR= \frac{1+|\Gamma|}{1-|\Gamma|} } \\]

A perfectly matched line has:

\\[ VSWR=1 \\]

A completely reflected wave has an idealized infinite VSWR.

[Antennas and Transmission Lines Training materials for wireless](https://images.openai.com/static-rsc-4/ofLktbWHj_iqr70gdeb_bxaZwYs5QY5ZfxwehcHm3Cwkjg3zSZ9PPkUSUIsHS7CUVpjgjKnE1g4ulbWDbGNkICqS9H96qgxGCxrPxtJq7pfIWGJFVfOMk4OZCLZ4YgTdLEZBkEEwY2XEC2_ZyYtkpR0FzJopvXSYNmx08ccTYGw?purpose=inline)

[slidetodoc.com](https://slidetodoc.com/antennas-and-transmission-lines-training-materials-for-wireless/?utm_source=chatgpt.com)

### **16.8 Applications**

- RF cables.
- High-speed digital interconnects.
- Microwave circuits.
- PCB impedance control.
- Antenna feed networks.
- Radar systems.
- Satellite communication.

This leads to an important engineering distinction:

**A transmission line guides energy between circuits, while an antenna converts guided electromagnetic energy into radiated electromagnetic energy, or vice versa.**

## **17. Antenna theory: How does an electrical signal become a radio wave?**

This is the next major development.

We have established that electromagnetic waves propagate through space.

But what creates these waves?

The answer is accelerated electric charge.

### **17.1 Historical background**

[Кто и когда обнаружил электромагнитные волны: биография Генриха Герца](https://images.openai.com/static-rsc-4/GU7DB8NEJDgPQ8lUIECLOIeg9HUG5jkbZUko07tWa56np1G-WlIVZS8hIOUVEP3EolL11o_x48fauuqOa84v-Tu7NNiUWtpF7oA1PqIP5KTBMetchpWf_U7jSlO4HHrwW3CfgWzGjHy5TsjIeNTS39R7VuhSckUKlq2PhWRHPKo?purpose=inline)

**Heinrich Hertz (1857–1894)**

Experimentally demonstrated electromagnetic waves in the laboratory in the late 1880s, confirming Maxwell's predictions.

[Museum of the History of Science, University of Oxford](https://images.openai.com/static-rsc-4/kK1nIsfwxpcBnRiWHxKOIcHqcNHUldkGfXXOvKtfEfrGixg4J3B6ruEb0hPjohpTkYyMF7FmYXbmMB67NARdh6NfJWPn-Tp070ViNCZInw2q-ntYx81hujRDssoiCFvYyA2MCNmMN2qGqzkB0lLIXYH-ou0S7OpSIO1dNyy7DTg?purpose=inline)

**Guglielmo Marconi (1874–1937)**

Developed practical wireless telegraphy systems and helped establish radio communication.

Hertz demonstrated electromagnetic radiation using an oscillating spark-gap system.

This established that electromagnetic waves could be generated and detected experimentally.

### **17.2 What is an antenna?**

An antenna is a device that converts electrical energy in a guided structure into electromagnetic radiation, or converts an incoming electromagnetic wave into electrical energy.

There are two fundamental operating modes:

**Transmitting antenna:**

\\[ \text{Electrical signal} \rightarrow \text{Electromagnetic radiation} \\]

**Receiving antenna:**

\\[ \text{Electromagnetic radiation} \rightarrow \text{Electrical signal} \\]

[Wireless Communication: Electromagnetic Waves Enable Information Transfer | Dahiru Ohida posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/pZDQ_ynQ1hIK2FdsNEN9kSRNN_VE9oSVnmMZwuddysmVX-J2XHcQXazgRxlyBasUG6wY7CjiGZkpwZ92ue-SI6UIPLA1mZA5s9TeSxOCUpLqe6bUwRI2f9QMwqMsOSdmVH2aD5h_VIPXkMYXtLUtP46kKFJhDcrnvnrLuNiu8YU?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/dahiru-ohida-855119190_wireless-communication-allows-information-activity-7427156554753130496-ehEO?utm_source=chatgpt.com)

### **17.3 Why does an alternating current radiate?**

Consider a straight conductor carrying a time-varying current.

The current produces a time-varying magnetic field.

The associated time-varying electric and magnetic fields can propagate away from the source.

However, an important distinction exists between the near field and far field.

- Near field: energy can be stored and exchanged reactively around the antenna.
- Far field: radiated energy propagates outward as an electromagnetic wave.

The antenna's radiation is ultimately associated with accelerated charges and time-varying currents.

### **17.4 Hertzian dipole**

The Hertzian dipole is an idealized electrically short current element.

Assume:

- Length \\(l\ll\lambda\\).
- Uniform sinusoidal current.
- Sinusoidal time dependence.

For a short dipole aligned along the \\(z\\)-axis, its far-field components are:

\\[ \boxed{ E\_\theta= j\eta \frac{kI_0l\sin\theta}{4\pi r} e^{-jkr} } \\]

\\[ \boxed{ H\_\phi= \frac{E\_\theta}{\eta} } \\]

Here:

- \\(\eta\\) is intrinsic impedance.
- \\(k=2\pi/\lambda\\) is the wavenumber.
- \\(I_0\\) is current amplitude.
- \\(l\\) is dipole length.
- \\(r\\) is observation distance.
- \\(\theta\\) is the angle measured from the dipole axis.

These expressions use the \\(e^{j\omega t}\\) time convention.

Notice that:

\\[ E\_\theta\propto\sin\theta \\]

Radiation is strongest perpendicular to the dipole axis and zero along its axis in the ideal dipole model.

[7.3 Mathematical Treatment of the Hertzian Dipole - RF and Microwave Engineering: Fundamentals of Wireless Communications \[Book\]](https://images.openai.com/static-rsc-4/Bokl8neQoyO02eMIhLuBJANiH-7ebtY2K_ABsk85iQOwn5l5nZgv3Z1jAKyY8ECoReU2dUIZKd9vmUg3X8U9UZrAzYpabx18RiPj2MF81xm5I9AQikYXWj4boRWdbyg-P1jEoBo0GKbhg9V1lJ5GHQbUOHhmj1RNZhp45IC55pg?purpose=inline)

[oreilly.com](https://www.oreilly.com/library/view/rf-and-microwave/9781118349571/c07_level1_3.xhtml?utm_source=chatgpt.com)

### **17.5 Radiation pattern**

The radiation pattern describes how the antenna radiates energy in different directions.

It can be represented in two-dimensional or three-dimensional form.

Important characteristics include:

- Main lobe.
- Side lobes.
- Back lobe.
- Nulls.
- Half-power beamwidth.

### **17.6 Directivity and gain**

Directivity measures how concentrated the radiation is in a particular direction compared with an isotropic radiator.

\\[ \boxed{ D=\frac{4\pi U\_{\max}}{P\_{\text{rad}}} } \\]

Where:

- \\(U\_{\max}\\) is maximum radiation intensity.
- \\(P\_{\text{rad}}\\) is total radiated power.

Antenna gain also includes radiation efficiency:

\\[ \boxed{ G=\eta\_{\text{rad}}D } \\]

Where \\(\eta\_{\text{rad}}\\) is radiation efficiency.

Gain is commonly expressed in dBi:

\\[ G\_{\text{dBi}}=10\log\_{10}(G) \\]

### **17.7 Radiation resistance**

An antenna is not simply a resistor.

However, its radiation can be represented by an equivalent resistance in its input impedance.

For an ideal Hertzian dipole with uniform current:

\\[ \boxed{ R_r=80\pi^2 \left(\frac{l}{\lambda}\right)^2 } \\]

This is the radiation resistance for a sufficiently short current element.

For a practical short dipole with approximately triangular current distribution:

\\[ R_r\approx20\pi^2 \left(\frac{l}{\lambda}\right)^2 \\]

These formulas should not be interchanged without considering the assumed current distribution.

### **17.8 Half-wave dipole antenna**

One of the most commonly studied antennas is the half-wave dipole.

Its approximate length is:

\\[ \boxed{ L\approx\frac{\lambda}{2} } \\]

In practice, its physical length is often somewhat shorter because of end effects and construction details.

Using:

\\[ \lambda=\frac{c}{f} \\]

We get:

\\[ L\approx\frac{c}{2f} \\]

A practical approximation for a thin wire dipole is:

\\[ \boxed{ L\_{\text{m}}\approx\frac{143}{f\_{\text{MHz}}} } \\]

For a 100 MHz antenna:

\\[ L\approx\frac{143}{100}=1.43\ m \\]

This is the approximate total dipole length, not the length of each arm.

### **17.9 Antenna input impedance**

An antenna has a complex input impedance:

\\[ \boxed{ Z\_{\text{in}}=R\_{\text{in}}+jX\_{\text{in}} } \\]

The real part represents power dissipation and radiation, while the imaginary part represents reactive energy storage.

For efficient power transfer, the antenna and feed line should be appropriately matched.

### **17.10 Important antenna parameters**

| Parameter          | Meaning                                             |
| ------------------ | --------------------------------------------------- |
| Resonant frequency | Frequency at which input reactance is zero          |
| Bandwidth          | Frequency range satisfying performance requirements |
| Gain               | Radiation concentration including efficiency        |
| Directivity        | Directional concentration of radiation              |
| Efficiency         | Ratio of radiated power to accepted input power     |
| Polarization       | Orientation and trajectory of electric field        |
| Radiation pattern  | Angular distribution of radiation                   |
| Input impedance    | Electrical impedance at antenna terminals           |
| VSWR               | Degree of impedance matching                        |

### **17.11 Major antenna types**

[UHF Semi-rigid dipole 433 MHz (IBCrazy)](https://images.openai.com/static-rsc-4/1ZnxvhJeHG9JmIFQqmEZkVWqDVfiBEqpnQilcIUt5g243nTc3t1xVv6Z_pWyfISUHEglKW48prhECZgJ2sKAVn7bRamYv_ZJ8GDs9d-QR2_JMUnUHEsTbioUQp-uxWg28sdFDftY_qP39M_53ddDj-HFpkv5YqnhCBnVUNIWdmc?purpose=inline)

**Dipole antenna**

Common for basic radio communication, broadcasting and laboratory demonstrations.

[Antenna - Satellite Wiki](https://images.openai.com/static-rsc-4/CMffALDfmP-Ad_sUGGkxfWPTYi9zFULOyb_2se8mcxn06iEw03KVPSLotDrQ2H1hnmCDVX4WmAd8qgVaz5kKRjay98y42Yjb7Rismmu4Dk1SmyXlH2GnVjmiKXYBujTX9ByN0Uzi_8mVxmfEe6EeuZFJ_KgHyB9eFeO8pAtyhdA?purpose=inline)

**Monopole antenna**

Used in mobile devices, vehicles and wireless communication.

[2.4ghz Microstrip Patch Antenna: PDF & Gerber Files (5.3 Dbi) - Etsy](https://images.openai.com/static-rsc-4/fq-alswvk4RlOytZY_0BbsN4Qx1dW2O9y1lZDoGkFOYCKdbopdOTDCxCmcJanKc8a8iEGvWfjEI5EwHuyxhQxKiMG-Rp3-Fv2wSfHYauuMssSt6MUXdofC-U3I2BWkmz8FFxVl7CrKj_RG3jQMh1cMcCHm3IKNxqhtUY5nTeByQ?purpose=inline)

**Microstrip patch antenna**

Used in GPS, satellite communication, Wi-Fi and compact RF systems.

[Différents types d'antennes et leurs applications](https://images.openai.com/static-rsc-4/zB1VV1lnxVrkwdKGYUTBWfBBMA6X9QiQIbekwvioX06hiEyN4NY1tDr0LZ_D3PGxPy4VbuiXE_ewoaWK4ZNUGlKZGPrTh6OQXovl75xw_WES4rgmuMlZwi7aeKrbDcWocO04sEunMeFIObAoN1kVoKJe6KZ-S9CtOx1u2_Ygt88?purpose=inline)

**Parabolic reflector antenna**

Used in satellite communication, radio astronomy and radar.

[PPT - EE 350 / ECE 490 Analog Communication Systems PowerPoint Presentation - ID:2316059](https://images.openai.com/static-rsc-4/srP3UUvKicIfUrJQ4pZKjQgXbPNn-VdASibOkfJdiixe9f6iKTxRLAhV04M8a7C8BocOu09mSMbg4OLdly2f9tfATJtp04RmV9VdVZ6w-T_S9E-7MLXEq9x7Fjay7JuVK7Ptd5XHQlqWVZlDEqXY-zD-P9jSXOuXFLaNglqM3n0?purpose=inline)

**Yagi–Uda antenna**

Used in directional TV reception and radio communication.

[S Korean KF-X Jet’s AESA Radar to Match Performance of F-35 Radar](https://images.openai.com/static-rsc-4/79u-exb12b6pCOuOr4yvYk6yxp5QH4cfidRqB2kv7dH4hDHrQpEC2NGTcS-kGYkHOaThv-UAi2dM20H8Sw-tFQB1UJFd2gCCpFh3mhLidtRezuEIQyuDAgWaKyeBC5f-uTCwu5RdZRQO6zF_RxyuFH2noOemSWipGwsLTTvH-GI?purpose=inline)

**Phased-array antenna**

Used in radar, satellite communication and beamforming systems.

## **18. Antenna arrays and beamforming**

A single antenna may provide limited directivity.

What happens when multiple antennas are arranged in a particular geometry and fed with controlled phase differences?

Their radiated fields combine constructively in some directions and destructively in others.

This is the principle of antenna arrays.

### **18.1 Two-element array**

Consider two identical antennas separated by distance \\(d\\).

The phase difference between their signals is \\(\beta d\cos\theta\\), depending on the angle convention.

If an additional excitation phase difference \\(\alpha\\) is introduced, the array factor becomes:

\\[ \boxed{ AF(\theta)= 1+e^{j(kd\cos\theta+\alpha)} } \\]

The magnitude is:

\\[ \boxed{ |AF(\theta)|= 2\left| \cos\left( \frac{kd\cos\theta+\alpha}{2} \right) \right| } \\]

By changing \\(\alpha\\), we can change the direction of maximum radiation.

This is the foundation of electronic beam steering.

[About 3 — Invig - Fremtidens digitale sporbarhetsløsninger](https://images.openai.com/static-rsc-4/Y97sk8GxaRYcOd4JiDZOQ8K7-pn-1zd4Sv1NDjU6-v6kVYeHiu8FwL5xfU-DK4y6DNku4kpQVGrE_fgWvhDdqbqHKDS6ufjrKYIXgQLFbDb6UpzgOs0BRi0BECVXj0XqepekuqjdxMkWWLlePvxAPP3iDfUt39GtEo2bvMYbf6A?purpose=inline)

[invig.no](https://invig.no/rfid-phased-array?utm_source=chatgpt.com)

### **18.2 Applications**

- 5G and emerging 6G systems.
- Phased-array radar.
- Satellite communication.
- Massive MIMO.
- Direction finding.
- Wireless sensor networks.
- Smart antennas.

An important research connection is the integration of antenna arrays with AI algorithms for adaptive beamforming and interference suppression.

## **19. Friis transmission equation: How much power reaches the receiver?**

Once an antenna radiates electromagnetic energy, how can we estimate the power received by another antenna?

The Friis transmission equation provides an ideal free-space relationship.

\\[ \boxed{ P_r= P_tG_tG_r \left(\frac{\lambda}{4\pi R}\right)^2 } \\]

Where:

- \\(P_t\\) is transmitted power.
- \\(P_r\\) is received power.
- \\(G_t\\) is transmitting antenna gain.
- \\(G_r\\) is receiving antenna gain.
- \\(\lambda\\) is wavelength.
- \\(R\\) is separation distance.

This equation assumes far-field propagation, appropriate polarization alignment, free-space conditions and impedance-matched systems.

### **19.1 Example**

Consider:

- Transmit power = 1 W.
- Transmit gain = 2.
- Receive gain = 2.
- Frequency = 2.4 GHz.
- Distance = 10 m.

Wavelength:

\\[ \lambda=\frac{3\times10^8}{2.4\times10^9} =0.125\ m \\]

Therefore:

\\[ P_r= 1\times2\times2 \left( \frac{0.125}{4\pi\times10} \right)^2 \\]

Approximately:

\\[ \boxed{ P_r=9.9\times10^{-6}\ W } \\]

Or:

\\[ P_r\approx9.9\ \mu W \\]

This demonstrates why antenna gain, wavelength and propagation distance are important in wireless communication link budgets.

## **20. Waveguides: Guiding electromagnetic waves inside a structure**

We have discussed transmission lines and antennas.

There is another important question:

Can we guide electromagnetic waves through a hollow metallic structure without using a conventional conducting wire pair?

Yes. This is the principle of a waveguide.

### **20.1 Historical development**

[undefined_搜狗百科](https://images.openai.com/static-rsc-4/B7EGv8smQhz_f_whBJCnMNiTyEsd2VFIu2kDuUUDvK_vvGen_gEAfvisaNbwLGon698qDBu7EUDjI5jA54BFMKfkRiLBd2KZiR2D9wC3VFt7VcyTpbcHh3agWjWSSbIAuD_hitcRG5unne3AeDHa8D4kjyf5zC5c0lWcbRKx9oE?purpose=inline)

**George C. Southworth**

Made important contributions to practical microwave waveguide technology at Bell Laboratories.

**William L. Barrow**

Contributed significantly to the development and understanding of microwave waveguides and electromagnetic propagation.

Waveguide research became particularly important as microwave engineering developed in the twentieth century.

### **20.2 What is a waveguide?**

A waveguide is a structure that confines and guides electromagnetic waves.

Common examples include:

- Rectangular metallic waveguides.
- Circular metallic waveguides.
- Dielectric waveguides.
- Optical fibres.

[Radartutorial](https://images.openai.com/static-rsc-4/d9lqJkADpNfXXPMx00gks_yd48ECST4CAAVhR9hQy_3gdqRPdnkp7fYNqW9kx0t01WfLUU3UtAKbCRPSIXEPEleQJEVGHeC2es6Ip8SpL9LEH1B9o0aJlzqBKkuPp3EYYatc-JCvj-chMVMUZzwl_Mekk0zlJQTdiuiRunRLHlk?purpose=inline)

[4.7 Circular Waveguide - RF and Microwave Engineering: Fundamentals of Wireless Communications \[Book\]](https://images.openai.com/static-rsc-4/cC1rYA08rZ9RJYE2tLb1ocPKsoS8wixVKCw2Z6NA8yxPuGwpVRLjQ_MZn4lonHgdTZJmIcU-_UZWRBToMlUKWLjHrlNwFwh-Rr3i3AKqXVtJq2emnW50qHZB-6AHG1hwwZbXvxrV_uPzY6VYgk5O5vuwbV7XOcB4uz9xHv6lEY4?purpose=inline)

[Virtual Labs](https://images.openai.com/static-rsc-4/8xaihPNCQU1hYhwKFetaJQLrwUYKnqd4X7hfiZrNQo_mXIZbTDRYxCUTcBVRNhYjElAaPyv4a75oqpU2S9S2u0bncrM9CBJjK8vly2OXdf-BRpWnBl6Fpv_NzxjsM8rAiu7ZdXV3iUu6hJ1Y2cjGMZkM5VZthSCGUaSjyogh0Ho?purpose=inline)

10

Unlike a conventional two-conductor transmission line, a hollow single-conductor metallic waveguide generally does not support a TEM mode.

Instead, it supports TE and TM modes.

### **20.3 Why do waveguides need boundary conditions?**

A metallic waveguide has conducting walls.

For an ideal perfect electric conductor (PEC):

\\[ \boxed{ \vec E\_{\text{tangential}}=0 } \\]

The tangential electric field must vanish at the conducting surface.

This boundary condition restricts which electromagnetic field patterns can exist inside the waveguide.

These allowed field configurations are called modes.

## **21. TE, TM and TEM modes**

This is one of the most important topics in waveguide theory.

Consider a wave propagating along the \\(z\\)-axis.

### **21.1 Transverse Electric (TE) mode**

TE means Transverse Electric.

The electric field has no component in the direction of propagation.

\\[ \boxed{E_z=0} \\]

However:

\\[ H_z\neq0 \\]

### **21.2 Transverse Magnetic (TM) mode**

TM means Transverse Magnetic.

The magnetic field has no component in the direction of propagation.

\\[ \boxed{H_z=0} \\]

However:

\\[ E_z\neq0 \\]

### **21.3 Transverse Electromagnetic (TEM) mode**

For a TEM wave:

\\[ \boxed{ E_z=0,\qquad H_z=0 } \\]

Both electric and magnetic fields are entirely transverse to the propagation direction.

TEM propagation is supported by structures such as coaxial cables and two-conductor transmission lines.

A hollow, single-conductor rectangular metallic waveguide cannot support a true TEM mode because it lacks the necessary two-conductor potential structure.

[Transmission line waveguide  | PPTX](https://images.openai.com/static-rsc-4/Q4T9mvqT7r1j2IRin3orQ3lpTmhVziiB49BfNligqo5BeZyQCpC3Kz5sdl4C1OJn8Z4PcokiZw4uZAOyWpcCU-ijkAy1Vqu_vC-iY4_2k-nTW0SST_eMju_b4fnubLHzMRer00EEYy5C_9cIgIr1pTnXulmZ70qtOeOUK5B7rxY?purpose=inline)

[Transmission Lines and Transformers - Part 1 - Off Topic - SOTA Reflector](https://images.openai.com/static-rsc-4/lkbaVJHStzIzdbzv2b5fs_yaukH1Q9zw8Zfzbfs89ys9tZmz_WIKCpQ3O21oM4HVfNtQIAwnzJc59vGt3VPMXqKJZZ9_Su-ldVbZSK_NpsTT9TUMUVWh3Ly9B6UuuLYtbwMA513WdGcvCVb2hMisK_cziO-C7hyaNH7xYXCsJT8?purpose=inline)

[PPT - CHAPTER 2 PowerPoint Presentation, free download - ID:2914732](https://images.openai.com/static-rsc-4/iUv5kIidBuMesgixHb43KzXqAXmFmIL_eFKNz1f_8hGLNGI_ubs8CKsgI7ShBlHX-b4BxCX8QYPoXTcq1BY6LDHp7_MqRESCIhFUnZ0wfG8aYwOHB4ZvSnO7qXZHzLq1YxazAtkx6ZGFPFD5OP9uU90_dmsJE-zLdAUG0Fd-6D0?purpose=inline)

8

## **22. Rectangular waveguide: Mathematical derivation**

Consider a rectangular hollow waveguide with:

- Width \\(a\\) along the \\(x\\)-axis.
- Height \\(b\\) along the \\(y\\)-axis.
- Propagation along the \\(z\\)-axis.

[6.9: Прямокутний хвилевід- Режими TE - LibreTexts - Ukrayinska](https://images.openai.com/static-rsc-4/VVbXvqPIo591bjhiInv06rACHLJVsUjOGcA_Q5Nkocd7we0tday3Ms8XvUR1cgS3_wS8jrWWMGAgJyvIWZl7UdmFqbanLDOd7vDZG98regbFKiU9xNsZmbMogpP-mDSHEugFuUwypOoDvbHHHpXcXNozVs366aENVkMnY5Nl-Sw?purpose=inline)

[ukrayinska.libretexts.org](https://ukrayinska.libretexts.org/%D0%86%D0%BD%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%BD%D0%B0/%D0%95%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%BE%D1%82%D0%B5%D1%85%D0%BD%D1%96%D0%BA%D0%B0/%D0%95%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%BE%D0%BE%D0%BF%D1%82%D0%B8%D0%BA%D0%B0/%D0%9A%D0%BD%D0%B8%D0%B3%D0%B0%3A_%D0%95%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%BE%D0%BC%D0%B0%D0%B3%D0%BD%D1%96%D1%82%D0%B8%D0%BA%D0%B0_II_%28Ellingson%29/06%3A_%D0%A5%D0%B2%D0%B8%D0%BB%D0%B5%D0%B2%D0%BE%D0%B4%D0%B8/6.09%3A_%D0%9F%D1%80%D1%8F%D0%BC%D0%BE%D0%BA%D1%83%D1%82%D0%BD%D0%B8%D0%B9_%D1%85%D0%B2%D0%B8%D0%BB%D0%B5%D0%B2%D1%96%D0%B4-_%D0%A0%D0%B5%D0%B6%D0%B8%D0%BC%D0%B8_TE?utm_source=chatgpt.com)

We assume a source-free, homogeneous dielectric-filled waveguide and sinusoidal steady-state operation.

The electric field satisfies the Helmholtz equation:

\\[ \boxed{ \nabla^2\vec E+k^2\vec E=0 } \\]

Where:

\\[ k=\omega\sqrt{\mu\epsilon} \\]

For fields with dependence:

\\[ e^{j\omega t}e^{-j\beta z} \\]

The longitudinal field components satisfy a transverse Helmholtz equation:

\\[ \boxed{ \nabla_t^2\psi+k_c^2\psi=0 } \\]

Where:

\\[ k_c^2=k^2-\beta^2 \\]

Here:

- \\(k_c\\) is cutoff wavenumber.
- \\(\beta\\) is propagation constant along the guide.

### **22.1 TE modes**

For TE modes:

\\[ E_z=0 \\]

The longitudinal magnetic field is:

\\[ H_z= H_0 \cos\left(\frac{m\pi x}{a}\right) \cos\left(\frac{n\pi y}{b}\right) e^{-j\beta z} \\]

Where \\(m,n\\) are nonnegative integers, not both zero.

The cutoff wavenumber is:

\\[ \boxed{ k_c= \sqrt{ \left(\frac{m\pi}{a}\right)^2+ \left(\frac{n\pi}{b}\right)^2 } } \\]

### **22.2 TM modes**

For TM modes:

\\[ H_z=0 \\]

The longitudinal electric field is:

\\[ E_z= E_0 \sin\left(\frac{m\pi x}{a}\right) \sin\left(\frac{n\pi y}{b}\right) e^{-j\beta z} \\]

For TM modes:

\\[ m,n=1,2,3,\ldots \\]

The cutoff wavenumber has the same mathematical form:

\\[ \boxed{ k_c= \sqrt{ \left(\frac{m\pi}{a}\right)^2+ \left(\frac{n\pi}{b}\right)^2 } } \\]

### **22.3 Cutoff frequency**

Propagation is possible when:

\\[ \beta=\sqrt{k^2-k_c^2} \\]

For a propagating mode:

\\[ k>k_c \\]

At cutoff:

\\[ k=k_c \\]

Since:

\\[ k=\omega\sqrt{\mu\epsilon} \\]

The cutoff angular frequency is:

\\[ \omega_c=\frac{k_c}{\sqrt{\mu\epsilon}} \\]

Therefore:

\\[ \boxed{ f_c= \frac{1}{2\sqrt{\mu\epsilon}} \sqrt{ \left(\frac{m}{a}\right)^2+ \left(\frac{n}{b}\right)^2 } } \\]

For an air-filled rectangular waveguide:

\\[ \boxed{ f_c= \frac{c}{2} \sqrt{ \left(\frac{m}{a}\right)^2+ \left(\frac{n}{b}\right)^2 } } \\]

### **22.4 Dominant mode: TE10**

For a rectangular waveguide with:

\\[ a>b \\]

The dominant mode is generally TE10.

It has:

\\[ m=1,\qquad n=0 \\]

Therefore:

\\[ \boxed{ f\_{c,10}=\frac{c}{2a} } \\]

This is the lowest cutoff frequency of a conventional rectangular hollow waveguide.

### **22.5 Numerical example**

Consider an air-filled rectangular waveguide:

\\[ a=4\ cm=0.04\ m \\]

\\[ b=2\ cm=0.02\ m \\]

For TE10:

\\[ f\_{c,10}=\frac{3\times10^8}{2(0.04)} \\]

Therefore:

\\[ \boxed{ f\_{c,10}=3.75\ GHz } \\]

The waveguide cannot support propagating TE10 waves below this frequency in the ideal model.

At 6 GHz, it can support TE10 propagation.

However, higher-order modes must also be considered when determining the single-mode operating band.

### **22.6 Propagation constant and guide wavelength**

The propagation constant is:

\\[ \boxed{ \beta=\sqrt{k^2-k_c^2} } \\]

The guide wavelength is:

\\[ \boxed{ \lambda_g=\frac{2\pi}{\beta} } \\]

For a hollow rectangular waveguide:

\\[ \boxed{ \lambda_g= \frac{\lambda} {\sqrt{1-(f_c/f)^2}} } \\]

Notice:

\\[ \lambda_g>\lambda \\]

For propagating modes.

The guide wavelength is different from the free-space wavelength because the wave is constrained by the waveguide boundary conditions.

### **22.7 Phase velocity and group velocity**

Phase velocity:

\\[ \boxed{ v_p=\frac{\omega}{\beta} } \\]

Group velocity:

\\[ \boxed{ v_g=\frac{d\omega}{d\beta} } \\]

For an ideal hollow waveguide filled with a homogeneous lossless medium:

\\[ \boxed{ v_p=\frac{v}{\sqrt{1-(f_c/f)^2}} } \\]

\\[ \boxed{ v_g=v\sqrt{1-(f_c/f)^2} } \\]

Where \\(v=1/\sqrt{\mu\epsilon}\\).

An interesting result is:

\\[ \boxed{v_pv_g=v^2} \\]

For a lossless hollow waveguide with this dispersion relation.

Phase velocity can exceed the speed of light in vacuum in some waveguides, but this does not mean information or energy travels faster than light. Group velocity describes the energy propagation velocity in this ideal case.

### **22.8 Applications of waveguides**

[A Tutorial on Radar System Engineering | PPTX](https://images.openai.com/static-rsc-4/8ZS8t41ERBEJ78kgepntxDqusaLLLC-5OheqmMXtvaXVrk8d3x6KjXs0luJ5HZLZOci8XX9dW4g8VaMVzNcIqEnd3qx8_siZRCY6YtuQZFQY6UAnQBRPMQM7yBbbJPDWWbPqZzDLKpWbbOd5DXC6UUSvXBrgKg8emSCgZMYUSiU?purpose=inline)

[China Customized Ku Band Single Polarity LNB Feedhorn WR75 Waveguide Manufacturers, Suppliers, Factory - Quotation & Free Sample - Bowei Electronics](https://images.openai.com/static-rsc-4/a5FuZFnP8C4HIpJjkpFHjvkYyS3xwcFYd_M9emD_Ps7PWscyMayDfMCZNs_zCJN9qap_cgkVzkCFr6dwhLKegIht2YDhk3spMg5PTGuTOG-D5l2SswX0yEBVfIvkUfZjvs8s8BIY0pNYSvbRveJ3cKbQ0Pbiv0tNmMK_tjm391Y?purpose=inline)

[Compare step- index and graded-index fiber.](https://images.openai.com/static-rsc-4/LGoPubXZbinEdwGKPCUMmuDoEFdtA-PKsU6NTtlT3L1d2bghPEkEMOrN7Xc9NUCsKT6ne3jnl3Rgzj5AepjUDF4XuOvj1yP52i2RPHMfJ3QQ3oI1F7GPhzdWbACCH_zu5mi40Iomb4nqDTd9rPNdMCfi_UCcHG7gbX_t1WcLhro?purpose=inline)

11

- Radar transmitters and receivers.
- Satellite communication.
- Microwave ovens.
- Microwave test equipment.
- High-power RF transmission.
- Millimetre-wave communication.
- Optical fibre communication.
- Integrated photonics.

## **23. Waveguides versus transmission lines versus antennas**

These three concepts are closely related, but their functions are different.

| Feature               | Transmission line                   | Waveguide                               | Antenna                        |
| --------------------- | ----------------------------------- | --------------------------------------- | ------------------------------ |
| Main purpose          | Guided power transfer               | Guided EM propagation                   | Radiation and reception        |
| Typical structure     | Coaxial, microstrip                 | Hollow metallic or dielectric           | Conducting radiating structure |
| Field configuration   | Often TEM or quasi-TEM              | TE/TM in hollow metal guide             | Radiating near and far fields  |
| Frequency             | Low to microwave, depending on type | Mainly microwave and higher frequencies | Wide range                     |
| Example               | Coaxial cable                       | Rectangular waveguide                   | Dipole                         |
| Main design parameter | Characteristic impedance            | Mode and cutoff frequency               | Resonance, gain and pattern    |

A typical RF communication chain is:

**RF signal generator / transmitter**

**RF amplifier**

**Transmission line / waveguide**

**Transmitting antenna**

**Electromagnetic wave through space**

**Receiving antenna**

**Receiver / signal processing**

This is the fundamental architecture of many wireless communication systems.

## **24. Advanced topics that emerge from EMFT, antennas and waveguides**

Once Maxwell's equations and wave propagation are understood, several advanced research areas become accessible.

### **24.1 Scattering parameters (S-parameters)**

At microwave frequencies, conventional voltage and current measurements become difficult.

Engineers instead use incident and reflected travelling waves.

S-parameters describe how power waves interact with a microwave network.

For a two-port network:

\\[ \begin{bmatrix} b_1\\\b_2 \end{bmatrix} = \begin{bmatrix} S\_{11}&S\_{12}\\\ S\_{21}&S\_{22} \end{bmatrix} \begin{bmatrix} a_1\\\a_2 \end{bmatrix} \\]

Where:

- \\(S\_{11}\\): Input reflection coefficient.
- \\(S\_{21}\\): Forward transmission coefficient.
- \\(S\_{12}\\): Reverse transmission coefficient.
- \\(S\_{22}\\): Output reflection coefficient.

Applications include antenna measurement, RF amplifier design, microwave filters and impedance matching.

### **24.2 Smith chart**

[Support plotting to Smith Charts · Issue #4074 · plotly/plotly.js · GitHub](https://images.openai.com/static-rsc-4/XBPLKQSx7sQ4yPrexbG30l-nN7LUq8njmDbhjk-KVukDK3hg0JgA8scGLGC1iKQ6gxv2YBTAhVSf5CbqgavYgc-eAvG-CWnVL_O21teofgJjEyWqDbrma8rJoGWXcB-x7r8POOWGrxA1YMlkoFc65vHd-KOgreKZGDa8UokzIxM?purpose=inline)

[github.com](https://github.com/plotly/plotly.js/issues/4074?utm_source=chatgpt.com)

The Smith chart is a graphical representation of complex reflection coefficients and normalized impedances.

It is used to:

- Match antenna impedance.
- Design matching networks.
- Analyse transmission lines.
- Determine standing-wave ratios.
- Design RF circuits.

### **24.3 Metamaterials**

Metamaterials are engineered structures whose electromagnetic properties arise from their internal geometry and arrangement.

They can exhibit unusual effective material parameters, including negative permittivity and permeability over particular frequency bands.

Applications include:

- Compact antennas.
- Electromagnetic cloaking research.
- Frequency-selective surfaces.
- Microwave absorbers.
- Advanced lensing systems.

### **24.4 Computational electromagnetics**

Analytical solutions become difficult when antenna geometries, dielectric structures and boundary conditions become complicated.

Numerical techniques are therefore used.

| Method                               | Main purpose                                      |
| ------------------------------------ | ------------------------------------------------- |
| Finite Difference Time Domain (FDTD) | Time-domain electromagnetic simulation            |
| Finite Element Method (FEM)          | Complex geometries and field solutions            |
| Method of Moments (MoM)              | Integral-equation antenna and scattering analysis |
| Boundary Element Method (BEM)        | Boundary-based electromagnetic problems           |
| Transmission Line Matrix (TLM)       | Time-domain electromagnetic simulation            |

[HFSS 3D Layout Webinar Series | Ansys](https://images.openai.com/static-rsc-4/v3t7BDngTEkg_fBS7B1Afbnn5PAGfdTBkSSKZTyO9gTiuOJYbYDl9mPjh1RkAnprWiPUAmSyQjLlxbyLLep769Ny6a0crZrcmZia11E9W1LPhEGS0EGgJZDlbdFS5cnicIkAJNvBnv4IXw7_XHPOTaEjrYedbRgT4qbs79SHP3g?purpose=inline)

[1. Simulating a Waveguide in 2D — EMopt 2019.5.6 documentation](https://images.openai.com/static-rsc-4/K15DLFFVmMNbSiQJANoZl1Ovk43lqZ9-seuysfPtf0kjBHKfTDPZKT4uvwGKXeLrf4IEtif9elPo4_mnp5PoLsKuN8YSYyKDbEXS3VrEPF_803pi5TW8y15Dvqu_-lotWGvsetNsAb1jJeTjub1o1nJw93Q0t-X8LOFGnrbl-gc?purpose=inline)

[COMSOL 6.4 - Dipole Antenna](https://images.openai.com/static-rsc-4/8uxjqJN_fJrUfABWYCkK1mq2zOybx_P04Of4qy5JuAP057lb24NBPM1LBCloW8dSmf1qoVBi-Zw1vvFa7iHQhEQwsB9PAuXuhrxvUr5BDNxvLHNpVR8xy3Sduj0SbruxsM4O4hr5cSYAQ6LFQTNfkojTMG5Br-8QbshExHAJ47Q?purpose=inline)

14

These methods are extensively used in tools such as:

- Ansys HFSS.
- CST Studio Suite.
- COMSOL Multiphysics.
- Altair FEKO.
- openEMS.

They allow engineers to simulate antennas, waveguides, microwave circuits, scattering, radiation patterns and electromagnetic compatibility before fabricating hardware.

## **25. How all these concepts are connected**

The complete development can be understood through the following conceptual structure.

**Electricity and magnetism**

Coulomb, Ørsted, Ampère and Faraday

\\(\vec E,\quad\vec H,\quad\vec D,\quad\vec B\\)

**Maxwell's equations**

Unification of electric and magnetic fields

\\(\nabla\times\vec E=-\frac{\partial\vec B}{\partial t}\\)\\(\nabla\times\vec H=\vec J+\frac{\partial\vec D}{\partial t}\\)

**Electromagnetic wave equation**

\\(\nabla^2\vec E=\mu\epsilon\frac{\partial^2\vec E}{\partial t^2}\\)

Propagation of electromagnetic energy

**Free-space propagation**

Reflection, refraction, polarization, radiation

**Guided propagation**

Transmission lines and waveguides

**Antennas and microwave engineering**

Generation, transmission, reception and control of electromagnetic energy

**Modern engineering applications**

5G/6G, radar, satellite communication, IoT, remote sensing and photonics

## **26. Comprehensive formula reference**

This table collects the most important equations from the article.

| Concept                      | Formula                                                           |
| ---------------------------- | ----------------------------------------------------------------- |
| Coulomb's law                | \\(F=\frac{q_1q_2}{4\pi\epsilon r^2}\\)                           |
| Electric field               | \\(\vec E=\vec F/q\\)                                             |
| Electric potential           | \\(\vec E=-\nabla V\\)                                            |
| Gauss's law                  | \\(\nabla\cdot\vec D=\rho_v\\)                                    |
| Magnetic Gauss's law         | \\(\nabla\cdot\vec B=0\\)                                         |
| Biot–Savart law              | \\(d\vec B=\frac{\mu_0 I}{4\pi}\frac{d\vec l\times\hat r}{r^2}\\) |
| Faraday's law                | \\(\nabla\times\vec E=-\partial\vec B/\partial t\\)               |
| Ampère–Maxwell law           | \\(\nabla\times\vec H=\vec J+\partial\vec D/\partial t\\)         |
| Wave velocity                | \\(v=1/\sqrt{\mu\epsilon}\\)                                      |
| Wavelength                   | \\(\lambda=v/f\\)                                                 |
| Intrinsic impedance          | \\(\eta=\sqrt{\mu/\epsilon}\\)                                    |
| Poynting vector              | \\(\vec S=\vec E\times\vec H\\)                                   |
| Skin depth                   | \\(\delta=\sqrt{2/(\omega\mu\sigma)}\\)                           |
| Reflection coefficient       | \\(\Gamma=(\eta_2-\eta_1)/(\eta_2+\eta_1)\\)                      |
| Transmission-line impedance  | \\(Z_0=\sqrt{L/C}\\), lossless line                               |
| Transmission-line reflection | \\(\Gamma_L=(Z_L-Z_0)/(Z_L+Z_0)\\)                                |
| VSWR                         | \\((1+\|\Gamma\|)/(1-\|\Gamma\|)\\)                               |
| Dipole length                | \\(L\approx\lambda/2\\)                                           |
| Antenna gain                 | \\(G=\eta\_{\text{rad}}D\\)                                       |
| Friis equation               | \\(P_r=P_tG_tG_r(\lambda/4\pi R)^2\\)                             |
| Waveguide cutoff             | \\(f_c=\frac{1}{2\sqrt{\mu\epsilon}}\sqrt{(m/a)^2+(n/b)^2}\\)     |
| Guide wavelength             | \\(\lambda_g=2\pi/\beta\\)                                        |

## **27. Suggested learning sequence: From basic EMFT to advanced antenna engineering**

The following sequence is appropriate for developing a strong theoretical and practical understanding.

## **Stage 1: Electrostatics and magnetostatics**

1. Electric charge and Coulomb's law.
2. Electric field and electric potential.
3. Electric flux and Gauss's law.
4. Capacitance and dielectric materials.
5. Magnetic field and Biot–Savart law.
6. Ampère's circuital law.
7. Magnetic flux and electromagnetic induction.

## **Stage 2: Electrodynamics and Maxwell's equations**

1. Faraday's law and Lenz's law.
2. Displacement current.
3. Maxwell's four equations.
4. Boundary conditions.
5. Electromagnetic wave equation.
6. Plane-wave propagation.
7. Polarization and Poynting theorem.
8. Reflection, transmission and refraction.

## **Stage 3: Transmission lines and waveguides**

1. Distributed RLCG parameters.
2. Telegrapher's equations.
3. Characteristic impedance.
4. Reflection coefficient and VSWR.
5. Smith chart and impedance matching.
6. Rectangular waveguides.
7. TE, TM and TEM modes.
8. Cutoff frequency and dispersion.
9. Dielectric waveguides and optical fibres.

## **Stage 4: Antenna engineering**

1. Electromagnetic radiation and retarded potentials.
2. Hertzian dipole.
3. Short dipole and half-wave dipole.
4. Radiation patterns and directivity.
5. Radiation resistance and antenna impedance.
6. Polarization and antenna efficiency.
7. Antenna arrays and array factor.
8. Beamforming and phased arrays.
9. Microstrip and patch antennas.
10. RF link budget and Friis equation.

## **Stage 5: Advanced electromagnetic engineering**

1. Scattering parameters and microwave networks.
2. Microwave filters and resonators.
3. FDTD, FEM and Method of Moments.
4. Metamaterials and frequency-selective surfaces.
5. Electromagnetic compatibility and shielding.
6. Phased-array radar and MIMO antennas.
7. Millimetre-wave and terahertz engineering.
8. Computational antenna optimization.

## **28. Practical experiments and simulation tools**

The theory becomes much easier to understand when you connect the equations with actual electromagnetic fields.

Here are useful experiments to perform.

| Experiment                          | What to investigate             | Recommended tool |
| ----------------------------------- | ------------------------------- | ---------------- |
| Electric field around charges       | Coulomb's law and Gauss's law   | MATLAB / Python  |
| Magnetic field around a wire        | Ampère's law                    | MATLAB           |
| Capacitor charging                  | Electric-field energy           | LTspice          |
| Electromagnetic wave propagation    | Maxwell's equations             | MATLAB / Python  |
| Reflection at dielectric boundaries | Fresnel coefficients            | MATLAB           |
| Transmission-line matching          | Reflection coefficient and VSWR | RF simulation    |
| Rectangular waveguide               | TE10 field distribution         | CST / HFSS       |
| Dipole antenna                      | Radiation pattern and impedance | 4NEC2 / openEMS  |
| Patch antenna                       | Resonance and bandwidth         | CST / HFSS       |
| Antenna array                       | Beam steering                   | MATLAB / Python  |
| Electromagnetic scattering          | Field distribution              | COMSOL / openEMS |

### **Recommended software**

[Using Nanosatellites, Simulation, and Crop Residue to Help Farmers](https://images.openai.com/static-rsc-4/dHr1QoghnKqT1CM8CzdKZbSyZ6itHE_5CPOSuLY97SeXcqnWo1kKzBpLf3sgxfzZWcQRfM9_fDrCGgLTXn5ygLAWaP6o2KDeO1vy4f-cxesL1VMSbLO1t06oubyjpoy8CzTmRsfQTIFTJ6ObLHfuDe3i3PIr8MNIKbY7KBbuXb8?purpose=inline)

**Ansys HFSS**

Industry-standard 3D electromagnetic simulation, particularly useful for antennas, microwave circuits and waveguides.

[Official website](https://www.ansys.com/products/electronics/ansys-hfss?utm_source=chatgpt.com)

[SIMULIA CST Studio Suite – EMAG Simulation & Analysis Software](https://images.openai.com/static-rsc-4/PZ1KBOBlWGc5MXFtnTAR9zzFMSgHZ5s8_6gszf3Q4WBwkkw1mAQsmZRJINVWFJNWxfs9p-D5ay0s5BVcCuZ_oMi_AmLaEy-Q81Gf_k54uA4LBoY75Ym0TeB7xf5JiLJxe6O5c5pA-0VvHZi-GgvUPQ4AX-7874MkmeJCNG57_6I?purpose=inline)

**CST Studio Suite**

3D electromagnetic simulation for antenna, RF, microwave and EMC design.

[Official website](https://www.3ds.com/products/simulia/cst-studio-suite?utm_source=chatgpt.com)

[openEMS - open source electromagnetic simulator | Sudonull](https://images.openai.com/static-rsc-4/_by4bmA9Y79Xbjeh6AzSWEh7CIQScHVMQXxmYzq--ykydEuX9mcc1x1_AUVSBh3T_Edug6jAY307sD-kh9CHB-ISOyHtqKGaHON9RoX5ze8p4SCLB-tHXabQcVjUr2yKh8SoLizOg_6Vj0fl-px2ndYKZWBMCdER9w0-H4QRsns?purpose=inline)

**openEMS**

Open-source FDTD electromagnetic simulation environment. Particularly useful for research and reproducible experiments.

[Official website](https://openems.de/?utm_source=chatgpt.com)

[Antennenmodellierung mit 4NEC2](https://images.openai.com/static-rsc-4/BTHbqEHSM8U-N2pYRGeAg5cHKdRJMF6vlaWgOL6GgC26A3_HNGGXDZudjxeqwF5guu3IWDnUFihlh4C8XIsuPjtIspf9iptNOAa009tD4e_TlGq-aBuWZZAzdiq7GoGPf95X0_6ZUSf0S59ndK4dz9FQajn2ndcpyNFHe44ZYAc?purpose=inline)

**4NEC2**

Useful for modelling wire antennas and examining radiation patterns.

[Official website](https://www.qsl.net/4nec2/?utm_source=chatgpt.com)

[从单元到阵列——利用MATLAB进行天线和天线阵原型设计 - MATLAB & Simulink](https://images.openai.com/static-rsc-4/OQip-c_1eiShspu0uMgeQUg-MZaDtmguu_gK8sVTht-FTFYdCEBi2-cKw1Wmrtgg4tDxrqHZo0Ep3_343EjjcmN0-Cq_lTs8yi0MO50QW0BPbacF5fxRYb4EDeLnahe15YQRuEjbVi5SgiZhxu22RUr0bJ-8LPLy2QxEjkWwmXU?purpose=inline)

**MATLAB Antenna Toolbox**

Antenna modelling, radiation-pattern analysis, array design and RF propagation studies.

[Official website](https://www.mathworks.com/products/antenna.html?utm_source=chatgpt.com)

## **29. Recommended books and academic resources**

These resources provide a structured route from undergraduate EMFT to advanced antenna and microwave engineering.

| Book / resource                                            | Author / institution                  | Recommended focus                     |
| ---------------------------------------------------------- | ------------------------------------- | ------------------------------------- |
| *Engineering Electromagnetics*                             | William H. Hayt and John A. Buck      | Undergraduate EMFT                    |
| *Introduction to Electrodynamics*                          | David J. Griffiths                    | Physical and mathematical foundations |
| *Electromagnetic Field Theory: A Problem-Solving Approach* | Markus Zahn, MIT                      | Fields, waves and guided propagation  |
| *Antenna Theory: Analysis and Design*                      | Constantine A. Balanis                | Antenna theory and design             |
| *Antenna Theory and Design*                                | Warren L. Stutzman and Gary A. Thiele | Practical antenna engineering         |
| *Foundations for Microwave Engineering*                    | Robert E. Collin                      | Microwave and waveguide theory        |

Particularly useful free academic material:

1. [MIT – Electromagnetic Field Theory by Markus Zahn](https://ocw.mit.edu/courses/res-6-002-electromagnetic-field-theory-a-problem-solving-approach-spring-2008/pages/textbook-contents/?utm_source=chatgpt.com). Its chapters progress from electrostatics and magnetostatics to Maxwell's equations, guided waves and radiation.
2. [MIT – Electromagnetics and Applications lecture notes](https://ocw.mit.edu/courses/6-013-electromagnetics-and-applications-fall-2005/resources/lecture-notes/?utm_source=chatgpt.com). Includes dedicated lectures on Maxwell's equations, transmission lines, waveguides, radiation, dipole arrays and receiving antennas.
3. [MIT – Electromagnetics, 6.630](https://ocw.mit.edu/courses/6-630-electromagnetics-fall-2006/?utm_source=chatgpt.com). Covers polarization, dipole antennas, wireless communication, dielectric waveguides and transmission-line theory.
4. [IIT Madras – Engineering Electromagnetics course](https://ee.iitm.ac.in/~uday/2024b-EE2025/index.html?utm_source=chatgpt.com). Provides a useful sequence of lectures on dipole antennas, radiation patterns, waveguides and antenna arrays.
5. [MIT – Maxwell's Equations and Electromagnetic Waves](https://www.ocw.mit.edu/courses/8-03sc-physics-iii-vibrations-and-waves-fall-2016/pages/part-ii-electromagnetic-waves/lecture-12/?utm_source=chatgpt.com). Useful for understanding the derivation of the electromagnetic wave equation.

## **30. Final conceptual understanding**

The central idea behind the entire subject is that electricity and magnetism are not independent phenomena.

They are two interconnected aspects of the electromagnetic field.

The development of electromagnetic engineering can be understood through these fundamental questions:

| Question                                            | Mathematical concept                      |
| --------------------------------------------------- | ----------------------------------------- |
| How do charges interact?                            | Coulomb's law                             |
| How do we describe their influence in space?        | Electric field                            |
| How is electric potential related to the field?     | Gradient and potential                    |
| How do electric currents generate magnetic fields?  | Ampère's law                              |
| How do changing magnetic fields generate voltage?   | Faraday's law                             |
| How are electricity and magnetism unified?          | Maxwell's equations                       |
| How do fields propagate through space?              | Electromagnetic wave equation             |
| How does electromagnetic energy travel?             | Poynting theorem                          |
| How do we transfer RF energy between circuits?      | Transmission-line theory                  |
| How do we guide waves through hollow structures?    | Waveguide theory                          |
| How do we radiate energy into space?                | Antenna theory                            |
| How do we control radiation direction?              | Antenna arrays and beamforming            |
| How do we calculate real-world antenna performance? | Radiation patterns, gain and link budgets |
| How do we solve complicated field problems?         | FDTD, FEM and MoM                         |

The most important conceptual transition is:

**Electrostatics explains fields produced by stationary charges. Magnetostatics explains fields produced by steady currents. Maxwell's equations explain time-varying electromagnetic fields. The wave equation explains propagation. Antenna theory explains radiation and reception. Transmission-line and waveguide theory explain guided propagation.**

Together, these concepts provide the theoretical foundation for modern wireless communication, microwave engineering, radar, satellite systems, optical communication and advanced electronic systems.