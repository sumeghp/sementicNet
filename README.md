# Semantic Matrix Explorer

A high-performance, single-file Digital Humanities tool designed for **Distant Reading** and **Structural Text Analysis**. This tool transforms raw text into a dynamic knowledge graph and a mathematical adjacency matrix.

## Key Features

*   **NLP Concept Extraction:** Uses the `compromise.js` library to perform Part-of-Speech (POS) tagging, automatically isolating **Nouns** and **Adjectives** to filter out grammatical noise.
*   **Sequential Co-occurrence Logic:** Implements a sliding "Context Window" (2 to 10 words) to map relationships based on the actual narrative sequence of the text.
*   **Interactive Force-Directed Graph:** Built with `D3.js`, featuring a high-friction physics engine for stable, readable visualizations.
*   **Deep-Dive Interaction:** Click-to-Focus mode isolates specific nodes, highlighting their direct neighbors in red and dimming the rest of the network.
*   **Research-Grade Exports:** 
    *   **Adjacency Matrix (.CSV):** An $N \times N$ grid designed for linear algebra and statistical analysis.
    *   **Edge List (.CSV):** Compatible with professional network software like Gephi or Cytoscape.

## Methodology

### The Sliding Window Algorithm
The core of this tool is the **Sequential Window**. Instead of treating the text as an unordered collection of words, the algorithm processes the text in order.

1.  **Anchor Selection:** The system identifies a concept word.
2.  **Sequential Scan:** It looks a specific number of steps ahead in the sequence (determined by the user slider).
3.  **Link Creation:** If another concept is found within that specific sequence, a connection is recorded. If they appear together multiple times, the weight of that connection increases.

### Visual Encoding
*   **Node Radius:** Mapped to the square root of frequency to maintain a balanced visual hierarchy.
*   **Edge Thickness:** Directly represents the strength of the association between two concepts.
*   **Physics Engine:** Employs repulsion and link-gravity to naturally cluster related ideas into thematic groups.

## Technical Framework

*   **D3.js v7:** Handles data visualization and real-time physics simulation.
*   **Compromise.js:** Manages Natural Language Processing and POS tagging.
*   **Tailwind CSS:** Provides the responsive, utility-first UI styling.
*   **HTML5/JavaScript:** Fully client-side execution; no external server or database required.

## Usage Instructions

1.  **Input:** Paste a corpus (speeches, literature, or historical records) into the text area.
2.  **Configuration:** Adjust the **Context Window** slider. High values capture broad themes; low values capture immediate grammatical relationships.
3.  **Analysis:** Click **Build Matrix** to generate the visualization.
4.  **Exploration:** Hover over nodes for frequency counts; click nodes to isolate specific sub-networks.
5.  **Export:** Download the **Adjacency Matrix** for advanced statistical research in environments like Excel, R, or Python.
