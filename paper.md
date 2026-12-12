# Universal Melody DNA: A Multi-Layered Symbolic Representation of Expressive Musical Phrasing for Artificial Intelligence

**Author:** Marta Vakhtina (`mrtvhtn`)  
**Repository & Live Protocol:** `https://github.io`  
**Domain:** Computational Musicology, Music Information Retrieval (MIR), Expressive Performance Modeling  

---

## Abstract

Contemporary Music Information Retrieval (MIR) systems and Large Language Models (LLMs) predominantly rely on either raw audio spectrograms or quantized symbolic formats (such as standard MIDI and MusicXML). While quantized symbolic representations preserve pitch and metric structure, they systematically discard micro-timing, expressive rubato, and intentional breath pauses (*caesurae*) that define human musical interpretation. This paper introduces **Universal Melody DNA**, a lightweight, human-and-machine-readable symbolic protocol designed to encode expressive solo piano performances into four orthogonal data layers: absolute MIDI pitch, key-invariant semitone interval vectors, directional contour vectors, and continuous micro-timing pairs (note duration vs. inter-onset breath pauses). By explicitly modeling expressive pauses alongside pitch topology, this framework enables AI systems to recognize melodic identity across transpositions while simultaneously capturing the emotional dramaturgy of live human execution.

---

## 1. Introduction & Problem Statement

In expressive acoustic performance—particularly in solo piano repertoire—musical meaning emerges not merely from pitch sequences, but from temporal elasticity (*tempo rubato*) and acoustic silence. Existing symbolic encodings face two critical limitations when processed by text-based AI architectures:
1. **Transposition Sensitivity:** Absolute pitch representations fail to immediately group identical melodic motifs played in different keys without preprocessing.
2. **Loss of Expressive Phrasing:** Standard quantized notation strips away micro-durations and subjective breath pauses, rendering an emotional performance indistinguishable from a mechanical metronomic rendering.

To bridge the gap between human musical intuition and machine comprehension, we propose a transparent JSON symbolic schema that treats expressive micro-timing as a primary structural feature rather than performance noise.

---

## 2. The Four-Layer Symbolic Architecture

The **Universal Melody DNA** protocol formalizes any monophonic or top-voice expressive phrase $M$ as a four-dimensional vector sequence:

$$M = \{ P_{\text{MIDI}}, \Delta I, \vec{C}, T_{\text{micro}} \}$$

1. **Absolute Pitch Layer ($P_{\text{MIDI}}$):** Standard MIDI note integers ($n_i \in [0, 127]$, where $\text{C4} = 60$, $\text{D4} = 62$) providing exact tessitura and register context.
2. **Key-Invariant Interval Layer ($\Delta I$):** First-order discrete derivative in semitones, $\Delta I_i = n_i - n_{i-1}$. This guarantees invariance under transposition and instrument timbre shifts.
3. **Directional Contour Vector ($\vec{C}$):** Ternary melodic motion encoding ($\text{sgn}(\Delta I_i) \in \{-1, 0, +1\}$), representing downward motion, pitch repetition, and upward leaps, analogous to Parsons code.
4. **Micro-Timing & Breath Layer ($T_{\text{micro}}$):** Continuous time-value pairs $[d_{\text{sound}}, d_{\text{pause}}]$ measured in seconds or relative beat fractions, isolating note sustain from expressive inter-note silence.

---

## 3. Empirical Validation & Case Studies

The protocol was validated using real-time human keyboard capture across both canonical film/classical repertoire and original compositions:

* **Case Study A: Expressive Culmination Modeling (*Theme from Schindler's List*, John Williams — G minor).**  
  By capturing live phrasing, the protocol isolates high-tension expressive peaks through a heuristic rule (`pause_duration > 0.85s` combined with wide intervallic leaps `|ΔI| >= 7`). For instance, in the climactic phrase (`D5 → C5 → Eb5 → D5 → A4`), prolonged breath pauses on `Eb5` ($0.85\text{ s}$) and `A4` ($0.90\text{ s}$–$1.50\text{ s}$) mathematically encode the lyrical sigh characteristic of human performance.
* **Case Study B: Original Micro-Timing Compositions (*Miniature: Flight and Breath* & *Rain*, Marta Vakhtina).**  
  In *Rain*, octave leaps (`D5 → D6`, $\Delta I = +12$) with crisp staccato durations ($0.06\text{ s}$–$0.08\text{ s}$) and irregular pauses ($0.59\text{ s}$–$1.36\text{ s}$) transition into legato descending three-note motifs (`E5 → D5 → C5`), demonstrating how micro-timing vectors capture textural evolution from sparse droplets to continuous flow.

---

## 4. Potential Applications in Music & AI Research

This framework provides an open foundation for computational musicology, human-AI co-creativity, and expressive performance analysis:
* **Explainable Musical AI:** Provides LLMs with an immediate, text-native semantic representation of musical emotion without requiring heavy audio-to-MIDI neural inference pipelines.
* **Pedagogical & Analytical Applications:** Enables quantitative comparison between student performances and reference expressive profiles by measuring deviations in $T_{\text{micro}}$ rather than pitch errors alone.

---

## 5. Data Availability

The open-access machine-readable protocol and initial composer database (`John Williams`, `Wolfgang Amadeus Mozart`, `Edvard Grieg`, and `Marta Vakhtina`) are publicly hosted at:  
`https://github.io`
