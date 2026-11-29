# Enclosed


Fusion 360 3D CAD enclosures designed for **Week 1** and **Week 4**, featuring a redesigned main shell matched to the latest PCB revision, separated button carriers, and a dedicated display housing.

---

## Overview

This repository brings together the **Week 1** and **Week 4** mechanical enclosure designs built in **Autodesk Fusion 360**:

* **Week 1 Enclosure & Separate Button Parts:** Rebuilt to match the latest PCB layout, featuring wall notches/cutouts and separate 5-button and auxiliary 2-button parts for clean printing and assembly[cite: 2].
* **Week 4 Display Enclosure:** Purpose-built housing with a recessed viewing window, front-right oval and circular cutouts, internal alignment/mounting details, and top/side retention features[cite: 3].

---

## Visual Showcase & Design Breakdown

### Week 1 Enclosure & Separate Button Assemblies

![Week 1 Enclosure and Separate Button Parts](images/week1_enclosure_buttons.png)

* **Visual Appearance:** A dark rectangular outer shell with perimeter wall cutouts/notches, paired with a circular 5-cap button carrier and a compact 2-cap auxiliary part accented with contrasting gold/amber button caps[cite: 2].
* **Purpose & Function:** Protects the main PCB inside an updated shell while splitting the tactile button caps/carriers into standalone parts to avoid awkward overhangs, allow dual-color/contrasting prints, and keep button travel smooth[cite: 2].

### Week 4 Display Enclosure

![Week 4 Display Enclosure](images/week4_display_enclosure.png)

* **Visual Appearance:** A compact rectangular housing featuring a recessed display window on the left, one oval and two circular cutouts stacked on the right face, internal support/alignment posts, and raised rectangular retention tabs along the top and sides[cite: 3].
* **Purpose & Function:** Frames and shields the display module and adjacent front cutouts while providing external retention ribs/tabs and internal alignment geometry for solid mounting[cite: 3].

---

## Repository Structure

```text
enclosed/
├── README.md
├── images/
│   ├── week1_enclosure_buttons.png
│   └── week4_display_enclosure.png
└── stl/
    ├── week1_main_enclosure.stl
    ├── week1_buttons_5way.stl
    ├── week1_buttons_aux.stl
    └── week4_display_enclosure.stl
