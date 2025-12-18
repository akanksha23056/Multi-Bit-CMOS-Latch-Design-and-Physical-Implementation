# Multi-Bit-CMOS-Latch-Design-and-Physical-Implementation
End-to-end VLSI implementation of a 1-bit and 4-bit CMOS latch, covering schematic design, stick diagrams, custom layout optimization, DRC/LVS closure, and post-layout verification including PVT and Monte Carlo delay analysis.
This project involved the complete design and physical implementation of a multi-bit CMOS latch, with a focus on understanding how schematic-level decisions translate into layout, timing, power, and variability at the physical level.

I began by designing the 1-bit CMOS latch schematic, followed by creating the corresponding stick diagram to plan transistor placement and routing. Using this as a reference, I implemented the initial custom layout and identified design issues related to inefficient metal layer usage, which led to unnecessary area overhead. Based on these observations, the layout was iteratively optimized to reduce metal complexity and improve compactness while maintaining functional correctness.

After finalizing the 1-bit latch layout, I extended the design to a 4-bit latch, ensuring consistent bit-wise behavior and uniform clock-to-Q delay across all bits. The final layouts achieved clean DRC and LVS closure, confirming layout–schematic equivalence.

To evaluate performance, I carried out pre-layout and post-layout power and delay analysis, allowing direct comparison of ideal and extracted designs. The latch was tested under worst-case PVT conditions (SS, 1.8 V, 125°C) to verify robustness. Additionally, I performed Monte Carlo simulations to analyze delay variation due to process fluctuations, extracting statistical metrics such as mean delay and range for both pre- and post-layout designs.

The final optimized design achieved a compact layout area of 21.3 μm², with improved post-layout delay characteristics and consistent timing across all bits. Through this project, I gained hands-on experience with the digital VLSI physical design flow, layout optimization, post-layout verification, and variability analysis, and developed a deeper understanding of how physical design choices impact circuit performance and reliability.
