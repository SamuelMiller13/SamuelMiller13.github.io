---
title: "Ultrasound Probe Prosthetic Glove"
excerpt: "A custom-fit, additively manufactured assistive device designed to help a nurse hold and position an ultrasound probe."
header:
  teaser: "assets/img/Screenshot 2026-12-17 152130.png"
gallery:
  - url: "/assets/img/Prosthetic1.jpeg"
    image_path: "/assets/img/Prosthetic1.jpeg"
    alt: "Final dual-motion prosthetic design, view 1"
  - url: "/assets/img/Prosthetic2.jpeg"
    image_path: "/assets/img/Prosthetic2.jpeg"
    alt: "Final dual-motion prosthetic design, view 2"
  - url: "/assets/img/Prosthetic3.jpeg"
    image_path: "/assets/img/Prosthetic3.jpeg"
    alt: "Final dual-motion prosthetic design, view 3"
  - url: "/assets/img/Prosthetic4.jpeg"
    image_path: "/assets/img/Prosthetic4.jpeg"
    alt: "Final dual-motion prosthetic design, view 4"
  - url: "/assets/img/image0%20%2812%29.jpeg"
    image_path: "/assets/img/image0%20%2812%29.jpeg"
    alt: "Initial documented prosthetic prototype during fitting on the needknower's hand, view 1"
  - url: "/assets/img/image1%20%285%29.jpeg"
    image_path: "/assets/img/image1%20%285%29.jpeg"
    alt: "Initial documented prosthetic prototype during fitting on the needknower's hand, view 2"
toc: true
toc_label: "On this page"
toc_sticky: true
---

<figure style="display:block; max-width:760px; margin:0 auto 1.5rem; text-align:center;">
  <a href="{{ '/assets/img/Prosthetic1.jpeg' | relative_url }}">
    <img src="{{ '/assets/img/Prosthetic1.jpeg' | relative_url }}" alt="Final dual-motion ultrasound probe prosthetic design" style="display:block; width:100%; max-height:440px; object-fit:contain; border-radius:6px;">
  </a>
  <figcaption style="font-size:0.85em; text-align:center;">Final prosthetic design with two rotational degrees of freedom.</figcaption>
</figure>

**Patient-specific design | Mechanical articulation | Polymer powder bed fusion**

## Introduction

This project focuses on the development of a custom prosthetic glove for a nurse with a partial hand who needs to hold and maneuver an ultrasound probe. Rather than attempting to replicate every function of a human hand, the device is designed around a specific occupational task: supporting the probe while allowing its orientation to be adjusted during use.

The project was continued as an approved alternative to the skateboard truck generative design assignment for CHBE 4200. The focus was shifted toward iterative CAD development, additive manufacturing, fit evaluation, and the mechanical design of a user-specific assistive device. The project explores many of the same engineering principles, including load paths, functional geometry, material selection, assembly clearance, and manufacturability.

## Design Objectives

- Securely support the ultrasound probe using a dedicated clasp rather than relying solely on the user's grip.
- Conform to the user's residual hand while distributing contact over a comfortable area.
- Allow the glove to be put on and removed without excessive force.
- Provide controlled probe articulation, including a spring-return hinge and a left-to-right swivel.
- Minimize unnecessary mass and bulk while retaining adequate stiffness at mechanical interfaces.
- Produce geometry suitable for additive manufacturing and subsequent design revisions.

## CAD Design and Assembly

The device consists of a custom glove shell, a C-shaped probe clasp, and a hinged interface connecting the two. The glove geometry was developed from a scan of the user's hand, providing a starting surface for the lofted shell. This approach allows the prosthetic to follow the user's anatomy instead of requiring the user to adapt to a standardized component.

The clasp is intended to retain the ultrasound probe while leaving its functional surfaces accessible. A torsion spring at the hinge was selected as the design approach for biasing the probe toward an upright position. The final design incorporates a second rotational degree of freedom so the probe can also be angled left and right when viewed from above. The hinge and swivel serve distinct positioning functions.

### Interactive Fusion Model

The embedded Fusion model allows the assembly to be inspected from different orientations, including the geometry of the glove and the interfaces used to attach the probe holder.

<div style="position:relative; width:100%; padding-top:75%; height:0; overflow:hidden; border:1px solid #d2d2d2; border-radius:6px; margin:1.25rem 0;">
  <iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf9ee19d446705059d?mode=embed" title="Interactive Fusion 360 prosthetic glove model" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0" style="position:absolute; top:0; left:0; width:100%; height:100%; border:0;"></iframe>
</div>

[Open the Fusion model in a separate window](https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf9ee19d446705059d?mode=embed)

<!-- Add a separate rendering of the full glove/probe assembly here if the project photographs do not already show it. -->

### Functional Geometry and Optimization

The design can be divided into regions that must retain their function and regions that can be modified to improve weight, compliance, or manufacturability. This is analogous to defining preserve geometry and obstacle geometry in a generative design study, although it does not imply that a completed generative design study was performed.

| Region | Design treatment | Rationale |
|---|---|---|
| Hand-contact surfaces | Preserve fit; refine local clearance | Distribute contact and accommodate the user's anatomy. |
| Probe clasp | Preserve probe interface | Maintain retention and access to the probe's functional surfaces. |
| Hinge and fastener interfaces | Preserve axes, holes and support material | Maintain alignment and transfer forces through the joint. |
| Hand and probe motion envelopes | Keep clear | Avoid interference during donning, removal and articulation. |
| Outer glove shell | Modify thickness and local geometry | Balance stiffness, weight and flexibility. |
| Wrist-to-palm transition | Explore rounded kerf slots | Increase local compliance without weakening the entire shell. |
| Swivel interface | Final design articulation feature | Allow controlled lateral positioning of the probe. |

## Design Iterations

### Initial Prototype — Needknower Fit Testing

Early development used the scanned hand geometry to create a conforming shell. PETG FDM prototyping preceded the powder-printed glove, but photographs of that earlier PETG prototype are not available. The photographs below show the initial documented prototype during direct fitting on the needknower's hand.

The powder-printed prototype revealed that matching the general shape of the hand was not sufficient by itself. The shell remained too rigid, and the narrow transition near the base of the palm was slightly tight. The design work considered an offset of approximately 1.5 mm from the scanned surface, a nominal shell thickness of approximately 1.5 mm, and a thicker wrist region of approximately 2 mm. These are iteration-stage dimensions rather than verified measurements of every region in the final part.

<div style="display:flex; flex-wrap:wrap; align-items:flex-start; gap:1rem; margin:1.5rem 0;">
  <figure style="display:block; flex:1 1 240px; min-width:0; margin:0; text-align:center;">
    <a href="{{ '/assets/img/image0%20%2812%29.jpeg' | relative_url }}">
      <img src="{{ '/assets/img/image0%20%2812%29.jpeg' | relative_url }}" alt="Initial documented prosthetic prototype fitted on the needknower's hand, view 1" style="display:block; width:100%; height:auto; max-height:460px; object-fit:contain; border-radius:6px;" loading="lazy">
    </a>
    <figcaption style="font-size:0.85em; text-align:center;">Initial prototype during on-hand fit testing — view 1.</figcaption>
  </figure>
  <figure style="display:block; flex:1 1 240px; min-width:0; margin:0; text-align:center;">
    <a href="{{ '/assets/img/image1%20%285%29.jpeg' | relative_url }}">
      <img src="{{ '/assets/img/image1%20%285%29.jpeg' | relative_url }}" alt="Initial documented prosthetic prototype fitted on the needknower's hand, view 2" style="display:block; width:100%; height:auto; max-height:460px; object-fit:contain; border-radius:6px;" loading="lazy">
    </a>
    <figcaption style="font-size:0.85em; text-align:center;">Initial prototype during on-hand fit testing — view 2.</figcaption>
  </figure>
</div>

### Final Design — Two Ranges of Motion

Feedback from the fitting led to two priorities: improving the fit and flexibility of the glove and giving the needknower more control over the probe's orientation. The compliance revisions explored additional clearance around the palm and rounded lateral kerf slots near the wrist-to-palm transition. These features are intended to allow local outward flex during donning and removal while preserving stiffness at the probe mount; their effectiveness still requires fit verification.

The final design incorporates two rotational degrees of freedom:

- **Hinge motion:** The torsion-spring hinge allows the probe to pivot relative to the glove, with the spring intended to bias it back toward its neutral position.
- **Lateral swivel motion:** A second rotational joint allows the probe to turn left and right when viewed from above, expanding the available positioning options without requiring the entire glove to rotate.

The four photographs below show different angles of the same final dual-motion design. They document the revised assembly and its two ranges of motion, rather than four separate prototype iterations. The photographs are not quantitative measurements of the angular range or spring-return performance.

<div style="display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:1rem; margin:1.5rem 0;">
  <figure style="display:block; min-width:0; margin:0; text-align:center;">
    <a href="{{ '/assets/img/Prosthetic1.jpeg' | relative_url }}">
      <img src="{{ '/assets/img/Prosthetic1.jpeg' | relative_url }}" alt="Final dual-motion prosthetic design, view 1" style="display:block; width:100%; height:auto; max-height:460px; object-fit:contain; border-radius:6px;" loading="lazy">
    </a>
    <figcaption style="font-size:0.85em; text-align:center;">Final dual-motion design — view 1.</figcaption>
  </figure>
  <figure style="display:block; min-width:0; margin:0; text-align:center;">
    <a href="{{ '/assets/img/Prosthetic2.jpeg' | relative_url }}">
      <img src="{{ '/assets/img/Prosthetic2.jpeg' | relative_url }}" alt="Final dual-motion prosthetic design, view 2" style="display:block; width:100%; height:auto; max-height:460px; object-fit:contain; border-radius:6px;" loading="lazy">
    </a>
    <figcaption style="font-size:0.85em; text-align:center;">Final dual-motion design — view 2.</figcaption>
  </figure>
  <figure style="display:block; min-width:0; margin:0; text-align:center;">
    <a href="{{ '/assets/img/Prosthetic3.jpeg' | relative_url }}">
      <img src="{{ '/assets/img/Prosthetic3.jpeg' | relative_url }}" alt="Final dual-motion prosthetic design, view 3" style="display:block; width:100%; height:auto; max-height:460px; object-fit:contain; border-radius:6px;" loading="lazy">
    </a>
    <figcaption style="font-size:0.85em; text-align:center;">Final dual-motion design — view 3.</figcaption>
  </figure>
  <figure style="display:block; min-width:0; margin:0; text-align:center;">
    <a href="{{ '/assets/img/Prosthetic4.jpeg' | relative_url }}">
      <img src="{{ '/assets/img/Prosthetic4.jpeg' | relative_url }}" alt="Final dual-motion prosthetic design, view 4" style="display:block; width:100%; height:auto; max-height:460px; object-fit:contain; border-radius:6px;" loading="lazy">
    </a>
    <figcaption style="font-size:0.85em; text-align:center;">Final dual-motion design — view 4.</figcaption>
  </figure>
</div>

## Mechanical Design and Load Cases

The main structural load path runs from the probe through the clasp, hinge, mounting region, and glove shell into the user's hand. A useful analysis must consider both external forces on the probe and internal loads at the hinge, as well as the separate deformation associated with putting on the glove.

### Proposed Load-Case Table

The following values are preliminary engineering assumptions for a future bench-test or simulation plan. They are not measured clinical forces, prescribed forces for patient use, or loads confirmed to have been applied in a completed simulation. A representative probe mass of 0.20 kg is assumed solely to illustrate how gravity and other load cases could be defined.

| Name of load | Magnitude | Proposed application location | Rationale |
|---|---:|---|---|
| Probe weight | 1.96 N | Probe center of mass, downward | Represents gravity for the assumed 0.20 kg probe. |
| Axial contact reaction | 10 N (assumed) | Probe contact face, along its axis | Represents a trial reaction force for a non-clinical fixture test. |
| Lateral reaction | 5 N (assumed) | Probe contact face, perpendicular to axis | Evaluates resistance to sideways loading and clasp movement. |
| Cable pull | 3 N (assumed) | Probe cable attachment | Represents a possible external disturbance from cable handling. |
| Hinge spring moment | 0.169 N·m (design target) | About the hinge axis | Corresponds to the previously considered minimum spring torque of 1.5 in·lbf. |
| Swivel twisting moment | 0.10 N·m (assumed) | About swivel axis | Provides an initial torsional load case for the final-design joint. |

### Preliminary Engineering Calculations

The assumed probe weight is calculated using:

<div style="text-align:center; margin:1rem 0;">
<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mi>W</mi><mo>=</mo><mi>m</mi><mi>g</mi><mo>=</mo><mn>0.20</mn><mo>×</mo><mn>9.81</mn><mo>=</mo><mn>1.96</mn><mtext>&nbsp;N</mtext></math>
</div>

The moment generated by a force about a joint depends on the perpendicular distance between its line of action and the joint axis:

<div style="text-align:center; margin:1rem 0;">
<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mi>M</mi><mo>=</mo><mi>F</mi><msub><mi>r</mi><mo>⊥</mo></msub></math>
</div>

For example, an assumed 10 N perpendicular load acting 30 mm from the hinge axis would produce a moment of 0.30 N·m. This illustrates why the mounting geometry and actual moment arms must be considered when evaluating the hinge and clasp. The spring torque is a positioning target, not the structural torque capacity of the hinge.

### Structural Constraints and Validation

A simplified simulation could constrain a representative support region of the glove shell and transfer forces from the probe through the clasp and hinge. The actual hand is compliant, so a fully fixed shell is only an initial approximation. A more representative model would account for contact, support from the hand, joint connections, and material deformation.

A preliminary safety factor of 2 can be used as an engineering screening objective for suitable structural components, consistent with the original course assignment. However, a stress-based safety factor alone cannot establish the safety, comfort, durability, or clinical suitability of the complete prosthetic. No completed stress, displacement, or safety-factor results are reported here.

## Additive Manufacturing and Material Selection

| Material / process | Role in development | Main consideration |
|---|---|---|
| PETG / FDM | Early physical prototyping | Accessible and useful for rapid fit and geometry checks; layer orientation affects performance. |
| PA12 nylon / SLS | Powder-printed fit prototype | Supports complex customized geometry without attached support structures; shell geometry still controls flexibility. |
| TPU | Candidate for flexible interfaces or liners | May improve local compliance, but requires separate retention, cleaning and compatibility evaluation. |
| Carbon-fiber-reinforced nylon | Alternative considered for rigid interfaces | Increased stiffness may benefit mounting regions, but is not necessarily desirable for a compliant glove shell. |

SLS uses a laser to consolidate selected regions of a polymer powder bed. The surrounding powder supports the part during fabrication, which is useful for curved, personalized shells and complex shapes. Powder removal, surface finishing, and checking the dimensions of small mechanical interfaces remain important after printing.

## Physical Prototype and Testing

The most important confirmed prototype feedback was that the glove was too rigid and slightly restrictive near the base of the palm. The additional request for lateral probe rotation also changed the design objectives. These findings are qualitative; quantitative retention, force, fatigue, and motion measurements have not yet been established.

| Validation activity | Status | What to evaluate |
|---|---|---|
| Physical glove fitting | Initial fit completed | Palm bottleneck and shell stiffness. |
| Revised donning and removal | Proposed | Ease of use and local deformation of the kerf regions. |
| Probe retention | Proposed bench test | Slippage, clasp release and fastener integrity using a suitable fixture. |
| Spring-return motion | Design documented in photographs; dynamic test pending | Hinge travel, neutral return and interference. |
| Lateral swivel motion | Design documented in photographs; dynamic test pending | Angular range, holding resistance and mechanical clearance. |
| Repeated loading | Proposed bench test | Wear, loosening, fatigue and permanent deformation. |

### Motion Demonstrations

The final-design photographs above document the two articulation mechanisms as still images. If animated demonstrations are required, separate hinge-return and lateral-swivel GIFs can be added to show continuous movement and clearance through the full travel. The still photographs do not establish measured travel angles or dynamic performance.

<!-- When the hinge-return GIF is available, replace the filename below with its actual path and uncomment the line. -->
<!-- ![Spring-return hinge demonstration]({{ '/assets/img/Prosthetic-Hinge.gif' | relative_url }}) -->

<!-- When the lateral-swivel GIF is available, replace the filename below with its actual path and uncomment the line. -->
<!-- ![Lateral swivel demonstration]({{ '/assets/img/Prosthetic-Swivel.gif' | relative_url }}) -->

## Project Gallery

{% include gallery caption="Final dual-motion design (four views) and initial on-hand prototype fitting (two views). Select an image to view it at full resolution." %}

## Discussion

### Powder Bed Fusion and Generative Design

Powder bed fusion and generative design are complementary because they address two different limitations in engineering. Generative design explores possible geometries based on functional interfaces, loads, objectives, and manufacturing constraints. Powder bed fusion offers a way to manufacture complex geometries that would otherwise be difficult to create with conventional machining or molding. Together, they can reduce unnecessary material, combine features, and enable designs that are more closely tailored to their intended use.

An automotive example is the seat bracket developed by General Motors in collaboration with Autodesk. In this proof-of-concept project, eight separate components were consolidated into one additively manufactured stainless-steel component. Autodesk reports that the selected design was 40% lighter and 20% stronger than the original bracket. The significance of this example is not simply the reduction in weight; it also shows how a design can be reconsidered at the assembly level rather than optimizing each existing component independently. [Source: Autodesk, General Motors generative design case study](https://www.autodesk.com/customer-stories/general-motors-generative-design).

The prosthetic glove offers a related opportunity at a smaller scale. Integrating mounting features and compliant regions into a personalized shell could reduce unnecessary hardware and simplify assembly. However, the hinge and swivel must retain their intended movement, so consolidation is only beneficial when it does not eliminate adjustability, serviceability, or access to replaceable hardware.

### Importance of Appropriate Load Cases

The quality of an optimized design depends directly on the forces, constraints, and objectives used to define it. For the prosthetic, the relevant loads include the weight of the ultrasound probe, reaction forces applied through the probe, cable disturbances, spring moments, and twisting loads at the swivel. These forces follow different paths through the clasp, joints, and glove shell. Evaluating gravity alone would not capture the range of mechanical demands that might occur during positioning or adjustment.

The proposed load table uses preliminary values to establish a starting point rather than presenting them as experimentally determined magnitudes. A better approach would involve weighing the actual probe, measuring its center of mass, collecting force and torque data using a bench fixture, and measuring spring torque over the full hinge travel. These data could then support separate load cases and realistic combinations of forces. It would also be useful to evaluate cyclic loading because repeated motion could cause fatigue or wear even when a component survives a single static test.

The support conditions are equally important. Treating the glove as completely fixed may be appropriate for a simplified initial analysis, but it does not capture the movement and compliance of the hand. The model should eventually be refined using contact conditions and physical measurements. Donning and removal require a separate assessment because large local deformation at the kerf slots is a different design problem from supporting a probe during ordinary positioning.

### Comparison of Manufacturing and Material Approaches

Instead of comparing two hypothetical metal skateboard hangers, this project compares the polymer prototyping approaches relevant to the actual prosthetic. PETG printed using FDM is useful because it allows quick adjustments and relatively inexpensive checks of fit and assembly. Its mechanical behavior is affected by layer bonding and print orientation, and surface finishing may be needed in areas that contact the user or interact with mechanical hardware.

PA12 nylon produced through SLS provides a different manufacturing approach. It enables complicated curved shells and openings without requiring attached support structures, which is particularly valuable for custom anatomical geometry. Nevertheless, the powder-printed glove remained too rigid around the base of the palm. This result illustrates that selecting a different material or printing process does not automatically solve a fit problem. Shell thickness, local geometry, and clearance remain essential design variables. A more compliant region or separate flexible interface could improve usability while preserving stiffness around the probe mount, but these alternatives need further testing. This is a qualitative comparison, not a controlled material-property study.

### Critique of Generative Design

Generative design is most valuable when a component has identifiable structural load paths and several competing geometric solutions. It can suggest material distributions that would be difficult to anticipate manually, especially for lightweight brackets or consolidated mounting structures. Its output, however, is only as useful as the assumptions behind the study. Unrealistic loads, overly rigid constraints, or missing obstacle geometry can produce a result that looks efficient but fails to assemble or function as intended.

For a personalized assistive device, mass minimization cannot be the only objective. Comfort, controlled flexibility, cleaning, ease of removal, and compatibility with the existing probe may be more important than achieving the lightest possible structure. The physical fitting of the nylon glove highlights the importance of keeping the user involved in the design process. A promising CAD geometry still needs physical evaluation to determine whether it solves the actual problem. Generative design would therefore be most useful for the rigid mounting regions of this device, while scan-based modeling and targeted compliance features may remain more appropriate for the glove itself.

## Conclusion and Next Steps

The prosthetic project demonstrates the relationship between personalized CAD geometry, additive manufacturing, and iterative physical feedback. The initial powder-printed prototype revealed two areas for continued development: the restrictive palm transition and insufficient shell flexibility. Additional lateral articulation was identified as a user requirement and incorporated into the final two-degree-of-freedom design.

The next steps are to evaluate the revised glove opening and kerf geometry, test the final swivel and spring-return hinge, measure realistic mechanical loads, and document the continuous motion of both joints. Clinical use would require additional appropriate review and validation, including retention, durability, skin-contact compatibility, and cleaning or disinfection. The prototypes documented here are engineering development and fit-evaluation devices, not clinically validated equipment.

## References

1. [Autodesk — General Motors: Generative Design in Automotive Manufacturing](https://www.autodesk.com/customer-stories/general-motors-generative-design).
2. [Autodesk — GM and Autodesk Generative Design Proof of Concept](https://adsknews.autodesk.com/en/news/gm-autodesk-using-generative-design-vehicles-future/).
