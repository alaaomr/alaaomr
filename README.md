<img src="images/sea.svg" width="100%" alt="Alaa Mohamed. How few bits can you get away with? A small boat crosses a wave at night. 32 bits: smooth sailing. 4 bits: a bit bumpy. 1 bit: hold on.">

Hi, I'm Alaa, a fifth-year Electronics and Communications student at E-JUST in Egypt. I put AI models on FPGAs and try to make them small enough to run well there. The boat is what happens to a signal, or a model, when you keep taking bits away.

These are the questions I've been working on.

### Why is the chip waiting?

For our graduation project, my team put a small language model (SmolLM2) on an FPGA, using an open-source RISC-V accelerator called Ztachip. It worked, but slowly, so we counted where the cycles went. Many of them were spent waiting for memory. We moved to a board with a wider path to memory and counted again.

<img src="images/waiting.svg" width="100%" alt="On the first board, 42 of every 100 cycles were spent waiting for memory reads. On the second board, 13 were.">

The first part became a paper at JAC-ECC 2026. [You can read it here.](https://drive.google.com/file/d/1DuezWEE6lw9mWYS2A7queuNNptwg6l3x/view?usp=sharing)

### How precise do you need to be if the channel is noisy anyway?

This is my winter at KAUST. An FPGA compresses a picture and sends it over a wireless link. If the link is going to damage the picture anyway, maybe the FPGA can do its part with fewer bits. I'm finding out how few.

<img src="images/channel.svg" width="100%" alt="A pixel boat goes through a noisy channel and arrives with some wrong pixels. It is still a boat.">

### When do two symbols become one?

If you multiply the frequency of a signal, you multiply its phase too. Sometimes two different symbols land on the same point, and the receiver can't tell them apart. In a summer project with Sabancı University I worked out which multipliers are safe. The work led to a paper submitted to IEEE VCC.

<img src="images/phases.svg" width="100%" alt="Eight symbols with different phases. Multiplied by 2 they land on 4 points. Multiplied by 3 they stay 8 separate points.">

### Smaller things

- An SVM on the ZCU102 that runs 4.6 times faster than on the CPU, from my internship at Nile University.
- A [health monitor](https://github.com/alaaomr/IoT-Health-Monitoring-System-with-Emergency-Alerts) that sends a photo when your vital signs look wrong, built with a team.
- A [small vehicle](https://github.com/alaaomr/-Autonomous-Fire-Fighting-Vehicle-with-Wireless-Control) that finds a flame and puts it out, also with a team.

Most days I'm in Verilog, HLS, Vivado and Vitis, with Python, PyTorch and Brevitas for the models and MATLAB for the signals.

### The way here

<img src="images/places.svg" width="100%" alt="Dakahlia STEM High School until 2022. Alexandria since 2022, E-JUST. Fukuoka 2025 to 2026, Kyushu University, exchange semester. Thuwal this winter, KAUST.">

If one of these questions is yours too, write to me: [alaa.essa@ejust.edu.eg](mailto:alaa.essa@ejust.edu.eg) or [LinkedIn](https://www.linkedin.com/in/alaa-mohamed-86b924284/).
