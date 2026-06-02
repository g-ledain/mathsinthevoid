---
layout: post
title:  "A Thousand And One Monoidal Category Definitions"
date:   2024-08-24 00:00:00 +0100
tags: maths category-theory
---

# Flavours of monoidal category, functor, natural transformation

*Definition: Monoidal category*  
A **monoidal category** is a category $\mathcal{C}$ with an object $I \in \mathcal{C}$, a functor $\otimes \mathcal{C} \otimes \mathcal{C} \to \mathcal{C}$ and natural isomorphisms
$$\alpha_{x,y,z}: (x\otimes y)\otimes z \to x \otimes (y\otimes z) $$
$$\lambda_x: I\otimes x \to x $$
$$\rho_x: x \otimes I \to x $$

such that the following diagrams commute:
{% tikz monoidal-cat-def-assoc %}
% https://q.uiver.app/#q=WzAsNSxbMCwxLCIoKEEgXFxvdGltZXMgQilcXG90aW1lcyBDKSBcXG90aW1lcyBEIl0sWzAsMywiKEFcXG90aW1lcyhCXFxvdGltZXMgQykpXFxvdGltZXMgRCJdLFsyLDMsIkFcXG90aW1lcyAoKEJcXG90aW1lcyBDKSBcXG90aW1lcyBEKSJdLFsyLDEsIkEgXFxvdGltZXMgKEIgXFxvdGltZXMgKENcXG90aW1lcyBEKSkiXSxbMSwwLCIoQVxcb3RpbWVzIEIpIFxcb3RpbWVzIChDXFxvdGltZXMgRCkiXSxbMCw0LCJcXGFscGhhX3tBXFxvdGltZXMgQiwgQyxEfSJdLFswLDEsIlxcYWxwaGFfe0EsQixDfVxcb3RpbWVzIDFfRCIsMl0sWzEsMiwiXFxhbHBoYV97QSxCXFxvdGltZXMgQywgRH0iLDJdLFsyLDMsIjFfQSBcXG90aW1lcyBcXGFscGhhX3tCLEMsRH0iLDJdLFs0LDMsIlxcYWxwaGFfe0EsIEIsIENcXG90aW1lcyBEfSJdXQ==
	& {(x\otimes y) \otimes (z\otimes w)} & \\
	{((x \otimes y)\otimes z) \otimes w} && {x \otimes (y \otimes (z\otimes w))} \\
	\\
	{(z\otimes(y\otimes z))\otimes w} && {x\otimes ((y\otimes z) \otimes w)}
	\arrow["{\alpha_{x, y, z\otimes w}}", from=1-2, to=2-3]
	\arrow["{\alpha_{x\otimes y, z,w}}", from=2-1, to=1-2]
	\arrow["{\alpha_{x,y,z}\otimes 1_w}"', from=2-1, to=4-1]
	\arrow["{\alpha_{x,y\otimes z, w}}"', from=4-1, to=4-3]
	\arrow["{1_x \otimes \alpha_{y,z,w}}"', from=4-3, to=2-3]
{% endtikz %}

{% tikz monoidal-cat-def-identity %}
% https://q.uiver.app/#q=WzAsMyxbMCwwLCIoQVxcb3RpbWVzIEkpXFxvdGltZXMgQiJdLFsyLDAsIkFcXG90aW1lcyhJXFxvdGltZXMgQikiXSxbMSwxLCJBXFxvdGltZXMgQiJdLFswLDEsIlxcYWxwaGFfe0EsSSxCfSJdLFswLDIsIlxccmhvX0FcXG90aW1lcyAxX0IiLDJdLFsxLDIsIjFfQVxcb3RpbWVzIFxcbGFtYmRhX0IiXV0=
{(x\otimes I)\otimes y} && {x\otimes(I\otimes y)} \\
	& {A\otimes B}
	\arrow["{\alpha_{x,I,y}}", from=1-1, to=1-3]
	\arrow["{\rho_x\otimes 1_y}"', from=1-1, to=2-2]
	\arrow["{1_x\otimes \lambda_y}", from=1-3, to=2-2]
{% endtikz %}

*Fact*: We have $\lambda_I$ = $\rho_I$

Since we are considering categories equipped with some extra structure, we should ask for our morphisms (i.e. categories) between these structures to preserve this extra structure. Unlike in the case of sets with (algebraic) structure, there is more than one sensible way to do this. Essentially, this is because in the case of sets-with-structure the compatibility relations are expressed by equalities, which are symmetric, but for categories-with-structure[^2-theory] the compatibilities are given by certain morphisms, which are not. One then two choices about which way to make the morphisms "point"[^higher]. All of the classes of functor between monoidal categories that we are about to discuss are closed under both horizontal and vertical composition.

From now on, let $\mathcal{C},\mathcal{D}$ be monoidal categories.  

*Definition: (Strong) Lax monoidal functor*\\
A **lax monoidal functor** from $\mathcal{C}$ to $\mathcal{D}$ is a functor 
$$F:\mathcal{C}\to \mathcal{D} $$
together with natural transformations
$$\phi_{x,y}: F(x)\otimes_{\mathcal{D}} F(y) \to F(x\otimes_\mathcal{C} y)$$
$$i: 1_\mathcal{D} \to F(1_\mathcal{C}) $$
such that the following diagrams commute:

{% tikz lax-functor-def-assoc %}
% https://q.uiver.app/#q=WzAsNixbMCwwLCIoRih4KVxcb3RpbWVzIEYoeSkpXFxvdGltZXMgRih6KSJdLFswLDEsIkYoQVxcb3RpbWVzIEIpXFxvdGltZXMgRihDKSJdLFswLDIsIkYoKHhcXG90aW1lcyB5KVxcb3RpbWVzIHopIl0sWzIsMCwiRih4KVxcb3RpbWVzIChGKHkpXFxvdGltZXMgRih6KSkiXSxbMiwxLCJGKHgpXFxvdGltZXMgRih5XFxvdGltZXMgeikiXSxbMiwyLCJGKHhcXG90aW1lcyAoeVxcb3RpbWVzIHopKSJdLFswLDEsIlxccGhpX3t4LHl9XFxvdGltZXMgMV96IiwyXSxbMSwyLCJcXHBoaV97eFxcb3RpbWVzIHksen0iLDJdLFszLDQsIjFfeFxcb3RpbWVzIFxccGhpX3t5LHp9Il0sWzQsNSwiXFxwaGlfe3gseX1cXG90aW1lcyB6Il0sWzAsMywiXFxhbHBoYV97Rih4KSxGKHkpLEYoeil9Il0sWzIsNSwiRihcXGFscGhhX3t4LHksen0pIiwyXV0=
{(F(x)\otimes F(y))\otimes F(z)} && {F(x)\otimes (F(y)\otimes F(z))} \\
	{F(x\otimes y)\otimes F(z)} && {F(x)\otimes F(y\otimes z)} \\
	{F((x\otimes y)\otimes z)} && {F(x\otimes (y\otimes z))}
	\arrow["{\alpha_{F(x),F(y),F(z)}}", from=1-1, to=1-3]
	\arrow["{\phi_{x,y}\otimes 1_z}"', from=1-1, to=2-1]
	\arrow["{1_x\otimes \phi_{y,z}}", from=1-3, to=2-3]
	\arrow["{\phi_{x\otimes y,z}}"', from=2-1, to=3-1]
	\arrow["{\phi_x,y\otimes z}", from=2-3, to=3-3]
	\arrow["{F(\alpha_{x,y,z})}"', from=3-1, to=3-3]
{% endtikz %} 

{% tikz lax-functor-def-left-unit %}
% https://q.uiver.app/#q=WzAsNCxbMCwwLCJJXFxvdGltZXMgRih4KSJdLFsyLDAsIkYoSSlcXG90aW1lcyBGKHgpIl0sWzAsMiwiRih4KSJdLFsyLDIsIkYoSVxcb3RpbWVzIHgpIl0sWzMsMiwiRihcXGxhbWJkYV94KSJdLFswLDIsIlxcbGFtYmRhX3giLDJdLFswLDEsImlcXG90aW1lcyAxX3giXSxbMSwzLCJcXHBoaV97SSx4fSJdXQ==
{I\otimes F(x)} && {F(I)\otimes F(x)} \\
	\\
	{F(x)} && {F(I\otimes x)}
	\arrow["{i\otimes 1_x}", from=1-1, to=1-3]
	\arrow["{\lambda_x}"', from=1-1, to=3-1]
	\arrow["{\phi_{I,x}}", from=1-3, to=3-3]
	\arrow["{F(\lambda_x)}", from=3-3, to=3-1]
{% endtikz %}

{% tikz lax-functor-def-right-unit %}
% https://q.uiver.app/#q=WzAsNCxbMCwwLCJGKHgpXFxvdGltZXMgSSJdLFsyLDAsIkYoeClcXG90aW1lcyBGKEkpIl0sWzAsMiwiRih4KSJdLFsyLDIsIkYoeFxcb3RpbWVzIEkpIl0sWzMsMiwiRihcXHJob194KSJdLFswLDIsIlxccmhvX3giLDJdLFswLDEsIjFfeFxcb3RpbWVzIGkiXSxbMSwzLCJcXHBoaV97eCxJfSJdXQ==
	{F(x)\otimes I} && {F(x)\otimes F(I)} \\
	\\
	{F(x)} && {F(x\otimes I)}
	\arrow["{1_x\otimes i}", from=1-1, to=1-3]
	\arrow["{\rho_x}"', from=1-1, to=3-1]
	\arrow["{\phi_{x,I}}", from=1-3, to=3-3]
	\arrow["{F(\rho_x)}", from=3-3, to=3-1]
{% endtikz %}

We say that the functor $F$ is **strong lax** or just **strong** if $\phi, i$ are isomorphisms. Note that 

The definition of lax monoidal functor has always seemed the "wrong way round" to me - it has this weird contravariance in the directions of $\phi, i$ relative to $F$. The name is perhaps better justified by the relationship between lax functors and algebras (and dually, between colax functors and coalgebras), which we will see later.

*Definition: (Strong) Colax monoidal functor*  
A **colax** (or* *oplax**) **monoidal functor** from $\mathcal{C}$ to $\mathcal{D}$ is a functor 
$$F:\mathcal{C}\to \mathcal{D} $$
together with natural transformations
$$\phi_{x,y}: F(x\otimes_\mathcal{C} y) \to F(x)\otimes_\mathcal{D} F(y)$$
$$j: F(1_\mathcal{C}) \to 1_\mathcal{D} $$
such that the following diagrams commute:

{% tikz colax-functor-def-assoc %}
% https://q.uiver.app/#q=WzAsNixbMCwwLCIoRih4KVxcb3RpbWVzIEYoeSkpXFxvdGltZXMgRih6KSJdLFswLDEsIkYoQVxcb3RpbWVzIEIpXFxvdGltZXMgRihDKSJdLFswLDIsIkYoKHhcXG90aW1lcyB5KVxcb3RpbWVzIHopIl0sWzIsMCwiRih4KVxcb3RpbWVzIChGKHkpXFxvdGltZXMgRih6KSkiXSxbMiwxLCJGKHgpXFxvdGltZXMgRih5XFxvdGltZXMgeikiXSxbMiwyLCJGKHhcXG90aW1lcyAoeVxcb3RpbWVzIHopKSJdLFsxLDAsIlxccHNpX3t4LHl9XFxvdGltZXMgMV96Il0sWzIsMSwiXFxwc2lfe3hcXG90aW1lcyB5LHp9Il0sWzQsMywiMV94XFxvdGltZXMgXFxwc2lfe3ksen0iLDJdLFs1LDQsIlxccHNpX3t4LHl9XFxvdGltZXMgeiIsMl0sWzAsMywiXFxhbHBoYV97Rih4KSxGKHkpLEYoeil9Il0sWzIsNSwiRihcXGFscGhhX3t4LHksen0pIiwyXV0=
	{(F(x)\otimes F(y))\otimes F(z)} && {F(x)\otimes (F(y)\otimes F(z))} \\
	{F(A\otimes B)\otimes F(C)} && {F(x)\otimes F(y\otimes z)} \\
	{F((x\otimes y)\otimes z)} && {F(x\otimes (y\otimes z))}
	\arrow["{\alpha_{F(x),F(y),F(z)}}", from=1-1, to=1-3]
	\arrow["{\psi_{x,y}\otimes 1_z}", from=2-1, to=1-1]
	\arrow["{1_x\otimes \psi_{y,z}}"', from=2-3, to=1-3]
	\arrow["{\psi_{x\otimes y,z}}", from=3-1, to=2-1]
	\arrow["{F(\alpha_{x,y,z})}"', from=3-1, to=3-3]
	\arrow["{\psi_{x,y}\otimes z}"', from=3-3, to=2-3]
{% endtikz %}


{% tikz colax-functor-def-left-unit %}
% https://q.uiver.app/#q=WzAsNCxbMCwwLCJJXFxvdGltZXMgRih4KSJdLFsyLDAsIkYoSSlcXG90aW1lcyBGKHgpIl0sWzAsMiwiRih4KSJdLFsyLDIsIkYoSVxcb3RpbWVzIHgpIl0sWzMsMiwiRihcXGxhbWJkYV94KSJdLFswLDIsIlxcbGFtYmRhX3giLDJdLFsxLDAsImpcXG90aW1lcyAxX3giLDJdLFszLDEsIlxccHNpX3tJLHh9IiwyXV0=
	{I\otimes F(x)} && {F(I)\otimes F(x)} \\
	\\
	{F(x)} && {F(I\otimes x)}
	\arrow["{\lambda_x}"', from=1-1, to=3-1]
	\arrow["{j\otimes 1_x}"', from=1-3, to=1-1]
	\arrow["{\psi_{I,x}}"', from=3-3, to=1-3]
	\arrow["{F(\lambda_x)}", from=3-3, to=3-1]
{% endtikz %}

{% tikz colax-functor-def-right-unit %}
% https://q.uiver.app/#q=WzAsNCxbMCwwLCJGKHgpXFxvdGltZXMgSSJdLFsyLDAsIkYoeClcXG90aW1lcyBGKEkpIl0sWzAsMiwiRih4KSJdLFsyLDIsIkYoeFxcb3RpbWVzIEkpIl0sWzMsMiwiRihcXHJob194KSJdLFswLDIsIlxccmhvX3giLDJdLFsxLDAsIjFfeFxcb3RpbWVzIGoiLDJdLFszLDEsIlxccHNpX3t4LEl9IiwyXV0=
	{F(x)\otimes I} && {F(x)\otimes F(I)} \\
	\\
	{F(x)} && {F(x\otimes I)}
	\arrow["{\rho_x}"', from=1-1, to=3-1]
	\arrow["{1_x\otimes j}"', from=1-3, to=1-1]
	\arrow["{\psi_{x,I}}"', from=3-3, to=1-3]
	\arrow["{F(\rho_x)}", from=3-3, to=3-1]
{% endtikz %}

We say that the functor $F$ is **strong colax** or just **costrong** if $\psi, j$ are isomorphisms. Note that a colax functor $\mathcal{C}\to\mathcal{D}$ is exactly a lax functor $\mathcal{C}^{op}\to\mathcal{D}^{op}$[^opposite]. Note also that $(F,\phi,i)$ is strong exactly when $(F, \phi^{-1},i^{-1})$ is costrong.

*Definition: (Co)Lax monoidal natural transformation*  
Let $(F, \phi, i), (G, \psi, j): \mathcal{C}\to \mathcal{D}$ be lax monoidal functors.   
A **lax monoidal natural transformation** is a natural transformation
$$\theta: F \Rightarrow G $$
such that the following diagrams commute

{% tikz lax-monoidal-natural-trans-def-1 %}
% https://q.uiver.app/#q=WzAsNCxbMCwwLCJGKHgpXFxvdGltZXMgRih4KSJdLFsyLDAsIkYoeFxcb3RpbWVzIHkpIl0sWzAsMiwiRyh4KVxcb3RpbWVzIEcoeSkiXSxbMiwyLCJHKHggXFxvdGltZXMgeSkiXSxbMCwxLCJcXHBoaV97eCx5fSJdLFsyLDMsIlxccHNpX3t4LHl9IiwyXSxbMCwyLCJcXHRoZXRhX3hcXG90aW1lcyBcXHRoZXRhX3kiLDJdLFsxLDMsIlxcdGhldGFfe3gseX0iXV0=
	{F(x)\otimes F(x)} && {F(x\otimes y)} \\
	\\
	{G(x)\otimes G(y)} && {G(x \otimes y)}
	\arrow["{\phi_{x,y}}", from=1-1, to=1-3]
	\arrow["{\theta_x\otimes \theta_y}"', from=1-1, to=3-1]
	\arrow["{\theta_{x,y}}", from=1-3, to=3-3]
	\arrow["{\psi_{x,y}}"', from=3-1, to=3-3]
{% endtikz %}

{% tikz lax-monoidal-natural-trans-def-2%}
% https://q.uiver.app/#q=WzAsMyxbMCwxLCJJIl0sWzIsMCwiRihJKSJdLFsyLDIsIkcoSSkiXSxbMCwxLCJpIl0sWzAsMiwiaiIsMl0sWzEsMiwiXFx0aGV0YV9JIl1d
	&& {F(I)} \\
	I \\
	&& {G(I)}
	\arrow["{\theta_I}", from=1-3, to=3-3]
	\arrow["i", from=2-1, to=1-3]
	\arrow["j"', from=2-1, to=3-3]
{% endtikz %}

For $(F, \phi, i), (G, \psi, j): \mathcal{C}\to \mathcal{D}$  colax monoidal functors, a **colax monoidal natural transformation** is a natural transformation
$$\theta: F \Rightarrow G $$
such that the following diagrams commute

{% tikz colax-monoidal-natural-trans-def-1 %}
% https://q.uiver.app/#q=WzAsNCxbMCwwLCJGKHgpXFxvdGltZXMgRih4KSJdLFsyLDAsIkYoeFxcb3RpbWVzIHkpIl0sWzAsMiwiRyh4KVxcb3RpbWVzIEcoeSkiXSxbMiwyLCJHKHggXFxvdGltZXMgeSkiXSxbMSwwLCJcXHBoaV97eCx5fSIsMl0sWzMsMiwiXFxwc2lfe3gseX0iXSxbMCwyLCJcXHRoZXRhX3hcXG90aW1lcyBcXHRoZXRhX3kiLDJdLFsxLDMsIlxcdGhldGFfe3gseX0iXV0=
	{F(x)\otimes F(x)} && {F(x\otimes y)} \\
	\\
	{G(x)\otimes G(y)} && {G(x \otimes y)}
	\arrow["{\theta_x\otimes \theta_y}"', from=1-1, to=3-1]
	\arrow["{\phi_{x,y}}"', from=1-3, to=1-1]
	\arrow["{\theta_{x,y}}", from=1-3, to=3-3]
	\arrow["{\psi_{x,y}}", from=3-3, to=3-1]
{% endtikz %}

{% tikz colax-monoidal-natural-trans-def-2%}
% https://q.uiver.app/#q=WzAsMyxbMCwxLCJJIl0sWzIsMCwiRihJKSJdLFsyLDIsIkcoSSkiXSxbMSwwLCJpIiwyXSxbMiwwLCJqIl0sWzEsMiwiXFx0aGV0YV9JIl1d
	&& {F(I)} \\
	I \\
	&& {G(I)}
	\arrow["i"', from=1-3, to=2-1]
	\arrow["{\theta_I}", from=1-3, to=3-3]
	\arrow["j", from=3-3, to=2-1]
{% endtikz %}

The definition of monoidal category we have been considering so far imposes no relationship between $x\otimes y$ and $y\otimes x$. Unlike in the case of "monoidal sets" (i.e. monoids), commutativity of monoidal categories comes in two different strengths[^higher-monoidal]: "braided" and "symmetric".

## Braidings and symmetry

*Definition: Braided monoidal category, Symmetric monoidal category*\
A **braided monoidal category** is a monoidal category $(\mathcal{C}, \otimes, I)$ equipped with a **braiding**, which is a natural isomorphism
$$\gamma_{x,y}: x\otimes y \to y\otimes x $$
such that the following diagrams commute
{% tikz braided-mon-cat-def-1 %}
% https://q.uiver.app/#q=WzAsNixbMCwyLCJ4XFxvdGltZXMgKHlcXG90aW1lcyB6KSJdLFsyLDIsIih5XFxvdGltZXMgeilcXG90aW1lcyB4Il0sWzAsMSwiKHhcXG90aW1lcyB5KVxcb3RpbWVzIHoiXSxbMiwxLCJ5XFxvdGltZXMgKHpcXG90aW1lcyB4KSJdLFswLDAsIih5XFxvdGltZXMgeClcXG90aW1lcyB6Il0sWzIsMCwieVxcb3RpbWVzKHhcXG90aW1lcyB6KSJdLFswLDEsIlxcZ2FtbWFfe3gseVxcb3RpbWVzIHp9IiwyXSxbMiwwLCJcXGFscGhhX3t4LHksen0iLDJdLFszLDEsIlxcYWxwaGFfe3kseCx6fSJdLFsyLDQsIlxcZ2FtbWFfe3gseX1cXG90aW1lczFfeiJdLFs1LDMsIjFfeVxcb3RpbWVzIFxcZ2FtbWFfe3gsen0iXSxbNCw1LCJcXGFscGhhX3t5LHgsen0iXV0=
	{(y\otimes x)\otimes z} && {y\otimes(x\otimes z)} \\
	{(x\otimes y)\otimes z} && {y\otimes (z\otimes x)} \\
	{x\otimes (y\otimes z)} && {(y\otimes z)\otimes x}
	\arrow["{\alpha_{y,x,z}}", from=1-1, to=1-3]
	\arrow["{1_y\otimes \gamma_{x,z}}", from=1-3, to=2-3]
	\arrow["{\gamma_{x,y}\otimes1_z}", from=2-1, to=1-1]
	\arrow["{\alpha_{x,y,z}}"', from=2-1, to=3-1]
	\arrow["{\alpha_{y,x,z}}", from=2-3, to=3-3]
	\arrow["{\gamma_{x,y\otimes z}}"', from=3-1, to=3-3]
{% endtikz %}

{% tikz braided-mon-cat-def-2 %}
% https://q.uiver.app/#q=WzAsNixbMCwyLCIoeFxcb3RpbWVzIHkpXFxvdGltZXMgeiJdLFsyLDIsInpcXG90aW1lcyAoeFxcb3RpbWVzIHkpIl0sWzAsMSwieFxcb3RpbWVzICh5XFxvdGltZXMgeikiXSxbMiwxLCIoelxcb3RpbWVzIHgpXFxvdGltZXMgeSJdLFswLDAsInhcXG90aW1lcyAoelxcb3RpbWVzIHkpIl0sWzIsMCwiKHhcXG90aW1lcyB6KVxcb3RpbWVzIHkiXSxbMCwxLCJcXGdhbW1hX3t4LHlcXG90aW1lcyB6fSIsMl0sWzAsMiwiXFxhbHBoYV97eCx5LHp9Il0sWzMsMSwiXFxhbHBoYV97eix4LHl9Il0sWzIsNCwiMV94XFxvdGltZXNcXGdhbW1hX3t5LHp9Il0sWzUsNCwiXFxhbHBoYV97eCx6LHl9IiwyXSxbNSwzLCJcXGdhbW1hX3t4LHp9XFxvdGltZXMgMV95Il1d
	{x\otimes (z\otimes y)} && {(x\otimes z)\otimes y} \\
	{x\otimes (y\otimes z)} && {(z\otimes x)\otimes y} \\
	{(x\otimes y)\otimes z} && {z\otimes (x\otimes y)}
	\arrow["{\alpha_{x,z,y}}"', from=1-3, to=1-1]
	\arrow["{\gamma_{x,z}\otimes 1_y}", from=1-3, to=2-3]
	\arrow["{1_x\otimes\gamma_{y,z}}", from=2-1, to=1-1]
	\arrow["{\alpha_{z,x,y}}", from=2-3, to=3-3]
	\arrow["{\alpha_{x,y,z}}", from=3-1, to=2-1]
	\arrow["{\gamma_{x,y\otimes z}}"', from=3-1, to=3-3]
{% endtikz %}

If $\gamma$ is such that $\gamma^2 = \textrm{Id}$, then we say that $\gamma$ is a **symmetry** on $\mathcal{C}$ and that $\mathcal{C}$ is a **symmetric monoidal category**.

Since symmetry is a *property* of a braided monoidal category, rather than being an extra structure on it, there are no new classes of functor or natural transformations between symmetric monoidal categories beyond those between braided monoidal categories. In other words, the functors and natural transformations between symmetric monoidal categories are just the functors and natural transformations between their underlying braided monoidal categories.

From now on suppose that $\mathcal{C}$ is a braided lax monoidal category with braiding $\gamma$. We shall also omit the unitor and associator morphisms form now on lest we go mad.

*Definition: Braided lax monoidal functor, Braided colax monoidal functor*  
Let $\mathcal{C},\mathcal{D}$ be braided monoidal categories. A lax monoidal functor $(F, \phi, i): \mathcal{C}\to\mathcal{D}$ is said to be to be **braided** if the following diagram commutes:
{% tikz braided-lax-mon-def %}
% https://q.uiver.app/#q=WzAsNCxbMCwwLCJGKHgpXFxvdGltZXMgRih5KSJdLFsyLDAsIkYoeSlcXG90aW1lcyBGKHgpIl0sWzAsMiwiRih4XFxvdGltZXMgeSkiXSxbMiwyLCJGKHlcXG90aW1lcyB4KSJdLFswLDEsIlxcZ2FtbWFfe0YoeCksRih5KX0iXSxbMiwzLCJGKFxcZ2FtbWFfe3gseX0pIiwyXSxbMCwyLCJcXHBoaV97eCx5fSIsMl0sWzEsMywiXFxwaGlfe3kseH0iXV0=
	{F(x)\otimes F(y)} && {F(y)\otimes F(x)} \\
	\\
	{F(x\otimes y)} && {F(y\otimes x)}
	\arrow["{\gamma_{F(x),F(y)}}", from=1-1, to=1-3]
	\arrow["{\phi_{x,y}}"', from=1-1, to=3-1]
	\arrow["{\phi_{y,x}}", from=1-3, to=3-3]
	\arrow["{F(\gamma_{x,y})}"', from=3-1, to=3-3]
{% endtikz %}

{% tikz braided-colax-mon-def %}
% https://q.uiver.app/#q=WzAsNCxbMCwwLCJGKHhcXG90aW1lcyB5KSJdLFsyLDAsIkYoeVxcb3RpbWVzIHgpIl0sWzAsMiwiRih4KVxcb3RpbWVzIEYoeSkiXSxbMiwyLCJGKHkpXFxvdGltZXMgRih4KSJdLFswLDEsIkYoXFxnYW1tYV97eCx5fSkgIl0sWzIsMywiXFxnYW1tYV97Rih4KSxGKHkpfSIsMl0sWzAsMiwiXFxwaGlfe3gseX0iLDJdLFsxLDMsIlxccGhpX3t5LHh9Il1d
	{F(x\otimes y)} && {F(y\otimes x)} \\
	\\
	{F(x)\otimes F(y)} && {F(y)\otimes F(x)}
	\arrow["{F(\gamma_{x,y}) }", from=1-1, to=1-3]
	\arrow["{\phi_{x,y}}"', from=1-1, to=3-1]
	\arrow["{\phi_{y,x}}", from=1-3, to=3-3]
	\arrow["{\gamma_{F(x),F(y)}}"', from=3-1, to=3-3]
{% endtikz %}

The relationship between $x\otimes y$ and $y\otimes x$ in braided monoidal categories allows us to express a compatibility condition between a lax and a colax structure on a functor, giving rise to the notion of a "bilax" monoidal functor. Note that this functor *need not neccesarily be braided lax/braided colax*. If it is both braided lax and braided colax, then it is said to be *braided bilax*. This is an unusual case where extra structure on objects (here categories) can induce classes of morphism between those objects which don't "respect" the object structure in the conventional sense.


*Definition: (Strong, Braided) Bilax monoidal functor*  
A **bilax monoidal functor** is a functor $F$ with both a lax monoidal structure $(\phi,i)$ and a colax monoidal structure $(\psi,j)$ such that the following diagram commutes:  

{% tikz bilax-functor-def-1 %}
% https://q.uiver.app/#q=WzAsNixbMCwxLCJGKHhcXG90aW1lcyB5XFxvdGltZXMgd1xcb3RpbWVzIHopIl0sWzAsMywiRih4XFxvdGltZXMgd1xcb3RpbWVzIHlcXG90aW1lcyB6KSJdLFsxLDAsIkYoeFxcb3RpbWVzIHkpXFxvdGltZXMgRih3XFxvdGltZXMgeikiXSxbMiwxLCJGKHgpXFxvdGltZXMgRih5KVxcb3RpbWVzIEYodylcXG90aW1lcyBGKHopIl0sWzIsMywiRih4KVxcb3RpbWVzIEYodylcXG90aW1lcyBGKHkpXFxvdGltZXMgRih6KSJdLFsxLDQsIkYoeFxcb3RpbWVzIHcpXFxvdGltZXMgRih5XFxvdGltZXMgeikiXSxbMCwxLCJGKDFfeFxcb3RpbWVzXFxnYW1tYV97eSx3fVxcb3RpbWVzIDFfeikiLDJdLFsyLDAsIlxccGhpX3t4XFxvdGltZXMgeSwgd1xcb3RpbWVzIHp9IiwyXSxbMSw1LCJcXHBzaV97eFxcb3RpbWVzIHcseVxcb3RpbWVzIHp9IiwyXSxbMiwzLCJcXHBzaV97eCx5fVxcb3RpbWVzIFxccHNpX3t3LHp9Il0sWzMsNCwiMV97Rih4KX1cXG90aW1lc1xcZ2FtbWFfe0YoeSksIEYodyl9XFxvdGltZXMgMV9GKHopIl0sWzQsNSwiXFxwaGlfe3gsd31cXG90aW1lcyBcXHBoaV97eSx6fSJdXQ==
	& {F(x\otimes y)\otimes F(w\otimes z)} & \\
	{F(x\otimes y\otimes w\otimes z)} && {F(x)\otimes F(y)\otimes F(w)\otimes F(z)} \\
	\\
	{F(x\otimes w\otimes y\otimes z)} && {F(x)\otimes F(w)\otimes F(y)\otimes F(z)} \\
	& {F(x\otimes w)\otimes F(y\otimes z)}
	\arrow["{\phi_{x\otimes y, w\otimes z}}"', from=1-2, to=2-1]
	\arrow["{\psi_{x,y}\otimes \psi_{w,z}}", from=1-2, to=2-3]
	\arrow["{F(1_x\otimes\gamma_{y,w}\otimes 1_z)}"', from=2-1, to=4-1]
	\arrow["{1_{F(x)}\otimes\gamma_{F(y), F(w)}\otimes 1_F(z)}", from=2-3, to=4-3]
	\arrow["{\psi_{x\otimes w,y\otimes z}}"', from=4-1, to=5-2]
	\arrow["{\phi_{x,w}\otimes \phi_{y,z}}", from=4-3, to=5-2]
{% endtikz %}

{% tikz bilax-functor-def-2 %}
% https://q.uiver.app/#q=WzAsNSxbMCwwLCJJIl0sWzIsMCwiRihJKSJdLFs0LDAsIkYoSVxcb3RpbWVzIEkpIl0sWzAsMiwiSVxcb3RpbWVzIEkiXSxbNCwyLCJGKEkpXFxvdGltZXMgRihJKSJdLFswLDEsImkiXSxbMiwxLCJGKFxcbGFtYmRhX0kpIiwyXSxbMywwLCJcXGxhbWJkYV9JIl0sWzMsNCwiaVxcb3RpbWVzIGkiLDJdLFsyLDQsIlxccHNpX3tJLEl9Il1d
	I && {F(I)} && {F(I\otimes I)} \\
	\\
	{I\otimes I} &&&& {F(I)\otimes F(I)}
	\arrow["i", from=1-1, to=1-3]
	\arrow["{F(\lambda_I)}"', from=1-5, to=1-3]
	\arrow["{\psi_{I,I}}", from=1-5, to=3-5]
	\arrow["{\lambda_I}", from=3-1, to=1-1]
	\arrow["{i\otimes i}"', from=3-1, to=3-5]
{% endtikz %}

{% tikz bilax-functor-def-3 %}
% https://q.uiver.app/#q=WzAsNSxbMCwwLCJJIl0sWzAsMiwiSVxcb3RpbWVzIEkiXSxbMiwwLCJGKEkpIl0sWzQsMCwiRihJXFxvdGltZXMgSSkiXSxbNCwyLCJGKEkpXFxvdGltZXMgRihJKSJdLFsxLDAsIlxcbGFtYmRhX0kiXSxbNCwzLCJcXHBoaV97SSxJfSIsMl0sWzQsMSwialxcb3RpbWVzIGoiXSxbMiwwLCJqIiwyXSxbMywyLCJGKFxcbGFtYmRhX0kpIiwyXV0=
	I && {F(I)} && {F(I\otimes I)} \\
	\\
	{I\otimes I} &&&& {F(I)\otimes F(I)}
	\arrow["j"', from=1-3, to=1-1]
	\arrow["{F(\lambda_I)}"', from=1-5, to=1-3]
	\arrow["{\lambda_I}", from=3-1, to=1-1]
	\arrow["{\phi_{I,I}}"', from=3-5, to=1-5]
	\arrow["{j\otimes j}", from=3-5, to=3-1]
{% endtikz %}

{% tikz bilax-functor-def-4 %}
% https://q.uiver.app/#q=WzAsMyxbMSwwLCJGKElfe1xcbWF0aGNhbHtDfX0pIl0sWzAsMSwiSV97XFxtYXRoY2Fse0R9fSJdLFsyLDEsIklfe1xcbWF0aGNhbHtEfX0iXSxbMSwyLCIxX3tJX1xcbWF0aGNhbHtEfX0iLDJdLFsxLDAsImkiXSxbMCwyLCJqIl1d
	& {F(I_{\mathcal{C}})} & \\
	{I_{\mathcal{D}}} && {I_{\mathcal{D}}}
	\arrow["j", from=1-2, to=2-3]
	\arrow["i", from=2-1, to=1-2]
	\arrow["{1_{I_\mathcal{D}}}"', from=2-1, to=2-3]
{% endtikz %}

Note that we can replace $\lambda_I$ with $\rho_I$ in the definition throughout because $\lambda_I = \rho_I$. Alos note that this is *not* one of those definitions where we just insist that "every diagram commutes". For example, $i\circ j \neq 1_{I_\mathcal{C}}$ in general.

We say a functor is **strong bilax** if the lax and colax structures are both strong. Note that in this case we actually have $\phi = \psi^{-1}$ and $i=j^{-1}$. "Strong bilax" is often shortened to **bistrong**.
We say a functor is **braided bilax** if the lax and colax structures are both braided.

The distinction between braided lax and bilax functors is parallel to the distinction between commutative monoifd snf bimonoids, and we will see later that this corresponds exactly to the structures that such functors preserve.

*Definition: Braided lax monoidal natural transformation, Braided colax monoidal natural transformation*  
These are just (co)lax natural transformations of the underlying (co)lax monoidal functors.


*Definition: Bilax monoidal natural transformation*  
When $F,G$ are bilax, a natural transformation $F \Rightarrow G$ is said to be **bilax monoidal** if it is both lax monoidal and colax monoidal.


[^2-theory]: There is an entire theory of 2-monads, largely due to Kelley, which formalises the resulting structure. Much of what we will discuss above is subsumed by this theory. See, for instance [here](https://ncatlab.org/nlab/show/doctrine) and [here](https://ncatlab.org/nlab/show/doctrinal+adjunction) as starting points

[^higher]: I am personally very interested in developing a systematic theory for describing and working with the myriad ways of directing coherence morphisms which occur in higher categories. 

[^higher-monoidal]: Why exactly two strengths? Why not just one as in the case of monoids, or why not many more? The case of monoidal structures on sets and on categories fits into a general story (conjectural, in some formulations) about monoidal structures on higher categories. Specifically, there is an equivalence between: $(n+k)$-categories which are trivial at level $k$ and below, $n$-categories with $k$ compatible monoidal structures, and $n$-categories with a monoidal structure which is suitably commutative. The aforementioned objects are called "$k$-tuply monoidal $n$-categories". A nice introduction to this phenomenon (among other things) is given in John Baez's ["What n-categories should be like"](https://math.ucr.edu/home/baez/n_categories/what.pdf).

[^usual]: In fact, it seems that these theorems are usually stated for the free monoidal category on a *single* object. However, I confess that I do not understand how one would obtain a 

[^morphisms]: As such, the coherence theorems we will present here only concerns commuting diagrams whose arrows are composed of the structural morphisms of the monoidal category (e.g. unitor, associator, braiding). In order to obtain a simi;ar description of commuting diagrams with non-structural morphisms, one would have to give a description of the free (braided/symmetric) monoidal category on a *categoy*. In full generality this is surely a hopeless task. Perhaps it would be more tractable if we were given some presentation of the category (over the category of graphs, say) by generators and relations, but even this sounds difficult.

[^alternative]: In fact, there are several traditional ways to formulate coherence theorems, one of which is a description of a class of diagrams which commute in any monoidal category. This can be obtained from our theorem by using a suitable universal property of free monoidal categories. It would be nice to examine the relationship between different statements of coherence theorems more closely in a future post, when I understand them better.

[^opposite]: Where $\mathcal{C}^{op}$ has the obvious monoidal structure inherited from $\mathcal{C}$