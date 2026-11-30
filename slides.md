---
# You can also start simply with 'default'
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: /sundog.jpg
# some information about your slides (markdown enabled)
title: LBM Electromagnetics — IRN Research Seminar, LOA
info: |
  ## IRN Research Seminar, LOA — 2 December 2026
  Mohd Meraj Khan · PhD work (IIT Madras) and postdoc plan (LOA)
# apply unocss classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions

# enable MDC Syntax: https://sli.dev/features/mdc
mdc: false
pointer: true

slideNumber: true
---
<div class="text-9 leading-tight font-500 mt--60">
  A Lattice Boltzmann Framework for Simulating
  Electromagnetic Scattering and Radiation Forces
</div>

<div class="mt-10 text-5">
  Mohd Meraj Khan
</div>

<div class="mt-0 text-3.5 opacity-70">
  Postdoctoral Researcher · LOA
</div>

<div class="mt-12 text-3.5 opacity-70">
  IRN meeting <br>
  2 December 2026
</div>

<div class="absolute bottom-8 left-12 text-3 opacity-60">
  Université de Lille · CNRS · UMR 8518
</div>

<div class="absolute bottom-6 right-12">
  <img src="/figures/loa.png" class="h-12 w-auto">
</div>


<div class="abs-br m-1.5 text-2.0 opacity-40">
  Background image: https://pixabay.com
</div>

---
slideNumber: 2
---

# Outline

<div class="grid grid-cols-2 gap-10 mt-12">

<div class="border rounded-xl p-6 shadow-sm">

### Part I — PhD work
<div class="text-sm text-gray-500 mb-4">IIT Madras</div>

- Lattice Boltzmann method for Maxwell's equations
- Solver design and parallel implementation
- Validation: scattering from cylinders, hexagons and spheres
- Radiation forces and torques on Janus particles

</div>

<div class="border rounded-xl p-6 shadow-sm">

### Part II — Postdoc at LOA
<div class="text-sm text-gray-500 mb-4">CNRS → CNES fellowship</div>

- Why ice crystal optics needs a new solver
- Step 1 — Code development: TF/SF source, absorption, MPI
- Benchmarking against established methods
- Step 2 — Optical property database of ice crystals

</div>

</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 4
layout: center
class: text-center
---

<div class="text-sm uppercase tracking-widest opacity-50">Part I</div>

# PhD Work

<div class="opacity-70 mt-2">A lattice Boltzmann framework for electromagnetic scattering and radiation forces</div>

---
slideNumber: 4
---

# Electromagnetic Scattering and Radiation Forces

<div class="text-gray-500 mb-8">
Light–matter interaction produces two fundamental effects
</div>

<div class="grid grid-cols-2 gap-12">

<div class="border rounded-xl p-6 shadow-sm">

### Electromagnetic Scattering

• Redistribution of EM energy   
• Observable scattering patterns  

**Applications**

• Remote sensing  
• Climate modeling  
• Optical diagnostics  

</div>

<div class="border rounded-xl p-6 shadow-sm">

### Radiation Force

• Momentum transfer from EM waves  
• Force on particles  

**Applications**

• Optical tweezers  
• Particle manipulation  
• Solar sails  

</div>

</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 5
---

# Computational Methods for EM Scattering

Comparison of existing numerical approaches

<table class="w-full border-collapse border text-center text-3.5 mt-2">
  <thead>
    <tr class="bg-gray-100">
      <th class="border px-3 py-2 text-center font-bold">Method category</th>
      <th class="border px-3 py-2 text-center font-bold">Method</th>
      <th class="border px-3 py-2 text-center font-bold">Domain</th>
      <th class="border px-3 py-2 text-center font-bold">Applicable shapes</th>
      <th class="border px-3 py-2 text-center font-bold">Challenges</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="border px-3 py-2" rowspan="2">Series expansion of basis function</td>
      <td class="border px-3 py-2">Mie</td>
      <td class="border px-3 py-2">Frequency domain</td>
      <td class="border px-3 py-2">Sphere, circular cylinder</td>
      <td class="border px-3 py-2"></td>
    </tr>
    <tr>
      <td class="border px-3 py-2">T-matrix</td>
      <td class="border px-3 py-2">''</td>
      <td class="border px-3 py-2">Shapes with symmetries</td>
      <td class="border px-3 py-2"></td>
    </tr>
    <tr>
      <td class="border px-3 py-2" rowspan="2">Solves IE at grids</td>
      <td class="border px-3 py-2">DDA</td>
      <td class="border px-3 py-2">''</td>
      <td class="border px-3 py-2">Arbitrary shape</td>
      <td class="border px-3 py-2">Size parameter 10 <div class="text-2"> Kahnert (2016) </div> </td>
    </tr>
    <tr>
      <td class="border px-3 py-2">MoM</td>
      <td class="border px-3 py-2">''</td>
      <td class="border px-3 py-2">''</td>
      <td class="border px-3 py-2">Low accuracy <div class="text-2"> Mishchenko (2014) </div> </td>
    </tr>
    <tr>
      <td class="border px-3 py-2" rowspan="2">Solves PDE at grids</td>
      <td class="border px-3 py-2">FEM</td>
      <td class="border px-3 py-2">''</td>
      <td class="border px-3 py-2">''</td>
      <td class="border px-3 py-2">Size parameter 10 <div class="text-2"> Mishchenko et. al (2000)  </div> </td>
    </tr>
    <tr>
      <td class="border px-3 py-2">FDTD</td>
      <td class="border px-3 py-2">Time domain</td>
      <td class="border px-3 py-2">''</td>
      <td class="border px-3 py-2">Size parameter 20 <div class="text-2"> Kahnert (2016)  </div> </td>
    </tr>
    <tr>
      <td class="border px-3 py-2" colspan="1">Solves particle populations at grids</td>
      <td class="border px-3 py-2"><span class="bg-yellow-200 px-2 rounded">Lattice Boltzmann method</span></td>
      <td class="border px-3 py-2">''</td>
      <td class="border px-3 py-2">''</td>
    </tr>
  </tbody>
</table>

<v-drag pos="783,27,155,_">
<div class="text-3 ">

$$
\text{Size parameter}  = 2 \pi \frac{a}{\lambda}
$$
</div>
</v-drag>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
layout: default
slideNumber: 6
---

# Electromagnetic Lattice Boltzmann Method

Macroscopic equations and their mesoscopic LBM representation

<div class="grid grid-cols-2 gap-6 mt--5">

<div class="pl-0">

<div  class="text-4" >
<p class="text-lg mb-3">Maxwell's equations</p>

$$
\begin{alignedat}{3}
\nabla \cdot \mathbf{D} &= \rho 
&\quad\quad &
\nabla \times \mathbf{E} &= -\frac{\partial \mathbf{B}}{\partial t} \\[1.2em]
\nabla \cdot \mathbf{B} &= 0
&\quad\quad &
\nabla \times \mathbf{H} &= \mathbf{J} + \frac{\partial \mathbf{D}}{\partial t}
\end{alignedat}
$$
</div>

<div class="text-4" >
<p class="mt-4 ">For linear media</p>

$$
\mathbf{D} = \varepsilon \mathbf{E}, \quad \mathbf{B} = \mu \mathbf{H}
$$

</div>

<div class="text-4" >
<p class="mt-4 ">Boundary conditions at the interface of two media</p>

$$
\begin{array}{cc}
\begin{aligned}
\hat{n} \cdot (\mathbf{D}_{2} - \mathbf{D}_{1}) &= \sigma \\[1.2em]
\hat{n} \times (\mathbf{E}_{2} - \mathbf{E}_{1}) &= 0
\end{aligned}
&
\begin{aligned}
\hat{n} \cdot (\mathbf{B}_{2} - \mathbf{B}_{1}) &= 0 \\[1.2em]
\hat{n} \times (\mathbf{H}_{2} - \mathbf{H}_{1}) &= \mathbf{K}
\end{aligned}
\end{array}
$$
</div>
</div>


</div>


<div class="abs-bl m-2 mr-5 text-2.5">
  Griffiths (2013)
</div>




<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
layout: default
slideNumber: 6
---

# Electromagnetic Lattice Boltzmann Method

Macroscopic equations and their mesoscopic LBM representation

<div class="grid grid-cols-2 gap-6 mt--5">

<div class="pl-0">

<div  class="text-4" >
<p class="text-lg mb-3">Maxwell's equations</p>

$$
\begin{alignedat}{3}
\nabla \cdot \mathbf{D} &= \rho 
&\quad\quad &
\nabla \times \mathbf{E} &= -\frac{\partial \mathbf{B}}{\partial t} \\[1.2em]
\nabla \cdot \mathbf{B} &= 0
&\quad\quad &
\nabla \times \mathbf{H} &= \mathbf{J} + \frac{\partial \mathbf{D}}{\partial t}
\end{alignedat}
$$
</div>

<div class="text-4" >
<p class="mt-4 ">For linear media</p>

$$
\mathbf{D} = \varepsilon \mathbf{E}, \quad \mathbf{B} = \mu \mathbf{H}
$$
</div>

<div class="text-4" >
<p class="mt-4 ">Boundary conditions at the interface of two media</p>

$$
\begin{array}{cc}
\begin{aligned}
\hat{n} \cdot (\mathbf{D}_{2} - \mathbf{D}_{1}) &= \sigma \\[1.2em]
\hat{n} \times (\mathbf{E}_{2} - \mathbf{E}_{1}) &= 0
\end{aligned}
&
\begin{aligned}
\hat{n} \cdot (\mathbf{B}_{2} - \mathbf{B}_{1}) &= 0 \\[1.2em]
\hat{n} \times (\mathbf{H}_{2} - \mathbf{H}_{1}) &= \mathbf{K}
\end{aligned}
\end{array}
$$
</div>
</div>


<div class="pl-0">

<div >
<p class="text-lg mb-3">Lattice Boltzmann method</p>


<div class="relative w-full mt-0">

<div  absolute inset-0 >
<div >
<div class="flex justify-between items-center text-3.5 mt-2">
  <div class="text-center mr-15 ml-10">
    Post collision
  </div>
  <div class="text-center ml-15 mr-15">
    Pre collision
  </div>
</div>

<figure class="text-center item-center my-1">
  <img src="/figures/LBM_Kruger.png" alt="Image 1" class="h-auto">
</figure>

</div>
</div>

</div>

</div>

<div class="abs-bl m-2 mr-5 text-2.5">
  Griffiths (2013)
</div>
<div class="abs-br m-2 mr-5 text-2.5">
  Timm Kruger (2017)
</div>

</div>

<v-drag  pos="478,359,282,_">
<div class="text-3 text-left">

$$
f_i^* (\vec{x}, t) = f_i (\vec{x}, t) + \frac{\Delta t}{\tau} \left[f_i^{eq} (\vec{x}, t) - f_i (\vec{x}, t) \right]
$$
</div>
</v-drag>

<v-drag pos="766,363,198,_">
<div class="text-3 text-left">

$$
f_i (\vec{x} + \vec{c}_i \Delta t, t + \Delta t) = f_i^* (\vec{x}, t)
$$
</div>
</v-drag>


</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
layout: default
slideNumber: 6
---

# Electromagnetic Lattice Boltzmann Method

Macroscopic equations and their mesoscopic LBM representation

<div class="grid grid-cols-2 gap-6 mt--5">

<div class="pl-0">

<div  class="text-4" >
<p class="text-lg mb-3">Maxwell's equations</p>

$$
\begin{alignedat}{3}
\nabla \cdot \mathbf{D} &= \rho 
&\quad\quad &
\nabla \times \mathbf{E} &= -\frac{\partial \mathbf{B}}{\partial t} \\[1.2em]
\nabla \cdot \mathbf{B} &= 0
&\quad\quad &
\nabla \times \mathbf{H} &= \mathbf{J} + \frac{\partial \mathbf{D}}{\partial t}
\end{alignedat}
$$
</div>

<div class="text-4" >
<p class="mt-4 ">For linear media</p>

$$
\mathbf{D} = \varepsilon \mathbf{E}, \quad \mathbf{B} = \mu \mathbf{H}
$$
</div>

<div class="text-4" >
<p class="mt-4 ">Boundary conditions at the interface of two media</p>

$$
\begin{array}{cc}
\begin{aligned}
\hat{n} \cdot (\mathbf{D}_{2} - \mathbf{D}_{1}) &= \sigma \\[1.2em]
\hat{n} \times (\mathbf{E}_{2} - \mathbf{E}_{1}) &= 0
\end{aligned}
&
\begin{aligned}
\hat{n} \cdot (\mathbf{B}_{2} - \mathbf{B}_{1}) &= 0 \\[1.2em]
\hat{n} \times (\mathbf{H}_{2} - \mathbf{H}_{1}) &= \mathbf{K}
\end{aligned}
\end{array}
$$
</div>
</div>


<div class="pl-0">

<div >
<p class="text-lg mb-3">Lattice Boltzmann method</p>


<div class="relative w-full mt-0">

<div  absolute inset-0 >
<div >
<div class="flex justify-between items-center text-3.5 mt-2">
  <div class="text-center mr-15 ml-10">
    Post collision
  </div>
  <div class="text-center ml-15 mr-15">
    Pre collision
  </div>
</div>

<figure class="text-center item-center my-1">
  <img src="/figures/LBM_Kruger.png" alt="Image 1" class="h-auto">
</figure>

</div>
</div>

</div>

</div>

<div class="abs-bl m-2 mr-5 text-2.5">
  Griffiths (2013)
</div>
<div class="abs-br m-2 mr-5 text-2.5">
  Hauser and Verhey (2017), Timm Kruger (2017)
</div>

</div>

<v-drag  pos="478,359,282,_">
<div class="text-3 text-left">

$$
f_i^* (\vec{x}, t) = f_i (\vec{x}, t) + \frac{\Delta t}{\tau} \left[f_i^{eq} (\vec{x}, t) - f_i (\vec{x}, t) \right]
$$
</div>
</v-drag>

<v-drag pos="766,363,198,_">
<div class="text-3 text-left">

$$
f_i (\vec{x} + \vec{c}_i \Delta t, t + \Delta t) = f_i^* (\vec{x}, t)
$$
</div>
</v-drag>


<v-drag pos="553,409,341,_">
<div class="text-3 text-left">

$$
{\bf e}_i^{eq} ({\bf r} ,t) = 
    \begin{cases}
      \frac{1}{6}\Big(\mathbf{E} ({\bf r} ,t) -   {\bf c}_i \times \mathbf{H} ({\bf r} ,t) \Big) & \text{if $i \neq 0$}\\
      (\varepsilon_{r} - 1 ) \mathbf{E} ({\bf r} ,t) & \text{if $i = 0$}
    \end{cases},  \\
    {\bf h}_i^{eq} ({\bf r} ,t) = 
    \begin{cases}
      \frac{1}{6}\Big(\mathbf{H} ({\bf r} ,t) +  {\bf c}_i \times \mathbf{E} ({\bf r} ,t) \Big) & \text{if $i \neq 0$}\\
      (\mu_{r} - 1 ) \mathbf{H} ({\bf r} ,t) & \text{if $i = 0$}
    \end{cases},  
$$
</div>
</v-drag>

</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 7
---

# D3Q7 Lattice Model for Electromagnetic LBM

One rest state and six velocity directions along the Cartesian axes

<div class="w-auto my-0 ml--10">
    <img src="/figures/D3Q7.png" class="h-95 object-contain" />
    <p class="text-sm mt-2"></p>
</div>


<v-drag pos="555,108,408,_" class="text-3.5">

$$
\mathbf{c}_0=(0,0,0), \quad \text{(rest population)}
$$

$$
\mathbf{c}_{1,2}=(\pm 1,0,0), \quad \mathbf{c}_{3,4}=(0,\pm 1,0), \quad \mathbf{c}_{5,6}=(0,0,\pm 1)
$$

$$
w_i=\frac{1}{6}, \quad i = 1,...,6
$$
</v-drag>


<v-drag pos="698,358,242,_" class="text-3.5">
**Macroscopic field reconstruction**

$$
\varepsilon_r E_\alpha = \sum_{i=0}^{6} e_{\alpha,i}
$$

$$
\mu_r H_\alpha = \sum_{i=0}^{6} h_{\alpha,i}
$$
</v-drag>




<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 8
---

# LBM Solver Architecture

Hybrid **Python–C** solver architecture


<div class="text-center mt-15 text-gray-600">

### Simulation workflow

</div>

<!--
Python (setup) ⟶ C solver (LBM) ⟶ Python (analysis)
-->

<div class="flex justify-center items-center gap-2 mt-10">

<div class="border rounded-lg p-6 w-85 h-40 text-center">
<strong>Python 🐍</strong>

Geometry definition  
Simulation parameters  
Call C solver via`ctypes`
</div>

<div class="text-3xl mx-6">➡️</div>

<div class="border rounded-lg p-6 w-72 h-40 text-center">
<strong>C LBM Solver ⚙️</strong>

Collision  
Streaming  
Boundary conditions

</div>

<div class="text-3xl mx-6">➡️</div>

<div class="border rounded-lg p-6 w-65 h-40 text-center">
<strong>Python 🐍</strong>

Data analysis  
Visualization

</div>

</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 9
---

# Sequential Implementation of the LBM Solver

Collision and streaming in a single memory field

<figure class="flex flex-col items-center mt-17">
    <img src="/figures/sequential.png" alt="Image 1" class="w-150 h-auto">
</figure>

<v-drag  pos="231,110,482,_">
<div class="text-3.5 text-left">

$$
f_i (\vec{x} + \vec{c}_i \Delta t, t + \Delta t) = f_i (\vec{x}, t) + \frac{\Delta t}{\tau} \left[f_i^{eq} (\vec{x}, t) - f_i (\vec{x}, t) \right]
$$
</div>
</v-drag>





<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 9
---

# Sequential Implementation of the LBM Solver

Collision and streaming in a single memory field

<figure class="flex flex-col items-center mt-17">
    <img src="/figures/sequential.png" alt="Image 1" class="w-150 h-auto">
</figure>

<v-drag  pos="231,110,482,_">
<div class="text-3.5 text-left">

$$
f_i (\vec{x} + \vec{c}_i \Delta t, t + \Delta t) = f_i (\vec{x}, t) + \frac{\Delta t}{\tau} \left[f_i^{eq} (\vec{x}, t) - f_i (\vec{x}, t) \right]
$$
</div>
</v-drag>


<div class="bg-gray-100 rounded-lg">

Loop ordering for streaming:

<div class="text-center mt-0 text-sm">

$c_0$ : no streaming

</div>

<div class="grid grid-cols-3 gap-6 text-center mt--5 text-3">


<div>

**x-direction**

 
$c_1(+x), \quad i=N_x-1 \rightarrow 0$


$c_2(-x), \quad i=0 \rightarrow N_x-1$

</div>

<div>

**y-direction**


$c_3(+y), \quad j=N_y-1 \rightarrow 0$


$c_4(-y), \quad j=0 \rightarrow N_y-1$

</div>

<div>

**z-direction**


$c_5(+z), \quad k=N_z-1 \rightarrow 0$


$c_6(-z), \quad k=0 \rightarrow N_z-1$

</div>

</div>

</div>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>


---
slideNumber: 10
---

# Parallel Implementation of the LBM Solver

Two-memory scheme to avoid race conditions


<figure class="flex flex-col items-center mt--3">
    <img src="/figures/parallel.png" alt="Image 2" class="w-165 h-auto">
</figure>





<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 10
---

# Parallel Implementation of the LBM Solver

Two-memory scheme to avoid race conditions


<figure class="flex flex-col items-center mt--3">
    <img src="/figures/parallel.png" alt="Image 2" class="w-165 h-auto">
</figure>



##### Algorithm

<div class="grid grid-cols-3 gap-25 text-center text-3.5 mt-2 mx--5">

<div>

**1. Collision**

Post-collision update

$$
f_i^*(\mathbf{x},t)=
f_i(\mathbf{x},t)+
\frac{\Delta t}{\tau}
\left[f_i^{eq}(\mathbf{x},t)-f_i(\mathbf{x},t)\right]
$$

Write results to **buffer**

$$
f_i^* \rightarrow f_{\text{buffer}}
$$

</div>

<div>

**2. Streaming**

Propagate distributions along discrete velocities

$$
f_i(\mathbf{x}+\mathbf{c}_i\Delta t,t+\Delta t)
=
f_i^{*}(\mathbf{x},t)
$$

Stream values

**buffer → active array**

</div>

<div class="bg-gray-100 rounded-lg p-2">

**Memory layout**

Two arrays are used

- $f$ : distribution function  
- $f_{\text{buffer}}$ : temporary storage  

Prevents data overwrite during parallel streaming

</div>

</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>


---
layout: two-cols-header
slideNumber: 11
---

# Open Boundary Conditions

Allowing EM waves to exit the computational domain

::left::

<figure class="text-center item-center my-1">
  <img src="/figures/openBC.svg" alt="Image 1" class="h-90">
</figure>

::right::


- Incoming **populations** at the boundary are **unknown**

- Incoming populations are reconstructed using **linear extrapolation**

<div class="bg-gray-100 rounded-lg p-2">

Linear extrapolation:


$$
f_i^{L} = f_i^{L-\Delta x} 
$$

$$
L \rightarrow \text{boundary node}
$$

$$
L - \Delta x \rightarrow \text{first interior node}
$$
</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 12
---

# Research Problems Addressed in this Thesis

Three studies using the lattice Boltzmann framework

<div class="flex flex-col gap-4 mt-10">

<div class="border rounded-lg py-3 px-6 text-center">

**Scattering and Radiation Forces from Curved Surfaces - Applicability study**  
 *Published — Journal of Applied Physics*

</div>

<div class="border rounded-lg py-3 px-6 text-center opacity-30">

**Scattering Benchmarking via Near-to-Far-Field Transformation**  
*Published — JQSRT*

</div>

<div class="border rounded-lg py-3 px-6 text-center opacity-30">

**Radiation Forces and Torques on Janus Cylinders**  
*Published — Physical Review E*

</div>

</div>


---
slideNumber: 13
---

# Electromagnetic Scattering Problem Setup

Plane wave interacting with a cylindrical scatterer

<div class="flex justify-center w-full mt--7">
  <div class="w-3/4 h-auto text-center">
    <img src="/figures/scattering_Schematic.png" alt="Image 1" class="mx-auto">
  </div>
</div>





<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 13
---

# Electromagnetic Scattering Problem Setup

Plane wave interacting with a cylindrical scatterer

<div class="flex justify-center w-full mt--7">
  <div class="w-3/4 h-auto text-center">
    <img src="/figures/scattering_Schematic.png" alt="Image 1" class="mx-auto">
  </div>
</div>


<div class="grid grid-cols-2 gap-10 items-start justify-center mt--1">


<div class="bg-gray-100 rounded-lg p-2 h-45">
<div class="flex flex-col items-center text-center gap-4">
<p class="text-lg ">Scattering width / Radar cross section</p>

<div class="text-3">

$$
\sigma_{2D} = \lim_{r \to \infty}\, 2\pi r \,\frac{|{\bf E}^S|^2}{|{\bf E}^I|^2}, \quad \sigma_{3D} = \lim_{r \to \infty}\, 4\pi r^2 \,\frac{|{\bf E}^S|^2}{|{\bf E}^I|^2}
$$
</div>

</div>
</div>


<div class="bg-gray-100 rounded-lg p-2 h-45">
<div class="flex flex-col items-center text-center gap-1">
<p class="text-lg ">Radiation force and torque</p>

<div class="text-3">

$$
\langle {\bf F} \rangle
= \oint \langle \mathbb{T} \rangle \cdot \hat{\bf n}\, dl, \quad \langle {\bf M} \rangle
= \oint {\bf r} \times ( \langle \mathbb{T} \rangle \cdot \hat{\bf n} )\, dl
$$
</div>


<div class="text-3 mt--5">

$$
\langle \mathbb{T} \rangle
= \frac{1}{2}\,\Re\!\left[
\varepsilon_0\, {\bf E}{\bf E}^*
+ \mu_0\, {\bf H}{\bf H}^*
- \frac{1}{2}\left(\varepsilon_0 |{\bf E}|^2 + \mu_0 |{\bf H}|^2\right)\mathbb{I}
\right]
$$
</div>
</div>

</div>

</div>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 14
---

# Scattering from a 2D Circular Cylinder

Scattering width comparison 

<div class="text-gray-600 ml-20 mt-5 text-left">

<div class="text-4 ml--110 mt-5">

$$
\sigma = 2\pi r \left(\frac{|{\bf E}^S|^2}{|{\bf E}^I|^2}\right)_{r/a=5}
$$

</div>

Near-field evaluated at $r/a = 5$ and interpolated <br>
at $(r,\phi)$ using cubic spline interpolation (SciPy).

</div>

<v-drag pos="646,21,289,_">
<figure class="text-center">
  <img src="/figures/tikz.svg" class="w-[420px]">
</figure>
</v-drag>



<div class="grid grid-cols-2 gap-8 mt-8">

<div class="flex flex-col items-center">
<div class="items-center mb--5 ml-15 text-gray-600 text-3.5">

$\varepsilon_r = 2$

</div>
<img src="/figures/RCS_GO_er_2.svg" class="w-[90%]">
</div>

<div class="flex flex-col items-center">
<div class="items-center mb--5  ml-15 text-gray-600 text-3.5">

$a/ \lambda = 1$

</div>
<img src="/figures/BRCS_ratio_0.5.svg" class="w-[90%]">
</div>

</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 15
---

# Radiation Force on a 2D Circular Cylinder

Validation against analytical results

<div class="grid grid-cols-3 gap-2 mx--12 mt-5">
  <figure class="text-center">
    <img src="/figures/FxDielRayleigh.svg" alt="Image 1" class="w-full h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/FxDielMie.svg" alt="Image 2" class="w-full h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/FxDielGO.svg" alt="Image 3" class="w-full h-auto">
  </figure>
  
</div>

<div class="bg-gray-100 rounded-lg mt-2 px-5 ml-2 py-2">
<div class="items-center mb--5 mt--3">
<p class="text-gray-600 text-3.5 text-center">Grid resolution for off-resonance cases</p>
</div>
<div class="text-3 mt-5 ">

| $a / \lambda$ | $\varepsilon_r$ | $a / \Delta x$ | $\lambda / \Delta x$ (within scatterer) | Time (seconds) |               $\%$ Error                |
| :-----------: | :-------------: | :------------: | :-------------------------------------: | :------------: | :-------------------------------------: |
|      1.0      |        2        |       15       |  <span class="bg-yellow-200 px-2 rounded">10</span>  |      0.98      | <span class="bg-yellow-200 px-2 rounded">4.33</span> |
|      1.0      |        4        |       20       |  <span class="bg-yellow-200 px-2 rounded">10</span>  |      2.53      | <span class="bg-yellow-200 px-2 rounded">3.20</span> |
|      0.9      |        9        |       30       |  <span class="bg-yellow-200 px-2 rounded">11</span>  |     10.41      | <span class="bg-yellow-200 px-2 rounded">5.19</span> |

</div>
</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 16
---

# Resonance Behaviour in Radiation Force

LBM capture of Mie resonances

<div class="grid grid-cols-3 gap-2 mt--2 mx--10">
  <figure class="text-center">
    <img src="/figures/FxMie_er4.svg" alt="Image 1" class="w-full h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Fx_Mie_err.svg" alt="Image 2" class="w-full h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Fx_Mie_peaks_0.95.svg" alt="Image 3" class="w-full h-auto">
  </figure>
  
</div>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 16
---

# Resonance Behaviour in Radiation Force

LBM capture of Mie resonances

<div class="grid grid-cols-3 gap-2 mt--2 mx--10">
  <figure class="text-center">
    <img src="/figures/FxMie_er4.svg" alt="Image 1" class="w-full h-auto">
  </figure>
  <figure class="text-center">
    <img src="/figures/Fx_Mie_err.svg" alt="Image 2" class="w-full h-auto">
  </figure>
  <figure class="text-center">
    <img src="/figures/Fx_Mie_peaks_0.95.svg" alt="Image 3" class="w-full h-auto">
  </figure> 
</div>

<div class="grid grid-cols-3 gap-2 mt-5 mx--12">
    <figure class="text-center">
      <img src="/figures/trac91_er_4_avg.svg" alt="Image 1" class="w-full h-auto">
    </figure>
    <figure class="text-center">
      <img src="/figures/trac93_er_4_avg.svg" alt="Image 2" class="w-full h-auto">
    </figure>
    <figure class="text-center">
      <img src="/figures/trac95_er_4_avg.svg" alt="Image 3" class="w-full h-auto">
    </figure>
</div>


<v-drag pos="165,294,76,_">
<div class="text-3 text-left">

$$
a/\lambda = 0.91
$$
</div>
</v-drag>


<v-drag pos="408,294,176,_">
<div class="text-3 text-left">

$$
a/\lambda = 0.93
$$
</div>
</v-drag>


<v-drag pos="785,293,112,_">
<div class="text-3 text-left">

$$
a/\lambda = 0.95
$$
</div>
</v-drag>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 17
---

# Research Problems Addressed in this Thesis

Three studies using the lattice Boltzmann framework

<div class="flex flex-col gap-4 mt-10">

<div class="border rounded-lg py-3 px-6 text-center opacity-30">

**Scattering and Radiation Forces from Curved Surfaces - Applicability study**  
 *Published — Journal of Applied Physics*

</div>

<div class="border rounded-lg py-3 px-6 text-center">

**Scattering Benchmarking via Near-to-Far-Field Transformation**  
*Published — JQSRT*

</div>

<div class="border rounded-lg py-3 px-6 text-center opacity-30">

**Radiation Forces and Torques on Janus Cylinders**  
*Published — Physical Review E*

</div>

</div>

---
slideNumber: 18
---

# Far-Field Scattering from a 2D Circular Cylinder



<div class="text-center text-3 mt-0 my--3 text-gray-600">

Fixed dielectric constant $\varepsilon_r = 2$, varying size to wavelength ratio

</div>

<div class="grid grid-cols-3 gap-0 place-items-center mb-5">
  <figure class="text-center">
    <img src="/figures/SW_polar_er_2_ratio_0.1.svg" alt="Image 1" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/SW_polar_er_2_ratio_1.0.svg" alt="Image 2" class="w-7/8 h-auto">
  </figure>

  <figure class="text-center">
    <img src="/figures/SW_polar_er_2_ratio_10.0.svg" alt="Image 3" class="w-7/8 h-auto">
  </figure>
</div>




<v-drag pos="31,233,55,_">
<div class="text-3 text-left">

$$
\frac{a}{\lambda} = \frac{1}{10}
$$
</div>
</v-drag>

<v-drag pos="325,233,55,_">
<div class="text-3 text-left">

$$
\frac{a}{\lambda} = 1
$$
</div>
</v-drag>


<v-drag pos="875,216,55,_">
<div class="text-3 text-left">

$$
\frac{a}{\lambda} = 10
$$
</div>
</v-drag>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>


---
slideNumber: 18
---

# Far-Field Scattering from a 2D Circular Cylinder



<div class="text-center text-3 mt-0 my--3 text-gray-600">

Fixed dielectric constant $\varepsilon_r = 2$, varying size to wavelength ratio

</div>

<div class="grid grid-cols-3 gap-0 place-items-center mb-5">
  <figure class="text-center">
    <img src="/figures/SW_polar_er_2_ratio_0.1.svg" alt="Image 1" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/SW_polar_er_2_ratio_1.0.svg" alt="Image 2" class="w-7/8 h-auto">
  </figure>

  <figure class="text-center">
    <img src="/figures/SW_polar_er_2_ratio_10.0.svg" alt="Image 3" class="w-7/8 h-auto">
  </figure>
</div>

<div class="text-center text-3 mt-0 my--3 text-gray-600">

Fixed size-to-wavelength ratio $a/\lambda = 1$, varying dielectric constant

</div>


<div class="relative w-full mt-0">
 
  <div class="absolute inset-0 grid grid-cols-3 gap-0 place-items-center transition-opacity duration-500 opacity-100">
    <figure class="text-center">
      <img src="/figures/SW_er_5_1.svg" alt="Image 1" class="w-7/8 h-auto">
    </figure>
    <figure class="text-center">
      <img src="/figures/SW_er_10_1.svg" alt="Image 2" class="w-7/8 h-auto">
    </figure>
    <figure class="text-center">
      <img src="/figures/SW_er_20_1.svg" alt="Image 3" class="w-7/8 h-auto">
    </figure>
  </div>
</div>


<v-drag pos="29,474,55,_">
<div class="text-3 text-left">

$$
\varepsilon_r = 5
$$
</div>
</v-drag>

<v-drag pos="574,487,55,_">
<div class="text-3 text-left">

$$
\varepsilon_r = 10
$$
</div>
</v-drag>

<v-drag pos="873,481,55,_">
<div class="text-3 text-left">

$$
\varepsilon_r = 20
$$
</div>
</v-drag>

<v-drag pos="31,233,55,_">
<div class="text-3 text-left">

$$
\frac{a}{\lambda} = \frac{1}{10}
$$
</div>
</v-drag>

<v-drag pos="325,233,55,_">
<div class="text-3 text-left">

$$
\frac{a}{\lambda} = 1
$$
</div>
</v-drag>



<v-drag pos="875,216,55,_">
<div class="text-3 text-left">

$$
\frac{a}{\lambda} = 10
$$
</div>
</v-drag>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>


---
slideNumber: 19
---

# Far-Field Scattering from a 2D Hexagonal Cylinder


<div class="relative w-full mt-7">

<div class="absolute inset-0 items-center justify-center">

  <div class="grid grid-cols-3 mt-5 gap-2 place-items-center justify-center transition-opacity duration-500 opacity-100">
    <figure class="flex flex-col items-center">
      <img src="/figures/SW_TM_Hexgon_polar_er_1.721_ratio_0.1.svg" alt="Image 1" class="w-7/8 h-auto">
    </figure>
    <figure class="flex flex-col items-center">
      <img src="/figures/SW_TM_Hexgon_polar_er_1.721_ratio_1.svg" alt="Image 2" class="w-7/8 h-auto">
    </figure>
    <figure class="flex flex-col items-center">
      <img src="/figures/SW_TM_Hexgon_polar_er_1.721_ratio_10.svg" alt="Image 3" class="w-7/8 h-auto">
    </figure>
  </div>
  
  
</div>

</div>

<v-drag pos="-24,190,137,_,270">
<div  class="text-3 text-left">
TM polarization
</div>
</v-drag>



<v-drag pos="442,73,90,_">
<div  class="text-3 text-left">

$$
a/\lambda = 1
$$
</div>
</v-drag>

<v-drag pos="737,76,90,_">
<div class="text-3 text-left">

$$
a/\lambda = 10
$$
</div>
</v-drag>

<v-drag pos="153,75,90,_">
<div class="text-3 text-left">

$$
a/\lambda = 1/10
$$
</div>
</v-drag>

<v-drag pos="877,73,90,_">
<div class="text-3 text-left">

$$
\varepsilon_r = 1.721
$$
</div>
</v-drag>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 19
---

# Far-Field Scattering from a 2D Hexagonal Cylinder


<div class="relative w-full mt-7">

<div class="absolute inset-0 items-center justify-center">

  <div class="grid grid-cols-3 mt-5 gap-2 place-items-center justify-center transition-opacity duration-500 opacity-100">
    <figure class="flex flex-col items-center">
      <img src="/figures/SW_TM_Hexgon_polar_er_1.721_ratio_0.1.svg" alt="Image 1" class="w-7/8 h-auto">
    </figure>
    <figure class="flex flex-col items-center">
      <img src="/figures/SW_TM_Hexgon_polar_er_1.721_ratio_1.svg" alt="Image 2" class="w-7/8 h-auto">
    </figure>
    <figure class="flex flex-col items-center">
      <img src="/figures/SW_TM_Hexgon_polar_er_1.721_ratio_10.svg" alt="Image 3" class="w-7/8 h-auto">
    </figure>
  </div>
  <div class="grid grid-cols-3 mt-10 gap-2 place-items-center justify-center transition-opacity duration-500 opacity-100">
      <figure class="flex flex-col items-center">
        <img src="/figures/SW_TE_Hexgon_polar_er_1.721_ratio_0.1.svg" alt="Image 4" class="w-7/8 h-auto">
      </figure>
      <figure class="flex flex-col items-center">
        <img src="/figures/SW_TE_Hexgon_polar_er_1.721_ratio_1.svg" alt="Image 5" class="w-7/8 h-auto">
      </figure>
      <figure class="flex flex-col items-center">
        <img src="/figures/SW_TE_Hexgon_polar_er_1.721_ratio_10.svg" alt="Image 5" class="w-7/8 h-auto">
      </figure>
  </div>
  
</div>

</div>

<v-drag pos="-24,190,137,_,270">
<div  class="text-3 text-left">
TM polarization
</div>
</v-drag>

<v-drag pos="-22,403,137,_,270">
<div class="text-3 text-left">
TE polarization
</div>
</v-drag>

<div class="abs-bl m-2 ml-5 text-3 bg-yellow-100 rounded px-3 py-1">
  ε<sub>r</sub> = 1.721 ⇒ n ≈ 1.31: <b>ice in the visible</b> — the hexagon is a 2D ice column
</div>

<v-drag pos="442,73,90,_">
<div  class="text-3 text-left">

$$
a/\lambda = 1
$$
</div>
</v-drag>

<v-drag pos="737,76,90,_">
<div class="text-3 text-left">

$$
a/\lambda = 10
$$
</div>
</v-drag>

<v-drag pos="153,75,90,_">
<div class="text-3 text-left">

$$
a/\lambda = 1/10
$$
</div>
</v-drag>

<v-drag pos="877,73,90,_">
<div class="text-3 text-left">

$$
\varepsilon_r = 1.721
$$
</div>
</v-drag>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 20
---

# Far-Field Scattering from a Sphere


<div class="grid grid-cols-3 gap-10 place-items-center justify-center mt-10">
    <figure class="flex flex-col items-center">
      <img src="/figures/RCS_Polar_0.02_2_90.svg" alt="Image 1" class="w-7/8 h-auto">
    </figure>
    <figure class="flex flex-col items-center">
      <img src="/figures/RCS_Polar_0.1_2_90.svg" alt="Image 2" class="w-7/8 h-auto">
    </figure>
    <figure class="flex flex-col items-center">
      <img src="/figures/RCS_Polar_1_2_90.svg" alt="Image 3" class="w-7/8 h-auto">
    </figure>
    <div class="col-span-3 flex justify-center gap-10 transition-opacity duration-500 opacity-100">
      <figure class="flex flex-col items-center">
        <img src="/figures/RCS_Polar_2_2_90.svg" alt="Image 4" class="w-7/8 h-auto">
      </figure>
      <figure class="flex flex-col items-center">
        <img src="/figures/RCS_Polar_5_2_90.svg" alt="Image 5" class="w-7/8 h-auto">
      </figure>
    </div>
</div>


<v-drag pos="768,33,90,_">
<div class="text-3 text-left">

$$
\varepsilon_r = 2
$$
</div>
</v-drag>

<v-drag pos="184,75,91,_">
<div class="text-3 text-left">

$$
a / \lambda = 1/50
$$
</div>
</v-drag>

<v-drag pos="442,75,90,_">
<div class="text-3 text-left">

$$
a / \lambda = 1/10
$$
</div>
</v-drag>

<v-drag pos="717,75,55,_">
<div class="text-3 text-left">

$$
a / \lambda = 1
$$
</div>
</v-drag>

<v-drag pos="332,302,55,_">
<div class="text-3 text-left">

$$
a / \lambda = 2
$$
</div>
</v-drag>

<v-drag pos="587,306,55,_">
<div class="text-3 text-left">

$$
a / \lambda = 5
$$
</div>
</v-drag>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 21
---

# Research Problems Addressed in this Thesis

Three studies using the lattice Boltzmann framework

<div class="flex flex-col gap-4 mt-10">

<div class="border rounded-lg py-3 px-6 text-center opacity-30">

**Scattering and Radiation Forces from Curved Surfaces - Applicability study**  
 *Published — Journal of Applied Physics*

</div>

<div class="border rounded-lg py-3 px-6 text-center opacity-30">

**Scattering Benchmarking via Near-to-Far-Field Transformation**  
*Published — JQSRT*

</div>

<div class="border rounded-lg py-3 px-6 text-center">

**Radiation Forces and Torques on Janus Cylinders**  
*Published — Physical Review E*

</div>

</div>


---
layout: two-cols-header
slideNumber: 22
---

# Far-Field Scattering from a Janus Cylinder

Scattering width comparison with analytical solution

::left::

<figure class="text-center item-center my-5">
  <img src="/figures/Janus_Half_schematic.svg" alt="Image 1" class="w-3/4 h-auto">
</figure>

::right::



<div class="text-center text-3.5 mt-7 ml-15 mb--3 text-gray-600">

Metallo-dielectric Janus cylinder for $\varepsilon_{r_1} = 5$

</div>


<div class="mt-3">
  <figure class="text-center">
    <img src="/figures/Janus/RCS_5.svg" alt="Image 1" class="w-100 h-auto">
  </figure>
</div>





<v-drag pos="676,469,157,_">
<div class="text-3 text-left">

$$
\theta = \text{scattering angle}
$$
</div>
</v-drag>


<div class="abs-br m-2 mr-10 text-2.5">
  Hurd and Sachdeva (1975)
</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 23
---

# Force and Torque on a Metallo-Dielectric Cylinder


<div class="grid grid-cols-3 gap-0 mt-5 mx-1">
  <figure class="text-center">
    <img src="/figures/Fx_LBM_Hurd.svg" alt="Image 1" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Fy_LBM_Hurd.svg" alt="Image 2" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Tz_LBM_Hurd.svg" alt="Image 3" class="w-7/8 h-auto">
  </figure>
</div>





<v-drag pos="174,67,53,_">
<div class="text-3 text-left">

$$
\langle \vec{F}_x \rangle
$$
</div>
</v-drag>

<v-drag pos="457,67,53,_">
<div class="text-3 text-left">

$$
\langle \vec{F}_y \rangle
$$
</div>
</v-drag>

<v-drag pos="749,67,53,_">
<div class="text-3 text-left">

$$
\langle \vec{M}_z \rangle
$$
</div>
</v-drag>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 23
---

# Force and Torque on a Metallo-Dielectric Cylinder


<div class="grid grid-cols-3 gap-0 mt-5 mx-1">
  <figure class="text-center">
    <img src="/figures/Fx_LBM_Hurd.svg" alt="Image 1" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Fy_LBM_Hurd.svg" alt="Image 2" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Tz_LBM_Hurd.svg" alt="Image 3" class="w-7/8 h-auto">
  </figure>
</div>

<div class="text-center text-3.5 mt--3 mb--3 text-gray-600">

Percentage error

</div>


<div class="grid grid-cols-3 gap-0 mt-1 mx-1">
  <figure class="text-center">
    <img src="/figures/Fx_Hurd_Per_Err.svg" alt="Image 1" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Fy_Hurd_Per_Err.svg" alt="Image 2" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Tz_Hurd_Per_Err.svg" alt="Image 3" class="w-7/8 h-auto">
  </figure>
  
</div>


<v-drag pos="174,67,53,_">
<div class="text-3 text-left">

$$
\langle \vec{F}_x \rangle
$$
</div>
</v-drag>

<v-drag pos="457,67,53,_">
<div class="text-3 text-left">

$$
\langle \vec{F}_y \rangle
$$
</div>
</v-drag>

<v-drag pos="749,67,53,_">
<div class="text-3 text-left">

$$
\langle \vec{M}_z \rangle
$$
</div>
</v-drag>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 24
---

# Force and Torque on a Dielectric-Dielectric Cylinder

<div class="grid grid-cols-3 gap-2 mt-8 mx-1">
  <figure class="text-center">
    <img src="/figures/Fx_Janus_er_1.svg" alt="Image 1" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Fy_Janus_er_1.svg" alt="Image 2" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Tz_Janus_er_1.svg" alt="Image 3" class="w-7/8 h-auto">
  </figure>
</div>




<v-drag pos="171,75,53,_">
<div class="text-3 text-left">

$$
\langle \vec{F}_x \rangle
$$
</div>
</v-drag>

<v-drag pos="461,76,53,_">
<div class="text-3 text-left">

$$
\langle \vec{F}_y \rangle
$$
</div>
</v-drag>

<v-drag pos="747,75,53,_">
<div class="text-3 text-left">

$$
\langle \vec{M}_z \rangle
$$
</div>
</v-drag>

<v-drag pos="9,164,60,_,270">
<div class="text-3 text-left">

$$
\varepsilon_{r_1} = 1
$$
</div>
</v-drag>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 24
---

# Force and Torque on a Dielectric-Dielectric Cylinder

<div class="grid grid-cols-3 gap-2 mt-8 mx-1">
  <figure class="text-center">
    <img src="/figures/Fx_Janus_er_1.svg" alt="Image 1" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Fy_Janus_er_1.svg" alt="Image 2" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Tz_Janus_er_1.svg" alt="Image 3" class="w-7/8 h-auto">
  </figure>
</div>

<div class="grid grid-cols-3 gap-2 mt-5 mx-1">
  <figure class="text-center">
    <img src="/figures/Fx_Janus_er_2.svg" alt="Image 1" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Fy_Janus_er_2.svg" alt="Image 2" class="w-7/8 h-auto">
  </figure>
  
  <figure class="text-center">
    <img src="/figures/Tz_Janus_er_2.svg" alt="Image 3" class="w-7/8 h-auto">
  </figure>
</div>


<v-drag pos="171,75,53,_">
<div class="text-3 text-left">

$$
\langle \vec{F}_x \rangle
$$
</div>
</v-drag>

<v-drag pos="461,76,53,_">
<div class="text-3 text-left">

$$
\langle \vec{F}_y \rangle
$$
</div>
</v-drag>

<v-drag pos="747,75,53,_">
<div class="text-3 text-left">

$$
\langle \vec{M}_z \rangle
$$
</div>
</v-drag>

<v-drag pos="9,164,60,_,270">
<div class="text-3 text-left">

$$
\varepsilon_{r_1} = 1
$$
</div>
</v-drag>

<v-drag pos="13,377,53,_,270">
<div class="text-3 text-left">

$$
\varepsilon_{r_1} = 2
$$
</div>
</v-drag>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 25
---

# Trajectories of Janus Cylinder


<div class="grid grid-cols-2 gap-10 mt-6">

<div class="text-center">

<p class="text-4 mb-3">Force and torque balance</p>

<div class="text-3.5">

$$
\mathbf{F}^{H} + \mathbf{F}^{EM} = 0
$$

$$
\mathbf{M}^{H} + \mathbf{M}^{EM} = 0
$$

</div>

</div>

<div class="text-center">

<p class="text-4 mb-3">Hydrodynamic resistance</p>

<div class="text-3.5">

$$
\mathbf{F}^{H} =
-\frac{4\pi \eta L}{\log(L/a)}\,\mathbf{U}
$$

$$
\mathbf{M}^{H} =
-4\pi\eta a^{2}\mathbf{\Omega}
$$

</div>

</div>

</div>



<div class="grid grid-cols-2 gap-8 mt-3">

<div class="flex flex-col items-center">
<div class="text-center text-3.5 mt-0 ml-15 mb--3 text-gray-600">

Metallo-dielectric Janus cylinder ($\varepsilon_{r_1} = 1$)

</div>
<img src="/figures/MDJC_Trajectory_er_1.svg" class="w-auto h-60">
</div>

<div class="flex flex-col items-center">
<div class="text-center text-3.5 mt-0 ml-10 mb--3 text-gray-600">

Dielectric-dielectric Janus cylinder ($\varepsilon_{r_1} = 2 , \varepsilon_{r_2} / \varepsilon_{r_1} = 2$)

</div>
<img src="/figures/DJC_Trajectory_er_2_er2byer1_2.svg" class="w-auto h-60">
</div>

</div>



<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
class: text-4
slideNumber: 26
---

# Part I — Summary

Key contributions of the PhD thesis

<div class="p-8 bg-gray-100 rounded-lg leading-relaxed mt-10">

<ul class="space-y-7 pt-1">

<li>Developed a <b>lattice Boltzmann framework</b> for electromagnetic scattering and radiation force calculations</li>

<li>Implemented a <b>hybrid Python–C solver</b> combining <b>Python for flexibility</b> and <b>C for computational efficiency</b></li>

<li>Validated results against <b>analytical and semi-analytical solutions</b> for <b>1D, 2D, and 3D geometries</b></li>

<li>Demonstrated capability for <b>curved and sharp-edged scatterers</b> across a <b>wide range of size parameters</b></li>


</ul>

</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
class: text-4
slideNumber: 27
---

# Limitations & Future Work

<div class="p-8 bg-gray-100 rounded-xl grid grid-cols-2 gap-16 mt-12">

<div>

### ⚠️ Limitations

<ul class="space-y-4 pt-5">

<li>Staircase approximation of <b>curved boundaries</b></li>

<li><b>Uniform grids</b> without adaptive mesh refinement</li>

<li>Assumption of <b>lossless materials</b></li>

</ul>

</div>

<div>

### 🚀 Future Work

<ul class="space-y-4 pt-5">

<li>Implementation of <b>PML and TF/SF</b> boundaries</li>

<li>Incorporation of <b>material absorption</b></li>

<li>Extension to <b>3D composite particles</b></li>

<li><b>Multi-physics coupling</b> and large-scale GPU simulations</li>

</ul>

</div>

</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 28
layout: center
class: text-center
---

<div class="text-sm uppercase tracking-widest opacity-50">Part II</div>

# Postdoc at LOA

<div class="opacity-70 mt-2">From an electromagnetic solver to ice crystal optics for remote sensing</div>

<div class="mt-8 text-3.5 opacity-60">Step 1: develop the code &nbsp;→&nbsp; Step 2: build the optical property database</div>

---
slideNumber: 29
---

# Why Ice Crystal Optics?

From single particles to satellite retrievals

<div class="flex justify-center items-stretch gap-2 mt-12 text-3.5">

<div class="border-2 border-yellow-400 bg-yellow-50 rounded-lg p-4 w-48 text-center">
<b>Ice crystal</b><br>
shape, size, orientation<br>
refractive index m(λ)
</div>

<div class="text-2xl self-center">➡️</div>

<div class="border rounded-lg p-4 w-48 text-center">
<b>Single scattering</b><br>
Q<sub>ext</sub>, ω<sub>0</sub>, g<br>
phase matrix P<sub>ij</sub>(θ)
</div>

<div class="text-2xl self-center">➡️</div>

<div class="border rounded-lg p-4 w-48 text-center">
<b>Radiative transfer</b><br>
radiances,<br>
polarization
</div>

<div class="text-2xl self-center">➡️</div>

<div class="border rounded-lg p-4 w-48 text-center">
<b>Satellite retrieval</b><br>
optical thickness,<br>
effective size, habit
</div>

</div>

<div class="grid grid-cols-2 gap-10 mt-12">

<div class="bg-gray-100 rounded-lg p-4 text-3.5">

**Ice clouds**

- Cover a large fraction of the globe and strongly affect the radiation budget
- Crystals are non-spherical: columns, plates, rosettes, aggregates
- Errors in single-scattering properties carry straight into the retrieval

</div>

<div class="bg-gray-100 rounded-lg p-4 text-3.5">

**The weak link**

- Existing databases (e.g. Yang/TAMU) combine different methods for different size ranges
- Results jump where the methods meet
- Refractive index is fixed; databases don't always agree with each other

</div>

</div>

<!-- TODO: name the CNES mission / instrument this fellowship targets -->

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 30
---

# From PhD Future Work to LOA

The postdoc picks up exactly where the thesis stopped

<div class="text-3.5 mt-3">

| PhD: limitation / future work | At LOA | Step | Status |
| :--- | :--- | :---: | :---: |
| Two simulations (with / without scatterer) to get the scattered field | **TF/SF plane-wave source**, 2D → 3D | 1 | ✅ |
| Two arrays for collision and streaming | **Fused collision–streaming** — half the memory | 1 | ✅ |
| Lossless materials only | **Absorption**: complex refractive index of ice | 1 | ✅ |
| Open boundaries by extrapolation: spurious reflections | **Absorbing boundary layer (PML)** | 1 | 📅 |
| Single-node, memory-limited runs | **Hybrid MPI + OpenMP** domain decomposition | 1 | 📅 |
| 2D cylinders, 3D spheres | **3D ice crystal habits** | 2 | 📅 |
| Results for individual validation cases | **Optical property database** of ice crystals | 2 | 📅 |

</div>

<div class="text-3 text-gray-500 mt-6 text-center">
✅ done &nbsp;·&nbsp; 📅 planned &nbsp;·&nbsp; Step 1: code &nbsp;·&nbsp; Step 2: database
</div>


<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
layout: two-cols-header
slideNumber: 31
---

# Total-Field / Scattered-Field Source

Injecting a plane wave without a second simulation

::left::

<div class="text-3.5 pr-6">

- Domain split into a **total-field** region (around the particle) and a **scattered-field** region (outside)
- Incident field from an auxiliary 1D simulation, injected at the TF/SF interface
- Outside the box only the **scattered field** remains → direct input to the near-to-far-field transform
- One run instead of two: **half the cost**

<div class="bg-gray-100 rounded-lg p-3 mt-5">

**Correction at the TF/SF boundary**

<div class="text-3">

$$
f_i^{*}(\mathbf{x}_b) \;\leftarrow\; f_i^{*}(\mathbf{x}_b) \;\pm\; f_i^{eq}\!\left(\mathbf{E}^{inc}, \mathbf{H}^{inc}\right)
$$

</div>

<div class="text-3 text-gray-500">
+ for populations entering the total-field region, − for those leaving.
Applied to post-collision populations crossing the boundary.
</div>

</div>

</div>

::right::

<div class="h-85 flex items-center justify-center">
  <SlidevVideo autoplay autoreset="slide" loop muted controls>
    <source src="/figures/Meraj_with_TF-SF.mp4" type="video/mp4" />
  </SlidevVideo>
</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 32
---


# Absorbing Materials: 1D Validation

Plane wave hitting an absorbing half-space, n = 2 + iκ

<div class="grid grid-cols-[3fr_1fr] gap-6 mt-2">

<div class="flex justify-center">
  <SlidevVideo autoplay autoreset="slide" loop muted controls
               class="h-100 w-auto">
    <source src="/figures/Meraj_Ez_Tot_Scat_1D.mp4" type="video/mp4" />
  </SlidevVideo>
</div>

<div class="text-3.5 flex flex-col justify-center gap-5">

<div class="bg-gray-100 rounded-lg p-3">

**Reflection** (red)

$$
|r| = \left|\frac{n_1 - n_2}{n_1 + n_2}\right|
$$

</div>

<div class="bg-gray-100 rounded-lg p-3">

**Decay** (cyan)

$$
|E^T| \propto e^{-2\pi \kappa x/\lambda}
$$

</div>

<div class="text-3 text-gray-500">
κ = 0 → 1: LBM follows theory from lossless to strongly absorbing
</div>

</div>

</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
slideNumber: 33
---

# Benchmarking the Solver

Validating the code before building the database

<div class="text-3.5 mt-8">

| | Reference | What we compare |
| :--- | :--- | :--- |
| **T-matrix** | NASA GISS | Spheroids, cylinders: exact reference |
| **DDA** | e.g. ADDA | Hexagonal crystals, accuracy vs. size parameter |
| **FDTD** | e.g. Meep | Same grid-based family: cost, memory, accuracy |
| **LBM** | this work | All of the above, plus near fields and forces |

</div>

<div class="grid grid-cols-3 gap-4 mt-8 text-3.5 text-center">
<div class="bg-gray-100 rounded-lg p-3">Error in P<sub>11</sub>, g, Q<sub>ext</sub></div>
<div class="bg-gray-100 rounded-lg p-3">CPU time and memory vs. size parameter</div>
<div class="bg-gray-100 rounded-lg p-3">Largest size parameter reached</div>
</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>


---
slideNumber: 34
---

# Optical Property Database of Ice Crystals

One method across the whole size range

<div class="grid grid-cols-3 gap-6 mt-8 text-3.5">

<div class="border rounded-xl p-5 shadow-sm">

### Particles

- Hexagonal columns and plates
- Bullet rosettes, aggregates
- Surface roughness

</div>

<div class="border rounded-xl p-5 shadow-sm">

### Inputs

- Size parameter from Rayleigh to the resonance region and beyond
- Visible → thermal IR
- Complex m(λ) of ice

</div>

<div class="border rounded-xl p-5 shadow-sm">

### Outputs

- Q<sub>ext</sub>, ω<sub>0</sub>, g
- Phase matrix P<sub>11</sub> … P<sub>44</sub>
- Depolarization δ, lidar ratio

</div>

</div>

<div class="bg-yellow-50 border border-yellow-300 rounded-lg p-4 mt-8 text-3.5 text-center">

**Goal:** a consistent database — no jumps between methods, refractive index as a free parameter

</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>

---
class: text-4
slideNumber: 35
---

# Summary

<div class="grid grid-cols-2 gap-10 mt-10">

<div class="p-6 bg-gray-100 rounded-lg leading-relaxed">

### PhD — IIT Madras

<ul class="space-y-3 pt-3 text-3.5">
<li>Developed an <b>LBM solver for Maxwell's equations</b></li>
<li>Validated for cylinders, hexagons and spheres across a <b>wide size-parameter range</b></li>
<li>Scattering, <b>forces and torques</b> from a single simulation</li>
<li>Three journal papers and an open-source code</li>
</ul>

</div>

<div class="p-6 bg-gray-100 rounded-lg leading-relaxed">

### Postdoc — LOA

<ul class="space-y-3 pt-3 text-3.5">
<li><b>Step 1 — Code:</b> TF/SF source, fused collision–streaming and absorption done; MPI + OpenMP next</li>
<li>Benchmarking against T-matrix, DDA and FDTD</li>
<li><b>Step 2 — Database:</b> optical properties of 3D ice crystals, consistent across all sizes</li>
<li>Input for radiative transfer and satellite retrievals</li>
</ul>

</div>

</div>

<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>


---
layout: default
slideNumber: 36
---

# Research Outputs

### Publications



<div class="mt-2">

<b>1. Electromagnetic scattering by curved surfaces and calculation of radiation force: Lattice Boltzmann simulations</b>

<span class="text-3">
<b>Mohd. Meraj Khan</b>, Sumesh P. Thampi and Anubhab Roy  
<i>J. Appl. Phys. 136, 193104 (2024)</i>
</span>

</div>

<div class="mt-3">

<b>2. Lattice Boltzmann method for electromagnetic wave scattering</b>

<span class="text-3">
<b>Mohd. Meraj Khan</b>, Sumesh P. Thampi and Anubhab Roy  
<i>J. Quant. Spectrosc. Radiat. Transf. 359, 109944 (2026)</i>
</span>

</div>

<div class="my-3">

<b>3. Radiation forces and torques on Janus cylinders</b>

<span class="text-3">
<b>Mohd. Meraj Khan</b>, Sumesh P. Thampi and Anubhab Roy  
<i>Phys. Rev. E 114, 015409 (2026)</i>
</span>

</div>

<hr class="my-2 border-gray-300">

### Code

Developed an **in-house open-source lattice Boltzmann solver** for electromagnetic scattering and radiation force simulations.




<div class="abs-br m-2 text-3">
  {{ $frontmatter.slideNumber }}
</div>



---
layout: center
class: text-center
---


# Thank You!

<div class="text-center text-xl opacity-70 mt-2">
I welcome your questions and feedback.
</div>


<div class="grid grid-cols-2 gap-12 items-center mt-12">

<!-- LEFT: Supervisors -->
<div class="flex flex-col items-center mt--15">

<div class="text-lg mb-6 opacity-80">
PhD supervisors (IIT Madras)
</div>

<div class="flex flex-row justify-center space-x-12">

<figure class="text-center">
<img src="/figures/Anubhab.jpg" class="h-32 w-auto rounded shadow-md" />
<figcaption class="text-sm mt-2 opacity-80">
Prof. Anubhab Roy
</figcaption>
</figure>

<figure class="text-center">
<img src="/figures/sumesh.jpeg" class="h-32 w-auto rounded shadow-md" />
<figcaption class="text-sm mt-2 opacity-80">
Prof. Sumesh P. Thampi
</figcaption>
</figure>

</div>

<div class="text-lg mt-8 mb-2 opacity-80">
At LOA
</div>
<div class="text-sm opacity-80">
Laurent C.-Labonnote · Odran Sourdeval<br>
Funding: CNRS · CNES
</div>

</div>

<!-- RIGHT: QR -->
<div class="flex flex-col items-center">

<img src="/figures/QR_github.png" class="w-3/4 h-auto shadow-xl rounded" />

<p class="text-base opacity-80 text-center mt-4">
📱 Scan for the code, papers and thesis 
</p>

</div>

</div>




